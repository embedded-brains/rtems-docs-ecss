% SPDX-License-Identifier: CC-BY-SA-4.0

% Copyright (C) 2026 embedded brains GmbH & Co. KG

(Inspections)=

# Inspections

A milestone review accepts a product because people have judged it. Each of
these verdicts says that someone looked at a piece of the product and found it
compliant. A verdict is only worth something as long as the piece it describes
stays the same. Software changes every day, so a verdict from last month may
describe code which no longer exists, and the review would then accept a
product that nobody has looked at.

This chapter explains how the project keeps its verdicts true. Every record of
an inspection names exactly what the inspector looked at, and an automatic
check reports each record whose inspected content has changed since. People
still make every judgement. The check only shows them where a judgement has to
be made again.

The chapter also explains who does what. The
@`/glossary/software-engineer:/plural` verify their own code and decide about
the findings of the analysis tools. The software product assurance function
checks a sample of this work and reports the result to the customer. Each role
keeps its own records, and the tools serve both of them.

(InspectionsPurpose)=

## Why a verdict is bound to its evidence

An inspection report has to identify what was reviewed and its author, who
reviewed it, against which criteria, and what the review found, as
@`/ecss/q/80/0720129:/standard-and-clause` requires. The record of an
inspection leaves the author to the version control system, as the chapter
{ref}`InspectionMethods` explains. A report in free text meets this requirement
on the day you write it. It names the reviewed item, perhaps with a file name
and a revision. The trouble starts with the next change of the item. The change
does not touch the report, so the report keeps its verdict and silently starts
to describe something else. Nobody notices, unless a person compares every
report with every change before each milestone, and in practice nobody does.

```{figure} ../images/inspection-purpose.*
---
alt: The same verdict as free text and as a bound record after a change
width: 100%
---
A free-text record and a bound record after a change of the content
```

The figure contrasts this with a record which is bound to its evidence. Such an
inspection item stores the verdict together with a digest of the content which
the inspector judged. You can think of a digest as a fingerprint: it is short,
and any change of the content, however small, gives a different one. In every
build, a check computes the digest of the current content and compares it with
the recorded one. If they differ, the check reports the record as stale. An
inspector then judges the new content in a new round, which is a new record of
the same inspection.

This binding gives each party something which free text cannot give:

- The @`/glossary/software-product-assurance-engineer:/term` knows at any time
  which verdicts still hold. A verdict about changed content can no longer
  reach a delivery unnoticed.

- The auditor and the customer can run the check on the delivered package and
  see the same states. They no longer have to trust the claim that a verdict
  covers the delivered revision.

- The software engineer learns exactly which verdicts a change invalidates. A
  change which touches nothing inspected costs no inspection at all.

The binding does not move any judgement from a person to a tool. The tools only
compute digests and report what they find, while the judgement of an inspection
is always recorded by an @`/glossary/inspector:/term`. A record without a
judgement fails the check, no matter what its digests say. In the same way, a
defect which an inspection finds becomes an issue, and the record links the
issue together with its status. The completion of the corrective action
therefore stays visible, as @`/ecss/q/80/0720122:/standard-and-clause`
requires.

(InspectionsRoles)=

## Roles and records

Three roles take part in the inspections of a project. A software engineer
develops and verifies the software, and the software product assurance engineer
assures the product and the process. The third role, the inspector, is the
person who judges one particular inspection. Either of the two other roles can
be the inspector, and the @`/glossary/inspection-group:/term` of the inspection
determines which one it is.

```{figure} ../images/inspection-roles.*
---
alt: The roles, the tools, the SVR, the SPAMR and the SPAP
width: 100%
---
The roles, the tools and the records of the inspections
```

This division of the work is not an invention of the project. It follows the
ECSS standards. The verification of the code, including its robustness, is an
activity of the supplier, as @`/ecss/e/40/0860134:/standard-and-clause` and
@`/ecss/e/40/0860141:/clause` require. Its results go into the
@`/glossary/svr:/term`, as @`/ecss/e/40/0860584:/standard-and-clause` requires.
When a software engineer decides whether a finding of an analysis tool shows a
defect, this @`/glossary/finding-disposition:/term` is part of that
verification, so it belongs in the SVR. The @`/glossary/spamr:/term`, in
contrast, is the report of the product assurance function on its own
verification activities, as @`/ecss/q/80/0720302:/standard-and-clause`
requires. Among other things, it reports how well the products adhere to the
coding standards, as @`/ecss/q/80/0720306:/standard-and-clause` requires. This
is why the software product assurance engineer does not repeat the
dispositions, but checks a sample of them and reports the result in the SPAMR.

