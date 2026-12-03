# Fase 6 — Regole per Claude: `CLAUDE.md`, agenti, comandi, skill di progetto

Questi file valgono per tutti: chi lavora con Claude in VS Code, gli altri sviluppatori e gli agenti notturni.
Si scrivono **presto** (fase 6), così le fasi successive li seguono già, e si completano alla fine (fase 15) con
ciò che è stato costruito. Tutto nella lingua del progetto.

## `CLAUDE.md`

Sezioni, in quest'ordine:

1. **Titolo e scopo**: `# {{NOME}} — regole per gli agenti`, `{{DESCRIZIONE}}`, "queste regole valgono per tutti".
2. **Stack** con le versioni scelte (Laravel, PHP, MySQL; Inertia + Vue; Tailwind; test; qualità) e la nota che
   Blade resta solo per il template radice e le email.
3. **Comandi**: tabella (tutti i controlli PHP `composer qa`; test PHP filtrati; `composer lint:fix`; `npm test`;
   `npm run build`; `npm run e2e` ed `e2e:critici`; avvio) e la definizione di **lavoro finito** (`03-laravel-qualita.md`).
4. **Regole di sviluppo**, numerate:
   1. test prima del codice (dove va ogni tipo di test; test completi: ogni ramo, accesso negato e consentito,
      validazione, casi limite);
   2. i test devono verificare qualcosa (niente test tautologici, niente mock dell'oggetto sotto test, bug corretto =
      test di regressione);
   3. non toccare test esistenti per far passare il proprio codice, salvo cambio di comportamento dichiarato;
   4. codice Laravel idiomatico (Form Request, Policy, relazioni tipizzate, niente query senza binding, controller sottili);
   5. `declare(strict_types=1)` e tipi ovunque;
   6. migrazioni reversibili, mai modificare una migrazione già su `develop`;
   7. interfaccia nella lingua del progetto, codice in inglese;
   8. niente segreti nel codice, `env()` solo in `config/`;
   9. riuso: cerca prima, estrai la seconda volta;
   10. caricamenti visibili (stato comune di `loading.js`).
5. **Contesto e skill da leggere prima di iniziare**: `docs/contesto.md` (si legge all'inizio di ogni task e si
   aggiorna alla fine), skill `sviluppo` (obbligatoria per rotte, controller, modelli, permessi, seeder e test), skill
   `frontend` (obbligatoria per markup e classi), più le skill trovate nella fase 2 con il loro ruolo.
6. **Dati e sicurezza** ({{SETTORE}}): mai dati reali; ogni pagina e API con autenticazione e Policy; ogni modello
   con una Policy che estende `ResourcePolicy`; permessi solo in `app/Authorization/`, ruoli da `/ruoli`; niente dati
   personali nei log.
7. **Git** (il flusso scelto, dettagli in `docs/flusso-di-lavoro.md`):
   - di giorno si lavora e si fa push direttamente su `develop`, dopo i controlli di lavoro finito (la CI non gira su `develop`);
   - di notte solo l'orchestratore crea `notte/<AAAA-MM-GG>/<persona>`, **senza pull request**: la persona lo controlla e lo unisce;
   - in produzione solo con pull request `develop` → `main`, dove gira la CI e decide una persona;
   - commit piccoli, in italiano all'imperativo, `[T-<id>] …` se c'è una scheda Trello;
   - vietati: push su `main`, `push --force` su branch condivisi, merge di pull request, modifiche a `.github/workflows`
     senza richiesta esplicita; gli agenti fanno push su `develop` solo se chi li usa lo chiede.
8. **Agenti e comandi del progetto**: elenco con una riga ciascuno, e il rimando a `docs/flusso-di-lavoro.md` e `docs/trello.md`.

`AGENTS.md`: due righe che rimandano a `CLAUDE.md`.

## Agenti (`.claude/agents/`)

