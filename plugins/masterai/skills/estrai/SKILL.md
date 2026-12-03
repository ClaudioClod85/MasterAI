---
name: estrai
description: Aggiorna il blueprint masterAI partendo da un progetto esistente - legge regole, skill, decisioni, registro e cronologia del progetto e propone le modifiche ai documenti di masterAI, senza codice e senza riferimenti al progetto o all'azienda di origine. Da usare quando l'utente chiede di "riportare in masterAI", "aggiornare masterAI" o "estrarre il blueprint" da un progetto.
---

# Aggiornare masterAI da un progetto

Lo scopo è che la prossima inizializzazione con `/masterai:init` produca un progetto con tutto ciò che di buono è
stato aggiunto a questo, **senza** portarsi dietro ciò che è specifico del progetto o dell'azienda.

## 1. Dove sono le due parti

- **Il progetto di origine**: il repository corrente.
- **Il blueprint da aggiornare**: una copia di lavoro del repository di masterAI. Chiedi all'utente dove si trova, oppure
  clonala da `ClaudioClod85/MasterAI`. Non modificare la copia installata del plugin:
  si modifica il repository e poi si aggiorna il plugin.

## 2. Cosa è cambiato

- Se il progetto ha `docs/masterai.md`, parti dalla data dell'"ultimo allineamento con masterAI"; altrimenti leggi
  tutto.
- Fonti, in quest'ordine: `docs/contesto.md` (decisioni, registro, stato, da fare), `CLAUDE.md`, le skill di
  `.claude/skills/`, agenti e comandi di `.claude/`, `docs/` (flusso di lavoro, Trello), configurazione dell'ambiente
  (`.devcontainer/`, `compose.yaml`, `docker/`), `.github/workflows/`, `composer.json`, `package.json`, e la
  cronologia dei commit dalla data di partenza (`git log`).
- Le "Note per il blueprint" in `docs/masterai.md` vanno riportate tutte.

## 3. Cosa portare e cosa no

| Si porta | Non si porta |
|---|---|
| Regole generali di sviluppo, sicurezza, test, riuso | Nomi di aziende, prodotti, persone, email, domini, organizzazioni GitHub |
| Funzionalità di base utili a qualsiasi gestionale (autenticazione, utenti, ruoli, profilo, strumenti di sviluppo) | Funzionalità del dominio specifico (es. chiamate, campagne, pratiche) |
| Comportamenti descritti con regole e test attesi | Codice: si descrive il comportamento, non lo si copia |
| Componenti dell'interfaccia e regole visive generali | Colori, logo e font del marchio (restano segnaposto e regole di scelta) |
| Errori incontrati e soluzioni (in `lezioni-apprese.md`) | Versioni fisse (al loro posto: la regola per sceglierle) |
| Decisioni di processo (Git, CI, notte) | Id di bacheche, token, password, segreti di qualunque tipo |

Ogni nome specifico diventa un segnaposto di `skills/init/SKILL.md` (aggiungine uno nuovo solo se serve davvero, e
in quel caso aggiungi anche la domanda in `00-intervista.md`).

## 4. Dove scrivere

Aggiorna il documento di `skills/init/riferimenti/` che copre l'argomento; una fase nuova solo per un blocco nuovo e
indipendente (aggiungila alla tabella delle fasi in `skills/init/SKILL.md`, nel posto giusto dell'ordine). Mantieni lo
stile dei documenti: frasi brevi, tabelle, regole verificabili, test attesi alla fine di ogni fase.

## 5. Chiudere

1. Mostra all'utente un riepilogo delle modifiche proposte (una riga per documento) e chiedi conferma prima di scrivere.
2. Dopo le modifiche: cerca nel blueprint nomi specifici rimasti (quelli del progetto di origine) e versioni fisse.
3. Esegui `claude plugin validate .` nella radice di masterAI e aumenta `version` in `plugins/masterai/.claude-plugin/plugin.json`
   (minore per aggiunte, patch per correzioni).
4. Fai commit su un branch nuovo; push solo se l'utente lo chiede.
5. Nel progetto di origine aggiorna in `docs/masterai.md` la data dell'"ultimo allineamento con masterAI".
6. Ricorda all'utente che chi ha installato il plugin lo aggiorna con `/plugin marketplace update masterai`.
