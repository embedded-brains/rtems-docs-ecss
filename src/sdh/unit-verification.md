% SPDX-License-Identifier: CC-BY-SA-4.0

% Copyright (C) 2026 embedded brains GmbH & Co. KG

(UnitVerification)=

# Verification of software units

@`/glossary/verification:/term` answers the question whether the product is
built right. It checks that the product implements its specification.
@`/glossary/validation:/term` answers the question whether the right product is
built. It checks that the product fits its intended use. The two activities
differ in their reference. They can share their means, such as a test.

The tests which the action requirements generate check the software against the
requirements of its technical specification. This project calls them validation
tests, since ECSS-E-ST-40C Rev.1 calls this activity the validation against the
technical specification @`/ref/ecss/e-st-40c-r1:/cite`. The same test runs also
give evidence for the verification of the software units below the API.

The verification of a unit gives evidence that the unit implements the
requirements which apply to it. The requirements are the reference. The
specification states them at the level where the behaviour is observable, which
is often a layer above the unit. The evidence comes from two sources. Tests
derived from the requirements run the unit and check its outcome. Structural
coverage shows that the tests reached every part of the unit, or a coverage gap
item justifies a part which they did not reach. This chapter explains how the
action requirements of {ref}`ActionRequirementModel` carry the requirements and
their tests down to the units, and which rules you follow so that they do.

## Software units

The glossary of the pre-qualified software defines a
@`/glossary/softwareunit:/term` as a C function or a function in assembler
language, with external or with internal linkage. Most units have no behaviour
of their own which a user could observe. `_CORE_semaphore_Seize()` decides
whether a task gets a semaphore, but no user calls it. The user calls
`rtems_semaphore_obtain()`.

The specification does not need a requirement for every unit. It needs one for
every behaviour, at the level where a reader can state it without describing
the code. The layers of a specification give that level.

## Layers down to the unit

The interface items state the functions of the @`/glossary/api:/term`. The
action requirement of an API function forms the API layer. Below it, the
requirements form the implementation layers. Each implementation layer is an
action requirement whose trigger is an event of the implementation, such as
"When the calling task tries to seize the semaphore." A layer which delegates
work to a layer below it states the delegation in a requirement. That
requirement links the lower layer with the role `function-implementation`, see
the @`/spec/function-implementation-role:/spec-name`. An implementation layer
refines the @`/glossary/design-group:/term` of its module with the role
`requirement-refinement`, see the @`/spec/requirement-refinement:/spec-name`.
The @`/spec/requirement-design-group:/spec-name` defines a design group. It
names the Doxygen group of the module, and each source file of the module joins
that group with `@ingroup`. This chain reaches the units.

```{figure} ../images/ar-layers.*
---
alt: The layers from the requirement of rtems_semaphore_obtain down to the 
  design groups and the software units
width: 100%
---
The layers of `rtems_semaphore_obtain()` down to the software units
```

The figure shows the chain for `rtems_semaphore_obtain()`. The requirement of
the directive delegates the seize operation to `/score/sem/req/seize-try` and
to `/score/sem/req/seize-wait`. The second one delegates the enqueue of the
task to the thread queue in `/score/tq/req/enqueue-fifo`. Each layer of the
implementation refines the design group of its module. The design group
`RTEMSScoreSemaphore` contains `_CORE_semaphore_Seize()`, and the design group
`RTEMSScoreThreadQueue` contains `_Thread_queue_Enqueue()`.

The chain allocates every requirement of an implementation layer to a module,
and the Doxygen group of the module lists its units. A reviewer follows the
chain in both directions: from a requirement to the units which implement it,
and from a unit to the requirements of its module.

## Decide when a behaviour gets a layer of its own

A layer costs an item, a test and a review. Give a behaviour a layer of its own
if one of these conditions holds:

- The behaviour depends on a state which persists between calls, such as the
  count of a semaphore or the wait state of a thread. The layer then names the
  classes of that state as pre-condition states.

