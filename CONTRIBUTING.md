# Contributing

Thanks for helping improve Awesome Gram. New resources, corrections to descriptions, better categories and broken link reports are all welcome.

You do not need any tooling to contribute: opening an issue is enough. A maintainer checks the resource and edits the list.

Please note that this project follows the usual etiquette of open source projects: be kind, assume good faith and keep discussions on topic.

## Scope

Awesome Gram focuses on the [Gram](https://gram-lang.org) recipe language and its ecosystem. It also includes selected open standards, protocols and applications that enable recipe portability, decentralized publishing, discovery and federation. Related projects do not need to support Gram directly, but must provide a concrete and relevant interoperability opportunity for structured recipes, and their current level of Gram support must be stated accurately.

The list therefore has two scopes:

1. **Core Gram ecosystem:** resources that use, produce, parse, transform or process Gram recipes, or that document Gram. They help people write, edit, validate, publish, exchange or cook from recipes written in Gram, and help developers build on Gram.
2. **Related ecosystem:** formats, specifications and applications that do not necessarily support Gram but make structured recipes portable across applications: structured recipe exchange, decentralized publishing, discovery and indexing, federation, cross-application interoperability, provenance and collaborative reuse. They go into the Related Formats and Recipe Federation and Interoperability sections, whose notes say that they are not Gram projects.

The list stays Awesome Gram. It is not a general list of cooking software, recipe managers, recipe websites, fediverse software or AT Protocol tooling.

| In scope | Out of scope |
| --- | --- |
| An application that reads or writes `.gram` files | A recipe manager with no Gram support and no open recipe exchange |
| An editor extension, parser or library for Gram | A plugin idea or roadmap item that is not usable yet |
| A cookbook or recipe collection written in Gram | A recipe website that does not show its use of Gram |
| A tutorial, article or talk about Gram | A general cooking or nutrition article |
| A format or standard that Gram tools import or export | A format with no practical link to Gram |
| A published specification or working application for exchanging, publishing, indexing or federating structured recipes | A fediverse server or client, AT Protocol library or infrastructure, social network, publishing platform or feed reader with no recipe-specific function |

## Inclusion criteria

A resource is generally included when it:

- has a clear, verifiable relationship with Gram, or, for the related ecosystem, a concrete role in exchanging, publishing, indexing or federating structured recipes, shown by working functionality or a publicly documented specification;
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
- recipe managers or websites with no demonstrated Gram support, unless they implement an open recipe exchange, publishing or federation mechanism;
- generic protocols, servers, clients and libraries (ActivityPub, AT Protocol, RSS and Atom) without a recipe-specific implementation or specification: they can be named in a section note instead;
- related projects whose interoperability with structured recipes is only speculative;
- marketing-only pages, affiliate links and SEO content;
- private resources, or anything that requires an account to see;
- features that a project only plans, or claims without evidence.

## Experimental, archived and unmaintained resources

An experimental project that is maintained and usable can be listed. Its description states the limitation, such as "Experimental", or names the part of the language it does not support.

Archived and unmaintained projects are not listed in `README.md`. If one remains indispensable, for example as the only tool of its kind or as a reference implementation, it goes into a separate `ARCHIVE.md` file, which is created when the first such resource needs it.

When a listed project is archived, deleted or abandoned, open an [update issue](https://github.com/juherr/awesome-gram/issues/new?template=update-resource.yml). The entry is then removed from `README.md`, or moved to `ARCHIVE.md` if it is still indispensable.

## Suggest a resource

Open an issue with the [Add a resource](https://github.com/juherr/awesome-gram/issues/new?template=add-resource.yml) form. Three answers are required: the link, a sentence on how the resource relates to Gram, and whether you are involved in the project. The maintainers look up the rest: the license, the maintenance status, the best category and the wording of the description.

## Update an entry or report a broken link

Open an issue with the [Update or remove a resource](https://github.com/juherr/awesome-gram/issues/new?template=update-resource.yml) form. It covers broken links, moved repositories, outdated descriptions and entries that no longer meet the criteria.

## Add a resource with a pull request

1. Check that the resource meets the [inclusion criteria](#inclusion-criteria) and is not already listed (see [Deduplication](#deduplication)).
2. Edit `README.md` and add one line to the most fitting category (see [Category selection](#category-selection)).
3. Keep the entries of the category in alphabetical order, ignoring case and leading symbols such as `@`.
4. Run the [local checks](#running-the-checks-locally) if you can. The continuous integration runs all of them except the external link check.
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
- Stay factual: no promotional language, no superlatives, no unverified performance or compatibility claims. Do not claim full support of the Gram language unless the project demonstrates it, and never imply that a related project supports Gram unless that support is publicly documented or demonstrable. Describe the format or protocol it actually supports.
- Do not add star counts, download counts, dates, badges or other information that changes over time.

## Category selection

Choose the category by what a reader wants to do, not by the technology used.

| Category | Holds |
| --- | --- |
| Getting Started | Main entry points: documentation, playground, syntax cheatsheet, example recipes |
| Editors and IDEs | Editor extensions and editor configurations |
| Developer Tools | The CLI, the language server, grammars and test suites |
| Libraries and SDKs | Libraries and packages for building on Gram |
| Recipe Applications | Web, mobile, desktop and self-hosted applications for reading or managing recipes |
| Publishing | Tools that turn Gram recipes into websites, documents or print |
| Cookbooks and Recipe Collections | Published cookbooks and repositories of real-world `.gram` recipes |
| Articles and Tutorials | Articles, tutorials and talks about Gram |
| Community | Places to ask questions, discuss and contribute |
| Related Formats | Other recipe formats and standards that Gram tools import or export, or that matter to Gram users (related ecosystem) |
| Recipe Federation and Interoperability | Specifications and applications that publish, index, exchange or federate structured recipes over open protocols, whether or not they support Gram yet (related ecosystem) |

The list links to the main entry points of the official documentation, not to each of its pages. Entry points are the documentation home, the first tutorial, the syntax cheatsheet and the page that documents each official tool, editor setup or package. Individual how-to guides, explanations and other reference pages are reached from the documentation itself. Its value lies in what exists outside the Gram repositories.

Each section says whether its entries are official resources maintained by the Gram project, community projects or related projects that are not part of the Gram ecosystem. When the first community resource joins a section that only holds official resources, the note of the section is updated to say which entries are official.

Each resource appears once. When a project fits several categories, use the one that matches its main purpose. A new category is created only when at least two or three resources need it; there are no empty categories. For example, an Importers and Converters category, distinct from Publishing, will be created once there are tools that convert other formats to Gram.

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

Some awesome-lint rules read the repository from the GitHub API: they check its description, its `awesome` and `awesome-list` topics and the license that GitHub detects on the default branch. They check the repository behind the push URL of the remote that the current branch tracks (`origin` on a detached HEAD), so a branch of a fork that tracks the upstream repository is checked against upstream, and a local branch that tracks no remote fails with "Awesome list must reside in a valid git repository" until an upstream is set. Without access to the API these rules are skipped silently. Every other rule works offline. awesome-lint 2.3.0 does not check the age of the repository, but [sindresorhus/awesome](https://github.com/sindresorhus/awesome/blob/main/pull_request_template.md) still requires a list to be at least 30 days old before it is submitted.

The continuous integration runs markdownlint, awesome-lint and the offline link check on every pull request, and they must pass. The external link check runs every week and on demand, not on pull requests: run it yourself before opening a pull request that adds or changes links.

## License

By contributing, you agree that your contribution to this list is dedicated to the public domain under the [CC0 1.0 Universal](LICENSE) dedication. The dedication covers the text of this list only. It does not cover the projects, documentation, recipes, names or logos that the list links to, which remain under their owners' terms. Do not copy third-party descriptions, recipes, screenshots or logos into this repository.
