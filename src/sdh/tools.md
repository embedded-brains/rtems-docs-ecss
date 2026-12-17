% SPDX-License-Identifier: CC-BY-SA-4.0

% Copyright (C) 2026 embedded brains GmbH & Co. KG

(Tools)=

# Tools

This chapter gives a brief overview of the command line tools used throughout
this handbook, what each tool is used for in this project, and where to find
more information.

(ToolsBuildDebugSimulation)=

## Build, debug, and simulation tools

(ToolMake)=

### make

[GNU Make](https://www.gnu.org/software/make/) is a build automation tool that
reads a `Makefile` describing how target files depend on other files and runs
the commands needed to bring outdated targets up to date.

In this project, the root `Makefile` builds the RTEMS tools installation, the
reference BSP installation, and the workspace application, see
{ref}`CreateWorkspace`. It also drives the day-to-day workflow around the
workspace application, for example `make run`, `make debug`, `make gdb`, and
`make distclean`.

See the [GNU Make manual](https://www.gnu.org/software/make/manual/) for more
information.

(ToolGdb)=

### gdb

@`/glossary/gdb:/term` is the GNU debugger. It lets you start a program under
its control, or attach to an already running program, and then inspect and
control its execution, for example by setting breakpoints, stepping through
code, and examining variables.

In this project, `make gdb` starts a @`/glossary/gdb:/term` client and connects
it to the workspace application started by `make debug`, see
{ref}`DebugWorkspaceApplication`.

See the [GDB website](https://www.sourceware.org/gdb/) for more information.

(ToolQemu)=

### qemu

[QEMU](https://www.qemu.org/) is a generic and open source machine emulator and
virtualizer.

In this project, `make run` and `make debug` execute the cross-compiled
workspace application under QEMU instead of on physical target hardware, see
{ref}`RunWorkspaceApplication` and {ref}`DebugWorkspaceApplication`.

See the [QEMU documentation](https://www.qemu.org/docs/master/) for more
information.

(ToolsSpecification)=

## Specification tools

The specification tools operate on the specification items in the `spec`
directory, see {ref}`SpecificationItems`. They are installed together with
`specmake` into the Python virtual environment of the RTEMS working tree, see
{ref}`CreateWorkingTree`. `uv` manages this environment from the
`pyproject.toml` of that tree. Run every tool through `uv run`, so that you get
the pinned version of each tool.

(ToolSpecverify)=

### specverify

`specverify` verifies the structural format of specification items: it checks
for well-formed YAML, resolvable links, and missing mandatory attributes. It
can also format specification items in place so that they follow this project's
YAML style, for example the list indentation convention.

In this project, `specverify` is run after every edit to a specification item,
first to format the changed files, then to validate the whole specification
tree:

```{raw} latex
\begin{footnotesize}
```

```{code-block} none
---
linenos:
---
$ uv run specverify --format-items --do-not-indent-lists \
    --clang-format-style=default:file:_clang-format \
    spec/rtems/timer/req/create.yml
$ uv run specverify spec
```

```{raw} latex
\end{footnotesize}
```

Some specification attributes hold C language source code, for example the
pre-condition states and the test actions of an action requirement.
`specverify` formats them with the `clang-format` tool. Without the
`--clang-format-style` option, it fails on every such item.

The specification types name the style `default`. The `--clang-format-style`
option binds that name to a style file. The RTEMS working tree provides the
style file `_clang-format` in its root directory. The `file:` prefix is
mandatory, because `clang-format` reads a bare value as a style name.

The style file requires `clang-format` 22 or later. An older version rejects it
with the message `unknown enumerated scalar`. The virtual environment of the
RTEMS working tree pins a suitable version, which `uv run` selects.

The CI job runs this command on the changed items. It rejects the branch when
the command changes an item.

See {ref}`interface-items-step-8` and {ref}`ActionRequirementsStep7` for this
workflow in context.

@`.:/subprocess:args=specverify --help,cwd=%(.:/component/deployment-directory),hide-cwd=1,font-size=-2`

(ToolSpecwareview)=

### specwareview

`specwareview` renders specification items into human-readable tables and
documents. The `--filter` option selects a rendering, for example
`action-compact-table` to render an action requirement's transition-map back
into a table, and `--format` selects the output format, for example `myst` or
`commonmark`.

In this project, `specwareview` is used to check the fully-resolved semantics
of a transition-map against the author's intent:

```{raw} latex
\begin{footnotesize}
```

```{code-block} none
---
linenos:
---
$ uv run specwareview --filter=action-compact-table --format=myst /rtems/timer/req/create
```

```{raw} latex
\end{footnotesize}
```

Running `specwareview` without arguments also validates the whole specification
tree, complementary to `specverify`.

@`.:/subprocess:args=specwareview --help,cwd=%(.:/component/deployment-directory),hide-cwd=1,font-size=-2`

(ToolSpecupdateinspections)=

### specupdateinspections

`specupdateinspections` updates an inspection item from the report of the
inspection check of a package build. The report is the file `inspection.json`
in the directory of the inspection check step. The tool never records a
judgement, because only an inspector may do that.

The tool works in two modes:

- Without options, it records the digests of the report in each scope which has
  no digest yet. This is the baseline of the inspection. It also records the
  moved ranges of each content-anchored scope whose content moved.

- With `--renew`, it writes a new round which supersedes the item. The new
  round carries the scopes of the old round with the current digests, but no
  judgement. A scope whose content is gone keeps its recorded digest. If the
  item inspects a superseded round which has exactly one current round, the
  link of the new round moves to this current round.

Both modes refuse a report whose inspected links differ from the item, since
the digests of such a report belong to other content. Build the package again
in this case.

```{raw} latex
\begin{footnotesize}
```

```{code-block} none
---
linenos:
---
$ uv run specupdateinspections $${INSPECTION_UID} $${REPORT}
$ uv run specupdateinspections --renew --output $${NEW_ITEM_FILE} \
    $${INSPECTION_UID} $${REPORT}
```

```{raw} latex
\end{footnotesize}
```

See {ref}`the inspection workflows <InspectionsWorkflows>` for the tasks which
use the tool.

@`.:/subprocess:args=specupdateinspections --help,cwd=%(.:/component/deployment-directory),hide-cwd=1,font-size=-2`

(ToolSpecwareexport)=

### specwareexport

`specwareexport` exports the specification into generated source code
(application configuration, interface, and validation code) and documentation
source files.

In this project, `make` invokes `specwareexport` internally to generate C code
from the specification items, see {ref}`QualEngGenerateCCode`. It can also be
run directly, for example to only generate source code and skip the
documentation sources:

```{raw} latex
\begin{footnotesize}
```

```{code-block} none
---
linenos:
---
$ uv run specwareexport --no-application-configuration-code --no-documentation
```

```{raw} latex
\end{footnotesize}
```

@`.:/subprocess:args=specwareexport --help,cwd=%(.:/component/deployment-directory),hide-cwd=1,font-size=-2`

(ToolSpecbuild)=

### specbuild

`specbuild` builds a package from its workspace items, see
{ref}`SpecTypePackageWorkspaceItemType`. It creates the deployment directory of
the package and builds each item of the package. A second run builds an item
again only if one of its inputs changed.

In this project, `make` runs `specbuild` to build the RTEMS ECSS documentation,
see {ref}`DocumentationGuidelines`.

@`.:/subprocess:args=specbuild --help,cwd=%(.:/component/deployment-directory),hide-cwd=1,font-size=-2`

(ToolSpecmake)=

### specmake

`specmake` builds selected items of a package which `specbuild` created. It
rebuilds one item without a build of the whole package, for example a document
after a change of its sources. The @`doc-package-manual:/cite-long` uses it to
build the @`/glossary/utr:/term`.

@`.:/subprocess:args=specmake --help,cwd=%(.:/component/deployment-directory),hide-cwd=1,font-size=-2`

(ToolSpecruntests)=

### specruntests

`specruntests` runs test executables through a subprocess test runner item, see
{ref}`SpecTypeSubprocessTestRunnerItemType`. Such an item gives the command
which starts a test executable, for example on a simulator. A package build
uses the same item, so a run by hand uses the command of the package. Outside a
package, a substitutions file provides the values of the substitution variables
in the command.

@`.:/subprocess:args=specruntests --help,cwd=%(.:/component/deployment-directory),hide-cwd=1,font-size=-2`