- Several callers use the behaviour. `/score/sem/req/seize-try` serves
  `rtems_semaphore_obtain()` and the self-contained semaphores of the C
  library. One layer states the behaviour once for all of them.

- The caller would have to multiply its transition map with the states of the
  behaviour. A layer keeps both maps small.

Otherwise, state the behaviour in the map of the caller. A unit which only
forwards a call or converts a value is covered by the requirement of its
caller.

(DelegationRequirement)=

## Delegation to a lower layer

Many directives do only a part of their work themselves and call a function of
a lower layer for the rest. `rtems_task_create()` and `rtems_task_construct()`,
for example, check their own parameters, and then both call the thread
initialization of the SuperCore. In this handbook, such a directive delegates
the thread initialization.

A delegation is one such use of a lower layer. It consists of one directive,
one lower layer and one way in which the directive forms the inputs of the
lower layer. You can therefore count delegations. `rtems_task_create()` has one
delegation to the thread initialization. A directive which forms the inputs in
two ways has two delegations, as `rtems_task_construct()` shows below. Where it
forms several inputs in several ways, each combination is a delegation. One
input with two ways and another input with three ways give six delegations.

A delegation raises a question for the specification: where do you state the
delegated behaviour? If you state it in the action requirement of each
directive, you write and review the same behaviour several times, and the
copies drift apart over time. If you state it only in the lower layer, the
directive has no requirement and no test for a large part of what its user
expects from it. The way out is to state the behaviour once, in the lower
layer, and to give each directive a short requirement which says that it uses
the lower layer and with which values. As a result, a delegation in the default
form of its test needs three items. The figure and the table show them for
`rtems_task_create()`.

```{figure} ../images/ar-delegation-structure.*
---
alt: The action requirement of rtems_task_create, its delegation requirement and
  the action requirement of the thread initialization, each with its test
width: 100%
---
The three items of a delegation and their tests
```

```{tabularcolumns} >{\raggedright\arraybackslash}p{0.25\linewidth}>{\raggedright\arraybackslash}p{0.33\linewidth}>{\raggedright\arraybackslash}p{0.34\linewidth}
```

| Item                                  | What it states                                                  | Example                                    |
| ------------------------------------- | --------------------------------------------------------------- | ------------------------------------------ |
| Action requirement of the lower layer | What the lower layer does. It does not name a directive.        | `/score/thread/req/initialize`             |
| Delegation requirement                | That the directive uses the lower layer, and with which values. | `/rtems/task/req/create-thread-initialize` |
| Action requirement of the directive   | What the directive does itself.                                 | `/rtems/task/req/create`                   |

### The delegation requirement

The @`/glossary/delegation-requirement:/term` connects the other two items, and
it consists of a single sentence. For `rtems_task_create()` it reads as
follows, shortened here:

> The `rtems_task_create()` directive shall initialize the thread of the task
> as specified by `/score/thread/req/initialize` where the `name` parameter
> specifies the object name, where the `initial_priority` parameter specifies
> the priority, [...] and where the task stack allocator provides the stack
> area.

The part up to "as specified by" names the behaviour and the item of the lower
layer. After it, each "where" clause takes one input of the lower layer and
says which value the directive passes for it. This handbook calls these clauses
the where-list. The where-list is what makes the requirement worth writing,
because the item of the lower layer does not know the directive. Only here can
a reader see that the `initial_priority` parameter becomes the priority of the
thread. Write one clause for each input of the lower layer, so that no input
stays open. When you review a where-list, compare it with the call of the lower
layer in the source code of the directive.

Sometimes a directive passes different values in different situations.
`rtems_task_construct()` passes the storage free handler of the task
configuration to the thread initialization, and if the configuration has none,
it passes a handler which does nothing. The where-list names both cases. Count
them as two delegations, since the lower layer gets different inputs in each,
and a test of one case says nothing about the other. The next section shows how
each delegation gets its own test run.

### The action requirement of the directive

