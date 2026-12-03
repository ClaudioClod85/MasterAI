# Fase 10 — Utenti e ruoli

## Gestione utenti (area `utenti`)

| Rotta | Abilità (Policy) | Pagina / note |
|---|---|---|
| `GET /utenti` | `viewAny` → `utenti.visualizza` | `users/Index`: ricerca per nome o email, filtro per ruolo e per stato, 25 per pagina (`AppTable`, `AppPagination`), azioni di riga con `IconAction` |
| `GET /utenti/nuovo`, `POST /utenti` | `create` → `utenti.crea` | `users/Create`: nome, email, ruolo; scelta con `ChoiceCard` tra **invito via email** (consigliato, link valido 3 giorni) e **password impostata** dall'amministratore |
| `GET /utenti/{user}/modifica`, `PUT /utenti/{user}` | `update` → `utenti.modifica` | `users/Edit`: dati e ruolo (il ruolo solo con `changeRole`) |
| `PUT /utenti/{user}/password`, `POST /utenti/{user}/invito` | `update` | Password impostata dall'amministratore, oppure nuovo link via email |
| `POST /utenti/{user}/disattiva`, `/riattiva` | `deactivate` / `reactivate` | Con conferma; nessuna eliminazione dall'interfaccia |

- I campi comuni di creazione e modifica stanno in un componente `users/UserFields.vue`; le regole comuni in una
  Form Request base `UserRequest` estesa da `StoreUserRequest` e `UpdateUserRequest`.
- Verso Vue l'utente passa solo da `UserResource` (con `with('roles')`, niente N+1): mai il modello intero.
  Una Resource singola come prop: `UserResource::make($user)->resolve($request)`.
- Le pagine ricevono i flag `can.*` (es. `can.create`, `can.update`, `can.deactivate`) per mostrare i bottoni.
- Opzioni dei ruoli assegnabili: solo quelli che l'utente corrente può assegnare.

### Regole di `UserPolicy` (estende `ResourcePolicy`)

- `NEVER_ON_SELF = ['changeRole', 'deactivate', 'reactivate', 'delete', 'impersonate']`: nessuno, nemmeno il super
  admin, le esercita sulla propria utenza (in `forbiddenForEveryone`, rispettata da `Gate::before`).
- Un super admin lo modifica, disattiva o cambia password solo un altro super admin (`update` lo esclude, e il super
  admin passa da `Gate::before`).
- `changeRole`, `deactivate`, `reactivate` richiedono `update` più le regole sopra.
- `assignRole(User, Role)`: mai il ruolo super admin (salvo da super admin); serve `crea` o `modifica` sugli utenti;
  chi assegna deve avere **tutti** i permessi del ruolo (`User::hasEveryPermission()`).

## Gestione ruoli (area `ruoli`)

| Rotta | Abilità | Pagina / note |
|---|---|---|
| `GET /ruoli` | `viewAny` → `ruoli.visualizza` | `roles/Index`: una card per ruolo (`RoleCard`) con numero di persone, permessi concessi sul totale e riepilogo area per area; griglia `md:grid-cols-2 xl:grid-cols-3`; il super admin non si elenca |
| `GET /ruoli/nuovo`, `POST /ruoli` | `create` → `ruoli.crea` | `roles/Create`: nome visibile, descrizione, permessi per area (`PermissionGroups`, con "Tutta l'area") |
| `GET /ruoli/{role}/modifica`, `PUT /ruoli/{role}` | `update` → `ruoli.modifica` | `roles/Edit` (stesso modulo, `RoleForm`) |
| `DELETE /ruoli/{role}` | `delete` → `ruoli.elimina` | Dalla pagina di modifica, con conferma |

### Regole anti-escalation (`RolePolicy`, `RoleRequest`)

- Si concedono solo i permessi che si hanno (`User::grantablePermissions()`; il super admin li ha tutti).
- Non si modifica né si elimina **il proprio ruolo**, né un ruolo che ha permessi che non si hanno.
- Per tutti, super admin compreso (`RolePolicy::forbiddenForEveryone`): il ruolo super admin è fisso (nessuna
  modifica), i ruoli di sistema non si eliminano, un ruolo assegnato a qualcuno non si elimina.
- Il nome tecnico non cambia; l'etichetta è unica.

## Menu

Voci "Utenti" e "Ruoli" in `navigation`, visibili con `viewAny` sulle rispettive classi; icone da `AppIcon`.
La home mostra i riquadri delle sezioni visibili.

## Test della fase

Per ogni rotta: ospite → login, senza permesso → 403, con permesso → 200 e contenuto (`assertInertia` con componente
e dati). Ogni abilità di `UserPolicy` e `RolePolicy` con dataset Pest (permesso sì/no × casi speciali: se stessi,
super admin, ruolo con più permessi, ruolo di sistema, ruolo assegnato). Validazione di ogni campo con i messaggi
nella lingua del progetto. Elenchi senza N+1. Vitest per `UserFields`, `RoleCard`, `PermissionGroups` e le pagine.
Browser `@critico`: un amministratore apre l'elenco utenti dal menu, crea un utente con invito, disattiva e riattiva;
crea un ruolo e lo assegna. Helper in `tests/e2e/support/users.js`: `createUserAsAdmin`, `logout`, `uniqueEmail`.