The following table summarizes who owns which activity and where its result
goes.

```{table}
---
class: longtable
widths: 34,22,14,30
---
| Activity                                              | Owner                               | Record | Basis                                                                                  |
| ----------------------------------------------------- | ----------------------------------- | ------ | -------------------------------------------------------------------------------------- |
| Dispose of the findings of an analysis tool           | software engineer                   | SVR    | @`/ecss/e/40/0860134:/standard-and-clause`, @`/ecss/e/40/0860141:/standard-and-clause` |
| Review requirements, design and code                  | software engineer                   | SVR    | @`/ecss/e/40/0860584:/standard-and-clause`                                             |
| Sample the dispositions                               | software product assurance engineer | SPAMR  | @`/ecss/q/80/0720306:/standard-and-clause`                                             |
| Review, inspect and walk through as product assurance | software product assurance engineer | SPAMR  | @`/ecss/q/80/0720302:/standard-and-clause`                                             |
| Define the persons, groups and independence           | software product assurance engineer | SPAP   | @`/ecss/q/80/0720002:/standard-and-clause`, @`/ecss/q/80/0720126:/standard-and-clause` |
| Run the release gate                                  | software product assurance engineer | SPAMR  | @`/ecss/q/80/0720022:/standard-and-clause`                                             |
```

This handbook describes the division for every project, but it does not name
any person. The @`/glossary/spap:/term` of each project does that. For each
group, it also states how independent the inspector has to be from the author
of the inspected work. These are decisions of the software product assurance
engineer, who has the authority and the independence for them, as
@`/ecss/q/80/0720008:/standard-and-clause` requires.

The division also protects the records of product assurance. As a software
engineer, you do not write any of the following:

- a verdict of a product assurance inspection,

- a text of the SPAMR,

- an inspection group of the product assurance function.

If one of your changes makes a product assurance inspection stale or
superseded, ask the software product assurance engineer for a new round instead
of renewing the inspection yourself.

The inspection methods are part of this handbook, but the plans of a project
rely on them. A change of a method therefore needs the approval of the software
product assurance engineer.

(InspectionsBinding)=

## How a record binds to its evidence

An item of the @`/spec/pkg-inspection:/spec-name` records one round of one
inspection. The chapter {ref}`InspectionMethods` describes the parts of the
item which say how the inspection was done. The item links its group, an item
of the @`/spec/pkg-inspection-group:/spec-name`, with the role
`inspection-member` of the @`/spec/pkg-inspection-member-role:/spec-name`. This
section adds the part which ties the item to the content it judged.

An inspection links each inspected artefact with the role `inspection-subject`
of the @`/spec/inspection-subject-role:/spec-name`. An artefact is an item of
the specification, a build step whose directory holds files, such as the logs
of an analysis, or a reference to a work, such as the source tree. A build step
provides the files of a reference through a link with the role
`reference-directory` of the @`/spec/reference-directory-role:/spec-name`.
Usually you judge only a part of an artefact, for example some lines of a file
or one finding of an analysis. Each link therefore carries a list of scopes,
and each scope selects one such part, as the
@`/spec/inspection-scope:/spec-name` specifies. When the inspector
judges the content, each scope records its digest.

A record goes through four steps before it counts:

1. An inspector writes the item with its scopes. At this point, the scopes have
   no digest yet.

2. The build runs the inspection check. Its report lists the current digest of
   each scope.

3. The inspector copies the digests from the report into the item. This step is
   called the baseline. It binds the record to exactly the content which the
   inspector saw in this build.

4. The inspector records the judgement.

The judgement is what only a person can provide. It consists of these
attributes and links of the item:

- the date of the inspection,

- the verdict,

- the rationale of the verdict,

- the links to the inspectors with the role `inspector` of the
  @`/spec/pkg-inspector-role:/spec-name`.

The check fails a record which lacks one of these parts:

- the date,

- the verdict,

- a link to an inspector,

- a method, which the item or one of its groups links.

The check does not test the rationale, since only a person can tell whether a
text explains a verdict. Write it anyway, because a verdict without its reason
cannot be reviewed.

Keep the baseline and the judgement apart in your mind. The baseline records
digests and nothing else, so a record with digests but without a judgement
still fails the check.

