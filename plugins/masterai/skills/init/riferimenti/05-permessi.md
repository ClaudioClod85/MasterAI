# Fase 8 — Sicurezza: permessi, Policy, protezione delle rotte

Principio: **niente è accessibile senza un permesso, e ogni permesso passa da una Policy.** Si controllano sempre
i permessi, mai i ruoli (unica eccezione: `Gate::before` per il super amministratore).

## Modello dei permessi

Pacchetto `spatie/laravel-permission` (tabelle pubblicate e migrate, cache dei permessi normale).

`app/Authorization/` è l'**unica fonte dei nomi dei permessi**:

| File | Contenuto |
|---|---|
| `Resource.php` (enum, valori nella lingua del progetto) | Le aree: `Users = 'utenti'`, `Roles = 'ruoli'` (e quelle delle fasi successive). Metodi: `actions()` (azioni previste per l'area), `label()`, `description()`, `permission(Action)` → `"<area>.<azione>"`, `permissions()`, `allPermissions()` statico, `toGroup()` e `groups()` statico (l'area come gruppo di caselle per la pagina dei ruoli) |
| `Action.php` (enum) | Standard: `View = 'visualizza'`, `Create = 'crea'`, `Update = 'modifica'`, `Delete = 'elimina'` (`standard()`), più le azioni speciali aggiunte quando servono (es. `Impersonate = 'impersona'`, fase 11). `label()` per l'interfaccia |
| `UserRole.php` (enum) | Ruoli **di sistema**: `SuperAdmin = 'super-admin'` più i ruoli di `{{RUOLI}}`. `label()` (nome visibile iniziale) e `permissions()` (permessi **iniziali**: super admin nessuno, perché passa da `Gate::before`; `amministratore` tutti; gli altri nessuno salvo indicazioni dell'utente) |

- I permessi non si scrivono mai come stringhe sparse nel codice applicativo: `Resource::Users->permission(Action::View)`.
  Nei test e nelle viste la stringa va bene.
- Un utente ha **un solo ruolo**.

## Ruoli nel database

Modello `App\Models\Role` che estende quello del pacchetto, con colonne aggiunte `label` (nome visibile, unico) e
`description`; `name` è il nome tecnico, immutabile. Metodi: `createWithLabel(label, description, permessi)`
(ricava `name` dall'etichetta), `isSuperAdmin()`, `isSystem()` (è un caso di `UserRole`), `hasUsers()`,
`permissionNames()`, `toOption()`. Configura il pacchetto per usare questo modello.

## Seeder `RolesAndPermissionsSeeder` (rieseguibile, gira a ogni deploy)

- Crea i permessi mancanti (`Resource::allPermissions()`) e i ruoli di sistema mancanti con etichetta e permessi iniziali.
- **Non sovrascrive mai** i permessi dei ruoli esistenti (si gestiscono da `/ruoli`). Un permesso **appena creato**
  lo assegna ai ruoli di sistema che lo prevedono in `UserRole::permissions()`.
- Svuota la cache dei permessi del pacchetto prima e dopo.

## Super amministratore

- `Gate::before` in `AppServiceProvider`: un utente con il ruolo `super-admin` supera ogni controllo, **salvo** le
  regole "per tutti" delle Policy (`UserPolicy::forbiddenForEveryone()`, `RolePolicy::forbiddenForEveryone()`): se
  una di queste restituisce vero, `Gate::before` nega invece di concedere.
- `User::isSuperAdmin()`; il ruolo super admin lo assegna solo un super admin.

## Policy

- `App\Policies\ResourcePolicy` (astratta), base di tutte le Policy: dichiara `resource()` e collega le abilità
  standard ai permessi (`viewAny`, `view` → `View`; `create`; `update`; `delete`) con un metodo protetto
  `allows($user, Action)` che usa `checkPermissionTo` (restituisce falso, invece di un'eccezione, se il permesso non esiste).
- Ogni modello in `app/Models` ha una Policy che estende `ResourcePolicy`. Per restringere un'abilità: override che
  chiama `parent::` e aggiunge condizioni, **mai allargarla** senza il permesso.
- Un'azione che non è CRUD (impersonare, esportare, approvare…) diventa un caso di `Action`, aggiunto alle
  `actions()` della sua area, con un metodo nella Policy che usa `allows`. Mai controlli solo nel controller.
- Regole che valgono per tutti, super admin compreso, in un metodo statico `forbiddenForEveryone($user, $ability, $target)`.
- Regole sullo *stato della sessione* (es. "non durante un'impersonificazione") in un middleware sulla rotta.

## Rotte

- Ogni rotta ha `auth` **e** `->can(<abilità>, <Classe>)` (elenchi, creazione) o `->can(<abilità>, '<parametro>')`
  (singolo record), che passa dalla Policy. Le API seguono le stesse regole.
- Eccezioni (rotte pubbliche o con solo login) **elencate e verificate** in un test: inizialmente `/login` e le pagine
  di accesso da ospite, `/up`, `/` (nessun dato), `/logout`; poi quelle aggiunte con una decisione scritta in
  `docs/contesto.md` (es. il proprio profilo).
- Anche ciò che si vede dipende dalla Policy: menu da `navigation` con `can`, bottoni dai flag `can.*` passati dal controller.
- La Policy decide *se* si accede; uno scope della query decide *cosa* si vede. Entrambi testati.

## Reti di sicurezza automatiche (test)

- `tests/Feature/Authorization/RouteProtectionTest.php`: scorre tutte le rotte registrate e fallisce se una non ha
  `auth` e un middleware `can`, salvo l'elenco esplicito delle eccezioni (con il motivo accanto a ciascuna). Le rotte
  dei pacchetti di sviluppo si ignorano.
- `tests/Feature/Authorization/PolicyCoverageTest.php`: ogni modello in `app/Models` ha una Policy registrata.

## Helper di test in `tests/Pest.php`

`seedRolesAndPermissions()`, `userWithRole(UserRole $ruolo)`, `userWithPermissions(...$permessi)` (nessun permesso =
utente senza accessi), `customRole($etichetta, $permessi)` (ruolo non di sistema), `runSeeder($classe)` (esegue un
seeder senza `artisan db:seed`, che in produzione chiede conferma: serve per provare i seeder con ambiente "production").

## Test della fase

Unit: `Resource` e `Action` (azioni, nomi dei permessi, gruppi), `UserRole` (permessi iniziali). Feature:
seeder (risultato, rieseguibilità, non sovrascrive, permesso nuovo ai ruoli di sistema), `Gate::before` con le regole
per tutti, protezione delle rotte, copertura delle Policy.
