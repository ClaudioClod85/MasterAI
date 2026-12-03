# Fase 9 — Autenticazione

Login classico con email e password e sessione Laravel. **Nessuna registrazione pubblica**, nessuna verifica
dell'email, nessun 2FA (possibili sviluppi futuri da scrivere in `docs/contesto.md`).
Gli indirizzi sono nella lingua del progetto: qui in italiano, da tradurre se `{{LINGUA}}` è un'altra.

## Utenti

- Colonna `users.deactivated_at` (nullable): gli utenti **non si eliminano**, si disattivano e si riattivano
  (lo storico resta collegato alla persona). Metodi `isActive()`, `deactivate()`, `reactivate()`; scope
  `onlyActive()` usato da login e link per la password.
- `User::changePassword(string $password)`: salva la password e rinnova il `remember_token` (chi aveva "ricordami"
  su altri dispositivi esce). Parametri con la password marcati `#[\SensitiveParameter]`.
- Modello con attributi `Fillable` espliciti e `Hidden` per `password` e token.

## Login e logout

| Rotta | Accesso | Pagina |
|---|---|---|
| `GET/POST /login` | Solo ospiti | `auth/Login` |
| `POST /logout` | Autenticati | — |

- Form Request `LoginRequest`: al massimo **5 tentativi** per combinazione email + IP, poi blocco temporaneo con il
  messaggio dei secondi di attesa.
- **Stesso messaggio** per credenziali sbagliate e per utenza disattivata: il modulo non rivela quali utenze esistono.
- "Ricordami" facoltativo; rigenerazione della sessione dopo il login; dopo il logout sessione invalidata e token rigenerato.
- Middleware `EnsureUserIsActive` nel gruppo `web`: se l'utente collegato (anche con "ricordami") risulta
  disattivato, viene fatto uscire alla richiesta successiva e portato al login con un messaggio.

## Link per scegliere la password: recupero e invito

Un enum `App\Authentication\PasswordLink` con due casi, che concentra tutto ciò che li distingue:

| | `Reset` (recupero) | `Invitation` (invito) |
|---|---|---|
| Broker di Laravel | `users` | `invites` (stessa tabella dei token: un nuovo link annulla il precedente) |
| Validità | 60 minuti | 3 giorni |
| Pagina | `GET /reimposta-password/{token}` (nome rotta `password.reset`, quello che Laravel si aspetta) | `GET /attiva-account/{token}` |
| Invio del modulo | `POST /reimposta-password` | `POST /attiva-account` |

Metodi: `broker()`, `expiresInMinutes()`, `expiresInText()` (per le email), `routeName()`, `storeRouteName()`,
`url($token)`, `pageTitle()`, `successMessage()`, `invalidMessage()`, `send(User)` (crea il token e invia la mail;
non invia a utenze disattivate), `mail(User, $token)`.

- Nell'URL c'è **solo il token**, mai l'email: chi imposta la password scrive la propria email nel modulo.
- Link a **uso singolo**; dopo l'uso, `changePassword()` e login automatico (o ritorno al login: scegli e annota).
- `User::sendPasswordResetNotification()` usa `PasswordLink::Reset` (email propria, non la notifica standard).

## Recupero password

| Rotta | Accesso | Pagina |
|---|---|---|
| `GET /password-dimenticata` | Solo ospiti | `auth/ForgotPassword` |
| `POST /password-dimenticata` | Solo ospiti, `throttle:5,1` | — |

- Risposta **identica** per email registrate e non (e per utenze disattivate). Il broker limita a un link al minuto
  per utenza.
- Pagina per scegliere la password unica per recupero e invito: `auth/SetPassword`, con titolo e messaggi presi da
  `PasswordLink`. Validazione con un trait comune `ValidatesNewPassword` (usa `Password::defaults()` e la conferma).

## Seeder degli utenti

| Seeder | Cosa fa | Dove gira |
|---|---|---|
| `SuperAdminSeeder` | Crea o promuove il super amministratore da `config('{{SLUG_DB}}.super_admin')`. Se manca la password: in locale ne genera una casuale e la stampa **una volta**; fuori dal locale si ferma con un errore | Ovunque |
| `DemoUsersSeeder` | Un utente finto per ruolo di sistema: `<ruolo>@example.test`, password `password`. Rifiuta di girare in produzione | Locale e test da browser |
| `DatabaseSeeder` | `RolesAndPermissionsSeeder` e `SuperAdminSeeder`; in locale anche i demo | |

## Sicurezza

- Limiti di tentativi su ogni modulo pubblico. Attenzione: `throttle:5,1` è condiviso per IP fra le rotte che lo
  usano; valuta limiti con nome per rotta (vedi `lezioni-apprese.md`).
- Nessun dato personale nei log, negli URL o nei messaggi d'errore.

## Test della fase

Login riuscito, fallito, utenza disattivata (stesso messaggio), limite dei tentativi, logout, uscita forzata di un
utente disattivato anche con "ricordami"; recupero: risposta identica, email inviata solo alle utenze attive, link
scaduto, link riusato, regole della password, rinnovo del `remember_token`; invito: validità di 3 giorni, nuovo link
che annulla il precedente; seeder (in locale, in produzione senza password, rieseguibilità). Test da browser
`@critico`: login e logout, recupero password fino all'email in Mailpit (o con il mailer di test).
