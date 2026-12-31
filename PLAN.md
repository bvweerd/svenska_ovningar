# Plan: Svenska övningar (A1–A2 and B1–B2)

The only plan, also for the B site. How to write content: [CONTENT.md](CONTENT.md). Finished work is in the git
history; here only what still guides decisions.

## Copyright

The site is public. The answer keys of the course (© Boom 2025) explicitly reserve the right of text and data mining,
so **all material is our own**: texts, sentences, dialogues, word lists, chapter titles and explanations. Take nothing
from a course book and do not read in or mine one. Following the usual **structure** of a course is fine: the order of
grammar and themes and the kinds of exercises. Chapters are numbered 0–30, not by the parts of a book.

## Rules (agreed with the owner)

- **No AI and no external services.** Everything works offline in the browser; no texts or recordings go to a server.
  Exceptions: anonymous counts (GoatCounter), "Fout gezien?" and opt-in synchronisation through our own Worker.
- **The app checks, not the learner.** No self-assessment. What the app cannot check (free text) is practice without a
  judgement, with help and a model answer.
- **No speaking, no checking of pronunciation.** Speech recognition is not good enough for that and works in the
  browser only through an external service; listening back asks for self-assessment; there is no native speaker for
  real recordings. Listening uses the computer voice, and says so.
- **Language review** of every new or changed Swedish sentence before publication ([CONTENT.md](CONTENT.md)).
  In doubt → owner; if the owner cannot judge it, leave it out.
- On B1/B2 mainly tasks with a fixed answer; free writing is the last, optional step.
- **Progress hangs on ids**: never change a question id, exercise id or chapter number.

## Didactic line (always follow)

`npm test`, `difficulty-report` and `content-report` check what can be measured; the rest belongs in the reviews.

1. **Four strands in balance** (Nation). Besides practice of form:
   - *input for meaning*: the reading text plus **at least 4 easy texts** per chapter from chapter 1 (`makkelijk`),
     and from chapter 7 a longer story (`verhaal`);
   - *output for meaning*: guided writing, and from chapter 1 **"Wat zeg je?"** (`situatie`, at least 4 questions),
     with several correct answers;
   - *fluency*: "Vlot herhalen" (only known material) and the quick rounds.
2. **Retrieve, space and mix**: every checked question or word returns in the daily review; new forms of practice use
   the Leitner boxes, not a memory of their own. The review must be manageable: long intervals, a mistake costs two
   boxes, retrieving early does not count, the daily goal is what is due (at most 60), and no backlog is shown.
   From chapter 7 the definite form on its own returns only for exceptions; the rule is known, using it is practised
   in sentences. The plural stays (about half has no sure rule), except en-words on *-a*, *-ing* and *-are*.
3. **Feedback in layers**: tip (error rule or diagnosis) → rule with a link to the explanation → answer. "Toon
   antwoord" is there from the first mistake. A new question comes with error rules for the expected mistakes.
4. **From form to use**: per topic recognise → make → choose → mixed → use (reading, task, situation, writing).
   Translating is one of the forms, not the main one; from A2 part of it becomes situations and Swedish → Swedish.
5. **Can-do goals promise what the app measures**: word them as what the questions test.
6. **Start at your level**: the level test over all chapters says where to begin (an indication, it changes no
   progress); the placement test per chapter puts what you know higher in the review.
7. **Pronunciation**: hearing the difference between sj/tj and word accent 1/2 comes in chapter 0 and returns in the
   review. No listening questions on vowel length: the computer voice does not make it audible; only through spelling.
8. **Vocabulary**: by theme and frequent; on B1–B2 aimed at the most used words.

## Difficulty line

A saw-tooth: rising within a chapter; older material returns in the review at its own level. The numbers are our own
guideline; the A1/A2 border at 6/7 is an assumption. `npm run difficulty-report` marks what is below it with `!`.

