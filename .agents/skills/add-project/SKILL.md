---
name: add-project
description: >-
  Add a resource (repository, application, website, library, cookbook, article
  or recipe interoperability project) to the Awesome Gram list, or handle an
  "Add a resource" issue. Use it for requests such as "Add <repository URL> to
  the list". It inspects the resource, checks its relevance to Gram or to recipe
  interoperability, public access, duplicates and canonical URL, picks a
  category, writes a factual English description, edits README.md and runs the
  checks.
---

# Add a resource to Awesome Gram

The list is hand-written in `README.md`. `AGENTS.md` holds the rules for agents and `CONTRIBUTING.md` the editorial rules; read both before you start. This skill is the step-by-step procedure.

## 1. Inspect the resource

Open the URL and read the README or main page, not only its one-line description. For a repository, browse its files on the forge. Clone it with plain `git clone` (without credentials) only when the web view is not enough, for example to search the code or read many files. Note what it does, who maintains it and what it actually ships today.

## 2. Determine its relevance to Gram

Look for evidence: `.gram` files, a dependency on `@gram-lang/*` packages, code that parses Gram, or an explicit public statement. Rule out the usual false positives (unit of mass, n-grams, Telegram, TON "GRAM", the unrelated `@gram-data/*` graph notation).

Without Gram evidence, check whether it belongs to the related ecosystem defined in `CONTRIBUTING.md#scope`: a published specification or a working application that exchanges, publishes, indexes or federates structured recipes. Read the specification or the code that implements the exchange, and note which formats and protocols it supports today. A generic fediverse, AT Protocol or feed tool, or a recipe manager without an open exchange mechanism, is out of scope. If it fits neither scope, stop and report that the resource is out of scope.

## 3. Check public accessibility

The resource must be reachable without signing in. Check it with a signed-out request to its page, and for a repository with a signed-out `git ls-remote`. A failure alone does not prove that it is private: it can also be a network error, rate limiting or an authentication prompt for a URL that is mistyped or has moved. Retry, and check the owner's public profile or project list. If the resource still cannot be read signed out, treat it as private: stop, and do not mention its name or URL anywhere in the repository.

## 4. Check duplicates and mirrors

Search `README.md` for the project name, its domain and its repository name. Gram project repositories live on `git.gram-lang.org`; their GitHub and Codeberg copies are mirrors. A fork without significant changes is not listed.

## 5. Identify the canonical name and URL

Use the name and capitalization the project uses for itself. Link to its main website, or to its source repository when the website does not show its use of Gram. Follow redirects and use the final URL.

## 6. Choose the category

Use the category table in `CONTRIBUTING.md#category-selection`. Each section says whether it holds official or community resources; official ones are maintained by the Gram project. Prefer an existing category to a new one, and do not create empty categories. Do not add individual pages of the official documentation: the list links to its main entry points only, as defined in that section.

## 7. Write the description

One English sentence that starts with a capital letter and ends with a period. Say what it does and what sets it apart; mention the language of the recipes when it is not English; state real limitations (experimental, partial language support). For a related project, name the format or protocol it supports and never suggest Gram support that is not publicly documented or demonstrable. Archived or unmaintained projects do not go into `README.md`; see `CONTRIBUTING.md#experimental-archived-and-unmaintained-resources`. Check the license before calling it open source. No marketing words, no stars, no dates, nothing copied from the project's tagline.

## 8. Edit the README

Insert the line in alphabetical order (ignoring case) in the chosen category. If you created or renamed a section, update `## Contents` and the section names used in `## Start by Use Case`.

## 9. Validate

Run the commands listed in `CONTRIBUTING.md#running-the-checks-locally`. Fix real problems; never disable a rule to pass. awesome-lint's repository rules (description, topics, detected license) query the GitHub API: they are skipped silently when it is unreachable, and they check the repository of the remote that the current branch tracks. Say so instead of hiding it.

## 10. Report

Tell the requester what was added, where, and with which description, the evidence of the Gram relationship you relied on, and any uncertainty (unverified features, unclear license, unreachable pages). Commit with a Conventional Commit message such as `docs: add <name>`, without any AI attribution. When the request came from an issue, add `Closes #<number>` to the commit body. Ask before pushing, commenting on or closing anything.
