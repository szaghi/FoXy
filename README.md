<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)"  srcset="docs/public/logo-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/public/logo.svg">
  <img src="docs/public/logo.svg" alt="FoXy, a low-poly arctic fox whose eyes and white blaze read &lt;/&gt;" width="320">
</picture>

#### *Read, query, edit and write XML from modern Fortran*

### **Fo**rtran **X**ML librar**y** for poor people

> A DOM for documents, an index for huge files, a streaming parser with your own callbacks, a writer for any size:
> pure Fortran 2008, no C, one module (`use foxy`).

[![Version](https://img.shields.io/github/v/release/szaghi/FoXy?label=version)](https://github.com/szaghi/FoXy/releases)
[![CI](https://github.com/szaghi/FoXy/actions/workflows/ci.yml/badge.svg)](https://github.com/szaghi/FoXy/actions/workflows/ci.yml)
[![Fortran](https://img.shields.io/badge/Fortran-modern-734f96?logo=fortran&logoColor=white)](https://fortran-lang.org/)
[![License: GPL v3](https://img.shields.io/badge/license-GPL%20v3-blue)](LICENSE.gpl3.md)
[![License: BSD-2](https://img.shields.io/badge/license-BSD--2--Clause-blue)](LICENSE.bsd-2.md)
[![License: BSD-3](https://img.shields.io/badge/license-BSD--3--Clause-blue)](LICENSE.bsd-3.md)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE.mit.md)

<div>
<table>
<tr>
<td><b>📄 Parse strings and files</b><br><sub>One single-pass tokenizer; files read in chunks, over 2 GiB too; UTF-8, UTF-16, UTF-32 and Latin-1 sources. Tolerant: the first problem is reported with its line. <a href="https://szaghi.github.io/FoXy/guide/parsing">Parsing</a></sub></td>
<td><b>🔎 Find what you need</b><br><sub>Tags by name, path or parent; path expressions as <code>select('//boundary[@type="wall"]')</code>; regular expressions on names, contents and attributes; namespaces by <code>{uri}local</code> or with your own prefixes. <a href="https://szaghi.github.io/FoXy/guide/querying">Querying</a> · <a href="https://szaghi.github.io/FoXy/guide/namespaces">Namespaces</a></sub></td>
</tr>
<tr>
<td><b>🔢 Numbers, not strings</b><br><sub>Contents and attributes read and written as integers, reals, logicals or lists, with an error status for a missing or bad value. <a href="https://szaghi.github.io/FoXy/guide/values">Typed values</a></sub></td>
<td><b>✏️ Edit and save</b><br><sub>Build documents in code; change contents, attributes and names by tag ID; insert and delete tags; save with the prolog kept. <a href="https://szaghi.github.io/FoXy/guide/editing">Editing</a></sub></td>
</tr>
<tr>
<td><b>🖋️ Write any size</b><br><sub><code>xml_writer</code> writes element by element to a file, a unit or memory: layout, escaping, numbers, binary blocks, only well-formed XML. <a href="https://szaghi.github.io/FoXy/guide/writing">Writing</a></sub></td>
<td><b>🗂️ Huge files, little memory</b><br><sub><code>xml_index</code> keeps the tags without their content, reads contents on demand, stops before raw data. <a href="https://szaghi.github.io/FoXy/guide/index-files">The index</a></sub></td>
</tr>
<tr>
<td><b>📡 Stream with your callbacks</b><br><sub><code>xml_handler</code> calls your start, end and text callbacks in source order: nothing stored, any size, stop when you have what you need. <a href="https://szaghi.github.io/FoXy/guide/events">Streaming parser</a></sub></td>
<td><b>🆓 Free and portable</b><br><sub>Pure Fortran 2008, no C; gfortran, ifx, nvfortran; fpm, FoBiS, CMake; GPLv3, BSD or MIT. <a href="https://szaghi.github.io/FoXy/guide/installation">Installation</a></sub></td>
</tr>
</table>
</div>

<table>
<tr>
<td width="33%"><a href="https://szaghi.github.io/FoXy/guide/parsing"><img src="docs/examples/images/check_wellformed.svg" alt="six XML strings parsed: one well-formed, five each reported with the line and the problem: a duplicate attribute, a second root tag, a stray '&lt;', an invalid UTF-8 byte, a malformed reference"></a><br><sub><b>Tolerant parsing</b>: every malformed source answered with its line and what is wrong</sub></td>
<td width="33%"><a href="https://szaghi.github.io/FoXy/manual/tutorial/03-walking"><img src="docs/examples/images/solver_3.svg" alt="the outline of case.xml, its 18 tags indented by level with their attributes and contents, then the boundaries found by path, by regular expression and by a path expression"></a><br><sub><b>Walking the tree</b>: the outline of a case file, then its boundaries found three ways</sub></td>
<td width="33%"><a href="https://szaghi.github.io/FoXy/manual/tutorial/05-writing"><img src="docs/examples/images/solver_5_cat.svg" alt="results.xml as written by xml_writer: three snapshot elements with attributes, an escaped ampersand, lists of numbers and a comment"></a><br><sub><b>Writing results</b>: the file <code>xml_writer</code> wrote, element by element</sub></td>
</tr>
</table>

**[Full documentation](https://szaghi.github.io/FoXy/)**: [start](https://szaghi.github.io/FoXy/guide/) · [tutorial](https://szaghi.github.io/FoXy/manual/tutorial/01-first-document) · [cookbook](https://szaghi.github.io/FoXy/manual/cookbook) · [reference](https://szaghi.github.io/FoXy/guide/features) · [API](https://szaghi.github.io/FoXy/api/)

</div>

---

## Quick start

```bash
git clone https://github.com/szaghi/FoXy && cd FoXy
fobis fetch                                                   # PENF, StringiFor, BeFoR64, FACE
fobis build --mode foxy-static-gnu                            # lib/libfoxy.a, the modules in lib/mod
fobis build --mode tests-gnu && bash scripts/run_tests.sh     # the tests
```

or install the latest release into `~/.local` with its one-line installer (the
[installation page](https://szaghi.github.io/FoXy/guide/installation) has its options: build system, compiler,
prefix):

```bash
curl -fsSL https://github.com/szaghi/FoXy/releases/latest/download/install.sh | bash
```

as a FoBiS dependency, in the `fobos` of your project (then `fobis fetch && fobis build`):

```ini
[dependencies]
deps_dir   = src/third_party
PENF       = https://github.com/szaghi/PENF :: branch=master         # FoXy's own dependencies:
BeFoR64    = https://github.com/szaghi/BeFoR64 :: branch=master      # fobis fetch is not transitive
FACE       = https://github.com/szaghi/FACE :: branch=master
StringiFor = https://github.com/szaghi/StringiFor :: branch=master
FoXy       = https://github.com/szaghi/FoXy :: branch=master
```

or as an fpm dependency, in your `fpm.toml`:

```toml
[dependencies]
FoXy = { git = "https://github.com/szaghi/FoXy", branch = "master" }
```

Read the settings of a case file as numbers:

```fortran
use foxy
type(xml_file) :: doc
real(R8P)      :: dt
integer(I4P)   :: steps

call doc%parse(filename='case.xml')
call doc%get_content(id=doc%find(path='case/time/dt'), value=dt)
call doc%get_content(id=doc%find(path='case/time/steps'), value=steps)
```

The [tutorial](https://szaghi.github.io/FoXy/manual/tutorial/01-first-document) builds the input and output of a
solver in nine short chapters; the [cookbook](https://szaghi.github.io/FoXy/manual/cookbook) has one recipe for each
"how do I ...?"; the [reference](https://szaghi.github.io/FoXy/guide/features) documents every method and argument.

## See it run

<p align="center"><img src="docs/examples/images/tour.svg" alt="a terminal session of fx, a tool built on FoXy: the tree of a case file, a value read as a number, a path expression, a regular expression, a malformed file and a UTF-16 file streamed through a handler"></p>

`fx`, a small command line tool built on FoXy, on the files of the tutorial; the whole tool is one program,
[`tour.f90`](docs/examples/src/tour.f90).

## Authors

**[Stefano Zaghi](https://github.com/szaghi)**
> *Chief Yak Shaver & Serial Library Resurrector* — needed to read one case file, and now keeps a tokenizer that
> knows UTF-16, Latin-1 and the line of every malformed tag

Contributions are welcome: see the [Contributing](https://szaghi.github.io/FoXy/guide/contributing) page.

## License

FoXy is available under your choice of license:

| License | SPDX | File |
|---|---|---|
| GNU General Public License v3 | `GPL-3.0-or-later` | [LICENSE.gpl3.md](LICENSE.gpl3.md) |
| BSD 2-Clause | `BSD-2-Clause` | [LICENSE.bsd-2.md](LICENSE.bsd-2.md) |
| BSD 3-Clause | `BSD-3-Clause` | [LICENSE.bsd-3.md](LICENSE.bsd-3.md) |
| MIT | `MIT` | [LICENSE.mit.md](LICENSE.mit.md) |

© [Stefano Zaghi](https://github.com/szaghi)
