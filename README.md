# Awesome Gram [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[Gram](https://gram-lang.org) is a plain-text language for writing recipes. A `.gram` file annotates ingredients, cookware, durations, temperatures and intermediate preparations inside ordinary sentences, and the Gram compiler turns it into structured JSON that tools use to scale quantities, aggregate shopping lists, plan cooking sessions backward from a serving time and estimate nutrition.

Gram is young and still evolving. Resources maintained by the Gram project are listed in the sections marked as official; every other section lists community projects, which may support only part of the language.

## Contents

- [Start by Use Case](#start-by-use-case)
- [Getting Started](#getting-started)
- [Guides](#guides)
- [Editors and Developer Tools](#editors-and-developer-tools)
- [Libraries and Integration](#libraries-and-integration)
- [Applications](#applications)
- [Publishing](#publishing)
- [Cookbooks and Recipe Collections](#cookbooks-and-recipe-collections)
- [Articles](#articles)
- [Community](#community)
- [Related Formats](#related-formats)

## Start by Use Case

Each use case points to entries further down this list.

- **Discover Gram:** read [What is Gram?](https://gram-lang.org/docs/explanation/philosophy/), then try the [Playground](https://gram-lang.org/play) without installing anything.
- **Write a first recipe:** follow [Getting Started](#getting-started) and install an editor from [Editors and Developer Tools](#editors-and-developer-tools).
- **Validate a recipe:** run `gram check` from the [Gram CLI](https://gram-lang.org/docs/reference/tooling/cli/), or get live diagnostics from the [Gram language server](https://gram-lang.org/docs/reference/tooling/language-server/).
- **Publish a cookbook:** render recipes with the [Publishing](#publishing) tools, and study the build setups of the [Cookbooks and Recipe Collections](#cookbooks-and-recipe-collections).
- **Cook from a phone or tablet:** use one of the [Applications](#applications), several of which are designed for reading at the counter.
- **Self-host a recipe reader:** run [amstram](https://github.com/almarzn/amstram) on your own server.
- **Import or export recipes:** see [Related Formats](#related-formats) for Schema.org Recipe data, which the CLI and several applications import.
- **Build an integration:** start from [Libraries and Integration](#libraries-and-integration).
- **Contribute to Gram:** see [Community](#community).

## Getting Started

*Official resources maintained by the Gram project.*

- [Gram website](https://gram-lang.org) - Project home with an overview of the language, its tools and its release notes.
- [Documentation](https://gram-lang.org/docs/) - Language reference, how-to guides, tooling reference and engine API documentation, in English and French.
- [Playground](https://gram-lang.org/play) - In-browser editor that shows the parsed syntax tree, the compiled JSON and the rendered recipe as you type.
- [Getting started](https://gram-lang.org/docs/tutorials/getting-started/) - Installation of the CLI, editor setup and compilation of a first recipe.
- [Your first recipe](https://gram-lang.org/docs/tutorials/first-recipe/) - Step-by-step tutorial that writes a complete lemon tart with intermediate preparations, target states and background timers.
- [Syntax cheatsheet](https://gram-lang.org/docs/reference/syntax/cheatsheet/) - One-page summary of every sigil and modifier of the language.
- [Example recipes](https://git.gram-lang.org/gram-lang/gram/src/branch/main/packages/docs/public/examples) - English and French recipes used by the playground, including a lemon tart that imports base recipes.

## Guides

*Official resources maintained by the Gram project.*

- [Design decisions](https://gram-lang.org/docs/explanation/design-decisions/) - Why the engine is deterministic and offline-first, how the language differs from Cooklang, and what the roadmap is.
- [Ingredient database](https://gram-lang.org/docs/how-to/manage-database/) - How to sync, validate, enrich and share the local `ingredients.yaml` used for mass and nutrition calculations.
- [Modular recipes](https://gram-lang.org/docs/how-to/organize-modular-recipes/) - How to share base recipes between files with `@use` imports and yield scaling.
- [Meal planning](https://gram-lang.org/docs/how-to/plan-a-meal/) - How to choose a serving time, get a run sheet of kitchen visits, print it and export it to a calendar.
- [Writing Gram programmatically](https://gram-lang.org/docs/reference/syntax/ai-generation-notes/) - Conversion checklist and common mistakes for scripts and language models that generate `.gram` files.

## Editors and Developer Tools

*Official resources maintained by the Gram project.*

- [Gram CLI](https://gram-lang.org/docs/reference/tooling/cli/) - Command-line tool, published on npm as `@gram-lang/cli`, to check, format, build, scale, plan, print and import recipes.
- [Gram for VS Code](https://marketplace.visualstudio.com/items?itemName=gram-lang.gram-lang) - Extension with diagnostics, completion, formatting and a live recipe and run sheet preview, also published on [Open VSX](https://open-vsx.org/extension/gram-lang/gram-lang) for VSCodium and other compatible editors.
- [zed-gram](https://git.gram-lang.org/gram-lang/zed-gram) - Zed extension that combines Tree-sitter highlighting with the Gram language server.
- [tree-sitter-gram](https://git.gram-lang.org/gram-lang/tree-sitter-gram) - Tree-sitter grammar and highlight queries used for Neovim, Helix and Zed.
- [Gram language server](https://gram-lang.org/docs/reference/tooling/language-server/) - Standard Language Server Protocol implementation, published on npm as `@gram-lang/language-server`.
- [Editor configurations](https://gram-lang.org/docs/reference/tooling/editors/) - Ready-to-adapt setups for Neovim, Helix, Emacs, Sublime Text and JetBrains IDEs, with a feature comparison per editor.

## Libraries and Integration

*Official resources maintained by the Gram project. The engine is written in TypeScript and published on npm under the `@gram-lang` scope.*

- [API overview](https://gram-lang.org/docs/reference/api/) - Map of the engine packages and of how each stage passes JSON to the next, including the module resolver, formatter and localization packages.
- [@gram-lang/parser](https://gram-lang.org/docs/reference/api/parser/) - Parser that turns `.gram` source into a typed syntax tree and exports the TextMate grammar.
- [@gram-lang/kitchen](https://gram-lang.org/docs/reference/api/kitchen/) - Compiler that turns the syntax tree into a recipe with a shopping list, cookware registry, scaling and task graph.
- [@gram-lang/analyzer](https://gram-lang.org/docs/reference/api/analyzer/) - Mass standardization, yield metrics, baker's percentages, nutrition estimates and semantic recipe diffs.
- [@gram-lang/scheduler](https://gram-lang.org/docs/reference/api/scheduler/) - Backward scheduling engine that places tasks on a calendar and groups them into run sheets.
- [@gram-lang/renderer](https://gram-lang.org/docs/reference/api/renderer/) - Renders recipes and run sheets to HTML, print HTML, Markdown and plain text.
- [Data formats](https://gram-lang.org/docs/reference/api/data-formats/) - Reference shapes of the syntax tree, the compiled and analyzed JSON, the run sheet and the ingredient database schema.
- [Building a custom UI](https://gram-lang.org/docs/how-to/build-custom-ui/) - Guide to consuming the compiled JSON from React, Vue or Svelte.
- [Conformance suite](https://git.gram-lang.org/gram-lang/gram/src/branch/main/conformance) - Language-agnostic golden tests that pin the syntax tree and JSON outputs, useful to check an alternative implementation.

## Applications

*Community projects.*

- [amstram](https://github.com/almarzn/amstram) - Self-hosted, mobile-first web reader that serves the recipes of a GitHub repository or local folder, with scaling kept in the URL, distributed as a container image.
- [CookiGram](https://cookigram.github.io/cookigram/) - French-language web app for cooking from a catalogue of Gram recipes, with guided steps, offline reading and a meal planner in beta; the engine that builds it is not public.
- [GramCookbook](https://github.com/Thblink1995/GramCookbook) - Android app that keeps recipes as files on the phone or in a Git repository, scales servings and imports recipes from web pages, using its own lenient reader without `@use` support.

## Publishing

*Community projects.*

- [gram-quarto](https://github.com/antoinelucasfra/gram-quarto) - Quarto extension that compiles Gram code blocks and shortcodes at render time into recipe pages with several scales, a cook mode and nutrition metadata.

## Cookbooks and Recipe Collections

*Community projects. Each entry links to the source repository, where the `.gram` files can be read as real-world examples.*

- [Carnet de cuisine](https://github.com/Bernardstanislas/cuisine) - French-language cookbook published as a static site generated with the official parser and compiler, showing aggregated quantities and make-ahead sections.
- [Cookbook](https://github.com/antoinelucasfra/cookbook-web) - French and English cookbook website built with Quarto and gram-quarto, with an ingredient database for nutrition and a page that drafts Gram from pasted recipes.
- [Recettes](https://github.com/mathieuouillon/recettes) - French-language recipe site built with Jekyll through the official CLI pipeline, with shared base recipes and recipe variants.

## Articles

*Official resources maintained by the Gram project.*

- [From text markup to a compiler](https://gram-lang.org/blog/2026-08-22-from-markup-to-dsl) - How the limits of simple recipe markup led from Cooklang to a compiled language.
- [Why Gram generates your ingredient database](https://gram-lang.org/blog/2026-08-16-why-gram-generates-database) - Why Gram builds a per-user ingredient database instead of bundling a nutrition dataset.
- [Why Gram schedules your kitchen in visits](https://gram-lang.org/blog/2026-11-19-cooking-in-visits-run-sheet) - Design story of the run sheet that groups active work into kitchen visits.
- [Why Gram doesn't have a Cooking for Engineers view](https://gram-lang.org/blog/2026-12-07-cooking-for-engineers-view) - Why generating tabular recipe diagrams for arbitrary recipes is harder than it looks.

## Community

*Official channels of the Gram project.*

- [Gram forge](https://git.gram-lang.org/gram-lang) - Canonical home of the Gram repositories, issues and pull requests; the GitHub and Codeberg repositories are read-only mirrors.
- [Contributing guide](https://git.gram-lang.org/gram-lang/gram/src/branch/main/CONTRIBUTING.md) - How to report issues, propose changes and set up the monorepo.
- [Discord](https://discord.gg/nsCBkhjuAR) - Community chat server linked from the official website.
- [r/gramlang](https://www.reddit.com/r/gramlang/) - Community subreddit linked from the official website.
- [Open Collective](https://opencollective.com/gram-lang) - Financial support for the project.

## Related Formats

*Neighboring standards that matter for Gram users. They do not read or write Gram themselves.*

- [Cooklang](https://cooklang.org) - Lightweight plain-text recipe markup that inspired the first Gram syntax, with its own applications and ecosystem.
- [Schema.org Recipe](https://schema.org/Recipe) - Structured data vocabulary published by recipe websites, which `gram import` and some projects in this list read to create `.gram` files.

## Contributing

Suggestions are welcome. Read the [contribution guidelines](CONTRIBUTING.md) first, then [open an issue](https://github.com/juherr/awesome-gram/issues/new/choose) to suggest a resource or report a problem, or send a pull request.

## Footnotes

This list is maintained independently and is not affiliated with the Gram project. Linked software, documentation, recipes, names and logos belong to their respective owners and remain under their own terms.