| Chapters | Level | Reading text (words) | Easy text | Story | Answer sentence (words) | Questions |
|---|---|---|---|---|---|---|
| 1–6 | A1 | 70–120 | 30–80 | – | 4–6 | ≥ 80 |
| 7–12 | A2 | 120–200 | 40–120 | 200–400 | 6–9 | ≥ 80 |
| 13–24 | B1 | 200–350 | 60–180 | 300–600 | 8–12 | ≥ 70 |
| 25–30 | B2 | 350–500 | 80–250 | 400–800 | 10–15 | ≥ 70 |

Easy texts and stories have at least 95% known words. Vocabulary: about 60 words per chapter in 1–6, 100 in 7–12, 60–70 on the B site.

## Chapters

| # | Grammar | Theme |
|---|---|---|
| 0 | sj/tj, hard and soft vowels, stress, spoken forms | pronunciation |
| 1 | presens, V2 and inversion, personal pronouns, yes/no questions, *inte*, *en/ett* + definite form | meeting people, countries, numbers, clock |
| 2 | time expression first, plural, imperative, modal verbs | daily rhythm, days of the week |
| 3 | adverbs of frequency, *gilla / tycka om*, subject and object forms | hobbies |
| 4 | preteritum (weak, strong), subject/object/possessive | family, last week |
| 5 | perfekt + supinum, preteritum ↔ perfekt, *hemma/hem*, *där/dit* | experiences, outings |
| 6 | time expressions (*om, för … sedan, i, på*), *åka/ta/gå* | travel, public transport, money |
| 7 | coordinating conjunctions, *Det gör jag också / Inte jag heller* | summer, nature, rules |
| 8 | *tycka / tro / tänka*, telling a story in the past | food, parties |
| 9 | principal parts, reported speech | telephone, digital |
| 10 | subordinating conjunctions and word order, *sin/sitt/sina*, prepositions of place | home, interior |
| 11 | position verbs (*ligger/sitter/står*) | health, doctor |
| 12 | adjective (indefinite/definite/plural), *liten/lilla/små*, comparison | Christmas, Lucia |
| 13 | passive with -s, som-clauses, formal mail | work and applying (B1) |
| 14 | passive with bli, participles | education |
| 15 | particle verbs (1), *där/dit/vars* | housing and neighbourhood |
| 16 | verbs in -s, formal language | authorities and rules |
| 17 | *ska / kommer att / tänker*, prepositions with verbs | health and care |
| 18 | *skulle*, condition and wish | relationships |
| 19 | reported speech, *vem som* | media and news |
| 20 | *någon/ingen*, *man/en/ens* | nature and environment |
| 21 | definite form without article, compounds | culture and traditions |
| 22 | particle verbs (2), linking words | travel and traffic |
| 23 | word formation, comparing | food and consuming |
| 24 | giving an opinion, *trots att / även om / medan*; review of B1 | society |
| 25 | nominalisation | work and economy (B2) |
| 26 | participle constructions, long noun phrases | science |
| 27 | argument, *det är … som* | politics and debate |
| 28 | register, expressions | language and identity |
| 29 | long subordinate clauses, choice of the first element | history |
| 30 | review of B2 | future |

Each B chapter also has a practical goal and a writing goal (`content/index.yaml`).

## Open

1. **Measure** with `npm run stats -- --min 5`; there is no test group. On 17 December 2026 (A: 56 browsers, 10,608
   answers; B: 8 browsers) difficult were: words in a sentence (37–48% correct: irregular forms), plural (45–48%), time
   prepositions in chapter 6 (46%), tables and tasks (50–75%, few attempts). Review: other questions in box 1–4
   64 · 77 · 89 · 95% correct (the intervals fit); words in box 1–3 71 · 68 · 79%. Answer sentences on A2 were not made
   longer: it goes wrong on forms, not on length. Next: do the explanation with all forms and the tips help with words
   in a sentence and plural?
2. **Review**: after 1–2 weeks of counts (`herhaling/…/doos-N/…`) decide on the first interval (10 days) and on one card
   per exercise × topic for grammar (then count can-do goals per card).
3. **Computer voice**: no Swedish voice in Chrome in 57 of 215 measurements; only 5 judgements of voices (Microsoft
   Sofie and Bengt good, Alva moderate). Measure further before changing anything.
4. **One repo instead of two** would end the copying, but changes publishing and URLs: **the owner decides**.
