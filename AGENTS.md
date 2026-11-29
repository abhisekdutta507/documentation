# AGENTS.md

## What this repo is

A **documentation-only knowledge base** ("Project Documentation Sitemap"), not a runnable app.
~137 Markdown guides on Java, JavaScript, React, Next.js, Spring Boot, Node.js, MySQL, MongoDB,
and Low-Level Design, aimed at learning + interview prep. Author/maintainer: Abhisek Dutta. MIT.

## No build, test, lint, or typecheck

- `package.json` has **no `scripts`**; nothing compiles. There are **no CI workflows**
  (`.github/` contains only `copilot-instructions.md`), no test suites, no formatter/linter config.
- Root `package.json` exists for metadata + two deps only: `react`, `@abhisek507/html2multipagepdf`
  (`@types/react` dev). Do not assume `npm test`/`npm run build` exists.
- **Verification for changes = content correctness**: Markdown renders, code samples are accurate,
  and **links still resolve** (renames break references; many links are relative).
- The only actual source file is `reactjs/implement-html-to-pdf-on-reactjs-or-javascript/html2multipagepdf.ts`
  (a `"use client"` React snippet using `@abhisek507/html2multipagepdf`; snippet name `handleMuliPageDownload` (sic)).
  All other code is illustrative inside fenced blocks; there are no runnable projects, no `.java`/`.sql`/`pom.xml`.

## Structure & conventions (where an agent would go wrong)

- **One topic per kebab-case folder + `README.md`.** Section-level `README.md` files are hand-maintained **indexes**.
- **When adding/renaming a guide, update its section `README.md` index**, and the root `README.md` sitemap
  and `.github/copilot-instructions.md` tech list if the *section* list changes. Indexes are not auto-generated.
- **Links are inconsistent**: relative `./...` and root-absolute `/section/...` both appear; anchors into long docs
  (e.g. Spring IoC `#registering-and-injecting-spring-beans`) are used. Folder names containing `?`
  must be **URL-encoded `%3F`** in links (e.g. `what-is-hoisting%3F/README.md`).
- Nine sections: `java/`, `javascript/`, `reactjs/`, `nextjs/`, `springboot/`, `nodejs/`, `mysql/`, `mongodb/`, `LLD/`.
  - `java/` has 3 subsections (`fundamentals-of-java`, `object-oriented-programming-with-java`, `advanced-concepts`), each indexed.
  - `LLD/`: `SOLID/`, `creational-design-patterns/`, `structural-design-patterns/`, `behavioral-design-patterns/`.
- Standalone root file `java_concurrency_patterns.md` (concurrency cheat sheet; not part of `java/`).
- One image asset: `javascript/what-is-bubble-and-capture?/divs.png`.
- Doc style is **not enforced**; match the surrounding file. Title + optional italic summary + short prose +
  fenced examples with output is the dominant shape. No formatter configured.

## Known quirks — do not "fix" blindly

- **Misspelled `mongodb/what-is-ordered-insert?/REDME.md`** (not `README.md`); it *is* referenced in
  `mongodb/README.md`. Renaming requires updating that link.
- Misnamed folders that are referenced: `springboot/iot-container` (Spring **IoC** container; file is `iot-container/README.md`),
  `javascript/what-is-de-structuring?`, `java/fundamentals-of-java/casting-and-type-convertion`.
- **Placeholder links**: `LLD/creational-design-patterns` lists Singleton/Factory/Abstract Factory with `(#)`
  and has **no pattern pages**; `LLD/structural-design-patterns` has `(#)` for "Adaptar Pattern" (sic)/Decorator/Facade
  (only Composite exists); only Composite + 6 behavioral patterns are real.
- Other sic/quirks inside docs: `ERROR_COLLETION`, `Adaptar`, question-mark folder names, mixed emoji usage.
  Don't rename/fix these unless the task asks; check inbound links first.

## Existing instruction sources

- `.github/copilot-instructions.md` — repo's own guide for AI assistants; states the interview-prep goal and tech list.
  Keep it in sync with section changes; treat it as guidance, not executable truth.
- `.vscode/settings.json` — `chat.permissions.default: autoApprove` (repo-provided VS Code chat setting).
- No `opencode.json`, no repo-local OpenCode agent config.
