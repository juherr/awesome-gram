---
name: add-project
description: >-
  Add a resource (repository, application, website, library, cookbook or
  article) to the Awesome Gram list, or handle an "Add a resource" issue. Use it
  for requests such as "Add https://github.com/example/project to the list".
  It inspects the resource, checks its relevance to Gram, public access,
  duplicates and canonical URL, picks a category, writes a factual English
  description, edits README.md and runs the checks.
---

# Add a resource to Awesome Gram

The list is hand-written in `README.md`. `AGENTS.md` holds the rules for agents and `CONTRIBUTING.md` the editorial rules; read both before you start. This skill is the step-by-step procedure.

## 1. Inspect the resource

Open the URL and read the README or main page, not only its one-line description. For a repository, clone it with plain `git clone` (without credentials) and look at its files. Note what it does, who maintains it and what it actually ships today.

## 2. Determine its relevance to Gram

Look for evidence: `.gram` files, a dependency on `@gram-lang/*` packages, code that parses Gram, or an explicit public statement. Rule out the usual false positives (unit of mass, n-grams, Telegram, TON "GRAM", the unrelated `@gram-data/*` graph notation). If you find no evidence, stop and report that the resource is out of scope.

## 3. Check public accessibility

The resource must be reachable without signing in. A repository that a signed-out `git ls-remote` cannot read is private: stop, and do not mention its name or URL anywhere in the repository.

## 4. Check duplicates and mirrors

Search `README.md` for the project name, its domain and its repository name. Gram project repositories live on `git.gram-lang.org`; their GitHub and Codeberg copies are mirrors. A fork without significant changes is not listed.

## 5. Identify the canonical name and URL

Use the name and capitalization the project uses for itself. Link to its main website, or to its source repository when the website does not show its use of Gram. Follow redirects and use the final URL.

## 6. Choose the category

Use the category table in `CONTRIBUTING.md#category-selection`. Official sections are only for resources maintained by the Gram project. Prefer an existing category to a new one.

## 7. Write the description

One English sentence that starts with a capital letter and ends with a period. Say what it does and what sets it apart; mention the language of the recipes when it is not English; state real limitations (experimental, archived, partial language support). Check the license before calling it open source. No marketing words, no stars, no dates, nothing copied from the project's tagline.

## 8. Edit the README

Insert the line in alphabetical order (ignoring case) in the chosen category. If you created or renamed a section, update `## Contents` and the anchors used in `## Start by Use Case`.

## 9. Validate

Run the commands listed in `CONTRIBUTING.md#running-the-checks-locally`. Fix real problems; never disable a rule to pass. awesome-lint's license and repository age rules depend on GitHub and may fail outside the main repository: say so instead of hiding it.

## 10. Report

Tell the requester what was added, where, and with which description, the evidence of the Gram relationship you relied on, and any uncertainty (unverified features, unclear license, unreachable pages). Commit with a Conventional Commit message such as `docs: add <name>`, without any AI attribution. When the request came from an issue, add `Closes #<number>` to the commit body. Ask before pushing, commenting on or closing anything.
