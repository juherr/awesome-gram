# Contributing

Thanks for helping improve Awesome Gram. New resources, corrections to descriptions, better categories and broken link reports are all welcome.

You do not need any tooling to contribute: opening an issue is enough. A maintainer checks the resource and edits the list.

Please note that this project follows the usual etiquette of open source projects: be kind, assume good faith and keep discussions on topic.

## Scope

Awesome Gram is a curated entry point to the [Gram](https://gram-lang.org) recipe language and its ecosystem. It lists resources that help people write, edit, validate, publish, exchange or cook from recipes written in Gram, and resources that help developers build on Gram.

The list stays focused on Gram. It is not a general list of cooking software, recipe managers or recipe websites.

| In scope | Out of scope |
| --- | --- |
| An application that reads or writes `.gram` files | A recipe manager with no Gram support |
| An editor extension, parser or library for Gram | A plugin idea or roadmap item that is not usable yet |
| A cookbook or recipe collection written in Gram | A recipe website that does not show its use of Gram |
| A tutorial, article or talk about Gram | A general cooking or nutrition article |
| A format or standard that Gram tools import or export | A format with no practical link to Gram |

## Inclusion criteria

A resource is generally included when it:

- has a clear, verifiable relationship with Gram;
- is publicly accessible, without an account or a private invitation;
- provides usable functionality or valuable documentation today;
- has enough documentation to understand what it does;
- has a stable destination URL;
- adds something to the resources already listed.

There is no minimum number of stars, downloads or contributors. Gram is a young ecosystem, and a small project can be the most useful one in its category.

A resource does not have to be open source. Applications and websites whose source is not public can be listed when their use of Gram can be verified publicly. A resource is only described as open source when it has an open source license.

## Exclusion criteria

The list does not include:

- empty repositories, placeholders and unimplemented roadmap ideas;
- unmodified forks, duplicate mirrors and generated repositories that add nothing;
- abandoned projects that no longer have practical or historical value;
- recipe managers or websites with no demonstrated Gram support;
- marketing-only pages, affiliate links and SEO content;
- private resources, or anything that requires an account to see;
- features that a project only plans, or claims without evidence.

## Experimental and archived resources

Experimental or archived projects can be included selectively, when they remain useful, for example as the only tool of their kind or as a reference implementation. Their description then states the limitation, such as "Experimental" or "Archived", or names the part of the language they do not support.

When a listed project is archived, deleted or abandoned, open an [update issue](https://github.com/juherr/awesome-gram/issues/new?template=update-resource.yml). The entry is then updated or removed.

## Suggest a resource

Open an issue with the [Add a resource](https://github.com/juherr/awesome-gram/issues/new?template=add-resource.yml) form. Three answers are required: the link, a sentence on how the resource relates to Gram, and whether you are involved in the project. The maintainers look up the rest: the license, the maintenance status, the best category and the wording of the description.

## Update an entry or report a broken link

Open an issue with the [Update or remove a resource](https://github.com/juherr/awesome-gram/issues/new?template=update-resource.yml) form. It covers broken links, moved repositories, outdated descriptions and entries that no longer meet the criteria.

## Add a resource with a pull request

1. Check that the resource meets the [inclusion criteria](#inclusion-criteria) and is not already listed (see [Deduplication](#deduplication)).
2. Edit `README.md` and add one line to the most fitting category (see [Category selection](#category-selection)).
3. Keep the entries of the category in alphabetical order, ignoring case and leading symbols such as `@`.
4. Run the [local checks](#running-the-checks-locally) if you can. The continuous integration runs them too, as described in [Running the checks locally](#running-the-checks-locally).
5. Open a pull request and fill in the template. One resource per pull request makes reviews faster.

`README.md` is the only source of truth for the catalogue: there is no data file or generator to update.

## Entry format

Each entry is a single line:

```markdown
- [Project Name](https://example.org) - Concise factual description.
```

- Use the official name and capitalization of the project.
- Link to the canonical home of the project (see [Deduplication](#deduplication)).
- Write the description in English, even for a resource in another language, and mention that language when it matters, for example "French-language cookbook ...".
- Start the description with a capital letter and end it with a period.
- Describe what the resource does and what makes it different, in one sentence. Do not repeat the project name.
- Write your own description instead of copying the project's tagline.
- Stay factual: no promotional language, no superlatives, no unverified performance or compatibility claims. Do not claim full support of the Gram language unless the project demonstrates it.
- Do not add star counts, download counts, dates, badges or other information that changes over time.

## Category selection

Choose the category by what a reader wants to do, not by the technology used.

| Category | Holds |
| --- | --- |
| Getting Started | Official entry points: website, documentation, tutorials, playground, examples |
| Guides | Official how-to guides and explanations |
| Editors and Developer Tools | The CLI, editor extensions, syntax highlighting and the language server |
| Libraries and Integration | Libraries, data format references and test suites for developers |
| Applications | Web, mobile, desktop and self-hosted applications for reading or managing recipes |
| Publishing | Tools that turn Gram recipes into websites, documents or print |
| Cookbooks and Recipe Collections | Published cookbooks and repositories of real-world `.gram` recipes |
| Articles | Articles, tutorials and talks about Gram |
| Community | Places to ask questions, discuss and contribute |
| Related Formats | Other recipe formats and standards that Gram tools import or export |

Official sections only hold resources maintained by the Gram project. A community project always goes into a community section, even when it is closely related to an official one.

Each resource appears once. When a project fits several categories, use the one that matches its main purpose. A new category is created only when at least two or three resources need it.

## Deduplication

Before adding an entry, search `README.md` for the project name, its domain and its repository name.

- The Gram project develops on its own forge at [git.gram-lang.org](https://git.gram-lang.org/gram-lang). Its GitHub and Codeberg repositories are read-only mirrors: link to the forge or to the official website, never to a mirror.
- List a project once, at project level. Its packages, plugins or sub-repositories get their own entries only when they serve a different audience.
- Prefer the main website of an application, or its source repository when the website does not show its use of Gram.
- An unmodified fork is not listed. A fork with significant, documented changes can be.

## Maintainers' own projects and affiliations

Maintainers and contributors may suggest projects they are involved in. Such a suggestion meets the same criteria as any other, and the affiliation is stated in the issue or pull request. Affiliated projects get no preferred position: entries are sorted alphabetically and described with the same neutral wording. A maintainer does not merge their own affiliated addition without another review when another reviewer is available.

## Running the checks locally

The checks need [Node.js](https://nodejs.org) 22 or later and, for links, [lychee](https://lychee.cli.rs). Nothing has to be installed in the repository.

```bash
# Awesome list rules on README.md (run from a clone of the GitHub repository)
npx --yes awesome-lint@2.3.0

# Markdown style of every Markdown file (configuration: .markdownlint-cli2.jsonc)
npx --yes markdownlint-cli2@0.24.2

# Internal links, relative files and section anchors, without network access
lychee --config lychee.toml --offline '**/*.md'

# All links, including external ones (configuration: lychee.toml)
lychee --config lychee.toml '**/*.md'
```

Some awesome-lint rules read the repository from the GitHub API: they check its description, its `awesome` and `awesome-list` topics, the license that GitHub detects on the default branch, and its age, which must be at least 30 days. Without access to the API these rules are skipped silently; on a fork they check the fork. The repository age rule fails until the list is 30 days old. Every other rule works offline.

The continuous integration runs the same commands, but not all of them on every pull request: markdownlint runs when a Markdown file changes, awesome-lint only when `README.md` or `LICENSE` changes, and the offline link check always. The external link check runs every week and on demand; on a pull request that changes `README.md` it only reports broken links without failing. Run the external check yourself before opening a pull request that adds or changes links.

## License

By contributing, you agree that your contribution to this list is dedicated to the public domain under the [CC0 1.0 Universal](LICENSE) dedication. The dedication covers the text of this list only. It does not cover the projects, documentation, recipes, names or logos that the list links to, which remain under their owners' terms. Do not copy third-party descriptions, recipes, screenshots or logos into this repository.
