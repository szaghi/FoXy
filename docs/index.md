---
layout: home

hero:
  name: FoXy
  text: Read, query, edit and write XML from modern Fortran
  tagline: "Fortran XML library for poor people: A DOM for documents, an index for huge files, a streaming parser with your own callbacks, a writer for any size: pure Fortran 2008, no C, one module (use foxy)."
  image:
    light: /logo.svg
    dark: /logo-dark.svg
    alt: FoXy (Fortran XML library for poor people), a low-poly arctic fox whose eyes and white blaze read </>
  actions:
    - theme: brand
      text: Quick start
      link: /guide/
    - theme: alt
      text: Tutorial
      link: /manual/tutorial/01-first-document
    - theme: alt
      text: Cookbook
      link: /manual/cookbook
    - theme: alt
      text: Reference
      link: /guide/features
    - theme: alt
      text: API
      link: /api/
    - theme: alt
      text: View on GitHub
      link: https://github.com/szaghi/FoXy

features:
  - icon:
      light: /icons/parse.svg
      dark: /icons/parse-dark.svg
      width: 44
      height: 44
    title: Parse strings and files
    details: "One single-pass tokenizer; files read in chunks, over 2 GiB too; UTF-8, UTF-16, UTF-32 and Latin-1 sources. Tolerant: the first problem is reported with its line."
    link: /guide/parsing
    linkText: Parsing
  - icon:
      light: /icons/query.svg
      dark: /icons/query-dark.svg
      width: 44
      height: 44
    title: Find what you need
    details: "Tags by name, path or parent; path expressions as select('//boundary[@type=\"wall\"]'); regular expressions on names, contents and attributes; namespaces by {uri}local or with your own prefixes."
    link: /guide/querying
    linkText: Querying
  - icon:
      light: /icons/values.svg
      dark: /icons/values-dark.svg
      width: 44
      height: 44
    title: Numbers, not strings
    details: "Contents and attributes read and written as integers, reals, logicals or lists, with an error status for a missing or bad value."
    link: /guide/values
    linkText: Typed values
  - icon:
      light: /icons/edit.svg
      dark: /icons/edit-dark.svg
      width: 44
      height: 44
    title: Edit and save
    details: "Build documents in code; change contents, attributes and names by tag ID; insert and delete tags; save with the prolog kept."
    link: /guide/editing
    linkText: Editing
  - icon:
      light: /icons/write.svg
      dark: /icons/write-dark.svg
      width: 44
      height: 44
    title: Write any size
    details: "xml_writer writes element by element to a file, a unit or memory: layout, escaping, numbers, binary blocks, only well-formed XML."
    link: /guide/writing
    linkText: Writing
  - icon:
      light: /icons/index.svg
      dark: /icons/index-dark.svg
      width: 44
      height: 44
    title: Huge files, little memory
    details: "xml_index keeps the tags without their content, reads contents on demand, stops before raw data."
    link: /guide/index-files
    linkText: The index
  - icon:
      light: /icons/stream.svg
      dark: /icons/stream-dark.svg
      width: 44
      height: 44
    title: Stream with your callbacks
    details: "xml_handler calls your start, end and text callbacks in source order: nothing stored, any size, stop when you have what you need."
    link: /guide/events
    linkText: Streaming parser
  - icon:
      light: /icons/portable.svg
      dark: /icons/portable-dark.svg
      width: 44
      height: 44
    title: Free and portable
    details: "Pure Fortran 2008, no C; gfortran, ifx, nvfortran; fpm, FoBiS, CMake; GPLv3, BSD or MIT."
    link: /guide/installation
    linkText: Installation
---

<script setup>
import { VPTeamMembers } from 'vitepress/theme-without-fonts'

const authors = [
  {
    avatar: 'https://github.com/szaghi.png',
    name: 'Stefano Zaghi',
    title: 'Chief Yak Shaver & Serial Library Resurrector',
    desc: 'Needed to read one case file, and now keeps a tokenizer that knows UTF-16, Latin-1 and the line of every malformed tag.',
    links: [{ icon: 'github', link: 'https://github.com/szaghi' }],
  },
]
</script>

## See it run

`fx`, a small command line tool built on FoXy, on the files of the tutorial: the outline of a case file, a value read as
a number, a path expression, a regular expression, a malformed file, and a UTF-16 file streamed through a handler.

