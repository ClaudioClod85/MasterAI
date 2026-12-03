# Fase 3 — Versioni

Il blueprint non fissa versioni: le scegli oggi con queste regole e le registri in `docs/masterai.md`
(strumento · versione · dove l'hai verificata · data). Ogni versione scelta va usata **uguale ovunque**:
Codespace, Docker locale, CI e documentazione.

## Regole di scelta

| Strumento | Regola | Dove verificare |
|---|---|---|
| **Laravel** | L'ultima versione stabile: `composer create-project laravel/laravel` senza versione | `composer show -a laravel/framework`, laravel.com/docs/releases |
| **PHP** | La versione minore più recente che: è in *supporto attivo*; è uscita da **almeno 60 giorni**; è supportata dall'ultima Laravel (campo `require.php`); esiste come immagine ufficiale Docker `php:<x.y>-cli` e in `shivammathur/setup-php`. Se la più recente è uscita da meno di 60 giorni, usa la precedente e annotalo | php.net/supported-versions.php, endoflife.date/php, Docker Hub `library/php` |
| **MySQL** | L'ultima versione **LTS** (mai le versioni "Innovation"), immagine `mysql:<x.y>` | dev.mysql.com (pagina dei rilasci), endoflife.date/mysql, Docker Hub `library/mysql` |
| **Node.js** | La versione **LTS attiva** più recente (non la "Current") | nodejs.org/dist/index.json (campo `lts`), endoflife.date/nodejs |
| **Pacchetti Composer** | `composer require <pacchetto>` senza versione: prende l'ultima stabile compatibile | `composer show -a <pacchetto>` |
| **Pacchetti npm** | `npm install <pacchetto>@latest`; i pacchetti della stessa famiglia con la stessa versione principale (`vitest` e `@vitest/coverage-v8`) | `npm view <pacchetto> version` |
| **Azioni GitHub** | L'ultima versione principale di ogni azione (`actions/checkout@vN`…) | pagina *Releases* del repository dell'azione |
| **Feature dei Dev Container** | L'ultima versione principale (`ghcr.io/devcontainers/features/node:N`) | containers.dev/features |
| **Mailpit** | Immagine `axllent/mailpit` all'ultima versione (è solo per lo sviluppo) | Docker Hub |

## Pacchetti del progetto

Composer, produzione: `inertiajs/inertia-laravel`, `spatie/laravel-permission`.
Composer, sviluppo: `pestphp/pest`, `pestphp/pest-plugin-laravel`, `larastan/larastan` (più quelli che Laravel
installa già, come Pint).

npm, produzione: `vue`, `@inertiajs/vue3`, `@heroicons/vue`, il font scelto da `@fontsource-variable/<font>`.
npm, sviluppo: `@vitejs/plugin-vue`, `vitest`, `@vitest/coverage-v8`, `@vue/test-utils`, `jsdom`,
`@playwright/test`, `concurrently` (più quelli che Laravel installa già: Vite, `laravel-vite-plugin`, Tailwind).

## Compatibilità

- Prima di registrare una scelta, controlla che i pacchetti principali supportino la versione principale di
  Laravel appena uscita (in particolare `spatie/laravel-permission`, `inertiajs/inertia-laravel`, Pest e Larastan).
  Se uno non la supporta ancora: usa la versione precedente di Laravel solo se l'utente è d'accordo, altrimenti
  segnala il pacchetto e cerca l'alternativa.
- Controlla che l'immagine Docker esista davvero **prima** di scriverla nel Dockerfile (Docker Hub o
  `docker manifest inspect`): un tag inesistente blocca la creazione del Codespace.
- Se una fonte non è raggiungibile, prova la successiva della colonna; se nessuna risponde, chiedi all'utente
  invece di scegliere a memoria.

## Dopo la scelta

Scrivi la tabella delle versioni in `docs/masterai.md` e, nella fase 15, nella sezione "Requisiti" del README.
Le versioni di PHP, Node e MySQL compaiono anche in `CLAUDE.md` (sezione "Stack").
