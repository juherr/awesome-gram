# AGENTS.md

Guidance for any coding agent working in this repository. This file is the shared source of truth: harness-specific files such as `CLAUDE.md` import it and must not restate it. Put any new fact that holds for every agent here.

## What this repository is

Awesome Gram is a curated Awesome list for the [Gram](https://gram-lang.org) recipe language and its ecosystem. It aims to meet the [sindresorhus/awesome guidelines](https://github.com/sindresorhus/awesome/blob/main/pull_request_template.md) so that it can be submitted there once it is mature. Never submit it, or open any issue or pull request outside this repository, unless the maintainer explicitly asks.

`README.md` is the catalogue and its only source of truth. It is written by hand: there is no generator, no data file and no build step. Do not introduce a package manager, a generated section, a JSON or YAML copy of the catalogue, or a website without the maintainer's agreement.

## Repository layout

| Path | Purpose |
| --- | --- |
| `README.md` | The list itself |
| `CONTRIBUTING.md` | Scope, inclusion criteria, entry format, categories and local checks: the editorial rules |
| `LICENSE` | CC0 1.0 Universal, for the text of the list only |
| `lychee.toml` | Link checker configuration |
| `.markdownlint-cli2.jsonc` | Markdown style configuration |
| `.github/` | Issue forms, pull request template, Dependabot and the two check workflows |
| `.agents/skills/add-project/` | The `add-project` workflow, shared by all harnesses |
| `.claude/skills/add-project` | Symbolic link to the directory above, for Claude Code |

## Editorial conventions

`CONTRIBUTING.md` holds the editorial rules; follow it exactly. The points agents most often get wrong:

- Entries are `- [Name](url) - Description.`, one line, alphabetical within a category, with an English description that starts with a capital letter and ends with a period.
- Descriptions are factual and written from what you verified, never copied from the project's tagline and never promotional. No stars, dates, badges or other volatile data.
- The list has two scopes, defined in `CONTRIBUTING.md#scope`: the core Gram ecosystem and a related ecosystem of recipe interoperability projects (Related Formats, Recipe Federation and Interoperability). Never imply that a related project supports Gram without public evidence, and do not turn the list into a general cooking, fediverse or AT Protocol list.
- Each section says whether its entries are official (maintained by the Gram project), community or related projects. Link only the main entry points of the official documentation, as defined in `CONTRIBUTING.md#category-selection`.
- Archived or unmaintained projects are not listed in `README.md`; an indispensable one goes into a separate `ARCHIVE.md`.
- A project appears once. Do not create a category for a single new entry unless no existing category fits; prefer a broader one.
- Keep `## Contents` in sync with the `##` headings (except `Contributing` and `Footnotes`, which must not appear in it), and update the section names in `## Start by Use Case` when a section is renamed.

## Inspecting a candidate

Verify everything yourself; do not trust the issue, a previous description or this file's examples.

1. Open the resource and read its README or main page, not only its description.
2. Confirm the relationship with Gram from evidence: `.gram` files, a dependency on `@gram-lang/*` packages, code that parses Gram, or an explicit statement on a public page. A keyword match is not evidence. For a related project, confirm instead that it implements or publishes a recipe-specific format, protocol or exchange mechanism, and record what it supports today, Gram included or not.
3. Watch for false positives: "gram" also names a unit of mass, n-gram language models, Telegram and TON "GRAM" projects, and an unrelated graph notation published as `@gram-data/*`.
4. Check that it is publicly accessible without signing in. For a GitHub repository, a signed-out request must succeed.
5. Check its license file before calling anything open source, and whether it is archived, a fork or a mirror.
6. Check that the advertised features exist in the code or the running application. Present nothing that is only planned as available, and state notable limitations, such as a reader that does not resolve `@use` imports.

## Canonical URLs and duplicates

- The Gram project's canonical forge is [git.gram-lang.org](https://git.gram-lang.org/gram-lang). Its GitHub (`github.com/gram-lang`) and Codeberg repositories are read-only mirrors and are never linked as the home of a project.
- Official documentation lives under `https://gram-lang.org/docs/`. Prefer a documentation page to a package registry page.
- Follow redirects and link the final URL. Use the form the site itself uses for trailing slashes.
- Search `README.md` for the name, the domain and the repository name before adding anything.

## Privacy and publication constraints

- Never publish anything from a private repository: no URL, name, roadmap item, issue reference or design discussion. If a repository is not publicly accessible, leave it out and do not mention it in the README, commits or pull requests.
- A public website can be listed independently of its source code when its use of Gram can be established publicly. Suspicions are not evidence.
- Do not copy third-party logos, screenshots, recipes or substantial documentation into the repository. Link to them.
- Projects of the maintainers follow the same criteria, ordering and tone as any other.

## Validating changes

Run the commands of [CONTRIBUTING.md](CONTRIBUTING.md#running-the-checks-locally) after every change:

```bash
npx --yes awesome-lint@2.3.0
npx --yes markdownlint-cli2@0.24.2
lychee --config lychee.toml --offline '**/*.md'
lychee --config lychee.toml '**/*.md'
```

awesome-lint needs a clone of the GitHub repository with its history. Its repository rules (description, topics, detected license) query the GitHub API and are skipped silently when the API is unreachable, so a local pass does not prove them; report that rather than hide it. Never disable a rule to get a green result. Report a check that could not run as not run, not as passed.

## Commits and pull requests

- Conventional Commits, in English, for example `docs: add gram-quarto`.
- No AI attribution in commit messages: no `Co-Authored-By:` trailer naming an assistant and no mention of one in the body. This is a standing preference of the repository owner.
- One resource per commit when adding resources, so each can be reviewed and reverted alone.
