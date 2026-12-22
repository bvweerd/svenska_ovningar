# Writing lesson content

For both sites. The rules and the didactic line are in [PLAN.md](PLAN.md); `npm test` checks most of what follows.

Content is in `content/chapters/NN-topic.yaml`, one file per chapter. A chapter appears as soon as its file exists
and its number is in `content/index.yaml` (B site: with `level`). Examples of the question types:
`01-kennismaken.yaml`; a complete B chapter: `13-werk.yaml`.

## Language review

Every new or changed Swedish sentence is reviewed before publication by someone who does not know the writer's work:

- spelling, en/ett, forms, word order, idiomatic Swedish, level;
- one clear Dutch translation; every correct answer is accepted, and every error rule is right;
- only material from this and earlier chapters, and it fits the difficulty line;
- exactly one correct option in a choice; a gap sentence is not (almost) the same as an example sentence;
  for `order`, all correct orders are in `answers`.

Process the findings, or reject them with a reason, and have the changes checked again.

## Ids and progress

Progress hangs on chapter + exercise `id` + question `id`, not on position.

- Write new questions without an id and run `npm run ids`.
- Adding, removing or moving questions and improving a text, tip or explanation keeps the progress.
- Changing the **correct answers** makes the question new again for learners.
- **Never change an id**, exercise `id` or chapter number: that progress is lost.
- Vocabulary questions are generated; their id is the Swedish word.

## Question types

| Type | What |
|---|---|
| `mc`, `multi` | multiple choice, one or more correct |
| `gap` | fill in at `___`; per gap an open field or a list (`options`) |
| `translate` | free sentence |
| `transform` | Swedish → Swedish: `prompt`, optional `task`, `answers` |
| `order` | put words in order (optional fixed beginning `start`) |
| `match`, `table`, `sort` | pairs; fill in a table; sort into `categories` |
| `truefalse` | rätt/fel, optional `correction` (learner improves the sentence) |
| `clock` | read a clock (`time: "07:30"`); answers are generated |
| `dialogue` | put lines in order (write them in the right order) |
| `listen` | `say` is read aloud: dictation, or a choice with `options` and `answer` |
| `findError` | `sentence`, `wrong` (word numbers from 0) and `answers` |
| `steps` | several of the above in a row |
| `free` | free text, not checked: "Hulp" and a model answer |

**Answer patterns:** `[optional]` and `{one|other}`, for example `"[Nej, ]vi {talar|pratar} inte finska."`

**Error rules:** `feedback: [{ match: "läsar", tip: "…" }]` or `{ contains: "…", tip: "…" }`. With `retry: true` the
answer is correct Swedish but not what is asked: the learner gets the tip and another try, and it is not a mistake.

**Hints** name the rule or the next step, never the answer (tested). Order: `help` on the question, `help` on the
exercise, what the type gives itself, `hint` on the grammar card of the topic. Beginning letters are not a hint for
gaps: they repeated the base word or gave away the difficult form.

**Topics:** every exercise or question has a `topic`: the id of a grammar card, or `woordenschat`.

**Can-do goals** (`canDo`, 2–4 per chapter): `{ text: "Ik kan …", topics: [presens, v2] }`. The app ticks a goal when
80% of the questions on those topics are in box 4 or higher; at least 5 questions per goal.

**Vocabulary** (`vocab:`): `src/core/content/build.js` makes the exercises. Every `ex` becomes a typed gap sentence in
which only the bold part is correct; if another correct word fits, use `{a|b}` or another sentence. A word belongs in
one chapter (`npm run vocab-report` lists duplicates). No Swedish in the Dutch translation; use `note`.

### Time expressions first or last

The checker accepts a time expression at the front (with inversion) and at the end, even if only one is in the
content. It is careful on purpose: only in one simple main clause with a recognisable subject, not in a question, with
a comma, a conjunction or a verb such as *tror/vet/hoppas*. Add other orders to the answers yourself. A rule in
`feedback` goes first. If the exercise asks for a fixed order, set `fixedOrder: true` on the exercise or question: the
other order then gives a tip, not a mistake.

## Kinds of exercises (`kind`)

| `kind` | What | Rules |
|---|---|---|
| `makkelijk` | short text with almost only known words, 2–3 checked questions | from chapter 1 at least 4 per chapter, right after the reading text; `text`, no `listen` |
| `verhaal` | longer story in episodes | from chapter 7; lengths in `LINE.story` |
| `situatie` | "Wat zeg je?": a situation in Dutch, the learner says it in Swedish | from chapter 1 at least 4 questions; no `text`; several correct answers |
| `taak` | a conversation with a goal, in `steps` | no `text` (then the steps come back in the review); on the B site the section `praktiskt` already gives the place, and `kind` is optional |

- **Listening text:** `text` with `listen: true`; the text is hidden at first. On the A site a short conversation per
  chapter from chapter 3.
- **Guided writing:** 3–5 checked questions that lead to the text, then one `free` question as the last item
  (`minWords`, `require` with `label`s, `model`), without `shuffle`. Chapters 25–30 also have an argument in steps
  (`skriva-betoog`).
- **Discover the rule:** for a few regular patterns a `steps` question with examples comes before the first exercise.

Lengths per level are in `LINE` in `scripts/difficulty-report.mjs` and in [PLAN.md](PLAN.md).

## Order in a chapter

The button "Begin/Verder" follows the order of the file, so the order is fixed:

- **A site:** words → per topic recognise, form, choose → mixed (translate, "Wat zeg je?", find the error) → reading
  (easy reading too) → dialogue and task → writing → listening → review → other vocabulary.
- **B site:** Läsa (easy reading too) → Ord → Grammatik (recognise → make → choose) → find the error → Lyssna →
  Praktiskt ("Wat zeg je?" too) → Skriva → review → other vocabulary.

The app puts the first word exercise at the front itself; "Verder" skips a word exercise after one round of 10. Use no
grammar from a later chapter.
