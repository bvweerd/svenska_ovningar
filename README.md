# Svenska övningar

Practice site for Swedish at beginner level (A1–A2), for speakers of Dutch: thirteen chapters (0–12) with grammar,
exercises and vocabulary. The app checks every answer and gives a specific tip after a mistake. The site itself is
in Dutch and Swedish. All material is our own; the site is not connected to a publisher or course book.

**Site:** <https://bvweerd.github.io/svenska_ovningar/> · **Next level (B1–B2):**
[svenska_ovningar_b](https://github.com/bvweerd/svenska_ovningar_b) · **Nederlands:** [README.nl.md](README.nl.md)

| Document | About |
|---|---|
| [CONTENT.md](CONTENT.md) | writing exercises: question types, ids, order in a chapter |
| [ARCHITECTURE.md](ARCHITECTURE.md) | code layers, progress and review rules, synchronisation, statistics |
| [PLAN.md](PLAN.md) | rules agreed with the owner, didactic line, open points |
| [worker/README.md](https://github.com/bvweerd/svenska_ovningar_b/blob/main/worker/README.md) | Cloudflare Worker for error reports and synchronisation |

CONTENT, ARCHITECTURE and PLAN hold for both sites and exist only here.

## Development

Node 22.12 or newer (CI uses 26).

```bash
npm ci
npm run dev                 # development server
npm test                    # checking logic, all lesson content, spelling and the interface (happy-dom)
npm run coverage            # the same with coverage of src/ (CI; minimum in vite.config.js)
npm run build               # static site in dist/
npx playwright install chromium   # once, for the two below
npm run smoke               # after build: every page, and each question type answered wrong and right
npm run test:ui             # core tasks on phone and desktop, accessibility (axe), sync, offline
npm run check-sync          # shared code equal to the other repo (checked out next to this one)
npm run ids                 # give new questions an id
npm run spelling            # Swedish words that hunspell (sv_SE) does not know
npm run difficulty-report   # difficulty per chapter against the line in PLAN.md
npm run content-report      # language content and didactics (also in the summary of each CI run)
npm run vocab-report        # word counts and duplicates
npm run stats               # which questions go wrong (needs GOATCOUNTER_TOKEN, see ARCHITECTURE.md)
```

The spelling test needs hunspell (`apt-get install hunspell hunspell-sv`); without it the test skips itself
locally, not in CI. Put a correct unknown word in `content/stavning.txt` (`npm run spelling -- --write`).

**Publishing:** every push to `main` is tested, built and put on GitHub Pages (`.github/workflows/pages.yml`).
The last part of the version number is the number of commits.

## Two sites, one code base

`src/` (except `src/config.js`), `tests/`, `scripts/`, `vite.config.js`, `playwright.config.js` and `package.json`
are equal in both repos. Different per site: `src/config.js`, `content/`, `index.html`, `public/icons/`, the
documents, and `worker/` (only in svenska_ovningar_b).

A change to shared code has to land in both repos, in this order:

1. Make a branch **with the same name** in both repos. Change one repo, copy the shared files, run `npm run check-sync`.
2. Push both branches, then open both pull requests. The check in `test.yml` compares with the branch of the same
   name in the other repo, or else with its `main`. So a pull request in only one repo stays red, as it should.
3. When both are green, merge one and then the other directly. The second still equals that branch or that `main`,
   so neither waits for the other. If the first was merged and the second has to change, open a new pair.

Bring both branches up to date with `main` first; otherwise the check sees changes that are not yours. The workflow
`Shared code` compares both `main` branches every week and finds a pair of which only half was merged. Dependabot
opens the same npm update in both repos: re-run the check when both exist.

## Licence

- **Code:** all rights reserved ([LICENSE](LICENSE)): reading is allowed; using, copying, changing or distributing
  only with written permission (ask in an issue). Versions published earlier under MIT stay MIT for those copies.
- **Lesson content** (`content/`): [CC BY-NC-SA 4.0](content/LICENSE.md).
