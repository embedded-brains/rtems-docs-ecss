% SPDX-License-Identifier: CC-BY-SA-4.0

% Copyright (C) 2026 embedded brains GmbH & Co. KG

(GitHubWorkflows)=

# GitHub workflows

The pre-qualified RTEMS is worth something only while its specification, its
sources and its test results agree. Every change can break that agreement, and
a break which nobody notices for weeks is expensive to repair. Automated checks
therefore examine each change before it enters the pre-qualified RTEMS, and
they report the result where you discuss the change. These checks are the
continuous integration (CI) of the eb repository.

The checks serve a second goal. The pre-qualified RTEMS starts from a fixed
version of the RTEMS mainline, and the mainline moves on. The closer the two
stay, the less work it takes to bring a new RTEMS release into the
pre-qualification. This chapter shows you how a change travels, which checks it
passes, and how your work can also reach the RTEMS mainline.

(GitHubWorkflowsRepositories)=

## Repositories and branches

Your change touches up to four repositories on two hosts. The pre-qualified
RTEMS lives in the eb repository on GitHub. The RTEMS mainline lives in the
rtems.org repository on GitLab. You work in a fork on each host, and you send
your change from a fork to the repository above it.

```{figure} ../images/repository-relationships.*
---
alt: The eb repository and your fork on GitHub, the rtems.org repository and 
  your GitLab fork on GitLab, and the routes of a change between them
width: 100%
---
Repositories and the routes of a change
```

The eb repository has two long-lived branches, and they differ in who changes
them. `eb/main` holds the RTEMS baseline of the rtems.org repository, the fixes
which the regression test runs need, and the files which build and test RTEMS.
`eb/qual` is `eb/main` plus the specification items and the pre-qualified
RTEMS. A change of `eb/main` reaches every branch, so a maintainer makes it.
You open your pull request against `eb/qual`.

Because `eb/qual` builds on `eb/main`, it has to take each change of `eb/main`.
The workflow Harmonia prepares this for you: after each change of `eb/main`, it
opens a pull request which merges `eb/main` into `eb/qual`.

(GitHubWorkflowsCategories)=

## Commit categories

