# Lezioni apprese

Errori già incontrati costruendo progetti come questo, e come evitarli. Rileggile prima di ogni fase.
Chi trova un problema nuovo lo aggiunge qui (con la skill `estrai`).

## Ambiente

| Problema | Soluzione |
|---|---|
| Il Codespace non si crea: il tag `mcr.microsoft.com/devcontainers/php:<versione>` non esiste per le versioni recenti di PHP | Immagine ufficiale `php:<x.y>-cli` più la feature `common-utils` per l'utente `vscode`. Verifica sempre che il tag esista prima di scriverlo |
| Una versione di PHP appena uscita non ha ancora immagini e pacchetti compatibili | Regola dei 60 giorni (`01-versioni.md`) |
| Il bottone "Codespaces" è grigio su un repository di un'organizzazione | Va abilitato dall'organizzazione (accesso dei membri e budget di spesa); su un account personale funziona subito |
| Le GitHub Actions non partono dopo il primo push | Spesso sono disattivate per i nuovi repository dell'organizzazione: va detto all'utente |
| Le pagine in Codespaces caricano CSS e JS in http e il browser li blocca | `trustProxies` in `bootstrap/app.php` |
| Il server di Vite con ricarica a caldo non funziona dietro l'inoltro delle porte di Codespaces | `vite build --watch` nello script `dev:codespaces` |
| Codespaces inoltra solo le porte del container principale, non di Mailpit | Ponte TCP `tools/dev/mailpit-ponte.js`; se la porta è occupata non deve uscire con errore, o `concurrently -k` ferma tutto |
| Le email di sviluppo si perdono a ogni riavvio di Mailpit | `MP_DATABASE` su un volume |
| A ogni rebuild del Codespace si perdono sessioni, memoria e accesso di Claude Code | `claude-persistente.sh`: `~/.claude` collegata a `/workspaces/.claude-persistente` |
| Gli script Python di alcune skill falliscono | Nell'immagine serve `python3` completo, non solo `python3-minimal` |
| I test svuotano il database di sviluppo | Mai variabili `DB_*` nell'ambiente del container: vincono su `phpunit.xml` |
| Rieseguire la preparazione invalida sessioni e dati cifrati | `key:generate` solo se `APP_KEY` è vuota |
| `npx playwright install --with-deps` fallisce fuori da Linux o senza sudo | `--with-deps` solo nell'ambiente container/CI; in `composer setup` senza |
| In un ambiente di lavoro con rete limitata Packagist o un sito non rispondono | Non aggirare il blocco (né con altri comandi né scaricando da altre fonti): dirlo all'utente e proseguire con ciò che non ne dipende |

## Laravel e sicurezza

| Problema | Soluzione |
|---|---|
| Il super amministratore con `Gate::before` supera anche le regole che devono valere per tutti (non disattivarsi, non cambiarsi il ruolo) | `Gate::before` rispetta `forbiddenForEveryone()` delle Policy |
| `php artisan db:seed` in produzione chiede conferma e senza interazione non fa nulla: i test dei seeder in "production" non provano niente | Helper `runSeeder()` che invoca il seeder direttamente |
| Il seeder dei ruoli riportava i permessi al valore iniziale a ogni deploy, cancellando le modifiche fatte da interfaccia | Il seeder crea solo ciò che manca e dà ai ruoli di sistema solo i permessi **appena creati** |
| `throttle:5,1` è condiviso per IP fra tutte le rotte che lo usano: chi chiede il link più volte resta bloccato anche alla reimpostazione, e i test da browser rieseguiti nello stesso minuto falliscono | Limiti con nome per rotta (`RateLimiter::for`) |
| Il mailer `log` scrive link e indirizzi nei log | Mailpit in sviluppo, sempre |
| Un prop di pagina con lo stesso nome di un prop condiviso (es. `impersonation`) sovrascrive quello del layout | I nomi dei prop condivisi sono riservati: il record della pagina si chiama `record` |
| La notifica standard di Laravel per il recupero password mette dati nell'URL e non segue il marchio | Mailable propri con solo il token nel link |

## Frontend

| Problema | Soluzione |
|---|---|
| Un font caricato da internet (anche tramite il plugin di Vite) blocca la build senza rete e chiama servizi esterni | Font da `@fontsource-variable/*` incluso nella build |
| `src="/brand/logo.svg"` scritto nel template Vue viene trattato come import di un modulo | URL del logo esportati da `brand.js` e usati con `:src` |
| Tailwind 4 non mette la manina sui bottoni | Regola globale in `app.css` per bottoni non disabilitati |
| La barra di avanzamento di Inertia e il caricamento proprio si sovrapponevano | Barra di Inertia disattivata, un solo stato in `loading.js` |
| Il `title` nativo del browser è lento, non accessibile da tastiera e fuori stile | `AppTooltip` |
| Sfumature scritte a mano nei componenti non seguono il tema scelto dall'utente | Solo le utilità `bg-brand` e `text-brand` |
| Un tema animato distraeva chi usa il gestionale tutto il giorno | Temi fissi, nessuna animazione nelle pagine interne |

## Test

| Problema | Soluzione |
|---|---|
| I test da browser creano utenti `e2e-…` a ogni esecuzione: un test che cercava un utente demo nella prima pagina dell'elenco ha cominciato a fallire | Cercare per email univoca, non per posizione; prevedere una pulizia dei dati dei test |
| Dopo l'invio di un modulo il test aspettava una navigazione che con Inertia non avviene | Aspettare ciò che deve comparire |

## Claude

| Problema | Soluzione |
|---|---|
| Il divieto `Read(./.env.*)` impedisce a Claude anche di leggere `.env.example` | Vietare solo i file reali (`.env`, varianti di produzione) |
| Le regole vivevano solo nella chat e si perdevano tra una sessione e l'altra | `docs/contesto.md` letto all'inizio e aggiornato alla fine di ogni task |
| Le pull request per ogni piccola modifica rallentavano troppo il lavoro di giorno | Push diretto su `develop` con controlli in locale; CI solo verso `main` |
