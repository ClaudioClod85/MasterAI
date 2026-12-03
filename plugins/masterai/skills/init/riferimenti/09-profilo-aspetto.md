# Fase 12 — Profilo e aspetto

Il profilo è diviso in sezioni con `SectionTabs`, una rotta per sezione; le sezioni sono elencate in un solo
componente `profile/ProfileSections.vue` (una sezione nuova si aggiunge lì).

| Rotta | Accesso | Pagina |
|---|---|---|
| `GET /profilo` | Solo login (eccezione elencata: mostra solo i propri dati) | `profile/Edit` — scheda **Account**: nome, email e ruolo in lettura; cambio password |
| `PUT /profilo/password` | Solo login, `throttle:5,1`, `not-impersonating` | Serve la password attuale; nuova password con `ValidatesNewPassword`; `changePassword()` |
| `GET /profilo/aspetto` | Solo login (eccezione elencata) | `profile/Appearance` — scheda **Aspetto** |
| `PUT /profilo/aspetto` | Solo login, `not-impersonating` | Salva le preferenze |

Nome ed email li modifica solo un amministratore (eventuale modifica da parte dell'utente: sviluppo futuro).

## Preferenze di aspetto

- Salvate **nel database**, per utente (seguono la persona su ogni computer): colonne `users.theme` e
  `users.menu_position` con cast agli enum `App\Appearance\Theme` (tema del marchio, con valore `{{SLUG}}` o il nome
  del marchio, e `arcobaleno` se scelto nell'intervista) e `App\Appearance\MenuPosition` (`laterale`, `alto`), ognuno
  con `label()` e `description()`. Metodo `User::changeAppearance(Theme, MenuPosition)`.
- La scelta "menu ridotto" resta invece nel browser (dipende dallo schermo).
- La pagina usa `ChoiceCard` con uno slot `preview` che mostra un'anteprima del tema (`data-theme` sull'anteprima) e
  della posizione del menu.
- Il layout applica `data-theme` e la posizione del menu dalle `preferences` del prop condiviso `auth.user`.
- Un tema nuovo: caso in `Theme`, blocco `[data-theme='…']` in `app.css` con contrasti verificati, riga nella skill `frontend`.

## Test della fase

Profilo: accesso solo da autenticati, cambio password (password attuale sbagliata, regole, limite, divieto durante
l'impersonificazione, rinnovo del "ricordami"). Aspetto: valori validi e non validi, salvataggio, divieto durante
l'impersonificazione, preferenze nel prop condiviso. Vitest: `SectionTabs`, pagina Aspetto, layout con tema e menu.
Browser: cambio del tema e della posizione del menu, che restano dopo un nuovo login.