Sooner or later, the content changes and the inspection has to be repeated. The
repeated inspection is a new item, which links the round it replaces with the
role `inspection-supersedes` of the
@`/spec/pkg-inspection-supersedes-role:/spec-name`. The superseded round stays
in the specification as the history of the inspection. The check leaves it
alone, because its digests describe content as it was on its date.

(InspectionsReferenceMechanisms)=

## Reference mechanisms

The scopes of a record decide which changes invalidate it, so choosing them is
a judgement of its own. A scope which is too wide makes the record stale for
changes which have nothing to do with the verdict. A scope which is too narrow
lets changes through which do. To help you choose, the tools offer five
reference mechanisms, and each of them reacts differently to a change.

```{figure} ../images/inspection-scopes.*
---
alt: Five reference mechanisms against four kinds of change
width: 100%
---
The effect of four kinds of change on each reference mechanism
```

The figure compares the mechanisms for four typical changes:

- Lines are inserted above the inspected content.

- The inspected content itself is edited.

- Other content of the same artefact is edited.

- The file or the finding disappears.

The following sections explain each mechanism and when you should use it.

(InspectionsScopeItem)=

### Item

An item scope inspects one item of the specification as a whole, for example a
requirement or another inspection. The link target is the inspected item
itself. The digest covers the data of the item, with three exceptions which do
not change its meaning:

- the license,

- the copyrights,

- the hash of the workspace.

A new copyright year therefore leaves the record valid, while any other change
of an attribute or a link makes it stale. The layout of the file does not
matter, since the digest covers the data and not the text of the file. If
someone removes the inspected item, the link loses its target, and the
verification of the specification fails before the check even runs.

To judge an item as a whole, use an item scope. A typical case is the sample of
the software product assurance engineer, which links each sampled finding
disposition with an item scope. If a software engineer later edits one of the
sampled dispositions, the sample becomes stale. If a new round replaces a
sampled disposition, the sample becomes superseded instead, because it judged a
round which no longer counts. The @`/spec/inspection-scope-item:/spec-name`
specifies this scope.

(InspectionsScopeFile)=

### Whole file

A file scope without line ranges inspects a complete file of a build step or of
a reference. The path of the file is relative to the directory of the step or
of the reference. Since the digest
covers every byte, every change makes the record stale, even an extra space or
a new comment. If the file disappears, the record is lost or absent, as the
section {ref}`InspectionsStates` explains.

This strictness suits a short file which the inspector judges as a whole, such
as a configuration file or a generated report. For source code it is usually
too strict. The @`/spec/inspection-scope-file:/spec-name` specifies the
file scopes of this and the next two sections.

(InspectionsScopeLines)=

### Line ranges anchored to the line numbers

A file scope with line ranges and the anchor `line` inspects the lines with the
recorded numbers. A scope may list several ranges, for example the declaration
and the body of a function. The digest covers the text of these lines. An edit
inside the ranges makes the record stale, while an edit elsewhere in the file
leaves it valid. There is one exception: if the edit inserts or removes lines
above the ranges, other text moves onto the recorded line numbers, and the
record becomes stale as well.

Where the position itself matters, for example for a table at a fixed place of
a file, choose this anchor. For most source code, the content anchor fits
better. The @`/spec/inspection-anchor:/spec-name` specifies both anchors.

(InspectionsScopeContent)=

### Line ranges anchored to the content

A file scope with line ranges and the anchor `content` inspects a block of
lines which may move within the file. The check first compares the recorded
lines. If their digest differs, the check searches the file for the same block
at another offset. All ranges of the scope move by the same offset, and the
nearest match wins. If the check finds the block, the record stays valid at the
new lines.

```{figure} ../images/inspection-anchors.*
---
alt: Two lines inserted above an inspected block, once with each anchor
width: 100%
---
An insertion above the inspected lines with each anchor
```

The figure shows why the difference matters. Someone inserts two lines above
the inspected block. With the anchor `line`, lines 3 to 5 now hold other text,
so the record is stale although nobody touched the inspected code. With the
anchor `content`, the check finds the block two lines lower, and the record
stays valid. An edit inside the block, however, makes the record stale with
both anchors.

Because the check finds a moved block in every build, the item does not have to
record the new line numbers. A baseline of the item would record them, but this
edits the item. An inspection which inspects the item with an item scope, such
as a sample, then becomes stale. If no other inspection inspects the item, you
may record the moved ranges. Otherwise, record them only together with a new
round of the inspection which inspects the item.

For a function or another block of source code, choose this anchor. Unrelated
changes above the block then cost no new round, while every change of the
inspected lines still does.

