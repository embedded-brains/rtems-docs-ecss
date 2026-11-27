% SPDX-License-Identifier: CC-BY-SA-4.0

% Copyright (C) 2026 embedded brains GmbH & Co. KG

(InspectionMethods)=

# Inspection methods

A verdict about a product is worth as much as the way it was reached. Two
inspectors who look at the same object should reach the same verdict, and an
auditor should be able to check afterwards that they looked the right way. This
works only when the inspectors follow a method which exists before the
inspection. A method also collects experience. A lesson from one inspection
changes the method, and every later inspection benefits from it.

This chapter defines the methods which the inspections of this project apply.
For each method, it describes these parts:

- the purpose of the method,

- its rules,

- the steps which the inspectors follow,

- the record which the method leaves behind.

The methods follow the ECSS requirements on reviews and inspections and the
practice which other standards describe. The plans of the project refer to
these methods, so a method can improve without a change of a plan.

## How an inspection applies a method

An inspection judges one object at one point in time. Its record holds two
kinds of information. The judgement says who reached which verdict on which
date, and why. The subject says what the inspectors looked at and against which
criteria, and how they chose their sample. The record does not describe what
the inspectors did. It links the methods which they applied instead, so all
inspections of one kind share one description of their work.
@`/ecss/q/80/0720127:/standard-and-clause` requires such a written procedure
for each review and inspection, and @`/ecss/q/80/0720129:/standard-and-clause`
requires that the report refers to it.

```{figure} ../images/inspection-record.*
---
alt: An inspection with its group, method, inspector, issues and object
width: 100%
---
The parts of an inspection record
```

The figure shows where each part of a record lives. An inspection group
collects the inspections of one topic, such as the dispositions of the findings
of one static analyser. A group may link a method with the role
`inspection-method` of the @`/spec/pkg-inspection-method-role:/spec-name`. Its
members then apply this method, and a member may add a method of its own. The
check of the inspections fails for an inspection which applies no method, since
nobody could tell how its verdict came about.

The record names the inspected object and its revision, but not its author. The
version control system records the author of each change of the object, so the
authorship can be retrieved on demand. The record does not carry the revision
of a method either. The history of this chapter shows which text of a method
applied at the date of an inspection.

A finding which needs a change becomes an issue, so that the change is tracked
to its end. The issue carries the class of the finding. A major finding affects
an objective of the inspection, and a minor finding belongs to the normal work
of the project. This is the classification of @`/ref/ecss/m-st-10-01c:/cite`
clause 5.6. The record links the issue together with its status. This verifies
and records the completion of the action, as
@`/ecss/q/80/0720122:/standard-and-clause` requires.

One inspector may perform an inspection. The ECSS standards require no size of
an inspection team. The formal inspection of NASA uses a team of at least three
persons, because a team finds more defects than a single person
@`/ref/std/nasa-std-8739-9:/cite`. NASA no longer maintains this standard, but
its software engineering requirements still name it as the source of their
inspection practice @`/ref/std/npr-7150-2d:/cite`. Add inspectors when a large
object or a critical one needs more than one perspective.

(InspectionMethodSampling)=

## Sampling

A review or a check often covers a part of a large object, such as some
sections of a design document. A complete review of a large object takes long,
and its effectiveness drops when the reviewers read too fast
@`/ref/std/nasa-std-8739-9:/cite`. A sample avoids this, but it supports a
verdict only if a reader can see how large it was and why the inspectors chose
it @`/ref/research/washizaki-2026-swebok:/cite`.

A sample decides whether the whole object is acceptable. It does not estimate
how many defects the object holds
@`/ref/research/nist-sematech-ehandbook:/cite`. Two kinds of choice exist, and
they support different statements:

- A random draw gives each item the same chance. It supports a statement on the
  whole object.

- A choice by risk takes the items which matter most, such as the functions
  with the most callers. It supports a statement on the chosen items only.

The size of a random sample follows from two numbers which the inspectors state
in advance. The first is the fraction {math}`p` of defective items which the
verdict shall exclude. The second is the risk {math}`\beta` that the sample
still accepts an object with this fraction. A sample of {math}`n` items without
any defect accepts such an object with the probability {math}`(1 - p)^n`. The
sample therefore needs {math}`n \ge \ln \beta / \ln(1 - p)` items
@`/ref/research/nist-sematech-ehandbook:/cite`. The table gives this size for
common values. The size holds for an object which is large against the sample.
A smaller object needs fewer items, so the table errs on the safe side.

```{table}
---
class: longtable
widths: 40,30,30
---
| Defective fraction {math}`p` | Size for {math}`\beta = 0.10` | Size for {math}`\beta = 0.05` |
| ---------------------------- | ----------------------------- | ----------------------------- |
| 0.20                         | 11                            | 14                            |
| 0.10                         | 22                            | 29                            |
| 0.05                         | 45                            | 59                            |
```

Each method of this chapter may use a sample under these rules:

- State the size of the sample and the size of the whole object.

- State how you chose the sample. For a random draw, state {math}`p` and
  {math}`\beta`. For a choice by risk, state the criterion of the risk.

