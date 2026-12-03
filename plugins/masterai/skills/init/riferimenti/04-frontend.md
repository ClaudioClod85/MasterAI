# Fase 7 — Frontend: Inertia, Vue, palette, componenti

Tutte le pagine sono componenti **Vue 3** (Composition API, `<script setup>`) serviti con **Inertia**: rotte, Policy
e validazione restano in Laravel. Blade resta solo per il template radice e per le email.
Usa la skill di design dell'interfaccia trovata nella fase 2 per le scelte visive, **dentro** le regole di questo
documento. Alla fine della fase tutte queste regole finiscono nella skill di progetto `frontend` (`12-claude.md`).

## Inertia e struttura

- Pacchetti: `inertiajs/inertia-laravel` (middleware `HandleInertiaRequests` registrato nel gruppo `web`) e
  `@inertiajs/vue3`. Template radice `resources/views/app.blade.php` con favicon, `@vite` e `@inertia`.
- `resources/js/app.js`: risolve le pagine da `resources/js/pages/**`; applica in automatico `layouts/AppLayout.vue`
  a tutte le pagine **tranne** quelle in `pages/auth/`; titolo della scheda `"<titolo> · {{NOME}}"` (pagina con
  `<Head title="…">`); barra di avanzamento di Inertia **disattivata**; monta una volta `LoadingOverlay`.
- Alias `@` → `resources/js` in Vite e in Vitest.
- Pagine in `resources/js/pages/<area>/<Nome>.vue` (es. `users/Edit.vue`), rese con `Inertia::render('users/Edit', …)`.
- Props condivisi da `HandleInertiaRequests` (una pagina non usa mai questi nomi per i suoi props):
  `appName`; `auth.user` (nome, email, `preferences` con `theme` e `menu`) o `null`; `navigation` (voci del menu
  filtrate dalle Policy, vedi sotto); `flash` (`status`, `error` dalla sessione); `impersonation` (fase 11).
  Tutti come funzioni pigre.
- **Menu dal server**: `navigation` è una lista di voci `{label, href, icon}` o gruppi `{label, icon, children}`,
  costruita con due helper privati `link(label, href, icon, visibile)` e `group(label, icon, [link…])`; la visibilità
  è sempre `$user->can(...)`. Un gruppo senza sottovoci visibili sparisce.

## Font e asset

- Font servito dall'app tramite `@fontsource-variable/<font>` importato in `app.css`: **niente font da internet**
  (il gestionale deve funzionare anche senza accesso esterno e non deve chiamare servizi terzi). Predefinito:
  Figtree; un'altra scelta va motivata (skill di design) e scritta nella skill `frontend`.
- `resources/js/brand.js` esporta gli URL del logo (`LOGO_URL`, `LOGO_ON_DARK_URL`). Nei template mai
  `src="/brand/…"` scritto a mano: la build lo tratterebbe come import di un modulo.
- Icone: `@heroicons/vue` (24, contorno) tramite un unico componente `AppIcon` con una mappa nome breve → icona.
  Mai SVG scritti a mano nelle pagine.

## Palette e temi (Tailwind CSS 4, `resources/css/app.css`)

- **La palette standard di Tailwind è disattivata** (`--color-*: initial`): esistono solo i colori del progetto,
  così `bg-blue-500` non si può usare per sbaglio.
- Scale da definire in `@theme`:
  - `primary-50…950` dal colore `{{COLORE_PRIMARIO}}`: generala in OKLCH mantenendo la tinta, e metti il colore del
    marchio nel gradino con la luminosità più vicina (spesso 600 o 700). I valori stanno in variabili
    `--<slug>-primary-*` su `:root`, perché i temi possano ridefinire `primary`.
  - `accent-50…950`: colore secondario (icone dei riquadri, avatar morbidi, righe al passaggio del mouse). Nel tema
    del marchio coincide con `primary`, salvo che `{{COLORE_ACCENTO}}` sia un colore non rosso.
  - `danger-50…950`: rosso, **solo** per errori, validazione e azioni distruttive. Se il marchio ha un rosso, il
    `danger-500` è quel rosso.
  - `neutral-50…950`: grigi leggermente intonati al primario.
  - `success-100`, `success-700`, `warning-100`, `warning-700`; `white`, `black`.
- **Temi** con `data-theme` sul contenitore del layout delle pagine interne (le pagine di accesso restano sempre nel
  tema del marchio). Ogni tema definisce le scale `primary` e `accent`, la variabile `--brand-gradient` e due
  sfumature leggere di sfondo (`--backdrop-a`, `--backdrop-b`). Il blocco del tema del marchio vale per `:root` **e**
  per `[data-theme='<marchio>']`, così un'anteprima del tema del marchio dentro un'altra pagina torna giusta.
