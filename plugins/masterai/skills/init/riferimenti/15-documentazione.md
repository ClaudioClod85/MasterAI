# Fase 15 — Documentazione

## `docs/contesto.md` — la memoria del progetto

Si legge all'inizio di ogni task e si aggiorna alla fine (persone e agenti). Struttura:

1. **Intestazione**: a cosa serve e come si aggiorna — *Stato attuale* e *Decisioni* si modificano perché restino veri
   oggi; il *Registro* si allunga con una riga in cima e non si cancella mai (`AAAA-MM-GG · chi · branch — cosa`);
   niente dati personali, password o segreti; nei conflitti si tengono entrambe le righe del registro.
2. **Il progetto**: `{{NOME}}`, `{{DESCRIZIONE}}`, chi lo usa, dove sono stack e processo; la nota che le specifiche
   funzionali del dominio vanno aggiunte qui o in un file dedicato in `docs/`.
3. **Skill del progetto**: tabella skill · contenuto · stato (progetto e esterne, con fonte, licenza e versione).
4. **Stato attuale**, una sottosezione per area: Trello (bacheca, id, comandi provati), Autenticazione, Email,
   Ruoli e permessi (con la tabella dei permessi iniziali dei ruoli di sistema), Impersonificazione, Pagine (tabella
   rotta · accesso · pagina/note, **tutte** le rotte), Seeder (tabella), Elementi riusabili, Reti di sicurezza (test).
5. **Decisioni**: tabella data · decisione · perché. Parti da quelle prese dal blueprint, ciascuna con la data
   dell'inizializzazione, per esempio:
   - colori solo dal marchio, palette standard di Tailwind disattivata, rosso solo per i problemi;
   - ogni pagina con autenticazione e Policy, eccezioni elencate e verificate;
   - permessi in codice (aree × azioni), ruoli e loro permessi nel database e gestiti da interfaccia;
   - si controllano i permessi, mai i ruoli;
   - email proprie con template del marchio, link con solo token; email di sviluppo in Mailpit;
   - utenti disattivati e non eliminati; un solo ruolo per utente; invito o password impostata;
   - impersonificazione senza aumento di poteri e con registro senza valori;
   - pagine tutte con Inertia; font incluso nella build;
   - push diretto su `develop`, CI solo verso `main`, branch notturni senza pull request;
   - MySQL LTS ovunque; produzione come capitolo futuro;
   - Trello con uno script proprio, non con integrazioni di terzi;
   - più quelle prese dall'utente durante l'intervista.
6. **Da fare / aperto**: orchestratore notturno (sotto), specifiche funzionali del dominio, eventuale migrazione dei
   dati da sistemi esistenti (procedura di import rieseguibile e testata, non un dump), produzione (server, deploy,
   email reali, code), finestre di conferma vere, tabelle su schermi piccoli, pulizia dei dati dei test da browser,
   limiti di richieste con nome, conservazione del registro delle impersonificazioni.
7. **Registro**: una riga per ogni fase dell'inizializzazione (`masterAI`).

## `docs/flusso-di-lavoro.md`

- **Ambienti e branch**: tabella branch · chi ci scrive · dove va (`develop` con push diretto → server di sviluppo;
  `notte/<data>/<persona>` solo dall'orchestratore, unito dalla persona; `main` solo da pull request con CI verde →
  produzione). `main` protetto; `develop` senza `--force`.
- **Di giorno**: scheda da Pronte a In lavorazione, `git pull`, lavoro con Claude (`/task`), `/verifica` e controlli di
  lavoro finito, commit e push; se rifiutato `git pull --rebase` (mai `--force`); lavori lunghi su `feature/…`.
- **Di notte (orchestratore, da costruire)**: alle 01:00 legge Coda notte e raggruppa per persona; nessuna scheda →
  nessun branch; per ogni scheda sviluppatore → tester → revisore (massimo 2 giri) su un ramo temporaneo; se tutto è
  verde entra nel branch della notte come commit `[T-<id>]`, altrimenti Bloccate con il motivo; alla fine verifica
  completa del branch, push (nessuna pull request), commenti sulle schede, spostamento in Da approvare, report del
  mattino. Limiti per scheda: tempo, costo, tentativi. Segreti necessari: chiave API di Anthropic e credenziali Trello.
- **Il report del mattino**: una riga per scheda, con l'esempio.
- **Dal mattino alla produzione**: controllo del branch notturno, merge su `develop`, pull request verso `main` con CI,
  deploy (capitolo futuro: runner interno, migrazioni, `RolesAndPermissionsSeeder`, controllo di `/up`, rollback).
- **Regole che non si saltano**: agenti mai su `main`/`develop`/produzione; mai dati reali; task piccoli.

## `README.md`

Logo, `{{NOME}}` e `{{DESCRIZIONE}}`; requisiti con le versioni; avvio con Codespaces (passi, porta 8000, Mailpit 8025,
accesso a Claude); avvio in locale con Docker (`docker compose up`, password del super admin stampata alla prima
volta, utenti demo, tabella dei comandi con `docker compose exec app …`, MySQL su `localhost:3307`, ripartire da zero
con `down -v`); avvio senza Docker (`composer setup`, `composer dev`); controlli di qualità; lavorare con Claude
(`/task`, `/verifica`, agenti); documentazione; struttura delle cartelle.

## `docs/masterai.md`

Chiudi lo stato dell'inizializzazione: tutte le fasi, versioni, note per il blueprint, data dell'"ultimo
allineamento con masterAI" (serve alla skill `estrai`).
