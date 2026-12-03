# Fase 4 — Ambiente: Codespaces, Docker in locale, Mailpit

Un solo ambiente, due modi di avviarlo: **GitHub Codespaces** (o VS Code con Dev Containers) e
**`docker compose up`** sul computer. Stessa immagine, stesso database, stessa preparazione.
Le versioni (`<PHP>`, `<NODE>`, `<MYSQL>`) sono quelle scelte nella fase 3.

## File da creare

| File | Contenuto |
|---|---|
| `.devcontainer/Dockerfile` | Immagine a due livelli (sotto) |
| `.devcontainer/docker-compose.yml` | Servizi `app`, `mysql`, `mailpit` per il Codespace |
| `.devcontainer/devcontainer.json` | Configurazione del Codespace |
| `.devcontainer/post-create.sh` | Preparazione rieseguibile (anche in locale) |
| `.devcontainer/claude-persistente.sh` | Conserva sessioni e memoria di Claude Code tra i rebuild |
| `compose.yaml` (radice) | Ambiente locale: riusa Dockerfile e servizi del Codespace |
| `docker/avvio.sh` | Comando del container `app` in locale |
| `tools/dev/mailpit-ponte.js` | Rende Mailpit raggiungibile dal Codespace |

## Dockerfile

- Livello `base` **dall'immagine ufficiale** `php:<PHP>-cli` (mai `mcr.microsoft.com/devcontainers/php`: i tag
  per le versioni recenti spesso non esistono). Installa `git unzip libicu-dev libzip-dev default-mysql-client python3`,
  le estensioni `pdo_mysql intl zip` (`pdo_sqlite` e `mbstring` sono già presenti) e copia Composer dall'immagine
  `composer:2` (`COPY --from=composer:2 /usr/bin/composer /usr/bin/composer`).