- Tema alternativo "Arcobaleno" (se scelto nell'intervista): sfumatura **fissa** e calda fucsia → rosso → arancio →
  giallo scuro, senza animazioni; primario fucsia, secondario arancio; colori `spectrum-*` usati solo dentro la
  sfumatura; il suo rosso tende all'arancio per non confondersi con `danger`. Tutti i colori reggono il testo bianco (AA).
- Utilità: `bg-brand` (fondo con `--brand-gradient`) e `text-brand` (testo con la sfumatura). Le parti "in evidenza"
  (azione principale, voce di menu attiva, intestazioni di tabella, avatar, titolo di pagina) usano **solo** queste:
  mai sfumature scritte a mano, non seguirebbero il tema.
- Regola di base: tutto ciò che si clicca mostra la manina (Tailwind 4 non la mette sui bottoni); i disabilitati no.

### Regole sui colori (vanno nella skill `frontend`)

1. Il rosso significa "problema": mai decorativo.
2. Contrasto almeno AA (4,5:1) per tutto il testo. Calcola e scrivi nella skill le combinazioni verificate
   (quali gradini reggono il testo su bianco, su `neutral-50` e quali reggono il testo bianco sopra).
3. Il colore non basta mai da solo: stati ed esiti hanno anche testo o icona.
4. Niente valori fuori palette (niente esadecimali nel markup, niente classi arbitrarie): un colore nuovo si aggiunge
   a `app.css` e alla skill insieme. Unica eccezione: le email (stili in linea).
5. Una sola azione principale (`bg-brand`) per schermata o per riquadro.
6. Niente varianti `dark:` per ora: le pagine di accesso sono scure per scelta, con classi esplicite (prop `dark`).

## Stile delle pagine

**Pagine di accesso** (login, recupero, nuova password, invito), sempre dentro `AuthCard`: sfondo molto scuro
(`neutral-950`) con macchie di colore del tema che si muovono piano (ferme con "riduci movimento"), grana leggera,
riquadro in vetro sfocato (`rounded-3xl`, `bg-white/5`, bordo `white/8`), logo chiaro, titolo bianco in grassetto.
Campi `FormInput` con `dark`, icona (`mail`, `lock`) e `revealable` per le password; azione principale a tutta
larghezza con `AppButton variant="brand"`.

**Pagine interne**: chiare e sobrie (si usano tutto il giorno). Sfondo `neutral-50` con le sfumature leggerissime
del tema; riquadri "in vetro" (`rounded-2xl`, `bg-white/85`, bordo `neutral-900/6`, ombra morbida,
`backdrop-blur-md`); angoli `rounded-xl`; sfumatura del tema solo per ciò che è principale o attivo.

**Layout** (`AppLayout`), con la posizione del menu scelta dall'utente nel profilo:
- *Laterale*: menu bianco a sinistra con ☰ accanto al logo che lo riduce alle sole icone (scelta salvata nel browser);
- *In alto*: logo e voci orizzontali; i gruppi diventano tendine (una sola aperta, si chiude con Esc o clic fuori);
- su schermi piccoli, in entrambi i casi, menu a scomparsa;
- intestazione bianca semitrasparente con avviso di impersonificazione, avatar, nome (→ profilo), "Esci", messaggi.
Voce attiva con `bg-brand` e testo bianco; gruppo della pagina corrente aperto e segnato con `bg-primary-50`; nel menu
ridotto il clic su un gruppo espande il menu con il gruppo aperto.

## Componenti da creare (`resources/js/components/`), ognuno con i suoi test Vitest

| Componente | Comportamento |
|---|---|
| `AppLayout` (in `layouts/`) | Tema e posizione del menu dalle preferenze, intestazione, `FlashMessages`, `ImpersonationBanner` |
| `MenuLinks`, `MenuLink` | Voci e gruppi del menu: `items`, `orientation` verticale/orizzontale, `collapsed`, evento `expand`; `sub` per le sottovoci |
| `navigation.js` | `isCurrentUrl(url, href)` (anche sottopagine) e `flattenNavigation(items)` |
| `PageHeader` | h1 con `text-brand`, descrizione, "Torna a…" (`back-href`, `back-label`), slot `badge` e `actions`. Un solo h1 per pagina |
| `AppCard` | Riquadro in vetro con `title`, `icon`, `description` facoltativi e slot `actions` |
| `SectionTabs` | Schede di una pagina divisa in sezioni, una rotta per sezione: `items` (`label`, `href`, `icon`), `label` |
| `AppTable` | Tabella in vetro: `columns` (`label`, `align`, `hidden`), righe nello slot, `empty`/`empty-text`, `caption`; intestazione `bg-brand` testo bianco maiuscolo; riga al passaggio del mouse con `accent` |
| `IconAction` | Azione con sola icona rotonda: `icon`, `label`, `full-label` (nome accessibile completo, es. "Modifica Mario Rossi"), `href`, `method` |
| `AppAvatar` | Iniziali in un cerchio decorativo: `name`, `tone` (`brand`/`soft`), `size` |
| `AppButton` | `variant` (`primary` = `bg-brand`, `secondary` bianco con bordo, `danger` rosso pieno, `brand` solo per le pagine di accesso), `size`, `icon`, `href` (diventa link), `loading` |
| `FormInput`, `FormSelect` | Etichetta, `hint`, errore con `role="alert"` e `aria-describedby`; `icon`, `revealable`, `dark`; `rounded-xl`, alone del tema al focus; `FormSelect` con `options: [{value, label}]` |
| `ChoiceCard` | Scelta a riquadro (radio) con `icon`, `label`, `description`, slot `preview`; più riquadri con lo stesso `name` e `v-model` |
| `AppAlert` | `type` `danger`/`success`/`warning`/`info` (`role="alert"` per gli errori, `status` per il resto), `dark` |
| `AppBadge` | `tone` `info`/`success`/`warning`/`neutral`, `dot` per gli stati (il testo dice sempre il significato) |
| `AppIcon` | Icone Heroicons per nome breve, decorative (`aria-hidden`) |
| `AppPagination` | Paginazione di una collection di API Resource (`meta`, `links`): "Precedente", "Pagina X di Y", "Successiva" |
| `AppTooltip` | Fumetto scuro con freccia al posto del `title` nativo: avvolge un elemento che ha già un nome accessibile; `text`, `placement`, `disabled`; compare dopo un attimo col mouse, subito con la tastiera, si chiude con Esc |
| `FlashMessages` | Messaggi `flash.status`/`flash.error` (già nel layout e in `AuthCard`), `dark` |
| `AuthCard` | Pagine di accesso: logo, riquadro, `title`, `subtitle`, messaggi |
| `AppSpinner`, `LoadingOverlay` | Rotellina e caricamento centrale (sotto) |
| `format.js` | `formatDateTime` nella lingua e nel fuso del progetto: il server manda ISO 8601, Vue formatta |

Un elemento che manca si crea come componente riusabile nello stesso linguaggio visivo e si aggiunge alla skill `frontend`.

## Stato di caricamento (regola per ogni pagina)

Un solo stato per tutta l'app in `resources/js/loading.js`, ricavato dagli eventi delle richieste di Inertia
(contatore delle richieste attive):

- `isBusy`: vero durante qualsiasi richiesta. `AppButton`, `IconAction` e ogni componente che avvia azioni si
  disattivano da soli; i link-bottone diventano `aria-disabled`. Niente doppi invii.
- Ogni salvataggio: il bottone che l'ha avviato mostra la rotellina e ha `aria-busy`. Con `useForm`:
  `:loading="form.processing"`. Con `router.post/put/delete`: `usePending()` restituisce `pending` e
  `track(chiave, opzioni)`, che aggiunge `onStart`/`onFinish` alle opzioni.
- `LoadingOverlay` (`role="progressbar"`): copre la pagina con la rotellina nei colori del tema e "Caricamento in
  corso…" / "Salvataggio in corso…" solo se la richiesta dura più di 250 ms (sotto non compare, per non lampeggiare).
- Un lavoro che non passa da Inertia (es. un'esportazione con `fetch`) usa lo stesso contatore, con una funzione in
  `loading.js`, non uno spinner a parte.

## Regole delle pagine (vanno nella skill `frontend`)

- Moduli con `useForm`, attributo `novalidate` (valida il server), errori da `form.errors.<campo>`.
- Collegamenti interni con `<Link>`; azioni senza modulo con `router.post(…, {}, track('chiave', { preserveScroll: true }))`.
- Azioni distruttive con conferma.
- Niente `title` nativo: suggerimenti con `AppTooltip`, e il testo c'è anche come etichetta accessibile.
- Bottoni e voci visibili solo se il server lo consente: flag `can.*` passati dal controller e `navigation`.
- Cifre e date in tabella con `tabular-nums`. Elenchi di oggetti da riassumere (non da scorrere a centinaia):
  card in griglia invece di una tabella.

## Test Vue (Vitest)

- `vitest.config.js`: ambiente `jsdom`, test in `resources/js/**/*.test.js` (e `tools/**/*.test.js` se c'è Trello),
  file di preparazione `resources/js/test/setup.js`, copertura v8.
- **Inertia simulato per tutti i test** (`resources/js/test/inertia.js`): `setPage({ url, props })` imposta la
  pagina corrente, `router.*` sono spie, `useForm` è quello vero; `Link` e `Head` semplificati.
- Test accanto al codice in `__tests__/`: cosa il componente mostra e nasconde, eventi, `aria-busy`.

## Controllo della fase

Pagina `Home` (benvenuto e riquadri delle sezioni del menu, che mostrano le sottovoci e non i gruppi), layout,
componenti con test, `npm test` e `npm run build` verdi; test da browser della home (vedi `11-test.md`).
