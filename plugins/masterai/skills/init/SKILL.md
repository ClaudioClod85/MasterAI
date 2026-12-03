---
name: init
description: Inizializza un nuovo progetto dal blueprint masterAI - gestionale Laravel + Inertia/Vue + MySQL con ambiente Codespaces e Docker, sicurezza con Policy, utenti e ruoli, test, agenti Claude, Trello e CI, usando le ultime versioni disponibili e le skill installate. Da usare quando l'utente chiede di "inizializzare masterAI", "creare un progetto con masterAI" o di riprendere un'inizializzazione interrotta.
argument-hint: "[riprendi]"
---

# Inizializzare un progetto masterAI

Costruisci da zero, in questo repository, il progetto descritto nei documenti di `riferimenti/`.
Il blueprint dice **cosa** costruire e **come deve comportarsi**; il codice lo scrivi tu, oggi, con le
versioni più recenti degli strumenti e seguendo le loro convenzioni attuali.

I documenti di riferimento si trovano nella cartella `riferimenti/`, accanto a questo `SKILL.md`
(nella copia del plugin installata da Claude Code). Leggili da lì: non vanno copiati nel progetto.

## Principi (valgono per tutte le fasi)

1. **Ultime versioni, verificate oggi.** Nessuna versione è scritta nel blueprint: le scegli con le regole di
   `riferimenti/01-versioni.md` e le registri in `docs/masterai.md`. Se una versione nuova cambia un'API o una
   convenzione rispetto a quanto descritto, segui la versione nuova e annota la differenza (sezione
   "Note per il blueprint" di `docs/masterai.md`).
2. **Il comportamento descritto è un requisito.** Nomi di file, classi e componenti indicati nel blueprint sono
   quelli da usare, salvo che la versione nuova di uno strumento imponga altro (annotalo).
3. **Test prima del codice**, in ogni fase. Una fase è finita solo quando tutti i controlli passano
   (`riferimenti/03-laravel-qualita.md`, sezione "Lavoro finito").
4. **Nessun riferimento ad aziende o progetti reali** oltre a quelli dati dall'utente nell'intervista: usa i segnaposto.
5. **Niente dati reali e niente segreti** nel repository: password, token e chiavi solo in `.env` o nei segreti di GitHub.
6. **Interfaccia nella lingua scelta** (`{{LINGUA}}`, predefinita italiano); codice e nomi tecnici in inglese.
7. **Usa le skill installate** (fase 2): una skill dell'utente che copre un'attività ha la precedenza sul tuo
   modo predefinito di farla, ma non sulle regole di sicurezza e di test del blueprint.

## Segnaposto

Nei documenti di riferimento i valori del progetto sono scritti come segnaposto. Li ricavi dall'intervista (fase 1)
e li sostituisci ovunque, anche nei nomi di file.

| Segnaposto | Esempio | Uso |
|---|---|---|
| `{{NOME}}` | Acme One | Nome del prodotto: titolo delle pagine, email, README |
| `{{SLUG}}` | acme-one | Repository, progetto Docker Compose, pacchetto npm |
| `{{SLUG_DB}}` | acme_one | Database, utente MySQL, file `config/{{SLUG_DB}}.php` |
| `{{VENDOR}}` | acme | Prefisso del pacchetto Composer (`{{VENDOR}}/{{SLUG}}`) |
| `{{AZIENDA}}` | Acme S.r.l. | Chi usa il gestionale |
| `{{DESCRIZIONE}}` | Gestionale unico per… | Una frase: README, `CLAUDE.md`, `docs/contesto.md` |
| `{{SETTORE}}` | assistenza clienti | Contesto per le regole sui dati personali e per gli esempi |
| `{{LINGUA}}` | it | Lingua dell'interfaccia, delle email e della documentazione |
| `{{COLORE_PRIMARIO}}` | #1D4ED8 | Colore principale del marchio: diventa la scala `primary` |
| `{{COLORE_ACCENTO}}` | #E11D48 | Secondo colore del marchio (facoltativo): regole in `04-frontend.md` |
| `{{SUPER_ADMIN_EMAIL}}`, `{{SUPER_ADMIN_NOME}}` | it@acme.example | Valori predefiniti del super amministratore |
| `{{ORG_GITHUB}}` | acme-it | Proprietario GitHub del repository |
| `{{RUOLI}}` | amministratore, team-leader, operatore | Ruoli di sistema oltre al super amministratore |

## Lo stato: `docs/masterai.md`

Il primo file che crei (fase 0) e l'ultimo che aggiorni. Contiene:

- **Risposte dell'intervista** (i valori dei segnaposto) — niente password.
- **Skill e strumenti trovati** (fase 2).
- **Versioni scelte** (fase 3): tabella strumento · versione · fonte controllata · data.
- **Fasi**: elenco con stato `da fare` / `fatta` / `saltata (motivo)` e il commit che la chiude.
- **Note per il blueprint**: differenze trovate rispetto ai documenti, problemi e soluzioni. Servono per
  migliorare masterAI (vedi la skill `estrai`).

Dopo ogni fase aggiorna il file e fai un commit. Così un'inizializzazione interrotta (rebuild del Codespace,
chat chiusa) riprende dalla prima fase non fatta.

## Le fasi

Crea una lista di attività con queste fasi e segnale man mano. Per ogni fase: leggi il documento di riferimento
**per intero**, costruisci, esegui i controlli, aggiorna `docs/masterai.md`, fai commit
(`masterAI: fase <n> — <titolo>`).