With the delegated behaviour stated in the lower layer, the action requirement
of the directive covers only what the directive does itself, such as the check
of the stack size parameter. Two rules help you to keep it apart from the item
of the lower layer.

First, treat a result of the lower layer as a pre-condition. A directive often
reacts to such a result, for example when it frees the task object after the
thread initialization failed. In this case, add a pre-condition with one state
for each result. `/rtems/task/req/create-task` has the pre-condition
`ThreadInit` with the states `Accepted` and `Rejected`, and it says what the
task creation does in each case, including the status which it returns. It does
not say when the thread initialization rejects a thread, because the item of the
lower layer says that. The where-list of the delegation requirement names only
the inputs of the lower layer, not the mapping of its results.

Second, give an input to each layer which reads it. For each input of the
directive, ask whether the directive uses it, the lower layer uses it, or both
do. The floating-point attribute of a task is an input which both use: the
thread initialization reads it to allocate the floating-point context, and
`rtems_task_construct()` reads it to calculate the storage size which the task
needs. Both items therefore have a pre-condition for the attribute. If only the
item of the lower layer had one, no test would fail when the directive ignores
the attribute in its own calculation.

(UnitVerificationTests)=

## Tests along the layers

Each action requirement generates its own test code. The action requirement of
a lower layer usually has a @`/spec/test-header:/spec-name`. It then generates
a test runner in place of a test case. The runner is a function which runs all
variants of its transition map with the parameters which its caller provides.
The test of a delegation requirement calls this runner through the directive.
You can arrange this call in two forms, and the figure shows what each of them
costs. In the figure, the map of the directive has m variants and the map of
the lower layer has n variants.

```{figure} ../images/ar-delegation-forms.*
---
alt: With a test case of its own the runner of the lower layer runs once, and 
  with a post-condition state it runs once for each variant of the directive
width: 80%
---
The two forms of the test of a delegation
```

**Test case of its own.** A test case item validates the delegation
requirement. For each delegation, it prepares the parameters of the runner as
the where-list states and calls the runner once. The variants of the two maps
then add up. Use this form by default.

**Post-condition state.** A post-condition state of the action requirement of
the directive states the delegation, such as "The calling task shall try to
seize the semaphore as specified by `/score/sem/req/seize-try`." The test code
of the state calls the runner, so the map of the lower layer runs each time a
variant of the directive reaches the state, and the variants of the two maps
multiply. This is worth its cost only where the pre-conditions of the directive
select the where-list, because then each variant which reaches the state is a
delegation of its own. `rtems_semaphore_release()` is such a case: the class,
the discipline and the locking protocol of the semaphore decide which lower
layer applies and with which parameters. One item then states many delegations
in a compact way, and each run of the runner checks something new. In this
form, the post-condition state takes the place of the delegation requirement,
so the directive needs no third item for these delegations.

To choose the form, ask one question: does the where-list differ between the
variants of the directive which reach the delegation? If it does not, every run
after the first one repeats the same check. The run time grows with the product
of the two maps, and the test finds nothing more.

```{figure} ../images/ar-layer-tests.*
---
alt: The requirement of rtems_semaphore_obtain generates a test case which runs 
  the test runner of seize-try
width: 100%
---
The post-condition form for `rtems_semaphore_obtain()`
```

In both forms the runner reaches the lower layer through the directive. The
test therefore runs the units of both layers together, and it checks the
outcome of the delegation for every state of the lower layer. In this way the
tests exercise the integration of the units along the layers. Each test
executable links the units which it needs from the static libraries of the
product, as an application does.

The tests reach the units through the API, with few exceptions. The reasons
come from the product:

- The RTEMS project tests at the API level by tradition, also where a test
  targets an internal function.

- RTEMS has no mocks for tests. Some units change the state of the processor at
  the register level, which makes a mock hard to write.

- RTEMS has no deep call hierarchies, and most internal states are independent
  of each other. Most code can therefore be reached through the API alone.