The eb repository mixes two kinds of content. Part of it is the RTEMS of the
rtems.org repository, and the rest exists only in the eb repository, such as
the specification items and the packaging. Each commit belongs to one category,
which the paths of the commit determine. The category tells whether the commit
can go to the rtems.org repository. Only a commit of the `source` category can.
The section
[Commit messages](https://github.com/embedded-brains/rtems/blob/eb/main/CONTRIBUTING.md#commit-messages)
of `CONTRIBUTING.md` defines the categories, their paths and the form of the
commit subject of each category.

This leads to the first rule: **keep each commit within one category.** A
commit which mixes categories cannot go to the rtems.org repository. To split
it afterwards, you have to rewrite the history of your branch. It is much
cheaper to split the work while you write the commits.

The second rule keeps the tree consistent: **leave what you touch clean.** Your
commit formats the specification items and the C language files which it
changes. It also includes the files which its specification items generate,
because a stale generated file breaks the agreement between specification and
sources.

The workflow Olympos checks both rules for each commit, not for the whole tree.
The eb repository holds a large amount of content which is older than the
rules. A check per commit cleans it up file by file, as the work touches it.

(GitHubWorkflowsRoute)=

## Route to the rtems.org repository

The eb repository took the RTEMS of the rtems.org repository at a fixed commit,
the baseline. From time to time, a maintainer rebases the eb repository onto a
new baseline, for example after an RTEMS release. A commit which the rtems.org
repository accepted in the meantime is already part of the new baseline, so it
drops out of the rebase. Each such commit shrinks the gap between the
pre-qualified RTEMS and the mainline, and the next rebase costs less.

You can help with this. When you open your pull request against `eb/qual`, also
open a merge request on gitlab.rtems.org with the commits of the `source`
category. The figure shows the two routes side by side.

```{figure} ../images/upstreaming-workflow.*
---
alt: A commit goes as a pull request to eb/qual and as a merge request to the 
  rtems.org repository, and both routes meet at the rebase onto a new baseline
width: 100%
---
The parallel routes of a change
```

The two reviews are independent. The merge request follows the rules of the
rtems.org repository, and its outcome does not hold up your pull request. You
decide which commits you submit. A fix of a driver or of the kernel is a good
candidate, because the mainline benefits from it directly.

Olympos helps you judge a commit. It warns when a commit of the `source`
category does not apply to the baseline of the eb repository. The warning does
not fail the check, but it tells you that the merge request will need a rebase.
{ref}`UpstreamPullRequest` shows how to open the merge request.

(GitHubWorkflowsWorkflows)=

## Workflows

Six workflows carry a change. Olympos checks it, and Hermes reports the result
on the pull request. Harmonia keeps `eb/qual` in step with `eb/main`, and
Themis prepares a reference for the checks of Olympos. Metis checks the static
analysis tools themselves. Prometheus brings the RTEMS mainline into the eb
repository, so that the checks of Olympos can also examine a merge request of
the rtems.org repository.

(WorkflowOlympos)=

### Olympos

Olympos inspects, builds and tests every change of `eb/main` and `eb/qual`. It
runs for a pull request and again for the push which merges it. It splits its
work into six jobs, so a failure points to its cause.

```{figure} ../images/olympos-jobs.*
---
alt: The six jobs of Olympos, the export of Themis and the comment of Hermes
width: 100%
---
The jobs of Olympos
```

The first job, Argos, inspects each commit of a pull request against the rules.
A malformed commit cannot enter the eb repository however well it builds, so
the other jobs wait for the inspection. Argos reads its list of exclusions from
the base of the pull request. As a result, a pull request cannot exempt its own
files from the inspection.

The jobs which build and test RTEMS run in a container image, the CI image. It
holds the host packages of the builds and the static analysis tools of the
package build, so every job finds the same environment. The second job, Atlas,
provides the CI image for Ubuntu 24.04 and 26.04. You can build the same image
on your own machine, as `CONTRIBUTING.md` describes. A package build outside of
GitHub then uses the same host packages and analysis tools as the CI.

The file `tooling/Dockerfile` of `eb/main` describes the CI image, and it needs
nothing but the eb repository and public source archives. Its first stage
builds the static analysis tools after the recipe in `spec-pkg-analyzers/`:
Cppcheck with fixes for constructs of the RTEMS sources, the Clang Static
Analyzer of LLVM with the Z3 solver, and nopinion. A tool with fixes of its own
carries a version suffix, such as `2.22.0+eb.1` for Cppcheck and the vendor
name `EB` for Clang. The CI image keeps only the stripped tools and their
license summary in `/opt/analyzers/`. It checks the versions which the tools
report, so a recipe and an image cannot drift apart unnoticed. The make items
of the analyses check the version once more in each log which a tool writes.
Two further stages export the source of the tools, which their GPL license
requires, and add the document tools for a local package build.

Next, Hephaistos builds the tools of 13 architectures and publishes them as a
package. The other jobs fetch the tools from this package.

The CI image and the tools take hours to build, so all branches share them. For
one RTEMS version, `eb/main` provides one set. Atlas and Hephaistos therefore
run only for `eb/main` and for a pull request against it. Such a pull request
may change the recipe of the set, so it builds the set of its recipe if that
set does not exist yet. Every other run skips Atlas and Hephaistos. Its jobs
take the set which `eb/main` published for the RTEMS version.

Three jobs build and test RTEMS with these tools:

- Zerberus builds, tests and packages the pre-qualified RTEMS of four BSPs. It
  builds the gr712rc package in the CI image for Ubuntu 26.04 and the others in
  the one for Ubuntu 24.04. Each run thus checks the package build on both
  Ubuntu versions. On `eb/qual`, Zerberus also runs Cppcheck, the Clang Static
  Analyzer and nopinion on the pre-qualified sources of each package. Each
  finding needs an inspection, so a pull request which brings a new finding
  fails until you dispose of it, see {ref}`InspectionsDisposeFindings`.

- Sisyphos builds all BSPs of each architecture. Several BSPs share the same
  code, so Sisyphos tests only one BSP of each processor family and simulator.
  It does not test the BSPs of the packages, because Zerberus tests them. The
  arm architecture has 86 BSPs, so Sisyphos splits them into two jobs, one for
  the Cortex-M BSPs and one for the others.

- Daidalos builds and tests special configurations, such as SMP with POSIX or
  the multiprocessing configuration.

These three jobs run as soon as the tools of their architecture exist. A tools
failure of an unrelated architecture therefore does not hide a test regression.

(WorkflowHermes)=

### Hermes

Hermes writes the result of Olympos into one comment on the pull request, and
each new run updates that comment. The comment holds the inspection report of
Argos and the package summaries of Zerberus.

A pull request from a fork runs with a token which cannot write a comment. Only
a workflow which the end of another workflow starts may write it, so Hermes is
a workflow of its own.

The pull request produces both reports from its own tree, so a pull request
could forge them. **A green report is not a verdict.** The result of the
Olympos run is the verdict. Hermes therefore shows the reports and says where
they come from.

(WorkflowHarmonia)=

### Harmonia

Harmonia brings each change of `eb/main` into `eb/qual`. It opens a merge pull
request, and a maintainer merges it with a merge commit once the checks of
`eb/qual` pass. A merge commit keeps the commits of `eb/main` as they are. A
rebase or a squash would copy them, and the next merge pull request would offer
the same changes again.

The eb repository builds only a pre-qualified subset of RTEMS. A source outside
that subset sits in an `objextra` build item, which the pre-qualified build
leaves out. The rtems.org repository does not know this split, so its build
changes conflict with it. Harmonia resolves the mechanical conflicts in the
`objextra` item. **An upstream build change never enters the pre-qualified set
by itself**, because that would change what the pre-qualification covers. A
maintainer decides every other conflict, see {ref}`HandleMergePullRequest`.

Harmonia also checks that no build item lists a file which the merge deleted.
Such an item merges without a conflict, but it refers to a file which is gone.

(WorkflowThemis)=

### Themis

Themis exports all specification items of each new `eb/qual` commit and stores
the result. Argos exports only the items which a pull request changes, which is
fast. On its own, it would miss a generated file which an earlier commit left
stale. Argos therefore compares against the stored result of the base of the
pull request.

Without a stored result, Argos exports all items of the base itself, which
takes longer. Themis also fails when its export changes a generated file. A
commit of `eb/qual` then left a generated file stale.

(WorkflowMetis)=

### Metis

A static analysis tool which misses a defect gives no sign of it. Its report
simply has one finding fewer, and no inspection can notice a finding which was
never reported. A new version of Cppcheck or of the Clang Static Analyzer, or a
new option in the make item of an analysis, can therefore weaken the analysis
silently. Metis checks the analysis tools themselves. It seeds known defects
into the pre-qualified sources and verifies that the tools still report them.

Metis runs for a pull request against `eb/qual` and for a push to `eb/qual`
which changes the make items of the analyses, the seeded defects or the Metis
tooling. The make items name the expected version of each tool, so a new tool
version always passes Metis first. Metis also runs once a week, because the
sources move on and a seeded defect may no longer apply to them. GitHub starts
a scheduled run only from the workflow file of the default branch, so the
workflow file lives on `eb/main`. Its scheduled run checks out `eb/qual`, which
holds the seeded defects and the make items of the analyses. The run writes a
table with one row per seeded defect and tool into the summary of the run.

(WorkflowMetisSeededDefects)=

#### Seeded defects

Each seeded defect is a patch file in `tooling/seeded-defects/` of `eb/qual`.
The patch changes one function of the pre-qualified sources. For example, it
drops the check of a status, reads a variable before it is set, or indexes one
element past the end of an array. The trailers `Cppcheck:` and `Clang:` in the
message of the patch state what each tool has to report, such as
`Clang: found unix.Malloc`. A trailer takes one of three expectations:

```{table}
---
class: longtable
widths: 25,75
---
| Expectation     | Meaning                                                                                        |
| --------------- | ---------------------------------------------------------------------------------------------- |
| `found <rule>`  | The tool reports a new finding of the rule in the patched function.                            |
| `absent <rule>` | The tool is not expected to report the rule there. Metis marks such a finding in its report.   |
| `complete`      | The patched unit compiles, and the tool analyses it to the end.                                |
```

The command `make metis` performs the check for `riscv/gr765`, the default
package of the Makefile. This BSP is the only 64-bit target of the analyses.
Metis builds the BSP and runs the commands of the make items of the analyses
once on the unchanged sources. This baseline holds the findings which the tree
already has. Then Metis applies one seeded defect after the other, analyses the
changed unit again and restores the tree. Only a finding which the baseline
lacks counts for the seeded defect, so the inspected findings of the tree do
not interfere.

Metis builds RTEMS with the warnings `-Wall -Wextra`, but without `-Werror`.
GCC warns about several seeded defects, and `-Werror` would stop the build
before the analysis sees them. A seeded defect fails as well when its unit does
not reach the analysis. Cppcheck reports a syntax error in a header only once
for all units which include it. Metis therefore fails on each fatal message of
Cppcheck, wherever it points, and it checks the baseline in the same way.

To change the analysis tools, open a pull request which raises the expected
version in the make items. Metis then runs with the new tools. If a seeded
defect which the old version found is missing, the run fails. You then decide
whether the new version is acceptable. A changed expectation in a patch file is
part of the pull request, so the review sees the decision.

(WorkflowMetisCalibration)=

#### Calibration

The expectations of the seeded defects come from a calibration with the tools
of the CI image. The seeded defects cover common defect kinds of C code:
missing checks of an allocation result, a return status or a table entry,
uninitialized values, off-by-one indices and bounds, a division by zero, an
inverted error condition, a use after free, a leak and a signed overflow.

Cppcheck finds the defects which are visible within one function: an unread
variable, an uninitialized variable and an index beyond a fixed array. The
Clang Static Analyzer follows the paths through a translation unit. It also
finds a use after free, the dereference of a NULL value which a function of the
same unit returns, and a NULL argument which an inverted error condition passes
on. Neither tool finds a defect which needs the knowledge of another
translation unit or of the application configuration, such as the missing check
of a table entry which the configuration provides. The expectation of such a
seeded defect is `complete`. It still verifies that the tools analyse the unit,
but tests and reviews have to find the defect itself.

With its default checkers, the Clang Static Analyzer missed the out-of-bounds
accesses. Its make item therefore enables the checkers `security.ArrayBound`
and `security.PointerSub`, follows loops for more iterations, explores more
paths and reports the paths through a NULL return value. It checks each report
with the Z3 solver, which removes a path that is impossible with exact integer
arithmetic. Z3 judges the path of the seeded division by zero impossible and
removes its report. This loss is acceptable, because the same check keeps the
false reports of impossible paths out of the analysis results. The stricter
options make the analysis slower. A pull request which changes the analysed
sources of a configuration repeats its full analysis.

The CI image builds Cppcheck with three fixes. One of them lets Cppcheck read a
register variable with an assembler label and an initializer. The SPARC and
RISC-V sources use this construct, and an unfixed Cppcheck stops with a syntax
error in each unit which includes it. A seeded defect with this construct
guards the fix. The other two fixes concern a library configuration and the
MISRA addon, which the analyses do not use, so no seeded defect can reach them.

(WorkflowPrometheus)=

### Prometheus

Prometheus lets you check a merge request of the rtems.org repository with the
CI of the eb repository. Every night, it mirrors the main branch of the
rtems.org repository into the branch `rtems.org/main` of the eb repository. It
then merges that branch into `rtems.org/ci`. This branch is the RTEMS mainline
plus the overlay of `eb/main`, which is the set of files that build and test
RTEMS. A pull request against `rtems.org/ci` therefore runs Olympos on a change
of the RTEMS mainline.

A push with the token of a workflow starts no other workflow. Prometheus
therefore starts Olympos on `rtems.org/ci` itself after each push. It warns
when the overlay of `rtems.org/ci` differs from `eb/main`. A maintainer then
updates the overlay with `make overlay`.

(GitHubWorkflowsExample)=

## Worked example

Suppose you find a defect in the UART driver of the GR740 BSP while you specify
a test for it. You create a branch from `eb/qual` and write two commits. The
first commit fixes the driver in `bsps/sparc/` and has the category `source`.
The second commit adds the specification item of the test and its generated
test code. It has the category `spec`, because its item exists only in the eb
repository.

You push the branch to your fork and open a pull request against `eb/qual`.
Argos inspects both commits. Each touches one category, and each includes its
generated files, so the inspection passes. Your pull request targets `eb/qual`,
so Atlas and Hephaistos do not run. The other jobs take the CI image and the
tools which `eb/main` published for the RTEMS version. Zerberus builds and
tests the pre-qualified RTEMS of `sparc/gr740`. Sisyphos builds all BSPs of
`sparc`, but it tests none of them, because each `sparc` BSP with a simulator
belongs to a package. Hermes then shows you one row per commit and the package
summary of each BSP.

You also push the first commit to your GitLab fork and open a merge request on
gitlab.rtems.org. A maintainer merges your pull request. Months later, the
RTEMS maintainers have merged your driver fix. When a maintainer moves the eb
repository to the next RTEMS release, your fix arrives with the new baseline,
and the eb repository no longer carries it as its own change.

(GitHubWorkflowsReference)=

## Reference

The file `CONTRIBUTING.md` of the eb repository states the rules: the table of
the branches, the table of the categories, the form of a commit subject and the
local checks. Where this chapter and `CONTRIBUTING.md` differ,
`CONTRIBUTING.md` is right. The workflow files below `.github/` are right about
what a workflow does.

```{table}
---
class: longtable
widths: 13,29,29,29
---
| Workflow | Trigger                                              | Output                                             | Fails when                                              |
| -------- | ---------------------------------------------------- | -------------------------------------------------- | ------------------------------------------------------- |
| Olympos  | a push to or a pull request against `eb/main` or `eb/qual`, a manual run | the inspection report, the package summaries, the test reports | a commit breaks a rule, or a build or a test fails |
| Hermes   | the end of an Olympos run of a pull request          | one comment on the pull request                    | never. Without an open pull request, it comments nothing |
| Harmonia | a push to `eb/main`, a manual run                    | the branch `harmonia/main` and a merge pull request | a conflict needs a decision, or a build item lists a deleted file |
| Themis   | a push to `eb/qual`, a manual run for one commit     | the stored export result of the commit             | the export changes a generated file                     |
| Metis    | a push to or a pull request against `eb/qual` which changes the seeded defects, the analysis make items or the Metis tooling, a weekly run, a manual run | one row per seeded defect and tool in the summary of the run | a tool misses an expected finding, or a seeded defect does not apply, compile or reach the analysis |
| Prometheus | a nightly run, a manual run                        | the branches `rtems.org/main` and `rtems.org/ci`, an Olympos run of `rtems.org/ci` | `rtems.org/ci` is missing, or the merge of the mainline conflicts |
```

```{table}
---
class: longtable
widths: 15,85
---
| Job        | Work                                                                          |
| ---------- | ----------------------------------------------------------------------------- |
| Argos      | inspects each commit of a pull request                                        |
| Atlas      | builds the CI image for Ubuntu 24.04 and 26.04, only for `eb/main` and the pull requests against it |
| Hephaistos | builds the tools of 13 architectures and publishes them as a package, only for `eb/main` and the pull requests against it |
| Zerberus   | builds, tests and packages the pre-qualified RTEMS of four BSPs, and on `eb/qual` analyses its sources |
| Sisyphos   | builds all BSPs of an architecture and tests one BSP of each processor family and simulator, arm in two groups |
| Daidalos   | builds and tests five special configurations                                  |
```

Olympos reuses the results of earlier runs. A pull request reads the stored
results of the branch which it targets and writes none, because no other run
could use them. A push writes the stored results of its branch. The CI image is
the exception. A job runs only in an image from a registry, so a pull request
against `eb/main` from a branch of the eb repository stores the CI image of its
recipe.

```{table}
---
class: longtable
widths: 25,40,35
---
| Stored result               | Content                                        | Writer                              |
| --------------------------- | ---------------------------------------------- | ----------------------------------- |
| CI image                    | the host packages and the static analysis tools of one Ubuntu version | Atlas, for a push or a manual run of `eb/main`, and for a pull request against `eb/main` from a branch of the eb repository |
| tools package               | the tools of one architecture and their source | Hephaistos, for a push or a manual run of `eb/main` |
| workspace                   | the package workspace of one BSP, under a key which contains the digest of the CI image | Zerberus, for a push                |
| build directory, test logs  | the build and the test reports of one job      | Sisyphos and Daidalos, for a push   |
| export result               | the export of all items of an `eb/qual` commit | Themis                              |
```

The CI image and the tools package live in the GitHub container registry of the
eb repository. The tag of a tools package names the operating system which
builds the tools, the architecture and the recipe of the tools. A run of
`eb/main` adds a second tag, which names the RTEMS version in place of the
recipe. The other branches fetch the package by this tag, so all branches share
one set of tools. Nothing which names a branch may enter a tag. The tag of the
CI image follows the same scheme with the Ubuntu version. The tools and the
static analysis tools contain GPL code, so the registry also holds their
source.