- Do not accept the object when the sample finds a defect. A defect in a sample
  suggests more defects of its kind in the rest of the object. Search the rest
  of the object for defects of this kind, and record the search as a part of
  the inspection. Acceptance sampling switches to a tighter inspection for the
  same reason @`/ref/research/nist-sematech-ehandbook:/cite`.

Consider a review of the requirements of a component with 400 requirements. The
inspectors want to exclude a defective fraction of 0.10 at a risk of 0.10. They
draw 22 requirements at random and review each one against the criteria. If all
22 hold, the record states the sample, the whole, {math}`p` and {math}`\beta`,
and the verdict covers all 400 requirements. If one of them fails, the
inspectors open an issue and search the other 378 requirements for the same
defect.

(InspectionMethodDocumentReview)=

## Document review

A document review judges a document, a set of items or a piece of source code
against stated criteria. Most reviews of a milestone apply it. ECSS calls the
use of approved records to show that a requirement is met a review of design,
and the check of source code against a coding standard an inspection
@`/ref/ecss/e-st-10-02c-r1:/cite`. Both follow this method.

The criteria come from a standard, such as a clause of ECSS-E-ST-40C Rev.1
@`/ref/ecss/e-st-40c-r1:/cite`, from a plan of the project, or from another
document which the reviewed one has to agree with. A checklist is a common form
of the criteria. Reviewers without a checklist or a clear perspective find
fewer defects @`/ref/std/nasa-std-8739-9:/cite`. For this reason, the software
engineering requirements of NASA demand a checklist or a formal reading
technique for each peer review @`/ref/std/npr-7150-2d:/cite`.

You work through the criteria one at a time. Each criterion either holds, or it
yields a finding with the place in the document and the deviation. To review a
document, follow these steps:

1. Identify the revision of each reviewed document. A review of another
   revision proves nothing about this one. The inspection report of annex E of
   ECSS-E-ST-10-02C Rev.1 @`/ref/ecss/e-st-10-02c-r1:/cite` therefore states
   the configuration of the inspected item.

2. List the criteria before you start the review. Criteria which you choose
   afterwards can follow the result instead of judging it.
   @`/ecss/q/80/0720119:/standard-and-clause` requires the verification against
   criteria which exist in advance, and @`/ecss/q/80/0720126:/clause` requires
   defined criteria for each review.

3. Choose a sample by the rules of {ref}`InspectionMethodSampling`, or review
   the whole document.

4. Record a result for each criterion. It holds, or a finding names the place
   and the deviation. The review-of-design report of annex D of
   ECSS-E-ST-10-02C Rev.1 @`/ref/ecss/e-st-10-02c-r1:/cite` states such a
   result for each verified requirement. A discrepancy of a project review
   names the violated document in the same way, as annex B of ECSS-M-ST-10-01C
   @`/ref/ecss/m-st-10-01c:/cite` shows.

5. Open an issue for each finding which needs a change, and give it its class.
   The issue tracks the change to its end, so that you can verify its
   completion as @`/ecss/q/80/0720122:/standard-and-clause` requires.

A review leaves a record with these parts:

- the documents and their revisions,

- the criteria,

- the sample,

- the findings.

(InspectionMethodFindingDisposition)=

## Finding disposition

A finding disposition decides for each finding of an analysis tool whether it
shows a defect. The static analysers, the errata checker and the quality
scanner report such findings. A tool reports a finding with a rule and a place
in a source file or an item.

The method follows the compliance process of MISRA Compliance:2020
@`/ref/research/misra-2020-compliance:/cite`. It sorts each finding into one of
four categories:

- A correct violation needs a change of the code or a justified deviation.

- A possible violation, a false diagnosis or a genuine issue which is no
  violation needs a record which explains it, if the code keeps it.

Findings of one rule often share their reason. An inspection may therefore
cover all findings of one rule, with one rationale which explains why the rule
does not apply to them. A finding which the rationale does not fit needs an
inspection of its own. To dispose of the findings of a tool, follow these
steps:

1. Identify each finding by its identifier, its rule and its place. The scopes
   of the inspection list every place where its rationale applies. They are the
   register of locations which a deviation record carries in clause 4.2 of
   MISRA Compliance:2020, so that a review can find every instance.

2. Read the source at the place of each finding. The finding alone does not
   show whether the source follows the rules of the project and its intent.
   This visual check is an inspection in the sense of clause 5.2.2.5a of
   ECSS-E-ST-10-02C Rev.1 @`/ref/ecss/e-st-10-02c-r1:/cite`.

3. Explain in the rationale why the finding shows no defect, or name the
   defect. Clause 3.4 of MISRA Compliance:2020 requires this explanation for
   each finding which the code keeps.

4. Open an issue for each defect. The same clause prefers a change of the code
   as the remedy of a correct violation.

5. Make sure that each finding of a covered analysis has an inspection. A
   finding without an inspection has no disposition, so the analysis is not
   complete.