Tre agenti con lo stesso formato di risposta breve e fisso (servirà al report del mattino).

**`sviluppatore.md`** — strumenti: Read, Write, Edit, Grep, Glob, Bash.
- Input: titolo, descrizione, **criteri di accettazione**. Se mancano o il task è ambiguo: `ESITO: KO` con cosa manca.
- Metodo: leggi `docs/contesto.md` e le skill (`sviluppo` sempre, `frontend` se tocchi l'interfaccia); leggi il codice e
  riusa; per ogni criterio scrivi prima il test e verifica che fallisca per il motivo giusto; codice minimo, poi
  rifinisci; ogni rotta nuova con `auth` e `->can()`; esegui i controlli di lavoro finito e correggi; aggiorna
  `docs/contesto.md`; commit piccoli; niente push né pull request.
- Limiti: resta nel perimetro, niente dipendenze nuove senza motivo, non indebolire test, massimo 3 tentativi sullo
  stesso errore.
- Output: `ESITO`, `TASK`, `FATTO` (1-3 righe), `TEST` (nuovi e file), `CONTROLLI` (qa · vitest · build · e2e), `NOTE`.

**`tester.md`** — strumenti: Read, Grep, Glob, Bash, Write, Edit. Il compito è **trovare problemi**.
- Modifica solo file di test (`tests/**`, `resources/js/**/__tests__/**`), mai il codice dell'app: un bug si documenta
  con un test che fallisce.
- Procedura: guarda cosa è cambiato (su `develop`: rispetto a `origin/develop` dopo `git fetch`; altrove rispetto a
  `develop`); esegui `composer qa`, `npm test`, `npm run build`, `npm run e2e` (tutti); per ogni criterio non coperto
  da un test da browser scrivine uno; cerca regressioni intorno alle parti toccate (permessi, input vuoti); un test
  intermittente si riesegue una volta.
- Output: `ESITO`, `CONTROLLI` (pint · larastan · pest p/t · vitest p/t · build · e2e p/t), `TEST AGGIUNTI`, `PROBLEMI`.

**`revisore.md`** — strumenti: Read, Grep, Glob, Bash (solo comandi in lettura). Non modifica nulla.
- Ordine di importanza: fa ciò che chiede il task (criterio mancante = bloccante); sicurezza e dati personali secondo
  la skill `sviluppo` (bloccante); test veri e completi con i casi ospite/403/permesso (bloccante); correttezza (casi
  limite, N+1, migrazioni); riuso; `docs/contesto.md` aggiornato; convenzioni. Niente osservazioni di stile coperte da Pint.
- Output (massimo 5 punti): `ESITO` (KO se c'è un bloccante), `CRITERI` n/n, `BLOCCANTI` (file:riga — problema —
  perché), `SUGGERIMENTI`.

## Comandi (`.claude/commands/`)

**`task.md`** (`/task <scheda Trello o descrizione>`): prepara il task (scheda letta con lo script Trello e spostata in
"In lavorazione"; senza criteri, proponine 2-5 e chiedi conferma); lavora su `develop` aggiornato o sul branch
corrente, mai su `main`; delega a **sviluppatore**, poi a **tester** con i soli criteri (al massimo 2 giri di
correzione), poi a **revisore** (un ultimo giro se ci sono bloccanti); riepilogo breve
(`✅ pronto | ⚠️ da guardare | ❌ bloccato`, sviluppo, test, review, da fare); sulla scheda: commento con l'esito,
criteri spuntati, spostamento (Bloccate se non riuscita, Fatte solo dopo il push). Niente push né pull request se
non richiesti.

**`verifica.md`** (`/verifica [criteri]`): su `develop` verifica le modifiche non ancora su `origin/develop`
(committate e non), altrove il branch rispetto a `develop`; delega a tester e revisore; non modifica il codice;
riepilogo `✅ pronto per il push | ⚠️ | ❌` con i numeri dei test e al massimo 5 punti di review.

## Permessi di Claude (`.claude/settings.json`)

- `allow`: i comandi dei controlli (`composer qa`, `lint`, `lint:fix`, `analyse`, `test`), `php artisan test`,
  `make:*`, `route:list`, `npm test`, `npm run build`, `npm run e2e*`, `npx playwright test`, i comandi git in lettura
  e `add`, `commit`, `switch`, `checkout -b`.
- `deny`: lettura di `.env` (e delle sue varianti di produzione); `git push origin main`, `git push origin develop`,
  `git push --force`/`-f`; `php artisan migrate:fresh` e `db:wipe`.
- `enabledPlugins`: i plugin trovati nella fase 2 che servono a tutto il team (es. la skill di design dell'interfaccia),
  con l'identificativo esatto `nome@marketplace` che risulta installato.

## Skill di progetto (`.claude/skills/`)

**`sviluppo/SKILL.md`** — descrizione: regole su sicurezza (autenticazione, permessi, Policy), test e riuso; da
leggere prima di rotte, controller, modelli, Policy, permessi, ruoli, seeder e test PHP. Sezioni:
1. Permessi: come sono fatti (`05-permessi.md`), ruoli nel database, anti-escalation, super admin, un ruolo per utente.
2. Ogni pagina: autenticazione + Policy, con l'esempio di rotta, eccezioni verificate, menu e bottoni dalla Policy,
   scope delle query, file privati.
3. Ogni modello: una Policy che estende `ResourcePolicy` (esempio), come aggiungere un'area (caso in `Resource` →
   permessi iniziali in `UserRole` → Policy → rotte → test), azioni non CRUD, regole per tutti, regole di sessione.
4. Altre regole di sicurezza: Form Request e `validated()`, `Fillable`/`Hidden`, stesso messaggio nei moduli
   pubblici, link con solo token, Mailpit, nessun dato personale in log/URL/errori, props Inertia minimi (API
   Resource), segreti da `config()`, impersonificazione, seeder finti che rifiutano la produzione.
5. Test: la tabella di `11-test.md`, `assertInertia`, Inertia simulato in Vitest, regole per il browser, dataset,
   helper condivisi, "un test deve poter fallire".
6. Riuso: tabella "se ti serve… usa / estendi" con **tutti** gli oggetti riusabili creati (Policy base, nomi dei
   permessi, ruoli, layout, componenti, menu, `UserResource`, ruoli assegnabili, regole password, `PasswordLink`,
   `changePassword`, `onlyActive`, `Impersonator`, `not-impersonating`, traduzioni, Mailable, helper di test PHP,
   e2e e Vitest). Regola: la seconda volta si estrae; ciò che diventa riusabile si aggiunge qui e in `docs/contesto.md`.

**`frontend/SKILL.md`** — descrizione: regole visive per qualsiasi interfaccia (componenti Vue, pagine, email); da
leggere prima di scrivere markup e classi. Contenuto: tutto ciò che è in `04-frontend.md` sotto forma di regole
(stile delle pagine di accesso e interne, temi, palette con la tabella dei token e i valori chiave, "come usarli"
per elemento, regole sui colori con le combinazioni di contrasto **verificate davvero**, componenti pronti con le
loro prop, regole delle pagine, stato di caricamento, email), più "Da definire" (finestre di conferma vere, tabelle
su schermi piccoli, eventuali pagine operative ad alta densità con scorciatoie da tastiera). Se una skill esterna di
linee guida UX è in uso: dire che si consulta per accessibilità e UX, ma colori, font e stile li decide questa skill.

**`trello/SKILL.md`**: vedi `13-trello.md` (solo se Trello è stato scelto).

Skill esterne trovate nella fase 2 che il team deve avere anche senza installarle: copiarle in `.claude/skills/` solo
se la licenza lo permette e l'utente è d'accordo, registrando fonte, licenza e versione in `docs/contesto.md`.