- Livello `locale` (da `base`): aggiunge Node `<NODE>` copiando `node` e `node_modules` da `node:<NODE>-bookworm-slim`
  (o la variante Debian corrispondente all'immagine PHP) e crea i collegamenti `npm` e `npx`.
- `python3` completo serve alle skill che eseguono script Python (per esempio skill di linee guida UX).

## `.devcontainer/docker-compose.yml`

- `app`: build del Dockerfile con `target: base`, volume `../..:/workspaces:cached`, `command: sleep infinity`,
  dipende da `mysql` sano.
- `mysql`: immagine `mysql:<MYSQL>`, database/utente/password `{{SLUG_DB}}` (password root a parte), volume
  `mysql-data`, controllo di salute con `mysqladmin ping` ogni 5 secondi.
- `mailpit`: immagine `axllent/mailpit`, variabile `MP_DATABASE: /data/mailpit.db` e volume `mailpit-data`
  (le email restano dopo un riavvio).

## `devcontainer.json`

- `dockerComposeFile`, `service: app`, `workspaceFolder: /workspaces/${localWorkspaceFolderBasename}`.
- Feature `common-utils` (utente `vscode`, uid/gid 1000, senza zsh né aggiornamento dei pacchetti) e feature `node`
  con `<NODE>`; `remoteUser: vscode`.
- `hostRequirements`: 4 CPU, 8 GB (MySQL e i test da browser ne hanno bisogno; con 2 CPU funziona ma è lento).
- Porte: `8000` (l'app, `openPreview`) e `8025` (Mailpit, `notify`), con etichetta.
- `postCreateCommand: bash .devcontainer/post-create.sh`.
- Estensioni di VS Code: Claude Code (`anthropic.claude-code`), Laravel, Intelephense, Vue (Volar), Tailwind CSS,
  Playwright, Pint.
- Facoltativo: `customizations.codespaces.repositories` con `{{ORG_GITHUB}}/*` in sola lettura, se l'utente vuole
  che Claude legga gli altri repository dell'organizzazione dal Codespace.

## `post-create.sh` (rieseguibile: ogni passaggio salta ciò che è già fatto)

1. Esegue `claude-persistente.sh`.
2. Se manca `.env`: lo copia da `.env.example` e imposta `DB_HOST=mysql`, `DB_PASSWORD`, `MAIL_MAILER=smtp`,
   `MAIL_HOST=mailpit`, `MAIL_PORT=1025` e `APP_URL` (in Codespaces
   `https://${CODESPACE_NAME}-8000.${GITHUB_CODESPACES_PORT_FORWARDING_DOMAIN}`, altrimenti `http://localhost:8000`),
   con una funzione che sostituisce la riga se esiste o la aggiunge.
3. `composer install`; `php artisan key:generate` **solo se** `APP_KEY` è vuota (rigenerarla invaliderebbe sessioni
   e dati cifrati); `php artisan migrate --force`.
4. `npm install`; `npx playwright install --with-deps chromium` solo se il browser manca; `npm run build`.
5. Stampa come avviare e come lanciare i controlli.

## `claude-persistente.sh`

Solo se `CODESPACES=true`: la home del container si ricrea a ogni rebuild, `/workspaces` resta. Sposta
`~/.claude` in `/workspaces/.claude-persistente/claude` (permessi 700, fuori dal repository) e la sostituisce con un
collegamento; ripristina `~/.claude.json` da lì se manca. Se esistono entrambe le copie vince quella conservata,
l'altra si rinomina con data e ora. Rieseguibile.

## Ambiente locale: `compose.yaml` e `docker/avvio.sh`

- `name: {{SLUG}}`. Servizio `app`: build del Dockerfile con `target: locale`, `working_dir: /app`, volume `.:/app`,
  volumi separati per `node_modules` e per la cache di Playwright (i binari del computer non sono compatibili),
  porta `8000`, `COMPOSER_ALLOW_SUPERUSER=1`, `command: bash docker/avvio.sh`.
- `mysql` e `mailpit` con `extends` dal file del Codespace; porte pubblicate `3307:3306` (client SQL dal computer)
  e `8025:8025`.
- **Mai variabili `DB_*` nell'ambiente del container**: vincerebbero su `phpunit.xml` e i test svuoterebbero il
  database di sviluppo. La connessione si scrive nel `.env`.
- `docker/avvio.sh`: esegue `post-create.sh`, poi `php artisan db:seed --force` (rieseguibile; la prima volta stampa
  la password generata del super amministratore), poi `exec npm run dev:codespaces`.

## Avvio dell'app

Script npm `dev:codespaces`: `concurrently -k` con tre processi nominati —
`php artisan serve --host=0.0.0.0 --port=8000`, `vite build --watch` e `node tools/dev/mailpit-ponte.js`.
In Codespaces il server di sviluppo di Vite con ricarica a caldo non è affidabile dietro l'inoltro delle porte:
si usa la build in ascolto.

## `tools/dev/mailpit-ponte.js`

Codespaces inoltra solo le porte del container principale, non quelle degli altri servizi. Il ponte è un
inoltro TCP (funziona anche il websocket dell'interfaccia) dalla porta 8025 del container `app` verso
`mailpit:8025`, configurabile con `MAILPIT_HOST` e `MAILPIT_UI_PORT`. Se la porta è già occupata (un altro ponte
attivo) non deve uscire con errore, altrimenti `concurrently -k` fermerebbe anche server e Vite: stampa un
messaggio e resta acceso senza fare nulla.

## Proxy e URL https

L'app gira dietro un proxy (Codespaces in sviluppo, reverse proxy in produzione): in `bootstrap/app.php` si
abilita la fiducia nelle intestazioni `X-Forwarded-*` (`trustProxies`), con un commento che ricorda di restringerla
agli indirizzi del proxy quando si prepara la produzione. Senza, le pagine in Codespaces caricano gli asset in http.

## Controllo della fase

Il Codespace (o `docker compose up`) si crea senza errori, `php -v`, `composer -V`, `node -v` danno le versioni
scelte, MySQL risponde, Mailpit è raggiungibile. Se stai lavorando fuori da questo ambiente, vedi
"Quando l'ambiente non basta" in `SKILL.md`.
