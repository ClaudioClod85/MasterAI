# Test: regole comuni e test da browser

## Cosa serve per ogni funzionalità

| Caso | Dove |
|---|---|
| Logica pura (enum, calcoli, regole): ogni ramo | `tests/Unit` |
| Ospite → redirect al login | `tests/Feature` |
| Autenticato **senza** permesso → 403 | `tests/Feature` |
| Autenticato **con** permesso → 200 e contenuto corretto (non solo `assertOk`) | `tests/Feature` |
| Ogni abilità della Policy: concessa, negata, più le restrizioni extra | `tests/Feature/Authorization` |
| Validazione: ogni regola, con il messaggio nella lingua del progetto | `tests/Feature` |
| Seeder: risultato, rieseguibilità, comportamento in produzione | `tests/Feature/Seeders` |
| Elenchi: niente N+1 | `tests/Feature` |
| Componenti e pagine Vue: cosa mostrano e nascondono, eventi, `aria-busy` | `resources/js/**/__tests__` |
| Flusso critico per chi usa il gestionale | `tests/e2e`, tag `@critico` |

- Pagine Inertia nei test PHP: `assertInertia(fn (Assert $page) => $page->component('users/Index')->where(...))`;
  il test fallisce se il file `.vue` della pagina non esiste.
- Dataset di Pest per coprire le combinazioni (abilità × permesso, ruoli) invece di copiare test.
- Un test deve poter fallire: dopo averlo scritto, verificalo rompendo il codice. Vietati test saltati, vuoti o che
  controllano solo che "non esploda"; vietato indebolire test esistenti per farli passare.

## Playwright (`playwright.config.js`)

- Cartella `tests/e2e`; base URL da `E2E_BASE_URL`, altrimenti `http://127.0.0.1:8000`.
- Senza `E2E_BASE_URL` avvia da solo `php artisan serve` e aspetta `/up`; riusa un server già acceso fuori dalla CI.
- `globalSetup` (`tests/e2e/support/global-setup.js`): solo per l'app locale, esegue le migrazioni e
  `DemoUsersSeeder`.
- In CI: niente `test.only`, un nuovo tentativo, rapporto HTML; sempre: traccia e screenshot solo sui fallimenti.
- Script npm: `e2e` (tutti) ed `e2e:critici` (`--grep @critico`).

## Helper (`tests/e2e/support/`)

- `auth.js`: `login(page, email, password)` che aspetta la risposta del server; `demoUser(ruolo)` con gli utenti di
  `DemoUsersSeeder`.
- `users.js`: `createUserAsAdmin`, `logout`, `uniqueEmail` (indirizzi `e2e-…@example.test`).

## Regole per i test da browser

- Dopo un'azione si aspetta ciò che deve comparire (`expect(...).toHaveText(...)`), non la navigazione: con Inertia
  l'invio dei moduli non ricarica la pagina.
- I test non devono dipendere da dati creati da esecuzioni precedenti (vedi `lezioni-apprese.md`): cerca per email
  univoca, non per posizione in un elenco.
- Lo stato di caricamento si prova rallentando una richiesta con `page.route` e controllando bottone in
  caricamento, azioni bloccate e caricamento centrale.
- Ogni test controlla anche che non ci siano errori JavaScript in pagina (`page.on('pageerror')`).
