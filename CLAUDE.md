# CLAUDE.md

This is a fork of `github/docs`, the source for docs.github.com: a Node.js app (Express and Next.js) that renders Markdown and Liquid. Articles are in `content/`, shared text and variables in `data/`, and application code in `src/<subject>/`, with tests in `src/<subject>/tests/`.

## Workflow

Follow these steps in order for every change. Scale each one to the size of the change: a typo needs a one-line plan, not a document.

1. **Plan.** Read the relevant files first. State what will change, which files it touches, and how you will know it worked. Ask only if the answer would change the approach.
2. **Test.** For code, write a test that fails for the right reason before you change the code. For content, run the content linter on the files first, so you know which problems were already there.
3. **Implement.** Make the smallest change that meets the plan. Leave unrelated code and text alone.
4. **Review.** Read the whole diff as a reviewer would. Look for bugs, missed cases, needless complexity, and edits that don't belong.
5. **Verify.** Run the checks below that match the change, and open affected pages in the running site. Report what you ran and what happened, including failures and anything you skipped.
6. **Remember.** If you learned something lasting that the code doesn't make obvious, add it to "Lessons" below. Correct or remove entries that are no longer true.
7. **Improve.** Fix what the review and checks turned up, then repeat steps 4 and 5. List out-of-scope ideas as follow-ups instead of adding them to the change.

## Commands

Setup: `npm ci`, then `npm run build`.

| Change | Checks |
| --- | --- |
| `content/` or `data/` Markdown | `npm run lint-content -- --errors-only --paths <files>` |
| Rendering of changed articles | `CHANGED_FILES="<files>" npm test -- src/content-render/tests/render-changed-and-deleted-files.js` |
| Code in `src/` | `npm test -- src/<subject>/tests/<file>`, `npx eslint <files>`, `npm run tsc`, `npm run prettier-check` |
| Rendering or page components | `ROOT=src/fixtures/fixtures npm test -- src/fixtures/tests/<file>` |

To view pages, run `npm start` and open `http://localhost:4000`.

## Conventions

- Before writing content, read `contributing/content-style-guide.md` and `contributing/content-markup-reference.md`.
- Use the existing variables and reusables in `data/` instead of repeating product names or shared text.
- Upstream does not accept changes to the paths in `src/workflows/unallowed-contribution-filters.yml`. Avoid them in work meant for `github/docs`.
- Pull request descriptions follow `.github/PULL_REQUEST_TEMPLATE.md`.

## Lessons

- **Use Node 20.18 for Jest and the site.** On Node 20.20 and 22, Jest fails in `globalSetup` with `ERR_REQUIRE_ASYNC_MODULE`. The site also refuses to start on Node 22. Without switching versions, put `npx -y -p node@20.18.1 --` before the command, as in `npx -y -p node@20.18.1 -- npm test -- <path>`.
- **Run `npm run build` again after `npm start`.** The dev server replaces the production build in `.next`, and Jest then fails because `.next/BUILD_ID` is missing.
- **Jest starts its own server on port 4000.** Stop the dev server first, and don't run two server-backed test runs at once. Tests that don't need a server can use `START_JEST_SERVER=false`.
- **Always set `CHANGED_FILES` for the changed-articles render test.** Without it, the test passes but checks no articles.
