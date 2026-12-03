# Fase 11 — Impersonificazione ("Accedi come")

Un utente con il permesso giusto entra nell'applicazione come un altro utente, per vedere ciò che vede lui.
Non deve mai servire ad avere più poteri, e tutto ciò che si fa viene registrato.

## Permessi

- Nuova azione `Action::Impersonate = 'impersona'`, aggiunta alle azioni dell'area `utenti` (permesso `utenti.impersona`).
- Nuova area `Resource::Impersonations = 'impersonificazioni'` con la sola azione `View` (il registro lo scrive solo
  l'applicazione). Il ruolo `amministratore` ha entrambi i permessi.
- `UserPolicy::impersonate($user, $target)`: serve `utenti.impersona`; mai sé stessi e mai un'utenza disattivata
  (regole per tutti, in `forbiddenForEveryone`: entrare come un'utenza disattivata la riattiverebbe di fatto); mai un
  super admin (salvo da un altro super admin, via `Gate::before`); mai qualcuno con permessi che `$user` non ha.

## Rotte

| Rotta | Accesso | Note |
|---|---|---|
| `POST /utenti/{user}/impersona` | `->can('impersonate', 'user')` + middleware `not-impersonating` | Dall'elenco utenti o dalla scheda utente; porta alla home |
| `POST /impersonificazione/termina` | Solo login (eccezione elencata in `RouteProtectionTest`) | "Torna al mio account": riporta all'account salvato in sessione |
| `GET /impersonificazioni` | `viewAny` → `impersonificazioni.visualizza` | Registro: elenco paginato |
| `GET /impersonificazioni/{impersonation}` | `view` | Dettaglio con le azioni. Il record arriva come prop `record`, perché `impersonation` è il prop condiviso del banner |

Nel menu il registro sta in un gruppo "Log" → "Impersonificazioni".

## `App\Authentication\Impersonator`

- `start($impersonator, $target, $request)`: crea il record, salva il suo id in sessione, fa il login come `$target`.
- `current()`, `isActive()`, `canStart($actor, $target)` (per mostrare "Accedi come").
- `stop($request, ImpersonationEndReason $motivo)`: chiude il record e torna all'account originale.
- `record($request, $response)`: registra un'azione.
- Enum `ImpersonationEndReason`: `Manual = 'manuale'`, `Logout = 'uscita'`, `Revoked = 'revocata'`, con `label()`.

## Durante un'impersonificazione

- Banner in cima a ogni pagina (`ImpersonationBanner`, nel layout) con chi sta impersonificando chi e il bottone
  "Torna al mio account"; prop condiviso `impersonation` (nomi di chi impersonifica e di chi è impersonificato).
- "Esci" è nascosto; se chiamato, esce del tutto (motivo `uscita`).
- Vietati, con il middleware `not-impersonating`: avviarne un'altra, cambiare la password del profilo, salvare le
  preferenze di aspetto.
- Middleware `TrackImpersonation`, a **ogni richiesta**: se chi impersonifica ha perso il permesso o l'utente
  impersonificato è stato disattivato, si torna all'account originale; se chi impersonifica è stato disattivato,
  escono tutti (motivo `revocata`).

## Registro

- Tabella `impersonations`: chi, come chi, inizio, fine, motivo di fine, IP.
- Tabella `impersonation_actions`: metodo HTTP, nome della rotta, percorso **senza query string**, esito HTTP, se ci
  sono stati errori di validazione, **solo i nomi** dei campi inviati (mai i valori; esclusi `_token` e `_method`).
- Modelli `Impersonation` e `ImpersonationAction` con le loro Policy (estendono `ResourcePolicy`, area
  `impersonificazioni`; nessuna creazione o modifica dall'interfaccia).
- Pagine `impersonations/Index` (elenco: chi, come chi, inizio, durata, motivo) e `impersonations/Show` (dettaglio e
  azioni, date formattate con `format.js`). Nessuna cancellazione o scadenza per ora: da decidere e annotare.

## Test della fase

Ogni regola di `impersonate` con dataset; avvio, ritorno, uscita; banner e prop condivisi; divieti durante
l'impersonificazione; revoca a metà sessione (permesso tolto, utente disattivato, chi impersonifica disattivato);
registro delle azioni (nessun valore dei campi, nessuna query string); pagine del registro con i tre casi di accesso.
Helper `startImpersonation($impersonator, $target)` in `tests/Pest.php`. Browser `@critico`: avvio dall'elenco
utenti, banner visibile, ritorno al proprio account.