(InspectionsScopeFinding)=

### Finding

A finding scope inspects one finding of an analysis tool. The link target is
the analysis step, and the check reads the findings from its logs in the Static
Analysis Results Interchange Format (SARIF). To follow a finding from one run
of the tool to the next, the check gives each finding an identity, which
consists of these parts:

- the tool,

- the rule,

- the file,

- the logical location, such as the function,

- the message,

- the text of the flagged line,

- the count of identical lines above it.

The identifier of the finding, such as `CPC-DNTPNC`, is a short digest of this
identity. The line number is not part of it, since it changes whenever
unrelated code moves.

The identity decides when a record of the finding becomes invalid:

- If the flagged line only moves, the record stays valid.

- If other lines of the function change, the record stays valid as well. The
  scope covers the identity of the finding and not the code around it. If your
  judgement depends on that code, add a line range scope for it.

- If a part of the identity changes, for example because someone edits the
  flagged line or renames the file, the finding gets a new identity. The old
  finding is then absent, and the new one has no disposition yet. The group of
  the analysis reports it as undispositioned until someone inspects it.

- If the finding disappears because the code changed or the tool no longer
  reports it, the record is absent. This passes the check, since a finding
  which is gone needs no disposition.

For each finding disposition, use a finding scope. Findings of one rule often
share their reason, so one inspection may dispose of all of them with one
rationale and one finding scope for each finding. The
@`/spec/pkg-inspection-scope-finding:/spec-name` specifies this scope.

(InspectionsStates)=

## Check states

The inspection check is a build step of the
@`/spec/pkg-inspection-check:/spec-name`, and it runs in every build of a
package. Its report is the file `inspection.json` in the directory of the step.
The report gives a state for each of these parts:

- each scope,

- each judgement,

- each finding which no inspection covers.

A failing state does not stop the build. The documents show it, and the release
gate decides whether the package can be delivered.

```{figure} ../images/inspection-states.*
---
alt: The states of one inspection round from the new item to a new round
width: 100%
---
The states of one inspection round
```

The figure shows the usual life of a round. A new item is not baselined. The
baseline makes it unjudged, and the judgement makes it valid. When the content
changes, the round becomes stale, and a new round replaces it. The new round is
unjudged again until an inspector has judged the new content.

The table lists every state with its meaning and what you do about it.

```{table}
---
class: longtable
widths: 16,34,10,40
---
| State           | Meaning                                                                                                       | Fails               | Remedy                                                                                            |
| --------------- | ------------------------------------------------------------------------------------------------------------- | ------------------- | ------------------------------------------------------------------------------------------------- |
| valid           | The digest matches the current content.                                                                       | no                  | none                                                                                              |
| not baselined   | The scope has no digest yet.                                                                                  | at the release gate | Record the digests from the report of the build which the inspector examined.                     |
| not checked     | The build has no directory of the inspected step, so the check could not read the file.                       | at the release gate | Build the inspected step, or run the release gate in a build which has it.                        |
| unjudged        | The record lacks a date, a verdict, an inspector or a method.                                                 | yes                 | The inspector records the missing parts.                                                          |
| untracked       | The verdict is non-compliant and no issue tracks the defect.                                                  | yes                 | Open an issue and link it.                                                                        |
| unrelated       | The group covers an analysis, but the inspection has no finding scope of it.                                  | yes                 | Add the finding scopes, or move the inspection to another group.                                  |
| undispositioned | A finding of a covered analysis has no inspection.                                                            | yes                 | Dispose of the finding.                                                                           |
| stale           | The digest differs from the current content.                                                                  | yes                 | Write a new round and judge the current content.                                                  |
| superseded      | An item scope inspects an inspection round which a newer round supersedes.                                    | yes                 | Write a new round which inspects the current round, and judge it.                                 |
| lost            | The content of a compliant or not applicable record no longer exists, so the evidence of the verdict is gone. | yes                 | Write a new round for the content at its new place, or judge why the verdict is no longer needed. |
| absent          | The content of a non-compliant record, or a finding, no longer exists.                                        | no                  | If an issue tracks the defect, close it. The correction removed the content.                                |
```

Lost and absent may look alike, since in both cases the inspected content has
gone. They differ in what the disappearance means. A compliant verdict about
content which vanished has lost its evidence, and nobody can show any more that
the delivered code is compliant. A non-compliant verdict about content which
vanished, in contrast, most likely led to the correction of the defect, so its
absence is exactly the expected outcome.

(InspectionsReleaseGate)=

