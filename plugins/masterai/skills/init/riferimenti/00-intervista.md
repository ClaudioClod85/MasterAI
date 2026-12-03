# Fase 1 — Intervista

Raccogli i valori dei segnaposto prima di scrivere qualsiasi file. Usa le domande a scelta (`AskUserQuestion`)
dove possibile, al massimo quattro domande per volta, e proponi un valore predefinito ricavato da ciò che sai già
(nome del repository, utente GitHub). Poi riassumi i valori in una tabella e chiedi una conferma unica.

## Domande

| Valore | Domanda | Predefinito |
|---|---|---|
| `{{NOME}}` | Come si chiama il prodotto? | Dal nome del repository, con le maiuscole |
| `{{SLUG}}`, `{{SLUG_DB}}` | (ricavati dal nome, da confermare) | `{{NOME}}` in minuscolo, con `-` / `_` |
| `{{VENDOR}}` | Prefisso del pacchetto Composer | Prima parola dell'azienda, minuscola |
| `{{AZIENDA}}` | Per quale azienda o reparto? | — |
| `{{DESCRIZIONE}}` | In una frase, a cosa serve? | — |
| `{{SETTORE}}` | Che tipo di dati tratterà? (clienti, pazienti, dipendenti…) | dati personali di clienti e dipendenti |
| `{{LINGUA}}` | Lingua dell'interfaccia | italiano |
| `{{COLORE_PRIMARIO}}` | Colore principale del marchio (esadecimale) o un logo da cui ricavarlo | — |
| `{{COLORE_ACCENTO}}` | Secondo colore del marchio, se c'è | nessuno |
| Logo | Hai un logo (SVG preferito, altrimenti PNG grande)? | Logo testuale con `{{NOME}}` |
| `{{SUPER_ADMIN_EMAIL}}`, `{{SUPER_ADMIN_NOME}}` | Chi è il super amministratore iniziale? | Email dell'utente GitHub, se la conosci |
| `{{RUOLI}}` | Quali ruoli di sistema, oltre al super amministratore? | `amministratore`, `operatore` |
| `{{ORG_GITHUB}}` | Proprietario del repository su GitHub | Dal remoto `origin` |
| Trello | Vuoi la bacheca Trello per i task (fase 13)? | Sì |
| Temi | Oltre al tema del marchio, vuoi il tema alternativo "Arcobaleno" nel profilo? | Sì |

## Regole

- **Niente password nell'intervista.** La password del super amministratore la genera il seeder in locale o la
  imposta l'utente nel `.env`; chiavi e token di Trello li inserisce l'utente, mai in chat.
- Se l'utente dà un logo: mettilo in `public/brand/` e ricava il colore primario dal colore dominante non neutro.
  Se il logo è solo per fondi chiari o solo per fondi scuri, chiedi l'altra versione o proponi di ricolorarlo
  (mai modificarlo senza consenso).
- I ruoli si scrivono come nomi tecnici in minuscolo con trattini (`team-leader`); il nome visibile si ricava
  (`Team leader`) ed è modificabile dall'interfaccia.
- Se `{{COLORE_ACCENTO}}` è un rosso, sarà il colore degli errori (`danger`) e non un colore decorativo;
  altrimenti diventa la scala `accent` (vedi `04-frontend.md`).
- Registra le risposte in `docs/masterai.md` prima di passare alla fase 2.
