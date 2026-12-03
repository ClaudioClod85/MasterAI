# Fase 5 — Laravel e strumenti di qualità

## Creare il progetto

- Il repository contiene già `docs/masterai.md` e `.devcontainer/`: crea Laravel in una cartella temporanea con
  `composer create-project laravel/laravel` (senza starter kit: le pagine le costruisci tu) e sposta i file nella
  radice senza sovrascrivere ciò che c'è. Togli file del modello di Laravel che non servono al progetto
  (changelog del modello, workflow GitHub del modello, configurazioni di servizi esterni del modello).
- `composer.json`: `name` `{{VENDOR}}/{{SLUG}}`, `description` con `{{DESCRIZIONE}}`, `license` `proprietary`,
  `require.php` uguale alla versione minore scelta (`^<PHP>`).
- Laravel installa già Pint, Pail, Tinker e un file `CLAUDE.md`/`AGENTS.md` del modello: `CLAUDE.md` lo riscrivi nella
  fase 6, `AGENTS.md` diventa un rimando di due righe a `CLAUDE.md`.

## Configurazione

- `.env.example`: `APP_NAME="{{NOME}}"`, `APP_LOCALE`/`APP_FALLBACK_LOCALE` = `{{LINGUA}}`, `APP_FAKER_LOCALE`
  corrispondente (es. `it_IT`), `DB_CONNECTION=mysql` con database e utente `{{SLUG_DB}}` e password vuota,
  righe `SUPER_ADMIN_EMAIL`, `SUPER_ADMIN_NAME`, `SUPER_ADMIN_PASSWORD` (vuote o commentate).
- `config/{{SLUG_DB}}.php`: configurazione propria del progetto. Contiene `super_admin` (`email`, `name`,
  `password` da `env()`, con predefiniti `{{SUPER_ADMIN_EMAIL}}` / `{{SUPER_ADMIN_NOME}}` e password senza
  predefinito). Nel resto del codice si legge solo con `config('{{SLUG_DB}}.…')`: `env()` solo in `config/`.
- Disattiva la rotta pubblica dei file del disco `local` (`serve => false` in `config/filesystems.php`):
  i file privati passano da un controller con Policy.
- Regole delle password (`Password::defaults()` in `AppServiceProvider`): almeno 10 caratteri, maiuscole e
  minuscole, almeno un numero.
- Traduzioni di validazione nella lingua del progetto in `lang/{{LINGUA}}/validation.php` (messaggi completi, nomi
  dei campi comuni in `attributes`). Anche i test girano in quella lingua.
- `trustProxies` in `bootstrap/app.php` (vedi `02-ambiente.md`).

## Stile e analisi statica

- **Ogni file PHP** inizia con `declare(strict_types=1);`. Aggiungilo a tutti i file del modello di Laravel
  (anche `config/`, `routes/`, `database/`, `bootstrap/`, `public/index.php`, test) e attiva la regola in `pint.json`
  (`"preset": "laravel"`, regola `declare_strict_types`).
- `phpstan.neon` con Larastan: percorsi `app/`, `routes/`, `database/`; livello di partenza 6, con il commento che
  si alza man mano.

## Test PHP con Pest

- Converti i test del modello a Pest. `tests/Pest.php`: i test `Feature` estendono `TestCase` e usano
  `RefreshDatabase`; i test `Unit` restano puri (niente framework, niente database).
- `phpunit.xml`: database SQLite in memoria e lingua del progetto per i test. Sono `<env>` senza `force`, così in
  CI le variabili d'ambiente (MySQL) vincono.
- `tests/Unit/ArchTest.php` con regole di architettura sempre attive:
  - nessuna funzione di debug (`dd`, `dump`, `ray`, `var_dump`, `print_r`, `die`) nel codice;
  - tutto il namespace `App` usa i tipi stretti;
  - i controller non usano direttamente il facade `DB`.
- `tests/Feature/HomeTest.php` (aggiornato nelle fasi successive) e un test per `GET /up` (pubblica, `200`).

## Script Composer

| Script | Cosa fa |
|---|---|
| `setup` | install, `.env` se manca, chiave, migrazioni, `npm install`, browser di Playwright, build |
| `dev` | quello del modello di Laravel (server, code, log, Vite) |
| `test` | `config:clear` poi `php artisan test` |
| `lint` / `lint:fix` | `pint --test` / `pint` |
| `analyse` | `phpstan analyse --memory-limit=1G` |
| `qa` | `lint`, `analyse`, `test` |

`.gitignore`: aggiungi i risultati di Playwright (`/test-results`, `/playwright-report`, `/blob-report`,
`/playwright/.cache`) e `/coverage`.

## Lavoro finito

Questa definizione va identica in `CLAUDE.md` e vale per ogni fase da qui in poi. Un lavoro è finito solo quando
passano, in quest'ordine:

```
composer lint:fix   →   composer qa   →   npm test   →   npm run build   →   npm run e2e:critici
```

(`npm test`, la build e i test da browser esistono dalla fase 7: fino ad allora vale solo `composer qa`.)

## Controllo della fase

`composer qa` verde, `php artisan serve` risponde su `/up`, `composer.lock` e `package-lock.json` nel repository.
