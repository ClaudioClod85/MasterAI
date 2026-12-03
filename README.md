# masterAI

masterAI non contiene codice: è un **blueprint** scritto in skill e documenti Markdown. Chiedi a Claude di
inizializzarlo in un repository vuoto, e Claude ricrea ogni volta da zero lo stesso tipo di progetto,
con **le ultime versioni** di tutto e tenendo conto delle skill che hai installato.

## Cosa costruisce

Un gestionale web pronto per crescere, con:

- **Stack**: Laravel (ultima versione), PHP, MySQL LTS, Inertia + Vue 3, Tailwind CSS, Vite.
- **Ambiente**: GitHub Codespaces e Docker in locale con la stessa configurazione (PHP, Node, MySQL,
  Mailpit per le email finte, browser per i test), sessioni di Claude conservate tra i rebuild.
- **Sicurezza**: ogni pagina protetta da login **e** Policy; permessi definiti in codice (aree × azioni),
  ruoli gestiti da interfaccia, regole anti-escalation, test che verificano che nessuna rotta resti scoperta.
- **Funzionalità di base**: login, recupero password, invito via email, gestione utenti (creazione,
  modifica, disattivazione), ruoli e permessi, impersonificazione con registro delle azioni, profilo con
  cambio password e preferenze di aspetto (tema colori, posizione del menu).
- **Interfaccia**: palette ricavata dai colori del marchio, temi, componenti Vue riusabili, stato di
  caricamento unico, pagine di accesso scure "in vetro" e pagine interne chiare.
- **Qualità**: Pest, Larastan, Pint, Vitest, Playwright (con i flussi `@critico`), CI su GitHub Actions.
- **Lavoro con Claude**: `CLAUDE.md`, agenti `sviluppatore`, `tester`, `revisore`, comandi `/task` e
  `/verifica`, skill di progetto `sviluppo`, `frontend` e `trello`, `docs/contesto.md` come memoria del progetto.
- **Trello**: script senza dipendenze per gestire la bacheca dei task da Claude e dall'orchestratore notturno.

## Installazione

masterAI è un plugin di Claude Code, distribuito da questo repository (che è anche il suo marketplace).
Da Claude Code, una volta sola per persona:

```
/plugin marketplace add ClaudioClod85/MasterAI
/plugin install masterai@masterai
```

Da terminale funziona allo stesso modo: `claude plugin marketplace add ClaudioClod85/MasterAI`, poi
`claude plugin install masterai@masterai`. Il repository è [github.com/ClaudioClod85/MasterAI](https://github.com/ClaudioClod85/MasterAI): se è privato, chi installa
il plugin deve avervi accesso.

## Uso

1. Crea un repository **vuoto** su GitHub per il nuovo progetto e aprilo in un Codespace (o clonalo sul computer).
2. Nella chat di Claude scrivi **"inizializza masterAI"** oppure `/masterai:init`.
3. Rispondi alle domande iniziali: nome del progetto, azienda, colori del marchio, logo, super amministratore,
   ruoli, Trello sì o no.
4. Claude controlla le versioni più recenti, prepara l'ambiente e costruisce il progetto un blocco alla volta,
   con i test. Se serve riavviare il Codespace a metà, rilancia `/masterai:init`: riprende da dove era rimasto
   (lo stato è in `docs/masterai.md` del nuovo progetto).

## Aggiornare il blueprint

Quando un progetto creato con masterAI migliora (nuove regole, componenti, lezioni imparate), si può
riportare il miglioramento qui: dentro quel progetto scrivi `/masterai:estrai` e Claude propone le
modifiche ai documenti del blueprint, senza riferimenti al progetto di origine.

## Struttura

```
.claude-plugin/marketplace.json        il marketplace (questo repository)
plugins/masterai/
  .claude-plugin/plugin.json           il plugin
  skills/init/SKILL.md                 /masterai:init — inizializza un nuovo progetto
  skills/init/riferimenti/*.md         il blueprint, un documento per blocco
  skills/estrai/SKILL.md               /masterai:estrai — aggiorna il blueprint da un progetto
```

Gli unici file non Markdown sono i due JSON richiesti da Claude Code per installare il plugin.

## Regole per chi modifica masterAI

- Niente codice applicativo nei documenti: si descrivono comportamento, struttura, regole e test. Brevi
  frammenti di configurazione sono ammessi solo dove la forma esatta conta (ad esempio un file di Docker Compose).
- Niente versioni fisse: il blueprint dice *come* scegliere la versione, la scelta si fa il giorno dell'inizializzazione.
- Niente riferimenti a un'azienda o a un progetto reale: si usano i segnaposto definiti in `skills/init/SKILL.md`.
- Ogni errore incontrato durante un'inizializzazione va in `riferimenti/lezioni-apprese.md`.
- Dopo ogni modifica: `claude plugin validate .` e aumentare `version` in `plugin.json`.
