# Architecture

Shared code of both sites. A static PWA: vanilla JS + Vite, YAML content, offline, no server of our own except the
Worker. No framework and no TypeScript build step: the helper `h()` is enough for these pages. The stored format
(`progress:v2`), ids and URLs (`#/k/13/o/…`) do not change.

## Layers

Imports only go **down**: `main.js` → `ui/` → `app/` → `platform/` → `core/`; `config.js` may be read everywhere.

| Layer | What | Rule |
|---|---|---|
| `main.js` | connects store, services and router | nothing else |
| `ui/` | router, pages (`views/`), `components/`, a renderer per question type (`items/`) | |
| `app/` | state of the running app: the store and its actions | |
| `platform/` | storage, sync, speech, PWA, GoatCounter | does not know the progress: `main.js` passes in what a service needs |
| `core/` | content, checking, question types, progress rules, badges | pure: no `window`, `document`, `localStorage` or `fetch`; runs in Node (scripts, tests) |

`tests/architecture.test.js` also checks: no cycles, `localStorage` only in `platform/storage.js`, no file over 400
lines (except `styles.css`).

## State

- Functions in `core/progress/` take the state and return a new one; time (`now`) and chance (`rand`) are arguments.
- `app/store.js` holds the state, saves it and reports changes: `subscribe((state, { reason, prev }) => …)` with reason
  `local`, `sync`, `import`, `reset` or `badge`. Pages use the functions in `app/progress.js`.
- Preferences in the progress synchronise; theme, opt-out and sync code are per device.

The learner's own texts (free writing) are not progress: `app/texts.js` keeps them on the device (`texts:v1`), outside
export and synchronisation. "Voortgang wissen" clears them too.

## Pages

`ui/routes.js` is the table of routes. A view is `({ params, query, signal }) → element | null` (null = not found).
`signal` aborts when the learner leaves the page: use it for listeners and timers. `refresh: true` redraws the page when
progress arrives from outside; only for pages without input. A message that must survive that is a toast.

## Question types

Each type has two halves with the same name: the definition in `core/items/` (`validate`, `answerPart`, `spoken`,
`selfChecking`, `produce` …) and the renderer in `ui/items/` (`{ el, check, reveal, lock }`). A new type needs only
these two; `tests/items.test.js` demands both. Checking itself is in `core/check/grade.js`.

## Daily review (`core/progress/srs.js`)

- Leitner boxes 1–7 wait 1, 4, 10, 25, 60, 150 and 365 days (`INTERVALS`). Correct at once the first time: box 3.
- Wrong or viewed: two boxes back (`LAPSE`). A long task (`SLIP_STEPS` steps or more) with one wrong step keeps its box.
- Correct before it was due: no change. Remembered much longer than the interval: moves on at once.
- The daily goal is what is due, at most 60 (`DAILY_GOAL`), mixed over topics, lowest box first.
- All questions about one word share one card (`srsKey`: `<chapter>/woord/<word>`); the form that was not practised for
  longest comes up. Recognition only ("Wat betekent het?") comes only if there is nothing else. The same holds from
  chapter 7 (`RULE_FROM`) for forms that follow a sure rule (`lastResort`): the regular definite form, and the plural
  of en-words on *-a*, *-ing* and *-are*. Exceptions (*nyckeln*, *fönstret*) and all other plurals do come back.
- Old progress is converted and a backlog spread over the coming days (`migrateSrs`, `SPREAD`).
- Placement test per chapter: 15 questions; correct ones go to box 4, and exercises whose topics were all correct are
  marked.

## Level test (`core/progress/level-test.js`)

`#/niveautoets` asks questions from all chapters, in order, and says where to start. The verdict per chapter depends
only on the answers:

- At most three questions: one to choose, then to write. Two right: strong. One of each: a third decides, two of three
  is shaky. Otherwise: not yet. "Weet ik niet" counts as not right.
- **Skipping ahead**: after 3 strong chapters in a row, one right written answer is enough for the next one.
- **Stopping early**: after 2 chapters in a row that are "not yet". The rest was not asked and counts as not known.
- **Where to start**: the border with the most strong chapters before it and the most "not yet" ones after it (shaky
  counts for neither; at a tie the earliest). So one slip does not send you back; weak chapters before the border are
  listed to repeat. Border after the last chapter: the other site.
- **Questions**: single, short, about a topic with a card in that chapter; no generated vocabulary, listening, long
  tasks, word order with given words, "Wat zeg je?" (too many right answers for one attempt) or steps towards a text.
  Per chapter different topics where possible. The last 120 questions of earlier tests come up only when nothing else
  is left.