Some tests set internal data structures directly to prepare the state which a
requirement names. The check still runs against the requirement.

## Delegation and the ECSS requirements

One run of the test runner for each delegation raises a question for the
qualification: is each requirement of each directive still validated by test?
The structure answers it with the delegation requirement. This section relates
the structure to the clauses of ECSS-E-ST-40C Rev.1
@`/ref/ecss/e-st-40c-r1:/cite` and to
@`/ecss/q/80/0720177:/standard-and-clause`. The table names the demand of each
clause in the words of this handbook. The tailoring of the project decides
about the compliance with a clause, and not this table.

| Clause                                                       | Demand                                                                                  | How the structure meets it                                                                                                                                            |
| ------------------------------------------------------------ | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| @`/ecss/e/40/0860097:/clause`                                | Tests exist for each requirement of the technical specification.                        | The delegation requirement is a requirement of the directive with a validation of its own. No directive relies on the test of another item by implication.            |
| @`/ecss/e/40/0860098:/clause`                                | The validation is done by test.                                                         | The runner executes the complete map of the lower layer through the directive, for each delegation.                                                                   |
| @`/ecss/e/40/0860144:/clause`                                | The tests cover all requirements, and the specification traces to the tests.            | Links between items lead from the interface of the directive to the delegation requirement, to its test case and to the action requirement of the lower layer.        |
| @`/ecss/e/40/0860088:/clause`, @`/ecss/e/40/0860089:/clause` | Each unit meets its requirements, also at boundaries, in error cases and at its limits. | The action requirement of the lower layer states the boundaries and the error cases of its units once. Each delegation runs all of them.                              |
| @`/ecss/e/40/0860091:/clause`                                | The integrated units are tested as an aggregate.                                        | The runner reaches the units of the lower layer through the directive, so each delegation tests the units of both layers together.                                    |
| @`/ecss/q/80/0720177:/standard-and-clause`                   | Coverage goals exist for each test level, and metrics monitor them.                     | The structural coverage of both layers is measured over these tests. It shows independently of the items whether one run for each delegation reaches all of the code. |

A delegation requirement makes one claim which no test of this structure
checks. The delegated behaviour must not depend on an input of the directive
which the where-list leaves out. The review of the requirement checks this
claim against the code of the directive, and the rule for an input which both
layers read covers the known case. The branch coverage gives a second view: a
branch of the directive which depends on such an input, and which the tests
take in one direction only, appears in the coverage report.

## Write the map for the tests of a unit

The transition map decides what the generated test runs. Write the map so that
the test exercises each of these aspects:

- **Outcomes and error cases.** Give a post-condition state to each outcome
  which the design names, including every error status. Give a pre-condition
  state to each unwanted situation which leads to an error, such as an invalid
  identifier.

- **State of the design.** Give a post-condition to each state variable which
  the module changes and which its design group documents, such as the count of
  a semaphore.

- **Range of an input.** Give a numeric input a state for each class of equal
  behaviour and a state for a value out of range, where the unit rejects such a
  value.

- **Boundaries.** Choose the representative of a numeric class at the edge of
  the class. A state for a value whose outcome equals the outcome of its class
  adds nothing to the map.

- **Limits.** Give a configured limit, such as the maximum number of objects,
  the states on both sides of the limit.

The limits of the model in {ref}`ActionRequirementModel` apply to these tests.
A test checks one representative of each class. It does not check the
interleaving of a trigger with an interrupt or with another processor, unless a
pre-condition state names the situation which the interleaving leaves behind.

## Traceability and coverage of a unit

The verification of a unit answers three questions. The first is which
requirements apply to the unit. These are the requirements which refine the
design group of its module, and the requirements above them in the chain.

The second question is which tests run the unit. Each test report carries the
coverage data of its test executable, so the test executables which run a unit
follow from the reports.

The third question is whether the tests reach all of its code. The coverage
report names each function, line and branch which no test reaches and which no
coverage gap item justifies. The limits of the
@`/spec/pkg-test-coverage:/spec-name` items decide whether such a spot is a
defect.

