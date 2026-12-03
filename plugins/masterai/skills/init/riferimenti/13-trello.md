# Fase 13 — Trello (se scelto nell'intervista)

La bacheca Trello è la coda dei task, di giorno (Claude in VS Code) e di notte (orchestratore). Claude la usa
**solo** tramite uno script del repository, senza dipendenze e senza server MCP di terzi: nessun codice esterno
maneggia il token della bacheca, e lo stesso script lo userà l'orchestratore notturno.

## Bacheca "{{NOME}} — Sviluppo"

Liste, da sinistra a destra: **Idee** (richieste grezze; gli agenti non le toccano), **Pronte** (complete di criteri),
**Coda notte** (da fare stanotte, assegnate a una persona), **In lavorazione**, **In verifica**, **Da approvare**
(tutto verde nel branch notturno, la persona lo controlla), **Bloccate** (motivo nell'ultimo commento), **Fatte**
(su `develop`). Una scheda sta in una sola lista.

Etichette: `bug` (rosso), `funzionalità` (verde), `tecnico` (nero), `critico` (viola: serve un test browser
`@critico`), `dati-personali` (arancione: review di sicurezza obbligatoria).

Modello di scheda: titolo all'imperativo + oggetto; descrizione con *Contesto*, *Comportamento atteso*, *Fuori
perimetro*; checklist **"Criteri di accettazione"** (2-6 voci verificabili da un test), obbligatoria per Pronte e
Coda notte.

## Lo script `tools/trello/`

Node (la versione LTS scelta), **nessuna dipendenza**, moduli ES, test Vitest in `tools/trello/__tests__/` con una
finta API Trello (`fakeTrello.js`).

| File | Responsabilità |
|---|---|
| `env.js` | Legge `TRELLO_API_KEY`, `TRELLO_TOKEN`, `TRELLO_BOARD_ID` dalle variabili d'ambiente o dal `.env` del progetto (solo le righe `TRELLO_*`; le variabili d'ambiente vincono). Se mancano, errore che dice come aggiungerle |
| `client.js` | Chiamate HTTP all'API REST di Trello. Chiave e token **solo nell'intestazione `Authorization`**, mai negli URL. Errori come `TrelloError` con messaggio leggibile |
| `board.js` | Convenzioni: nome della bacheca, liste, etichette e colori, nome della checklist; risoluzione di liste ed etichette per nome, membri per username, schede per `T-<numero>`, link `trello.com/c/…`, shortLink o id |
| `commands.js` | Un comando per funzione |
| `cli.js` | Interprete degli argomenti, elenco `COMMANDS` e testo `HELP`; stampa `Errore: …` ed esce con codice diverso da zero |

Comandi (`node tools/trello/cli.js <comando>`, `--json` per i dati grezzi):

| Comando | Cosa fa |
|---|---|
| `lists` | Liste con il numero di schede |
| `cards [--list …] [--member …]` | Elenco schede |
| `show <scheda>` | Descrizione, criteri, ultimi commenti |
| `create --title … [--list …] [--desc …] [--criteria …]… [--label …]… [--member …]…` | Crea (di default in Idee) |
| `update <scheda> [--title] [--desc] [--criteria]… [--label]… [--member]…` | Modifica e aggiunge |
| `move <scheda> --list …` | Sposta |
| `comment <scheda> --text …` | Commenta |
| `check <scheda> --item <n o testo> [--undo]` | Spunta un criterio |
| `setup` | Crea o riallinea bacheca, liste ed etichette; rieseguibile; stampa `TRELLO_BOARD_ID=…` |

Lo script non archivia, non cancella, non toglie membri o etichette: quelle operazioni le fa una persona da Trello.

## Skill `trello` (`.claude/skills/trello/SKILL.md`)

Descrizione: gestire la bacheca con lo script; da usare quando l'utente chiede di aggiungere o modificare una
scheda, mettere un task in coda per la notte, vedere la bacheca, o quando un task arriva da una scheda. Contenuto:
tabella dei comandi; **quando si crea una scheda** (titolo, lista indicata o Idee, descrizione dal modello senza
inventare requisiti, criteri da proporre e far confermare per Pronte e Coda notte, etichette, Coda notte solo con una
persona assegnata, risposta con `T-<numero>`, lista e link); **quando si lavora su una scheda** (`show`, spostamento
in lavorazione, alla fine spunta dei criteri, commento con l'esito, spostamento in Fatte o Bloccate, commit `[T-<id>]`);
**regole** (niente dati personali né segreti nelle schede, nessuna archiviazione, niente schede di altri in Coda notte
senza richiesta, errori riportati all'utente); **configurazione** (`.env` o segreti di Codespaces per le persone,
segreti di GitHub Actions per l'orchestratore; Claude non legge né scrive il `.env` e non chiede le chiavi in chat).

## Documentazione

`docs/trello.md`: liste, etichette, membri e notte, modello di scheda con un esempio di criteri buoni e cattivi,
cosa scrive l'agente sulla scheda a fine notte (formato del commento), script e configurazione.

## Dopo lo script

Se l'utente ha già chiave e token nel `.env`: `setup` crea la bacheca; registra l'id e il link in `docs/contesto.md`.
Altrimenti spiega come ottenerli (Power-Up su trello.com/power-ups/admin, token generato dalla stessa pagina) e lascia
il passo tra le cose da fare a mano.

## Test

Per ogni comando con la finta API: risoluzione di liste/etichette/membri/schede, errori leggibili, credenziali solo
nell'intestazione, `setup` rieseguibile senza duplicati, lettura del `.env` limitata alle righe `TRELLO_*`.