## Release gate

The check runs in one of two modes, which the attribute `strict` of the check
step selects. During development, it fails only the states which the table
marks with "yes". This lets the software engineers work with records which are
not baselined yet. The build of a delivery runs the check in the strict mode.
The strict mode also fails the states not baselined and not checked, because a
scope in one of these states covers nothing. A package is ready for delivery
only if the strict check reports no failing state, and the software product
assurance engineer makes sure that it does not. The SPAMR reports this result
at each milestone review, as @`/ecss/q/80/0720022:/standard-and-clause`
requires.

(InspectionsWorkflows)=

## Workflows

In daily work, the inspections come down to three tasks. As a software
engineer, you dispose of the findings of an analysis. As the software product
assurance engineer, you check a sample of these dispositions and report the
result. Both of you inspect again when a change makes one of your records stale
or superseded.

```{figure} ../images/inspection-workflows.*
---
alt: The disposition of findings and the sample of the dispositions
width: 100%
---
The disposition of findings and the sample of the dispositions
```

The figure shows how the first two tasks connect. The dispositions of the
software engineer go into the SVR. The software product assurance engineer then
draws a sample from them, inspects it and reports in the SPAMR.

(InspectionsDisposeFindings)=

### Dispose of the findings of an analysis

An analysis tool, such as a static analyser or the errata checker, reports
findings. Before a delivery, each finding needs a disposition, because the
group which covers the analysis fails for each finding without one. This task
applies the method {ref}`InspectionMethodFindingDisposition`.

Before you start, make sure that these prerequisites hold:

- The SPAP names you as an inspector of the group of the analysis.

- The group of the analysis belongs to the SVR and links the analysis with the
  role `inspection-covered-analysis` of the
  @`/spec/pkg-inspection-covered-analysis-role:/spec-name`.

- You have a build of the package with the current analysis.

To dispose of the findings of a rule, follow these steps:

1. Open the report of the inspection check of the build. Take the findings of
   the rule which the report lists as undispositioned.

2. Read the source at the place of each finding, and decide whether it shows a
   defect.

3. Write an inspection item as a member of the group. Add one finding scope for
   each finding which your rationale covers. If your judgement depends on code
   around the flagged line, also add a line range scope with the anchor
   `content`.

4. Build the package. The report now lists the digest of each new scope.

5. To record the digests, run
   `specupdateinspections $${INSPECTION_UID} $${REPORT}`. The section
   {ref}`ToolSpecupdateinspections` describes the tool.

6. Record your judgement. If you found a defect, open an issue and link it
   together with its status through the @`/spec/pkg-issue-role:/spec-name`.

7. Commit the item and submit it for review.

As a result, the group no longer reports these findings as undispositioned, and
the SVR shows your disposition with its rationale.

(InspectionsSampleDispositions)=

### Sample the dispositions and report

A group of an analysis can hold hundreds of dispositions. To verify them at a
reasonable cost, the software product assurance engineer reviews a sample. This
task applies the method {ref}`InspectionMethodDocumentReview` together with the
rules of {ref}`InspectionMethodSampling`.

Before you start, make sure that these prerequisites hold:

- The SPAP names you as the software product assurance engineer.

- The group of the dispositions has no undispositioned finding.

To sample the dispositions of a group, follow these steps:

1. Draw the sample from the members of the group. Record the sample as
   {ref}`InspectionMethodSampling` requires.

2. Review each sampled disposition against its finding and its source.

3. Write an inspection item as a member of a sample group of the SPAMR. Add one
   item scope for each sampled disposition.

4. Build the package. To record the digests, run `specupdateinspections`.

5. Record your judgement. If you find a wrong disposition, open an issue
   against the SVR.

6. Commit the item.

7. Before a delivery, run the inspection check in the strict mode. Resolve each
   failing state, and report the result in the SPAMR.

As a result, the SPAMR shows the sample with your verdict. If a software
engineer later edits a sampled disposition, your sample becomes stale. If a new
round replaces a sampled disposition, your sample becomes superseded.

The sample binds only the dispositions which you sampled, but its verdict
speaks for the whole group. A disposition which a software engineer adds or
renews after your sample therefore leaves the sample valid. Before a delivery,
look for members of the group with a date after the date of your sample. If you
find any, draw a new sample.

(InspectionsInspectAgain)=

### Inspect again after a change