<div class="fx-casts">
<img src="./examples/images/tour.svg" alt="a terminal session of fx, a tool built on FoXy: the tree of case.xml, case/time/dt read as a real, select of the wall boundaries, contents matching a regular expression, the problem of a malformed file with its line, and the events of a UTF-16 file">
</div>

The whole tool is one program: [`tour.f90`](https://github.com/szaghi/FoXy/blob/master/docs/examples/src/tour.f90).

## Quick start

Clone, fetch the dependencies, build the library and the tests:

```bash
git clone https://github.com/szaghi/FoXy && cd FoXy
fobis fetch                                                   # PENF, StringiFor, BeFoR64, FACE
fobis build --mode foxy-static-gnu                            # lib/libfoxy.a, the modules in lib/mod
fobis build --mode tests-gnu && bash scripts/run_tests.sh     # the tests
```

or install the latest release into `~/.local` with its one-line installer (the [installation page](/guide/installation)
has its options: build system, compiler, prefix):

```bash
curl -fsSL https://github.com/szaghi/FoXy/releases/latest/download/install.sh | bash
```

or use FoXy as a dependency of your project:

::: code-group

```ini [fobos]
[dependencies]
deps_dir   = src/third_party
PENF       = https://github.com/szaghi/PENF :: branch=master         # FoXy's own dependencies:
BeFoR64    = https://github.com/szaghi/BeFoR64 :: branch=master      # fobis fetch is not transitive
FACE       = https://github.com/szaghi/FACE :: branch=master
StringiFor = https://github.com/szaghi/StringiFor :: branch=master
FoXy       = https://github.com/szaghi/FoXy :: branch=master
```

```toml [fpm.toml]
[dependencies]
FoXy = { git = "https://github.com/szaghi/FoXy", branch = "master" }
```

:::

Read the settings of a case file, [`case.xml`](https://github.com/szaghi/FoXy/blob/master/docs/examples/files/case.xml)
(the input of the [tutorial](/manual/tutorial/02-reading)), as numbers:

<<< @/examples/snippets/read_number.f90

<<< @/examples/output/read_number.ansi{ansi}

The [tutorial](/manual/tutorial/01-first-document) builds the input and output of a solver in nine short chapters; the
[cookbook](/manual/cookbook) has one recipe for each "how do I ...?"; the [reference](/guide/features) documents every
method and argument.

## Gallery

Real runs of the documentation's examples, regenerated with their outputs by `scripts/docs_examples.sh`.

<div class="fx-gallery">
<div>

[![six XML strings parsed: one well-formed, five each reported with the line and the problem: a duplicate attribute, a second root tag, a stray '<', an invalid UTF-8 byte, a malformed reference](./examples/images/check_wellformed.svg)](/guide/parsing)

**Tolerant parsing**: every malformed source answered with its line and what is wrong.

</div>
<div>

[![the outline of case.xml, its 18 tags indented by level with their attributes and contents, then the boundaries found by path, by regular expression and by a path expression](./examples/images/solver_3.svg)](/manual/tutorial/03-walking)

**Walking the tree**: the outline of a case file, then its boundaries found three ways.

</div>
<div>

[![results.xml as written by xml_writer: three snapshot elements with attributes, an escaped ampersand, lists of numbers and a comment](./examples/images/solver_5_cat.svg)](/manual/tutorial/05-writing)

**Writing results**: the file `xml_writer` wrote, element by element.

</div>
</div>

## Authors

<VPTeamMembers size="medium" :members="authors" />

Contributions are welcome: see the [Contributing](/guide/contributing) page.

## License

FoXy is available under your choice of license:

| License | SPDX | File |
|---|---|---|
| GNU General Public License v3 | `GPL-3.0-or-later` | [LICENSE.gpl3.md](https://github.com/szaghi/FoXy/blob/master/LICENSE.gpl3.md) |
| BSD 2-Clause | `BSD-2-Clause` | [LICENSE.bsd-2.md](https://github.com/szaghi/FoXy/blob/master/LICENSE.bsd-2.md) |
| BSD 3-Clause | `BSD-3-Clause` | [LICENSE.bsd-3.md](https://github.com/szaghi/FoXy/blob/master/LICENSE.bsd-3.md) |
| MIT | `MIT` | [LICENSE.mit.md](https://github.com/szaghi/FoXy/blob/master/LICENSE.mit.md) |

© [Stefano Zaghi](https://github.com/szaghi)
