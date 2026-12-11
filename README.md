# prettier-plugin-markdown-compact-tables

[![CI](https://github.com/cudoment/prettier-plugin-markdown-compact-tables/actions/workflows/ci.yml/badge.svg)](https://github.com/cudoment/prettier-plugin-markdown-compact-tables/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](./LICENSE) [![Prettier 3](https://img.shields.io/badge/prettier-3.x-1A2B34?logo=prettier&logoColor=F7B93E)](https://prettier.io) [![Node.js 18+](https://img.shields.io/badge/node-%3E%3D18-5FA04E?logo=node.js&logoColor=white)](https://nodejs.org)

**English** | [한국어](./README.ko.md)

A [Prettier](https://prettier.io) plugin that prints Markdown and MDX tables in a compact form, without alignment padding. It hooks into Prettier 3's `markdown` and `mdx` parsers.

Pipes are surrounded by exactly one space, and cells are never padded to match column widths.

## Contents

- [Why](#why)
- [Requirements](#requirements)
- [Installation](#installation)
- [Configuration](#configuration)
- [Running it](#running-it)
- [Table compaction](#table-compaction)
- [prettier-plugin-markdown-replacements](#prettier-plugin-markdown-replacements)
- [Alternatives](#alternatives)
- [Compatibility](#compatibility)
- [Development](#development)
- [License](#license)

## Why

Prettier's built-in Markdown printer pads every cell to its column width. It prints a table in a compact form only when `proseWrap` is `"never"` and the aligned table would overflow `printWidth`. A documentation project that raises `printWidth` so prose is never wrapped therefore gets **alignment padding on practically every table.**

When a table packs several lines into one cell with `<br />`, mixing lists and code, that single cell decides the width of the whole table. In the table below only the `send_mode` description is long: `title` and `is_public` are barely a few words.

**What you write**

<!-- prettier-ignore -->
```md
| Name | Type | Description | Required |
| --- | --- | --- | --- |
| title | `String` | Notification title | O |
| send_mode | `Integer` | Delivery mode<br />- `0`: send immediately<br />- `1`: schedule for later<br />--set the time with `send_at`<br />- `2`: do not send<br />**Note**: defaults to `0` when omitted | X |
| is_public | `Boolean` | Whether the notice is public | X |
```

**What the default printer produces**

<!-- prettier-ignore -->
```md
| Name      | Type      | Description                                                                                                                                                                      | Required |
| --------- | --------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| title     | `String`  | Notification title                                                                                                                                                               | O        |
| send_mode | `Integer` | Delivery mode<br />- `0`: send immediately<br />- `1`: schedule for later<br />--set the time with `send_at`<br />- `2`: do not send<br />**Note**: defaults to `0` when omitted | X        |
| is_public | `Boolean` | Whether the notice is public                                                                                                                                                     | X        |
```

The description cells of `title` and `is_public` are padded out to the width of the `send_mode` description.

With word wrap on in an 80-column editor, it looks roughly like this. The padding stretches into what look like blank lines, the last cell of each row is pushed onto a line of its own, and the delimiter row runs on for four lines.

```text
| Name      | Type      | Description

                                           | Required |
| --------- | --------- |
--------------------------------------------------------------------------------
--------------------------------------------------------------------------------
---------------- | -------- |
| title     | `String`  | Notification title

                                           | O        |
| send_mode | `Integer` | Delivery mode<br />- `0`: send immediately<br />- `1`:
schedule for later<br />--set the time with `send_at`<br />- `2`: do not
send<br />**Note**: defaults to `0` when omitted | X        |
| is_public | `Boolean` | Whether the notice is public

                                           | X        |
```

**What this plugin produces**

<!-- prettier-ignore -->
```md
| Name | Type | Description | Required |
| --- | --- | --- | --- |
| title | `String` | Notification title | O |
| send_mode | `Integer` | Delivery mode<br />- `0`: send immediately<br />- `1`: schedule for later<br />--set the time with `send_at`<br />- `2`: do not send<br />**Note**: defaults to `0` when omitted | X |
| is_public | `Boolean` | Whether the notice is public | X |
```

Under the same word wrap, only the long `send_mode` row folds, into three lines; the other four rows stay on one line each.

```text
| Name | Type | Description | Required |
| --- | --- | --- | --- |
| title | `String` | Notification title | O |
| send_mode | `Integer` | Delivery mode<br />- `0`: send immediately<br />- `1`:
schedule for later<br />--set the time with `send_at`<br />- `2`: do not
send<br />**Note**: defaults to `0` when omitted | X |
| is_public | `Boolean` | Whether the notice is public | X |
```

**Line lengths**

| Line | Default printer | This plugin |
| --- | --- | --- |
| Header | 215 chars | 40 chars |
| Delimiter | 215 chars | 25 chars |
| `title` row | 215 chars | 45 chars |
| `send_mode` row | 215 chars | 208 chars |
| `is_public` row | 215 chars | 60 chars |

Not a single character of content was added, yet the short lines grew three to nine times longer, and every added position is padding: spaces in the header and data rows, extra hyphens in the delimiter row.

It also affects review. Adding one sentence to the `send_mode` description recomputes the column widths, so with the default printer **all five lines of the table show up in the diff.** With this plugin, only the line you actually edited does.

**The diff from the default printer**, after ``**Note**: defaults to `0` when omitted`` is added to `send_mode`:

```diff
-| Name      | Type      | Description                                                                                                                          | Required |
-| --------- | --------- | ------------------------------------------------------------------------------------------------------------------------------------ | -------- |
-| title     | `String`  | Notification title                                                                                                                   | O        |
-| send_mode | `Integer` | Delivery mode<br />- `0`: send immediately<br />- `1`: schedule for later<br />--set the time with `send_at`<br />- `2`: do not send | X        |
-| is_public | `Boolean` | Whether the notice is public                                                                                                         | X        |
+| Name      | Type      | Description                                                                                                                                                                      | Required |
+| --------- | --------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
+| title     | `String`  | Notification title                                                                                                                                                               | O        |
+| send_mode | `Integer` | Delivery mode<br />- `0`: send immediately<br />- `1`: schedule for later<br />--set the time with `send_at`<br />- `2`: do not send<br />**Note**: defaults to `0` when omitted | X        |
+| is_public | `Boolean` | Whether the notice is public                                                                                                                                                     | X        |
```

**The diff from this plugin**, for the same edit:

```diff
-| send_mode | `Integer` | Delivery mode<br />- `0`: send immediately<br />- `1`: schedule for later<br />--set the time with `send_at`<br />- `2`: do not send | X |
+| send_mode | `Integer` | Delivery mode<br />- `0`: send immediately<br />- `1`: schedule for later<br />--set the time with `send_at`<br />- `2`: do not send<br />**Note**: defaults to `0` when omitted | X |
```

## Requirements

| Item | Version |
| --- | --- |
| Node.js | 18 or later |
| Prettier | 3.0 or later |

Every Prettier 3 minor release is covered by the test suite. See [Compatibility](#compatibility).

## Installation

Install it as a dev dependency alongside Prettier.

```sh
# npm
npm install --save-dev prettier prettier-plugin-markdown-compact-tables

# yarn
yarn add --dev prettier prettier-plugin-markdown-compact-tables

# pnpm
pnpm add --save-dev prettier prettier-plugin-markdown-compact-tables
```

The plugin is ESM-only and cannot be loaded through `require()`. Prettier 3's plugin loader handles ESM directly, so naming it in the configuration file is all that is needed.

## Configuration

Add the package name to `plugins` in your [Prettier configuration](https://prettier.io/docs/configuration).

```json
{
  "plugins": ["prettier-plugin-markdown-compact-tables"]
}
```

To vendor the plugin inside your repository instead of installing it, point at the file.

```json
{
  "plugins": ["./tools/prettier-plugin-markdown-compact-tables/index.js"]
}
```

### Recommended setup

The plugin compacts tables regardless of `printWidth`, so you never have to tune `printWidth` for the sake of tables. The options below concern the prose around them. Applying them through `overrides` keeps the rest of the repository on your usual formatting.

| Option | Recommended value | Why |
| --- | --- | --- |
| `parser` | `"markdown"` for `.md`, `"mdx"` for `.mdx` | Prettier already infers it from the extension, but stating it makes the override self-explanatory |
| `proseWrap` | `"never"` | Keeps each paragraph on a single line, so editing one word produces a one-line diff |
| `printWidth` | `99999` | Stops that single line from being folded again. It has no effect on how tables are printed |

**Using Markdown**

```json
{
  "plugins": ["prettier-plugin-markdown-compact-tables"],
  "overrides": [
    {
      "files": "*.md",
      "options": {
        "parser": "markdown",
        "printWidth": 99999,
        "proseWrap": "never"
      }
    }
  ]
}
```

**Using MDX**

```json
{
  "plugins": ["prettier-plugin-markdown-compact-tables"],
  "overrides": [
    {
      "files": "*.mdx",
      "options": {
        "parser": "mdx",
        "printWidth": 99999,
        "proseWrap": "never"
      }
    }
  ]
}
```

A project that carries both formats lists both entries in `overrides`.

## Running it

```sh
# format everything
npx prettier --write .

# format documents only
npx prettier --write "**/*.{md,mdx}"

# check whether anything needs formatting
npx prettier --check "**/*.{md,mdx}"
```

### Adopting it in an existing repository

The first run can change tables across many documents at once. Put those changes in a commit of their own, then list that commit in `.git-blame-ignore-revs` so that `git blame` skips it. GitHub reads that file on its own; locally, run `git config blame.ignoreRevsFile .git-blame-ignore-revs` once.

```sh
# start from a clean working tree
git status --short

npx prettier --write "**/*.{md,mdx}"

# check that only documents changed, then stage them
git diff --stat
git add -u

# the SHA is recorded only when the commit was actually made
git commit -m "Format Markdown tables without alignment padding" &&
  git rev-parse HEAD >> .git-blame-ignore-revs &&
  git add .git-blame-ignore-revs &&
  git commit -m "Ignore the table formatting commit in git blame"
```

The ignore list has to name the commit as it lands on the default branch. If your pull requests are squashed or rebased, that commit gets a new SHA: merge the formatting change on its own first, then add the SHA from the default branch in a follow-up.

### Formatting on save

To format on save, follow the [Prettier editor integration guide](https://prettier.io/docs/editors). In VS Code, install the [Prettier extension](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode) and add:

```json
{
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.formatOnSave": true,
  "prettier.documentSelectors": ["**/*.mdx"]
}
```

## Table compaction

Table compaction has no option of its own: registering the plugin turns it on.

### Rules applied

| Target | Behavior |
| --- | --- |
| Spaces around pipes | Fixed at one space; no padding is added to match column widths |
| Runs of ASCII spaces inside a cell | Collapsed to a single space |
| Unicode spaces in a cell | NBSP and ideographic space are content, so they are kept as written, even at the ends of a cell |
| Trailing ASCII space in a cell | Removed |
| Alignment markers | `:--`, `:-:` and `--:` are preserved as written |

Line-break tags and the wording inside a cell are left as written. Correcting those is what [`prettier-plugin-markdown-replacements`](#prettier-plugin-markdown-replacements) is for.

### What is left untouched

Preserving the source beats correcting it automatically and breaking the table structure. The plugin does not touch:

- the contents of inline code, where spacing and tag spelling stay exactly as written
- pipe lines that are not read as a table because the delimiter row is missing
- tables whose rows do not match the header's column count
- tables inside an MDX comment, `{/* ... */}`
- MDX/JSX elements that contain a fenced code block

Prettier's own MDX printer can damage the last two. It can escape a table inside an MDX comment into `{/\*` and `\*/}`, and the document then no longer compiles. It can also join the lines of an indented fenced code block inside a JSX element into one line. This plugin keeps both as written; the test suite compiles the result with `@mdx-js/mdx`.

### The one repair the printer makes

A Markdown table written inside an MDX comment can come out of a formatter as `*/} |` on its closing row. The stray pipe is not valid MDX, and the next parse fails on it, so the printer drops it back to `*/}`.

This is the only place the plugin changes anything other than layout, and it is deliberately narrow. The pipe is removed only when it trails a real comment close, matched against the comment ranges found in the source, and only at the end of a row. It repairs damage a formatter caused rather than editing what an author wrote: without it a document can stop parsing after a round trip.

## prettier-plugin-markdown-replacements

This plugin only decides how a table is printed and never rewrites the words inside a cell. [`prettier-plugin-markdown-replacements`](https://github.com/cudoment/prettier-plugin-markdown-replacements) corrects spellings and unifies notations such as `<br>` versus `<br />`, and its `markdownReplacements` option can be set in the same configuration.

Prettier resolves one parser per language and both plugins contribute one, so **`prettier-plugin-markdown-replacements` has to be listed last.** Listed first, its rules are silently skipped.

```json
{
  "plugins": ["prettier-plugin-markdown-compact-tables", "prettier-plugin-markdown-replacements"],
  "markdownReplacements": ["Javascript=>JavaScript"]
}
```

## Alternatives

| Approach | Table source | Notes |
| --- | --- | --- |
| Prettier's built-in printer | Columns padded to the widest cell | Compact only when `proseWrap` is `"never"` and the table overflows `printWidth` |
| Patching Prettier to always print compact tables | Compact | The patch has to be carried across every Prettier upgrade |
| [`prettier-plugin-compact-markdown-table`](https://github.com/myl7/prettier-plugin-compact-markdown-table) | `\|Name\|Type\|`, no spaces, `-` delimiters | Chooses compact or padded output with its `tableLayout` option |
| This plugin | `\| Name \| Type \|`, one space, `---` delimiters | No option: registering the plugin turns compaction on |

Both plugins drop the padding, so with either one a one-cell edit is a one-line diff. Both outputs are valid GFM. If the goal is the fewest characters, for example tables fed to a language model, `prettier-plugin-compact-markdown-table` saves more.

They differ in what else reaches the output. Checked against Prettier 3.10.2 and `prettier-plugin-compact-markdown-table` 0.1.0:

- **Cell text.** This plugin prints each cell from its source, so `*em*` stays `*em*`. The other plugin prints Prettier's formatted cell, which rewrites it to `_em_`.
- **MDX structures.** A table inside an MDX comment and a fenced code block inside a JSX element go through Prettier's MDX printer there, with the damage it can cause, described under [What is left untouched](#what-is-left-untouched). This plugin keeps them as written.

## Compatibility

| Prettier | Status |
| --- | --- |
| 3.0 to 3.10 | Supported. The full test suite passes on 3.0.3, 3.1.1, 3.2.5, 3.3.3, 3.4.2, 3.5.3, 3.6.2, 3.7.4, 3.8.1, 3.8.5, 3.9.0, 3.9.6, 3.10.0 and 3.10.2 |

Prettier 3.9 changed `tableCell` positions to cover the surrounding pipes. The plugin accounts for that, and the test suite asserts the same output on every supported version.

Prettier 4 pre-releases are outside the declared peer dependency range and have not been tested.

Both of Prettier's built-in parsers, `markdown` and `mdx`, are supported. The plugin wraps the printer of the built-in Markdown plugin, so anything unrelated to tables follows Prettier's default behavior.

## Development

```sh
# install dependencies
npm install

# run the tests once
npm run test:run

# run the tests in watch mode
npm test

# format this repository's own documents
npm run format
```

The tests are written with [Vitest](https://vitest.dev) and live in `__tests__/`. The MDX fragments under `__tests__/fixtures/` come from real documents and serve as evidence that table structures survive formatting.

The GitHub Actions workflow in `.github/workflows/ci.yml` runs the same suite on Node.js 18, 20 and 22, and once more against each supported Prettier minor release.

### Releasing

A release is a version bump on `main`: raise `version` in `package.json` and push. The workflow in `.github/workflows/publish.yml` compares that version with the one on npm, and when it is new it runs the tests, publishes the package with provenance through npm trusted publishing, and creates the matching `v*` tag and GitHub release. Nothing is published while the version stays the same.

## License

[MIT](./LICENSE)
