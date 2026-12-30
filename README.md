<div align="center">

<img src="docs/banner.svg" alt="transfuse — Editor snippets, straight into the vein." width="100%">

[![version](https://img.shields.io/badge/version-0.2.0-0d9488?style=flat-square)](CHANGELOG.md)
[![license](https://img.shields.io/badge/license-MIT-0d9488?style=flat-square)](LICENSE)
[![language](https://img.shields.io/badge/language-Blood-0d9488?style=flat-square)](https://github.com/anomalyco/blood)
[![tests](https://img.shields.io/badge/tests-passing-2ea043?style=flat-square)](#tests)
[![site](https://img.shields.io/badge/site-novaterraventures.digital-2dd4bf?style=flat-square)](https://novaterraventures.digital/transfuse/)

**Editor snippets, straight into the vein.**


Site: https://novaterraventures.digital/transfuse/

[What is in the box](#what-is-in-the-box) · [Install](#install-the-vs-code-snippets) · [Checks](#checks) · [License](#license)

</div>

Editor snippets and a one-screen quick card for the [Blood](https://github.com/anomalyco/blood) language. `transfuse` gives editors and coding agents the five Blood snippets they reach for most, plus a short syntax card distilled from the language's own skill document.

![transfuse snippets validated in a terminal](docs/screenshot.png)

## What is in the box

| File | What it is |
| --- | --- |
| `blood.code-snippets` | Five VS Code snippets scoped to `blood`: `bmain`, `btest`, `bpackage`, `bseeded`, `bfails` |
| `blood.snippets.json` | Three-snippet JSON version (`bmain`, `btest`, `bpackage`) for other editors |
| `blood.std.code-snippets` | VS Code snippet set for the `std` patterns: `bjson`, `bbytes`, `bvec`, `bfails`, `bprovide` |
| `SKILL.md` | The one-screen quick card: "write this, not that" and the finish gate |
| `docs/banner.svg`, `docs/logo.svg` | Project mark and banner |

## Install the VS Code snippets

1. Open the Command Palette (`Cmd+Shift+P`) and run **Preferences: Configure User Snippets**.
2. Choose **blood** (or **New Global Snippets file**), then replace the file's contents with `blood.code-snippets`.
3. Save; type a prefix in a `.blood` file and press Tab.

No extension install is needed; the grammar in the upstream `editors/textmate/` folder provides `blood` syntax highlighting.

## Zed and Neovim

Both editors in the upstream repo already ship Blood support (`editors/zed/`, `editors/nvim/` — filetype detection, indent and tree-sitter queries). Snippets are not part of them:

- **Zed** — no snippet file is loaded per language in the way VS Code does it; paste the `blood.code-snippets` bodies into the Zed `snippets` (`Cmd+K Cmd+S`) with a `blood` scope, or keep `SKILL.md` open and copy from it. Zed's language server is `blood lsp`.
- **Neovim** — with luSnip: add `blood.code-snippets` as a VS Code snippet source (`luasnip.loaders.from_vscode`) for `blood`, or with nvim-snippets copy the JSON into `snippets/blood.json`. Completion from `blood lsp` is not available yet; the snippets cover the common forms.

## What the upstream repo already covers

Read from `editors/README.md` and `skills/blood/SKILL.md` in anomalyco/blood at commit `acb1244a`:

| Path | What exists |
| --- | --- |
| `editors/textmate/` | TextMate/VS Code grammar (`source.blood`) + language configuration; VS Code extension manifest and debugger setup |
| `editors/zed/` | Zed extension (`extension.toml`) + `languages/blood/`, `*.scm` queries |
| `editors/nvim/` | Filetype detection, ftplugin, indent, queries; nvim-treesitter + `blood lsp` setup |
| `editors/sublime/` | Sublime Text XML plist grammar |
| `editors/tree-sitter/` | Tree-sitter grammar and queries |
| `skills/blood/SKILL.md` | The agent skill: syntax table, `std` signatures, package list, ownership notes |
| `skills/blood/examples/` | 17 small example programs |

Also in the language: `blood lsp` (diagnostics, hover, go-to-definition, symbols, folding — no completion, rename or find-references yet) and `blood guide` offline cards.

This folder adds snippets and a short card; it does not duplicate the grammar or ship an extension package.

## Checks

`transfuse` is a snippet and documentation folder, so it has no Blood package to build. Both JSON files are validated on every change:

```sh
$ python3 -m json.tool blood.code-snippets > /dev/null && echo "valid JSON"
valid JSON

$ python3 -c 'import json; d=json.load(open("blood.code-snippets")); print(len(d), "snippets")'
5 snippets
```

## Project layout

| Path | What it is |
| --- | --- |
| `blood.code-snippets` | VS Code snippets, validated JSON |
| `blood.snippets.json` | Portable three-snippet JSON |
| `SKILL.md` | One-screen Blood quick card |
| `docs/screenshot.png` | Captured terminal output |
| `docs/banner.svg`, `docs/logo.svg` | Project mark and banner |
| `VERSION`, `CHANGELOG.md`, `LICENSE` | Version, history and MIT licence |

## Getting help and contributing

- **Issues and questions:** open an [issue](https://github.com/Mr-Process/transfuse/issues).
- **Contributing:** fork the repo, work on a branch, run `python3 -m json.tool` on both JSON files, and open a pull request.
- **Maintainer:** NovaTerra Ventures LLC ([Mr-Process](https://github.com/Mr-Process)).
- **Status:** v0.2.0, built on Blood 0.0.26. Blood is pre-alpha, so expect the language to move before 1.0.

## License

Copyright © 2026 NovaTerra Ventures LLC. Released under the [MIT License](LICENSE).

## About Blood

[Blood](https://github.com/anomalyco/blood) is a general-purpose language that compiles to native code and WebAssembly, with compile-time ownership checking, structured concurrency and built-in testing. Blood is early pre-alpha and changes before 1.0.

Install it, then check this project:

```sh
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"
blood check
blood test
```