The record lists the findings in its scopes and states the rationale. The
scopes already name the tool, the rule and the place, so the record needs no
subject.

(InspectionMethodComparison)=

## Comparison

A comparison sets two artefacts side by side which have to agree, such as the
public symbols of the libraries and the functions of a profile. In contrast to
a document review, a procedure produces the result, often a script. The
procedure makes the result repeatable, so the record describes it. To compare
two artefacts, follow these steps:

1. Identify both artefacts and their revisions. The inspection report of annex
   E of ECSS-E-ST-10-02C Rev.1 @`/ref/ecss/e-st-10-02c-r1:/cite` states the
   configuration of each inspected item for the same reason as a document
   review.

2. State the procedure which produces the result. Clause 5.2.2.3a of the same
   standard calls such an evaluation an analysis and requires a technique which
   the customer agrees to.

3. List each difference, in both directions. A difference in one direction only
   hides the artefacts which the other one lacks.

4. Accept each difference with a reason, or open an issue for it. The issue
   tracks the change to its end, as @`/ecss/q/80/0720122:/standard-and-clause`
   requires.

A comparison leaves a record with these parts:

- the compared artefacts,

- the procedure,

- the differences.

(InspectionMethodProblemReportAnalysis)=

## Problem report analysis

A problem report analysis decides for each report of a range whether it affects
the pre-qualified software. The reports come from the issue trackers of the
project and of the RTEMS Project. The criterion is the delivered behaviour,
which the SRelD of a release describes. To analyse the problem reports, follow
these steps:

1. Name each tracker and the range of reports, so that the next analysis knows
   where to start.

2. Identify the release against which you check the reports. A report can
   affect one release and not another. The inspection report of annex E of
   ECSS-E-ST-10-02C Rev.1 @`/ref/ecss/e-st-10-02c-r1:/cite` states the
   configuration of the inspected item for this reason.

3. Record a disposition for each report. It does not affect the software, or it
   affects the software and its SPR is named. A report which affects the
   software becomes an @`/glossary/spr:/term` of the release. The SPR carries
   the final disposition which @`/ecss/q/80/0720026:/standard-and-clause`
   requires.

4. Start the range where the previous analysis ended, so that no report is
   lost.

A problem report analysis leaves a record with these parts:

- the trackers,

- the ranges of reports,

- the release,

- the dispositions.

(InspectionMethodObservation)=

## Observation

An observation watches an activity while people perform it, such as the use of
the tools or the handling of generated code. It shows the practice, which may
differ from the documents which describe it.
@`/ecss/q/80/0720054:/standard-and-clause` requires that the correct use of the
methods and tools is verified, and an observation does this. To observe an
activity, follow these steps:

1. Name the observed activity and the practice which the documents expect.
   Include the work products and the infrastructure of the activity, because an
   assessment of ECSS observes them as well, as clause 6.2.2.4 of
   ECSS-Q-HB-80-02 Part 1A @`/ref/ecss/q-hb-80-02-1a:/cite` describes.

2. Record where and when the observation took place. The practice can change,
   so the observation holds for this place and time only. The inspection report
   of annex E of ECSS-E-ST-10-02C Rev.1 @`/ref/ecss/e-st-10-02c-r1:/cite`
   states both.

3. Record each deviation from the expected practice as a finding. The
   inspection report of the same annex states the conformance or the deviation
   of each inspected item.

An observation leaves a record with these parts:

- the observed activity,

- the expected practice,

- the place and the time,

- the deviations.

(InspectionMethodInterview)=

## Interview

An interview asks the people who perform an activity how they perform it. It
applies where the activity leaves no document, or where the documents do not
show whether people follow them. The interview of 2020-12-18 on the handling of
unreachable code is an example. Its result was that the process should be
documented.

The process assessments of ECSS gather their data mainly through interviews.
Documents of the organization then corroborate what the persons said
@`/ref/ecss/q-hb-80-02-1a:/cite`. The steps below follow the conduct of such an
assessment. To interview the people of an activity, follow these steps:

1. Write the questions down before the interview, so that the interview covers
   the whole activity. An assessment of ECSS prepares its interviews with a
   questionnaire for the same reason, as clause 6.2.2.1 of ECSS-Q-HB-80-02 Part
   1A @`/ref/ecss/q-hb-80-02-1a:/cite` describes.

2. Name the interviewed persons and their roles. Choose persons who perform the
   activity, so that their answers represent the practice. Clause 6.2.3.8 of
   the handbook selects its interviewees by the same rule.

3. Record each question and its answer in the minutes. The minutes are the
   evidence of the interview, as clause 6.2.3.5 of the handbook states.

4. Ask the interviewed persons to confirm the minutes. A statement counts as
   evidence only if the person confirms it. Without the confirmation, the
   record holds the understanding of the inspector and not the statement of the
   person.

5. Check each statement which a document can confirm against the document.
   Clause 6.2.2.4c of the handbook corroborates the testimony through the
   documents of the organization.

An interview leaves a record with these parts:

- the questions,

- the interviewed persons,

- the minutes,

- the confirmation of the minutes.
