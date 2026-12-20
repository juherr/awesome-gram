# Awesome Gram [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[Gram](https://gram-lang.org) is a plain-text language for writing recipes. A `.gram` file annotates ingredients, cookware, durations, temperatures and intermediate preparations inside ordinary sentences, and the Gram compiler turns it into structured JSON that tools use to scale quantities, aggregate shopping lists, plan cooking sessions backward from a serving time and estimate nutrition.

Gram is young and still evolving. Resources maintained by the Gram project are marked as official, and community projects may support only part of the language.

This list focuses on Gram and its ecosystem. It also includes selected open standards, protocols and applications that enable recipe portability, decentralized publishing, discovery and federation. These related projects, in the last sections, do not need to support Gram, and their entries state their current level of Gram support.

## Contents

- [Start by Use Case](#start-by-use-case)
- [Getting Started](#getting-started)
- [Editors and IDEs](#editors-and-ides)
- [Developer Tools](#developer-tools)
- [Libraries and SDKs](#libraries-and-sdks)
- [Recipe Applications](#recipe-applications)
- [Publishing](#publishing)
- [Cookbooks and Recipe Collections](#cookbooks-and-recipe-collections)
- [Articles and Tutorials](#articles-and-tutorials)
- [Community](#community)
- [Related Formats](#related-formats)
- [Recipe Federation and Interoperability](#recipe-federation-and-interoperability)

## Start by Use Case

Each use case names the sections of this list to read first.

**Discovering Gram:** the documentation and the playground under Getting Started.

**Writing a first recipe:** the tutorial under Articles and Tutorials, then an editor from Editors and IDEs.

**Installing the tools:** the Gram CLI under Developer Tools, which also lists a community Nix derivation.

**Validating a recipe:** `gram check` from the Gram CLI, or live diagnostics from the Gram language server, both under Developer Tools, which also holds the content contract of CookiGram for recipes written for that application.

**Publishing a cookbook:** the tools under Publishing, and the build setups of the projects under Cookbooks and Recipe Collections.

**Cooking from a phone or tablet, or self-hosting a recipe reader:** the projects under Recipe Applications.

**Importing or exporting recipes:** Schema.org Recipe under Related Formats, which `gram import` reads, gram-convert under Developer Tools for Schema.org, HTML and WordPress conversions, and the renderer under Libraries and SDKs for HTML and Markdown output.

**Building an integration:** the packages under Libraries and SDKs, including the module package for recipes split across files with `@use`, and the conformance suite under Developer Tools.

**Sharing recipes across applications and servers:** the specifications and applications under Recipe Federation and Interoperability, which exchange structured recipes but have no publicly documented Gram support.

**Contributing to Gram:** the forge and the channels under Community.

## Getting Started

*Official resources maintained by the Gram project.*

- [Documentation](https://gram-lang.org/docs/) - Language reference, tutorials, how-to guides for modular recipes, meal planning and the ingredient database, tooling reference and engine API documentation, in English and French.
- [Example recipes](https://git.gram-lang.org/gram-lang/gram/src/branch/main/packages/docs/public/examples) - English and French recipes used by the playground, including a lemon tart that imports base recipes.
- [Playground](https://gram-lang.org/play) - In-browser editor that shows the parsed syntax tree, the compiled JSON and the rendered recipe as you type.
- [Syntax cheatsheet](https://gram-lang.org/docs/reference/syntax/cheatsheet/) - One-page summary of every sigil and modifier of the language.

## Editors and IDEs

*Official resources maintained by the Gram project.*

- [Editor configurations](https://gram-lang.org/docs/reference/tooling/editors/) - Ready-to-adapt setups for Neovim, Helix, Emacs, Sublime Text and JetBrains IDEs, with a feature comparison per editor.
- [Gram for VS Code](https://marketplace.visualstudio.com/items?itemName=gram-lang.gram-lang) - Extension with diagnostics, completion, formatting and a live recipe and run sheet preview, also published on [Open VSX](https://open-vsx.org/extension/gram-lang/gram-lang) for VSCodium and other compatible editors.
- [zed-gram](https://git.gram-lang.org/gram-lang/zed-gram) - Zed extension that combines Tree-sitter highlighting with the Gram language server.

## Developer Tools

*The conformance suite, the Gram CLI, the Gram language server and tree-sitter-gram are official resources maintained by the Gram project; the other entries are community projects.*

- [Conformance suite](https://git.gram-lang.org/gram-lang/gram/src/branch/main/conformance) - Language-agnostic golden tests that pin the syntax tree and JSON outputs, useful to check an alternative implementation.
- [CookiGram Contract](https://github.com/CookiGram/cookigram-contract) - Versioned specification, JSON schemas and Python validator for the content that CookiGram builds, adding application-specific rules such as required front matter fields and ingredient provenance on top of Gram; it is not the language specification.
- [Gram CLI](https://gram-lang.org/docs/reference/tooling/cli/) - Command-line tool, published on npm as `@gram-lang/cli`, to check, format, build, scale, plan, print and import recipes.
- [Gram language server](https://gram-lang.org/docs/reference/tooling/language-server/) - Standard Language Server Protocol implementation, published on npm as `@gram-lang/language-server`.
- [Gram Nix derivation](https://github.com/Guekka/nixos-server/blob/main/pkgs/gram/default.nix) - Nix package that builds the Gram CLI from a pinned source revision, published as an output of a personal NixOS configuration flake and not in Nixpkgs, where the `gram` package is an unrelated code editor.
- [gram-convert](https://github.com/juherr/gram-convert) - Command-line converter and libraries that import Schema.org Recipe JSON-LD and HTML recipe fragments into Gram with English or French ingredient parsing, export a Gram recipe and its `@use` imports as Schema.org JSON-LD, and migrate a WordPress cooking blog export to a corpus of `.gram` recipes and articles, reporting every loss instead of guessing missing data; it is at an early stage and runs from source.
- [tree-sitter-gram](https://git.gram-lang.org/gram-lang/tree-sitter-gram) - Tree-sitter grammar and highlight queries used for Neovim, Helix and Zed.

## Libraries and SDKs

*Official resources maintained by the Gram project. The engine is written in TypeScript and published on npm under the `@gram-lang` scope; the [data formats reference](https://gram-lang.org/docs/reference/api/data-formats/) describes the main structured data formats.*

- [@gram-lang/analyzer](https://gram-lang.org/docs/reference/api/analyzer/) - Mass standardization, yield metrics, baker's percentages, nutrition estimates and semantic recipe diffs.
- [@gram-lang/kitchen](https://gram-lang.org/docs/reference/api/kitchen/) - Compiler that turns the syntax tree into a recipe with a shopping list, cookware registry, scaling and task graph.
- [@gram-lang/modules](https://gram-lang.org/docs/reference/api/modules/) - Resolves `@use` imports into a module graph with cycle detection, renames intermediates to avoid collisions and composes imported recipes into a single syntax tree before compilation.
- [@gram-lang/parser](https://gram-lang.org/docs/reference/api/parser/) - Parser that turns `.gram` source into a typed syntax tree and exports the TextMate grammar.
- [@gram-lang/renderer](https://gram-lang.org/docs/reference/api/renderer/) - Renders recipes and run sheets to HTML, print HTML, Markdown and plain text.
- [@gram-lang/scheduler](https://gram-lang.org/docs/reference/api/scheduler/) - Backward scheduling engine that places tasks on a calendar and groups them into run sheets.

## Recipe Applications

*Community projects.*

- [amstram](https://github.com/almarzn/amstram) - Self-hosted, mobile-first web reader that serves the recipes of a GitHub repository or local folder, with scaling kept in the URL, distributed as a container image.
- [CookiGram](https://cookigram.github.io/cookigram/) - French-language web app for cooking from a catalogue of Gram recipes, with guided steps, offline reading and a meal planner in beta; the engine that builds it is not public.
- [GramCookbook](https://github.com/Thblink1995/GramCookbook) - Android app that keeps recipes as files on the phone or in a Git repository, scales servings and imports recipes from web pages, using its own lenient reader without `@use` support.

## Publishing

*Community projects.*

- [astro-gram](https://github.com/juherr/astro-gram) - Astro content loader and components that compile `.gram` files, `@use` imports included, at build time with the official packages and render them as static HTML with Schema.org Recipe structured data.
- [gram-quarto](https://github.com/antoinelucasfra/gram-quarto) - Quarto extension that compiles Gram code blocks and shortcodes at render time into recipe pages with several scales, a cook mode and nutrition metadata.

## Cookbooks and Recipe Collections

*Community projects. Each entry links to the source repository, where the `.gram` files can be read as real-world examples.*

- [bourdakos1/recipes](https://github.com/bourdakos1/recipes) - English-language recipes, mostly breads and other baking, that use sections, named intermediates and background timers, alongside a few recipes still written in Cooklang.
- [Carnet de cuisine](https://github.com/Bernardstanislas/cuisine) - French-language cookbook published as a static site generated with the official parser and compiler, showing aggregated quantities and make-ahead sections.
- [Cookbook](https://github.com/antoinelucasfra/cookbook-web) - French and English cookbook website built with Quarto and gram-quarto, with an ingredient database for nutrition and a page that drafts Gram from pasted recipes.
- [nagromc/recipes](https://github.com/nagromc/recipes) - French-language recipes exported to HTML with `gram export` in a GitHub Actions workflow and published on GitHub Pages, with a mise configuration that installs the official CLI.
- [Recettes](https://github.com/mathieuouillon/recettes) - French-language recipe site built with Jekyll through the official CLI pipeline, with shared base recipes and recipe variants.
- [Thblink1995/recipes](https://github.com/Thblink1995/recipes) - French-language recipes committed through the Git synchronization of GramCookbook, most imported from recipe websites and annotated with ingredients and quantities only.

## Articles and Tutorials

*Official resources maintained by the Gram project.*

- [From text markup to a compiler](https://gram-lang.org/blog/2026-08-22-from-markup-to-dsl) - How the limits of simple recipe markup led from Cooklang to a compiled language.
- [Why Gram generates your ingredient database](https://gram-lang.org/blog/2026-08-16-why-gram-generates-database) - Why Gram builds a per-user ingredient database instead of bundling a nutrition dataset.
- [Why Gram schedules your kitchen in visits](https://gram-lang.org/blog/2026-11-19-cooking-in-visits-run-sheet) - Design story of the run sheet that groups active work into kitchen visits.
- [Your first recipe](https://gram-lang.org/docs/tutorials/first-recipe/) - Step-by-step tutorial that writes a complete lemon tart with intermediate preparations, target states and background timers.

## Community

*Official channels of the Gram project.*

- [Discord](https://discord.gg/nsCBkhjuAR) - Community chat server linked from the official website.
- [Gram forge](https://git.gram-lang.org/gram-lang) - Canonical home of the Gram repositories, issues and pull requests; the GitHub and Codeberg repositories are read-only mirrors.
- [Open Collective](https://opencollective.com/gram-lang) - Financial support for the project.
- [r/gramlang](https://www.reddit.com/r/gramlang/) - Community subreddit linked from the official website.

## Related Formats

*Neighboring standards that matter for Gram users. They do not read or write Gram themselves.*

- [Cooklang](https://cooklang.org) - Lightweight plain-text recipe markup that inspired the first Gram syntax, with its own applications and ecosystem.
- [Schema.org Recipe](https://schema.org/Recipe) - Structured data vocabulary published by recipe websites, which `gram import` and some projects in this list read to create `.gram` files.

## Recipe Federation and Interoperability

*Related projects, not Gram projects: no direct Gram support has been publicly documented for them. They publish, index or federate structured recipes over open protocols such as ActivityPub, AT Protocol and Atom or RSS feeds, which makes them concrete targets for future Gram import and export.*

- [arecipe](https://github.com/CroftCommunity/arecipe) - AGPL-licensed recipe-sharing web app with no backend, deployed as a static PWA, that stores each user's recipes as Recipe Exchange records in their own AT Protocol repository and adds its own lexicons for meal plans, comments and cook follows; it has no tagged release yet.
- [Cookifed](https://cookifed.dev/) - AGPL-licensed, self-hostable recipe notebook and cooking tracker whose instances share recipes over ActivityPub, with a documented REST API but no documented import or export of a structured recipe format.
- [Cooklang Federation](https://github.com/cooklang/federation) - [Specification](https://github.com/cooklang/federation/blob/main/spec.md) for publishing Cooklang recipes in Atom or RSS feeds, with a GPL-licensed crawler and search service that runs the [public index](https://recipes.cooklang.org/); it indexes `.cook` files only.
- [Pantry Host](https://pantryhost.app/) - MIT-licensed, self-hostable kitchen app for recipes, menus, pantry and grocery lists that imports and publishes recipes and menus as Recipe Exchange records over AT Protocol, imports recipes from the Cooklang Federation index and exports HTML with Schema.org metadata.
- [Recipe Exchange](https://recipe.exchange/lexicons/) - AT Protocol lexicons for recipes, recipe collections and profiles, whose recipe record mirrors Schema.org Recipe properties and keeps ingredients and instructions as free-text lines, used by the recipe.exchange site, arecipe and Pantry Host.

## Contributing

Suggestions are welcome. Read the [contribution guidelines](CONTRIBUTING.md) first, then [open an issue](https://github.com/juherr/awesome-gram/issues/new/choose) to suggest a resource or report a problem, or send a pull request.

## Footnotes

This list is maintained independently and is not affiliated with the Gram project. Linked software, documentation, recipes, names and logos belong to their respective owners and remain under their own terms.
