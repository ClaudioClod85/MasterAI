# Fase 16 — Verifica finale e consegna

## Controlli

1. Da un ambiente pulito (Codespace appena ricostruito o `docker compose down -v && docker compose up`): la
   preparazione termina senza errori e l'app risponde.
2. Tutti i controlli: `composer qa`, `npm test`, `npm run build`, `npm run e2e` (tutti, non solo i critici).
   Annota i numeri (test passati per tipo).
3. Verifica indipendente con gli agenti `tester` e `revisore` su tutto il progetto rispetto al blueprint.
4. Cerca ciò che non deve esserci:
   - segnaposto rimasti (`{{`);
   - nomi di aziende, prodotti o persone diversi da quelli dati nell'intervista;
   - segreti o password nel repository (anche nella cronologia dei commit);
   - colori fuori palette nei componenti, `title` nativi, `hasRole()` nel codice applicativo, `env()` fuori da `config/`.
5. Prova a mano, nel browser del Codespace: login con il super admin, creazione di un utente con invito (email in
   Mailpit, attivazione dal link), ruolo nuovo, impersonificazione e ritorno, cambio del tema e del menu.

## Da fare a mano (spiegalo all'utente, passo per passo)

- **GitHub, repository**: proteggi `main` (solo pull request, CI obbligatoria); su `develop` vieta il `--force`.
- **GitHub, Actions**: verifica che siano attive (repository e organizzazione) e lancia la CI a mano una volta.
- **GitHub, Codespaces** (repository di un'organizzazione): accesso abilitato per i membri e un budget di spesa,
  altrimenti il bottone resta grigio. Su un account personale funziona subito.
- **Super amministratore**: salva la password stampata dal seeder la prima volta, o impostala nel `.env`
  (`SUPER_ADMIN_PASSWORD`) prima del primo avvio.
- **Trello**: chiave, token e `setup` (se non fatti).
- **Skill e plugin**: chi lavora sul progetto installa i plugin elencati in `.claude/settings.json`.

## Riepilogo per l'utente

Breve: cosa è stato costruito (una riga per blocco), versioni usate, numeri dei test, link al repository e alle
cose da fare a mano, note per il blueprint (da riportare in masterAI con `/masterai:estrai`). Aggiorna
`docs/masterai.md` e `docs/contesto.md`, fai l'ultimo commit e il push.