A coverage gap item justifies a part of the code which no test reaches, for
example code which only a hardware fault can reach. Its type is the
@`/spec/verification-code-coverage-gap:/spec-name`. The coverage section of the
test report lists the files with justified gaps and the files with unjustified
gaps.

The coverage measurement uses `gcov`. It counts the branches of the object
code, not the decisions of the source code. A decision with several conditions
results in several branches, so branch coverage of the object code usually
demands more than decision coverage of the source code. The compiler can also
turn a decision into code without a branch. Such a decision has no branch to
count, so only the transition map makes sure that the tests take both of its
outcomes.

## Review the verification of a unit

The review of the verification of a unit checks its evidence: the tests and
their coverage. The generator derives the test of an action requirement from
the item. The review of the item therefore also covers the design of this test.
It checks that the pre-conditions name every input and every state which
affects the outcome, that the map covers each combination once, that the state
texts follow EARS, and that the prepare code and the check code match the state
texts. {ref}`ActionRequirements` contains the checklist. The tools check the
map for transition map coverage and transition map disjointness, so the review
concentrates on the choice of the classes and on the binding to the code.

### Find the action requirements of a unit

To review the verification of a unit, start at the unit in the Software Design
Document (SDD), the Doxygen documentation of the sources. The SDD and the
Software Requirements Specification (SRS) link each other, so you follow links
and do not search. The figure shows the path for `_CORE_semaphore_Seize()`.

```{figure} ../images/ar-trace-path.*
---
alt: The path from a function in the SDD through the design group and the action
  requirement in the SRS to the test case specification in the SVS
width: 100%
---
The path from a software unit to its action requirements and its test
```

1. Find the function in the SDD. Doxygen documents it on the page of its group.
   Its paragraph "Traceability" names the specification items of the unit. An
   internal unit relates to the design group of its module, here
   `score/sem/if/group`. An API function relates to its interface item.

2. Follow the link to the entry of the design group in the SRS. Its section
   "Refined by" lists the requirements of the module, among them
   `/score/sem/req/seize-try`.

3. Open the action requirement. Its section "Function implementation" names the
   layers which use it and the layers which it uses. For `seize-try`, these are
   `/rtems/sem/req/obtain` and `/newlib/req/sys-lock-semaphore-try-wait`. The
   SRS writes the name of a section in the plural if the section lists several
   items.

4. Follow the section "Validation" to the test case specification in the
   Software Validation Specification (SVS). The test report holds the results
   of this test case.

The SRS entry of a design group links back to its Doxygen group in the section
"Software design". You can therefore walk the path in both directions.

### Tooling behind the traceability links

The package build creates these links. Nobody maintains them by hand, so they
follow every change of the sources and of the specification.

```{figure} ../images/ar-trace-tooling.*
---
alt: The sources pass through a first Doxygen run, the link hub, the SDD linker 
  and the Doxygen run of the SDD, and the link hub also feeds the SRS builder
width: 100%
---
The tools which create the traceability links
```

1. A first Doxygen run over the sources writes a tag file. The tag file lists
   each design element, such as a function, a file or a group, with its file,
   its groups and its location in the SDD.

2. The link hub reads the tag file and the specification items. It maps each
   design element to items. An element whose name matches an interface item
   maps to that item. A Doxygen group maps to the design group item whose
   identifier names it. Any other element takes the items of its groups, or of
   the groups of its file. A source file without a group stops the build.

3. The SDD linker writes a header file. For each design element, the header
   holds a Doxygen block with the paragraph "Traceability" and the links to the
   documents of its items.

4. The Doxygen run of the SDD reads the sources and this header. Each page of
   the SDD therefore shows its paragraph "Traceability".

5. The SRS builder takes the location of each design element from the link hub.
   It adds the section "Software design" to an item with a design element. It
   adds the sections "Refined by", "Function implementation" and "Validation"
   from the links between the items.