| # | Fase | Riferimento |
|---|---|---|
| 0 | Controllo del repository e ripresa | questo file |
| 1 | Intervista | `riferimenti/00-intervista.md` |
| 2 | Skill e strumenti disponibili | questo file, sotto |
| 3 | Versioni | `riferimenti/01-versioni.md` |
| 4 | Ambiente: Codespaces, Docker, Mailpit | `riferimenti/02-ambiente.md` |
| 5 | Laravel e strumenti di qualità | `riferimenti/03-laravel-qualita.md` |
| 6 | Regole per Claude: `CLAUDE.md`, agenti, comandi, skill di progetto | `riferimenti/12-claude.md` |
| 7 | Frontend: Inertia, Vue, palette, componenti, caricamenti, test Vue e browser | `riferimenti/04-frontend.md`, `riferimenti/11-test.md` |
| 8 | Sicurezza: permessi, Policy, protezione delle rotte | `riferimenti/05-permessi.md` |
| 9 | Autenticazione ed email | `riferimenti/06-autenticazione.md`, `riferimenti/10-email.md` |
| 10 | Utenti e ruoli | `riferimenti/07-utenti-ruoli.md` |
| 11 | Impersonificazione | `riferimenti/08-impersonificazione.md` |
| 12 | Profilo e aspetto | `riferimenti/09-profilo-aspetto.md` |
| 13 | Trello (se scelto nell'intervista) | `riferimenti/13-trello.md` |
| 14 | CI su GitHub Actions | `riferimenti/14-ci.md` |
| 15 | Documentazione | `riferimenti/15-documentazione.md` |
| 16 | Verifica finale e consegna | `riferimenti/16-consegna.md` |

Prima di ogni fase rileggi anche `riferimenti/lezioni-apprese.md`: elenca errori già incontrati e come evitarli.

### Fase 0 — Controllo del repository e ripresa

- Se esiste `docs/masterai.md`: leggilo, dichiara all'utente da quale fase riprendi e continua da lì.
  Se le versioni registrate hanno più di 30 giorni e nessuna fase di codice è fatta, ricontrollale.
- Se il repository contiene già codice ma non `docs/masterai.md`: **fermati** e chiedi all'utente se vuole
  davvero inizializzare qui (masterAI è pensato per un repository vuoto o con solo README e licenza).
- Altrimenti crea `docs/masterai.md` con la struttura descritta sopra.

### Fase 2 — Skill e strumenti disponibili

Fai l'inventario di ciò che hai a disposizione e registralo in `docs/masterai.md`:

1. **Skill e plugin attivi in questa sessione** (l'elenco delle skill che vedi, più `~/.claude/skills/`,
   `.claude/skills/` e i plugin abilitati). Per ciascuna scrivi a cosa servirà nel progetto. Casi frequenti:
   - una skill di design dell'interfaccia (per esempio `frontend-design` di Anthropic): usala nella fase 7 per le
     scelte visive, dentro i vincoli di `04-frontend.md` (palette dal marchio, accessibilità, componenti comuni);
   - una skill di linee guida UX e accessibilità: consultala nella fase 7 e scrivila nella skill di progetto
     `frontend` come supporto, mai come fonte di colori o font;
   - skill di Laravel, Vue o test: seguile dove non contraddicono il blueprint.
   Se manca una skill di design dell'interfaccia, proponi all'utente di installare `frontend-design`
   dal marketplace ufficiale di Anthropic prima della fase 7 (non è obbligatoria).
2. **Strumenti da terminale**: `php`, `composer`, `node`, `npm`, `docker`, `gh`, `git`, con le versioni.
3. **Accesso alla rete**: verifica di raggiungere Packagist (`composer show -a laravel/framework`) e npm
   (`npm view vue version`). Se uno dei due è bloccato, non aggirarlo: dillo all'utente e prosegui solo con ciò
   che non ne dipende.

Le skill che scegli di usare vanno citate anche in `CLAUDE.md` e in `docs/contesto.md` del progetto (fase 6 e 15),
così le trovano anche gli altri sviluppatori e gli agenti.

### Quando l'ambiente non basta

Le fasi da 5 in poi richiedono PHP, Composer e Node delle versioni scelte. Se mancano dopo la fase 4:
fai commit e push della configurazione dell'ambiente, chiedi all'utente di aprire (o ricostruire) il Codespace
oppure di avviare `docker compose up`, e fermati. Al riavvio l'utente rilancia `/masterai:init` e si riprende
dalla fase 5.

## Come lavorare

- **Un blocco alla volta, sempre verde.** Non iniziare una fase con test rossi della fase precedente.
- **Verifica indipendente.** Dalla fase 8 in poi, quando gli agenti del progetto esistono (fase 6), chiudi ogni fase
  facendo verificare il lavoro dall'agente `tester` e poi dall'agente `revisore`, come farebbe `/verifica`.
- **Domande solo quando servono.** Fuori dall'intervista chiedi all'utente solo per decisioni irreversibili o per
  informazioni che non puoi ricavare; per il resto scegli il default del blueprint e annotalo.
- **Push**: alla fine di ogni fase, se il repository ha un remoto e l'utente non ha detto il contrario.
  Mai `push --force`.
- **Brevità con l'utente**: una riga quando parte una fase, un riepilogo breve quando finisce.

## Consegna

La fase 16 si chiude con un riepilogo per l'utente: cosa è stato costruito, versioni usate, controlli eseguiti
con i numeri (test passati), cosa resta da fare a mano (impostazioni di GitHub, segreti, Trello) e le note per il
blueprint emerse durante il lavoro.