A record becomes stale when its inspected content changes, and it becomes
superseded when the inspection it inspects gets a new round. In both cases, the
old verdict says nothing about the current content. The record keeps that
verdict as history, and a new round judges the current content. Only an
inspector of the group of the record writes the new round. If you are a
software engineer and find a stale or superseded product assurance inspection,
ask the software product assurance engineer for a new round.

To inspect a stale or superseded record again, follow these steps:

1. To write the new round, run
   `specupdateinspections --renew --output $${NEW_ITEM_FILE} $${INSPECTION_UID} $${REPORT}`.
   The new round links the old one with the role `inspection-supersedes`. It
   carries the scopes of the old round with the current digests, but no
   judgement. A scope whose content is gone keeps its recorded digest, so the
   new round reports it as absent or lost again. If the old round inspects a
   superseded round, the link moves to the current round. If the superseded
   round has several current rounds, choose the right one yourself.

2. Compare the old and the new content, and review the new content against the
   same criteria.

3. Record your judgement.

4. Commit the new round.

Until the third step, the new round is unjudged, so the check fails until an
inspector has judged the new content. The tool never carries an old verdict
over to new content.

Not every change needs a new round. If the content of a scope with the anchor
`content` only moved within the file, the check still finds it, and the verdict
stays valid. You can record the new lines with
`specupdateinspections $${INSPECTION_UID} $${REPORT}`. If another inspection
inspects the record, do not do this, since the edit would make that inspection
stale.

(InspectionsWorkedExample)=

## Worked example

This example follows one finding through its whole life. All names and values
in it are invented.

The function `towel_count_add()` in `src/travel/towel.c` returns the number of
towels which a traveller carries. It adds the packed towels and the borrowed
towels, two `int` values. Assume that Cppcheck reports a possible signed
integer overflow on line 42. The report of the inspection check lists the
finding `CPC-DNTPNC` as undispositioned in the group of the Cppcheck
dispositions.

A software engineer reads the function and its requirement. The requirement
states that the caller ensures that the sum is representable, so the finding
shows no defect. The software engineer writes this item:

```{raw} latex
\begin{footnotesize}
```

```{code-block} yaml
---
linenos:
---
SPDX-License-Identifier: CC-BY-SA-4.0 OR BSD-2-Clause
copyrights:
- Copyright (C) 2026 embedded brains GmbH & Co. KG
date: null
enabled-by: true
links:
- role: inspection-member
  uid: ../cppcheck
- role: inspection-subject
  scopes:
  - file: src/travel/towel.c
    hash: null
    identifier: CPC-DNTPNC
    logical-location: towel_count_add
    message: Signed integer overflow for expression 'packed+borrowed'
    rule: integerOverflow
    scope: finding
    tool: Cppcheck
  - anchor: content
    file: src/travel/towel.c
    hash: null
    ranges:
    - [40, 43]
    scope: file
  uid: /pkg/analysis/cppcheck
- role: inspection-subject
  scopes:
  - scope: item
    hash: null
  uid: /req/towel-count-add
pkg-type: inspection
rationale: null
subject: null
type: pkg
verdict: null
```

```{raw} latex
\end{footnotesize}
```

Each of the three scopes has a purpose. The finding scope binds the disposition
to the finding. The content-anchored range binds it to the body of the
function, because the judgement depends on that code. The item scope binds it
to the requirement, which states the precondition of the caller.

The software engineer builds the package and records the digests, so the item
now carries three of them. Then the software engineer records the judgement
with the verdict `compliant` and commits the item. From now on, the check
reports all three scopes as valid.

Later, the software product assurance engineer samples the group, and the
sample happens to include this disposition. A product assurance inspection with
an item scope on the disposition records the verdict `compliant` in the SPAMR.

Some weeks later, a software engineer adds an include of `<babel.h>` above the
function, which moves the function down by one line. The finding scope and the
content-anchored range stay valid. The software engineer does not record the
moved range, because this edit of the disposition would make the sample stale.
Neither the disposition nor the sample needs a new round.

Then a software engineer changes the function to saturate the sum. Now the
range of the function has another digest, so the disposition becomes stale. The
flagged line changed too, so `CPC-DNTPNC` is absent, and Cppcheck no longer
reports an overflow at all. The software engineer renews the disposition. The
new round keeps the finding scope with its recorded digest, so the check
reports the corrected finding as absent, which passes. In the new round, the
inspector judges the new body. The product assurance sample still links the old
round, so it is now superseded. The software engineer therefore asks the
software product assurance engineer for a new round of the sample. Its renewal
links the new round of the disposition, and the software product assurance
engineer judges it.