- A sentence starts as a text field, also on a phone: tiles would give the words away. Who chose tiles keeps them.
- **State**: `levelTest: { run, last }` in the progress, so it is exported and synchronised; every answer is saved at
  once. Nothing else changes: no items, boxes, exercises, practice days or badges. Marking a chapter as known needs more
  questions and is the learner's choice: the placement test of that chapter, linked from the result.
- No CEFR level: the A1/A2 border is an assumption (`PLAN.md`), and three questions per chapter are too few for one.

## Badges (`core/rewards/badges.js`)

Badges depend only on what the app checks, never on self-assessment; mastery counts for more than quantity. A badge that
was earned stays, and badge ids never change. Flashcards do not count, nor do exercises that the placement test skipped.
A level that a site cannot reach is not shown. Badges earned with old progress are added silently.

## Print

`#/k/<chapter>/g/<card>/print`, `#/k/<chapter>/print` and `#/grammatica/print` put each grammar card on one A4; long
explanations get a smaller letter until they fit (`ui/views/print.js`).

## App and offline

`scripts/pwa.mjs` makes the manifest and `sw.js`, which caches all files. After a new build the learner gets "Er is een
nieuwe versie" with a button. Both sites share a domain: every cache and storage key starts with `STORAGE_PREFIX`. On
iPhone and iPad the app has its own storage, separate from Safari. The build target is that of Vite 6 (Chrome 87,
Safari 14), so that older phones keep working.

All content is loaded at the start (about 1.1 MB of JS, 330 kB gzipped). Loading per chapter is only worth it above
about 2 MB, or when starting becomes noticeably slow on an average phone.

## Export, import and synchronisation

Importing and synchronising **merge** (`core/progress/merge.js`): per question the last attempt with its box, per
exercise, test and game the newest round with the best score, practice days of both; preferences of the device stay.

Synchronising (`platform/sync.js`) is opt-in and hidden without `SYNC_URL`. A code of 16 characters links devices, also
through `#/koppel/<code>`; it is stored under a key that both sites share, while the progress stays separate per site.
The site syncs on opening, on leaving (if something changed), when back online, and on returning at most every 10
minutes. A 409 from the Worker means: merge and try again. The learner can keep the code as a password (name "Svenska
övningar"), so that it survives erasing the site data: `PasswordCredential` in Chrome and Edge, and a form with a real
password field for other password managers. GoatCounter only ever sees `/koppel`, never the code.

Repository variables for the Pages build: `REPORT_URL`, `TURNSTILE_SITEKEY`, `SYNC_URL`.

## Statistics (GoatCounter)

Anonymous, without cookies or personal data; learners can switch it off under Instellingen. The code is in
`src/config.js` (empty = measure nothing). The B site puts `/b` in front of every path.

| Path | Meaning |
|---|---|
| `/k/1/o/presens-invullen` … | page view |
| `vraag/<chapter>/<exercise>/<question id>/goed\|fout\|bekeken` | right at once, right after mistakes, or answer viewed |
| `herhaling/woord\|overig/doos-<n>/goed\|fout\|bekeken/<chapter>/<exercise>/<question id>` | daily review, with the box before the answer |
| `herhaling/klaar-bij-openen/0\|1-20\|21-60\|61-120\|meer-dan-120` | once a day per browser: how much was due |
| `oefening/<chapter>/<exercise>/klaar/<score>` | exercise finished, score in groups |
| `werkwoord/<tense>/<verb>/goed\|fout\|bekeken` | verb trainer |
| `niveautoets/klaar/<chapter>\|alles` | level test finished, with the chapter to start with |
| `toets/<chapter>/klaar/<score>`, `spel/<name>/klaar` | tests and quick rounds |
| `kandoen/<chapter>/<number>/behaald` | can-do goal ticked for the first time |
| `nieuw/<yyyy-mm>`, `nieuw/al-bezig` | once per browser: new, or already in use when this count began |
| `luisteren/status/…`, `luisteren/oordeel/…`, `luisteren/dictee/…` | does reading aloud work, judgement of the voice, dictation finished |

GoatCounter counts a path once per visit. `npm run stats` puts right, wrong and viewed side by side per question:

```bash
GOATCOUNTER_TOKEN=… npm run stats -- --min 5 --top 30   # token with read rights: GoatCounter → Settings → API
```

Behind a proxy Node also needs `NODE_USE_ENV_PROXY=1`.
