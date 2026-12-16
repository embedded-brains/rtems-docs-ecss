% SPDX-License-Identifier: CC-BY-SA-4.0

% Copyright (C) 2026 embedded brains GmbH & Co. KG

(ActionRequirements)=

# Action requirements

This chapter assumes you have read {ref}`SpecificationItems` and
{ref}`InterfaceItems`. It continues the `rtems_timer_create()` example from
{ref}`InterfaceItems` to build the matching *functional specification*: a
precise, testable statement of what the directive does for every possible
combination of inputs and system state.

## What is an action requirement?

An interface item (the previous chapter) says *what a function is*: its name,
parameters, and the shape of its return value. It does not yet say *what the
function does*. That is the job of an **action requirement**. Where the text it
produces ends up (Test Reports, the Software Requirements Specification, the
Software Unit and Integration Test Plan, the Software Validation Specification,
and generated C-file comments) is covered in
{ref}`where the generated text ends up <QualEngWhereTextAppears>`.

An action requirement models a directive as a small, semi-formal state
transition table. {ref}`ActionRequirementModel` explains the model, its
relation to EARS and its limits. {ref}`UnitVerification` explains how action
requirements reach the software units. In short:

- **Pre-conditions**: every input, and every piece of system state, that can
  affect the outcome. Each pre-condition has a name and a list of possible
  *states*.
- **A trigger action**: the C statement that calls the function under test.
- **Post-conditions**: every observable effect of the call. Each post-condition
  also has a name and a list of possible states.
- **A transition-map**: the rules that say, for each combination of
  pre-condition states, which state each post-condition ends up in.

This is not test code with extra paperwork attached. The pre-condition and
post-condition state *names* are also used to generate human-readable
requirement text (each state carries a `text` field written as a requirement:
"While ... " for pre-conditions, "The ... shall be ..." for post-conditions).
The transition-map is simultaneously the formal definition of the behavior
*and* the input that drives generated test code covering every reachable
combination. Get the pre-conditions and post-conditions right, and both the
prose specification and the test coverage follow from the same source.

An action requirement item lives in a `req/` directory that is a sibling of the
interface item's `if/` directory. For `rtems_timer_create()`
(`spec/rtems/timer/if/create.yml`), the action requirement goes into
`spec/rtems/timer/req/create.yml`, UID `/rtems/timer/req/create`.

```{figure} ../images/action-requirement-workflow.*
---
alt: Overview of an action requirement's properties and activities
width: 70%
---
Action requirement overview
```

## Before you start

You need the same local checkout as in {ref}`InterfaceItems`, plus the RTEMS
implementation sources (`cpukit/`) and the validation test suite sources
(`testsuites/validation/`) so that you can read the actual C implementation you
are specifying.

## Step 1: Scaffold the requirement

Every `req/*.yml` file has the same overall shape, so start from a minimal
skeleton rather than inventing the structure from scratch: one placeholder
pre-condition per parameter, and a placeholder `Status` post-condition already
listing the interface item's discrete return values. For `rtems_timer_create()`
(two parameters, `name` and `id`; four return values, `Ok` / `InvName` /
`InvAddr` / `TooMany`), the skeleton at `spec/rtems/timer/req/create.yml` looks
like this:

```{raw} latex
\begin{footnotesize}
```

```{code-block} yaml
---
linenos:
---
SPDX-License-Identifier: CC-BY-SA-4.0 OR BSD-2-Clause
copyrights:
- Copyright (C) <year> <your name or organization>
enabled-by: true
functional-type: action
links:
- role: interface-function
  uid: ../if/create
pre-conditions:
- name: Name
  states:
  - name: Valid
    test-code: |
      /* TODO */
    text: |
      /* TODO: While the name parameter is ... */
  test-epilogue: null
  test-prologue: null
- name: Id
  states:
  - name: Valid
    test-code: |
      /* TODO */
    text: |
      /* TODO: While the id parameter is ... */
  test-epilogue: null
  test-prologue: null
post-conditions:
- name: Status
  states:
  - name: Ok
    test-code: |
      /* TODO */
    text: |
      /* TODO */
  - name: InvName
    test-code: |
      /* TODO */
    text: |
      /* TODO */
  - name: InvAddr
    test-code: |
      /* TODO */
    text: |
      /* TODO */
  - name: TooMany
    test-code: |
      /* TODO */
    text: |
      /* TODO */
  test-epilogue: null
  test-prologue: null
rationale: null
references: []
requirement-type: functional
skip-reasons: {}
test-action: |
  /* TODO: call $${../if/create:/name}() */
test-brief: null
test-cleanup: null
test-context: []
test-context-support: null
test-description: null
test-header: null
test-includes:
- rtems.h
test-local-includes:
- tx-support.h
test-prepare: null
test-setup:
  brief: null
  code: null
  description: null
test-stop: null
test-support: null
test-target: testsuites/validation/tc-timer-create.c
test-teardown: null
text: $${.:text-template}
transition-map: []
type: requirement
```

```{raw} latex
\end{footnotesize}
```

Every attribute is present from the start, even where the value is only a
placeholder or `null` -- the schema requires them. `test-target` is the C test
source file that will hold the generated test code; it does not need to exist
yet. The one placeholder state per pre-condition and the one state per known
return value are not yet the real states -- those come from Steps 3 and 4
below. Everything from here on is about turning this skeleton into a correct
specification.

(ActionRequirementsStep2)=

## Step 2: Read the implementation

A directive's pre-conditions and post-conditions come from two sources. Get all
of them right. Full code coverage depends on it: a missing pre-condition or
post-condition state leaves part of the implementation untested. The
documentation gives a first, partial set of pre-conditions and post-conditions.
The implementation then completes that set.

Look at the header file, the generated documentation, or the interface item
before you open the implementation. The header file
`cpukit/include/rtems/rtems/timer.h` declares `rtems_timer_create()` as
follows, together with its Doxygen comment. See the
[RTEMS license](https://www.rtems.org/license/) for the terms that apply to it,
and to every other RTEMS source quoted in this section.

```{raw} latex
\begin{footnotesize}
```

```{code-block} c
---
linenos:
---
/**
 * @ingroup RTEMSAPIClassicTimer
 *
 * @brief Creates a timer.
 *
 * @param name is the object name of the timer.
 *
 * @param[out] id is the pointer to an ::rtems_id object.  When the directive
 *   call is successful, the identifier of the created timer will be stored in
 *   this object.
 *
 * This directive creates a timer which resides on the local node.  The timer
 * has the user-defined object name specified in ``name``.  The assigned object
 * identifier is returned in ``id``.  This identifier is used to access the
 * timer with other timer related directives.
 *
 * @retval ::RTEMS_SUCCESSFUL The requested operation was successful.
 *
 * @retval ::RTEMS_INVALID_NAME The ``name`` parameter was invalid.
 *
 * @retval ::RTEMS_INVALID_ADDRESS The ``id`` parameter was NULL.
 *
 * @retval ::RTEMS_TOO_MANY There was no inactive object available to create a
 *   timer.  The number of timers available to the application is configured
 *   through the @ref CONFIGURE_MAXIMUM_TIMERS application configuration
 *   option.
 *
 * @par Notes
 * @parblock
 * The processor used to maintain the timer is the processor of the calling
 * task at some point during the timer creation.
 *
 * For control and maintenance of the timer, RTEMS allocates a TMCB from the
 * local TMCB free pool and initializes it.
 * @endparblock
 *
 * @par Constraints
 * @parblock
 * The following constraints apply to this directive:
 *
 * - The directive may be called from within device driver initialization
 *   context.
 *
 * - The directive may be called from within task context.
 *
 * - The directive may obtain and release the object allocator mutex.  This may
 *   cause the calling task to be preempted.
 *
 * - The number of timers available to the application is configured through
 *   the @ref CONFIGURE_MAXIMUM_TIMERS application configuration option.
 *
 * - Where the object class corresponding to the directive is configured to use
 *   unlimited objects, the directive may allocate memory from the RTEMS
 *   Workspace.
 * @endparblock
 */
rtems_status_code rtems_timer_create( rtems_name name, rtems_id *id );
```

```{raw} latex
\end{footnotesize}
```

Do not guess at behavior from the interface item's prose alone. Read the actual
C implementation next, quoted below verbatim from
`cpukit/rtems/src/timercreate.c`:

```{raw} latex
\begin{footnotesize}
```

```{code-block} c
---
linenos:
---
rtems_status_code rtems_timer_create( rtems_name name, rtems_id *id )
{
  Timer_Control *the_timer;

  if ( !rtems_is_name_valid( name ) ) {
    return RTEMS_INVALID_NAME;
  }

  if ( !id ) {
    return RTEMS_INVALID_ADDRESS;
  }

  the_timer = _Timer_Allocate();

  if ( !the_timer ) {
    _Objects_Allocator_unlock();
    return RTEMS_TOO_MANY;
  }

  the_timer->the_class = TIMER_DORMANT;
  _Watchdog_Preinitialize( &the_timer->Ticker, _Per_CPU_Get_snapshot() );

  *id = _Objects_Open_u32( &_Timer_Information, &the_timer->Object, name );
  _Objects_Allocator_unlock();
  return RTEMS_SUCCESSFUL;
}
```

```{raw} latex
\end{footnotesize}
```

Four branches, checked in this order: an invalid `name`, a `NULL` `id`, no free
timer object available, and otherwise success. This is exactly the kind of
white-box inspection that determines your pre-conditions and post-conditions --
for a function this small, the implementation *is* the specification.

## Step 3: Derive the pre-conditions

Ask, for every parameter and every relevant piece of system state: what
distinct value domains change the outcome? Each parameter is a natural starting
point; add one pre-condition for each piece of environment state the
implementation actually branches on.

- **`Name`**: the implementation calls `rtems_is_name_valid()`. Two states:
  `Valid`, `Invalid`.
- **`Id`**: the implementation checks `id` for `NULL`. Two states: `Valid`,
  `Null`.
- **`Free`**: the implementation calls `_Timer_Allocate()`, which can fail if
  no inactive timer object remains. This is not one of the two parameters -- it
  is environment state the test has to arrange (by exhausting the object pool)
  -- but it is still a pre-condition, because it changes the outcome. Two
  states: `Yes`, `No`.

The pre-conditions below, and the post-conditions, trigger action, and
transition-map through the rest of this chapter, are quoted verbatim from
`spec/rtems/timer/req/create.yml`; see the
[RTEMS license](https://www.rtems.org/license/) for the terms that apply to
them.

```{raw} latex
\begin{footnotesize}
```

```{code-block} yaml
---
linenos:
---
pre-conditions:
- name: Name
  states:
  - name: Valid
    test-code: |
      ctx->name = NAME;
    text: |
      While the $${../if/create:/params[0]/name} parameter is valid.
  - name: Invalid
    test-code: |
      ctx->name = 0;
    text: |
      While the $${../if/create:/params[0]/name} parameter is invalid.
  test-epilogue: null
  test-prologue: null
- name: Id
  states:
  - name: Valid
    test-code: |
      ctx->id = &ctx->id_value;
    text: |
      While the $${../if/create:/params[1]/name} parameter references an object
      of type $${../../type/if/id:/name}.
  - name: 'Null'
    test-code: |
      ctx->id = NULL;
    text: |
      While the $${../if/create:/params[1]/name} parameter is
      $${/c/if/null:/name}.
  test-epilogue: null
  test-prologue: null
- name: Free
  states:
  - name: 'Yes'
    test-code: |
      /* Ensured by the test suite configuration */
    text: |
      While the system has at least one inactive timer object available.
  - name: 'No'
    test-code: |
      ctx->seized_objects = T_seize_objects( Create, NULL );
    text: |
      While the system has no inactive timer object available.
  test-epilogue: null
  test-prologue: null
```

```{raw} latex
\end{footnotesize}
```

Each state's `text` is phrased as a requirement using `While ...`, and its
`test-code` is the C snippet that arranges the system into that state before
the trigger action runs. Notice `'Null'` and `'Yes'`/`'No'` are quoted: they
would otherwise be interpreted as the YAML literals `null`/`true`/`false`.

Two YAML-authoring rules worth internalizing here, from the wider `req/*.yml`
convention:

- Pre-condition and post-condition names are `CamelCase`, never start with a
  digit, and are unique within the item.
- The set of states of one pre-condition must be pairwise disjoint -- a given
  system state must map to exactly one state of each pre-condition, never zero
  and never more than one.

Each state above sets one value in its `test-code`. Where a state needs a value
at each edge of a range, such as a size, see
{ref}`ActionRequirementsRepresentatives`.

````{admonition} Helper functions for the C code
The pre-condition `Free`, state `No`, needs every free timer object seized.
The call `T_seize_objects( Create, NULL )` above does this. It is declared in
`cpukit/include/rtems/test.h`.

The matching `test-cleanup` attribute must give every seized object back:

```{raw} latex
\begin{footnotesize}
```

```{code-block} c
---
linenos:
---
T_surrender_objects( &ctx->seized_objects, rtems_timer_delete );
```

```{raw} latex
\end{footnotesize}
```

`test-cleanup`, `test-setup`, `test-teardown`, `test-prepare`, and
`test-support` are described in the *Software Test Framework* chapter of the
@`/ref/rtems/eng:/cite-long`.

Do not repeat the same helper function in several `req/*.yml` files. Define
it once in a local C file instead. `spec/rtems/timer/req/create.yml` already
does this: its `test-local-includes` key references the shared
`tx-support.h`/`tx-support.c` pair.
````

## Step 4: Derive the post-conditions, and keep them separate

The naive approach is to write one post-condition, `Status`, with four states
(`Ok`, `InvName`, `InvAddr`, `TooMany`) and be done. But look again at what the
implementation actually does on the success path: it also *writes to* `*id`,
and it makes the newly created timer *identifiable by name* through
`rtems_timer_ident()`. These are two more independently observable effects, and
the object being findable-by-name/not is not automatically the same fact as
`IdObj` being set/not.

**The rule**: any set of effects that can vary independently of each other
across the pre-condition space must each be their own post-condition, with its
own states and its own row in the transition-map -- even if one `test-code`
block could conveniently check several of them at once. Do not write a
post-condition whose `text` reads like "the return status shall be X and the
identifier shall be set", bundling two effects into one sentence. That is a
strong warning sign: grep your own drafts for "and ... shall be" in a state's
`text` -- it usually means two effects got merged.

So `rtems_timer_create()` gets three post-conditions:

- **`Status`**: the return status. States: `Ok`, `InvName`, `InvAddr`,
  `TooMany`.
- **`Name`**: whether the object is now findable by name via
  `rtems_timer_ident()`. States: `Valid`, `Invalid`.
- **`IdObj`**: whether the object referenced by `id` was written. States:
  `Set`, `Nop` -- plus `N/A` when the `id` parameter itself is `NULL`, since
  there is then no object to talk about.

```{raw} latex
\begin{footnotesize}
```

```{code-block} yaml
---
linenos:
---
post-conditions:
- name: Status
  states:
  - name: Ok
    test-code: |
      T_rsc_success( ctx->status );
    text: |
      The return status of $${../if/create:/name} shall be
      $${../../status/if/successful:/name}.
  - name: InvName
    test-code: |
      T_rsc( ctx->status, RTEMS_INVALID_NAME );
    text: |
      The return status of $${../if/create:/name} shall be
      $${../../status/if/invalid-name:/name}.
  - name: InvAddr
    test-code: |
      T_rsc( ctx->status, RTEMS_INVALID_ADDRESS );
    text: |
      The return status of $${../if/create:/name} shall be
      $${../../status/if/invalid-address:/name}.
  - name: TooMany
    test-code: |
      T_rsc( ctx->status, RTEMS_TOO_MANY );
    text: |
      The return status of $${../if/create:/name} shall be
      $${../../status/if/too-many:/name}.
  test-epilogue: null
  test-prologue: null
- name: Name
  states:
  - name: Valid
    test-code: |
      id = 0;
      sc = rtems_timer_ident( NAME, &id );
      T_rsc_success( sc );
      T_eq_u32( id, ctx->id_value );
    text: |
      The unique object name shall identify the timer created by the
      $${../if/create:/name} call.
  - name: Invalid
    test-code: |
      sc = rtems_timer_ident( NAME, &id );
      T_rsc( sc, RTEMS_INVALID_NAME );
    text: |
      The unique object name shall not identify a timer.
  test-epilogue: null
  test-prologue: |
    rtems_status_code sc;
    rtems_id          id;
- name: IdObj
  states:
  - name: Set
    test-code: |
      T_eq_ptr( ctx->id, &ctx->id_value );
      T_ne_u32( ctx->id_value, INVALID_ID );
    text: |
      The value of the object referenced by the $${../if/create:/params[1]/name}
      parameter shall be set to the object identifier of the created timer
      after the return of the $${../if/create:/name} call.
  - name: Nop
    test-code: |
      T_eq_u32( ctx->id_value, INVALID_ID );
    text: |
      The object referenced by the $${../if/create:/params[1]/name} parameter
      shall not be modified by the $${../if/create:/name} call.
  test-epilogue: null
  test-prologue: null
```

```{raw} latex
\end{footnotesize}
```

Every post-condition state's `text` uses `The ... shall be ...`, the
requirement-language mirror of the pre-conditions' `While ...`.

### Post-condition ordering is not arbitrary

List post-conditions in this order:

1. The return status (`Status`, `Retval`, whatever your item calls it).
2. Error indications (`Errno`, if the directive sets it).
3. Output-related states, in the order of the parameters they correspond to.
4. Everything else.

There is one override: if, in the transition-map, one post-condition's logic
needs to look at another post-condition's *already-resolved* state (see
`then-specified-by` below), the referenced post-condition **must** be listed
first, even if that conflicts with the category order. A forward reference to a
not-yet-resolved post-condition cannot be evaluated. That is exactly why
`Status` is listed first here: both `Name` and `IdObj` branch on whether
`Status` resolved to `Ok`.

## Step 5: The trigger action

The trigger action is the one line of C that actually calls the function under
test:

```{raw} latex
\begin{footnotesize}
```

```{code-block} yaml
---
linenos:
---
test-action: |
  ctx->status = rtems_timer_create( ctx->name, ctx->id );
```

```{raw} latex
\end{footnotesize}
```

Everything the pre-conditions set up (`ctx->name`, `ctx->id`) feeds into this
one call, and everything the post-conditions check (`ctx->status`, the object
referenced by `ctx->id`, ...) is observed after it returns. The surrounding
`test-context`, `test-setup`, `test-cleanup`, and similar attributes hold the C
state needed to make this work and follow the project's C test framework
conventions -- treat them as plumbing you will pick up by reading existing
`req/*.yml` items and getting review feedback, rather than something this
chapter derives from first principles.

## Step 6: Write the transition-map

With three pre-conditions of two states each, there are eight reachable
combinations. The most literal way to specify the behavior is one row per
combination -- the same shape `specwareview` can render back to you:

```{raw} latex
\begin{footnotesize}
```

```{code-block} none
---
linenos:
---
| Entry | Descriptor | Name    | Id    | Free | Status  | Name    | IdObj |
| ----- | ---------- | ------- | ----- | ---- | ------- | ------- | ----- |
| 0     | 0          | Valid   | Valid | Yes  | Ok      | Valid   | Set   |
| 1     | 0          | Valid   | Valid | No   | TooMany | Invalid | Nop   |
| 2     | 0          | Valid   | Null  | Yes  | InvAddr | Invalid | N/A   |
| 3     | 0          | Valid   | Null  | No   | InvAddr | Invalid | N/A   |
| 4     | 0          | Invalid | Valid | Yes  | InvName | Invalid | Nop   |
| 5     | 0          | Invalid | Valid | No   | InvName | Invalid | Nop   |
| 6     | 0          | Invalid | Null  | Yes  | InvName | Invalid | N/A   |
| 7     | 0          | Invalid | Null  | No   | InvName | Invalid | N/A   |
```

```{raw} latex
\end{footnotesize}
```

```{admonition} What N/A means in the table
The post-condition `IdObj` is `N/A` whenever the pre-condition `Id` is
`Null`. No object exists in that case, so no requirement applies to `IdObj`.
Since no requirement applies, no test checks `IdObj` either. The generated
test therefore skips the check code for `IdObj` on every row where `N/A`
applies.
```

You could write this out as eight explicit transition-map descriptors, one per
row. Do not. The project's convention is a single, minimal, **redundancy-free**
descriptor using `if`/`then`/`else` logic instead, with `pre-conditions: all`
for every pre-condition (or an `applicable:` clause where a pre-condition
genuinely does not apply to every combination -- not needed here, since all
three pre-conditions apply to all eight combinations):

```{raw} latex
\begin{footnotesize}
```

```{code-block} yaml
---
linenos:
---
transition-map:
- enabled-by: true
  post-conditions:
    Status:
    - if:
        pre-conditions:
          Name: Invalid
      then: InvName
    - if:
        pre-conditions:
          Id: 'Null'
      then: InvAddr
    - if:
        pre-conditions:
          Free: 'No'
      then: TooMany
    - else: Ok
    Name:
    - if:
        post-conditions:
          Status: Ok
      then: Valid
    - else: Invalid
    IdObj:
    - if:
        pre-conditions:
          Id: 'Null'
      then: N/A
    - if:
        post-conditions:
          Status: Ok
      then: Set
    - else: Nop
  pre-conditions:
    Name: all
    Id: all
    Free: all
```

```{raw} latex
\end{footnotesize}
```

`Name` does not re-derive "was the name valid, was the id non-null, was there a
free object" -- it simply branches on whether `Status` already resolved to
`Ok`. Chaining off an already-resolved post-condition like this is the primary
technique for keeping a transition-map non-redundant, and it is exactly why
`Status` had to be listed first in Step 4.

`IdObj` cannot chain off `Status` alone: when `Id` is `Null` there is no object
for "was it written" to be about at all, regardless of what `Status` resolves
to, so that case has to be routed to `N/A` by checking `Id` directly, ahead of
the `Status`-chaining fallback. Only once `Id` is known not to be `Null` does
`IdObj` fall back to the same "did `Status` resolve to `Ok`" chain as `Name`.

If you are unsure how to derive this compact form directly, write the naive
one-row-per-combination version first, save it, then mechanically apply the
{ref}`optimization pass <ActionRequirementsOptimizationPass>` from the
reference section below, step by step, to turn it into the if/then/else form.
Two shapes cannot be folded into the single if/then/else descriptor this way,
and must stay their own separate descriptor instead: one using a skip reason
(whose `post-conditions` is a bare string, not a dictionary, so it cannot carry
`if`/`then` logic), and one gated by a build-conditional `enabled-by` other
than `true` (since `if`/`then` can only test pre-condition and post-condition
*values*, never build options).

(ActionRequirementsStep7)=

## Step 7: Render, format, and validate

Render the transition-map back into a table and check it against your intent.
For an overview of the `specwareview` and `specverify` tools used in this step,
see {ref}`ToolsSpecification`.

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

```{eval-rst}
.. table::
    :class: longtable
    :widths: 22,18,13,24,13,10

    +----------------+-------------+---------+-----------------+---------+-------+
    | Pre-Conditions                         | Post-Conditions                   |
    +----------------+-------------+---------+-----------------+---------+-------+
    | Name           | Id          | Free    | Status          | Name    | IdObj |
    +================+=============+=========+=================+=========+=======+
    | Valid          | Valid       | Yes     | Ok              | Valid   | Set   |
    +----------------+-------------+---------+-----------------+---------+-------+
    | Valid          | Valid       | No      | TooMany         | Invalid | Nop   |
    +----------------+-------------+---------+-----------------+---------+-------+
    | Valid          | Null        | Yes, No | InvAddr         | Invalid | N/A   |
    +----------------+-------------+---------+-----------------+---------+-------+
    | Invalid        | Valid       | Yes, No | InvName         | Invalid | Nop   |
    +----------------+-------------+---------+-----------------+---------+-------+
    | Invalid        | Null        | Yes, No | InvName         | Invalid | N/A   |
    +----------------+-------------+---------+-----------------+---------+-------+
```

This is the fully-resolved semantics of the compact `if`/`then`/`else`
descriptor, grouped back by outcome -- compare it row by row against the
eight-row table from Step 6 (or against your own understanding of the
implementation) before moving on. Notice that the `InvName` outcome needs two
rows, not one: `Id: Valid` and `Id: Null` both produce `InvName`/`Invalid` for
`Status`/`Name`, but they diverge on `IdObj` (`Nop` vs `N/A`), so they cannot
share a row. `--format=myst` is what produces this exact `{eval-rst}` block,
ready to paste straight into a MyST document; use `--format=commonmark` instead
when you want a plain Markdown table for a terminal, a commit message, or a
code review comment.

Now format and validate, exactly as for an interface item:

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
$ uv run specwareview
```

```{raw} latex
\end{footnotesize}
```

### The diff check: Formatting is not semantics

`specverify` only proves the item is *structurally* valid -- well-formed YAML,
resolvable links, no missing attributes. It does **not** prove that a rewrite
of the transition-map (by hand, or by the compaction script) still means the
same thing. For that, capture the rendered table before and after your edit and
diff them:

```{raw} latex
\begin{footnotesize}
```

```{code-block} none
---
linenos:
---
$ uv run specwareview --filter action-compact-table /rtems/timer/req/create > /tmp/before.txt
# ... edit the transition-map ...
$ uv run specverify --format-items --do-not-indent-lists \
    --clang-format-style=default:file:_clang-format \
    spec/rtems/timer/req/create.yml
$ uv run specwareview --filter action-compact-table /rtems/timer/req/create > /tmp/after.txt
$ diff /tmp/before.txt /tmp/after.txt
```

```{raw} latex
\end{footnotesize}
```

An empty diff is your evidence that the rewrite preserved the item's actual
meaning. This has caught real correctness mistakes that a passing `specverify`
did not -- treat it as mandatory whenever you reshape an existing
transition-map, not just when you write one from scratch.

(ActionRequirementsRepresentatives)=

## Cover the edges of a class with representatives

A specification often defines one outcome for a whole range of input values,
while the implementation takes a different path through parts of this range. An
error of the implementation shows where the path changes, so the test has to
reach each of these places. A pre-condition state can therefore run a list of
values instead of one value.

`rtems_timer_create()` has no numeric input, so this section invents a small
function, `copy()`. It is a simplified form of `memcpy()` of the C library and
behaves like it, so your attention stays on the test technique and not on the
example.

### Edges of `copy()`

`copy()` copies `n` bytes from the memory referenced by `src` to the memory
referenced by `dst`. Each positive size has the same outcome, so the
specification has one class of positive sizes.

The implementation splits this class. It copies words of four bytes where it
can, and single bytes otherwise:

```{raw} latex
\begin{footnotesize}
```

```{code-block} c
---
linenos:
emphasize-lines: 3,4,12
---
void copy( unsigned char *dst, const unsigned char *src, size_t n )
{
  if ( n >= 4 && (uintptr_t) src % 4 == 0 ) {
    while ( n >= 4 ) {
      copy_word( dst, src );
      dst += 4;
      src += 4;
      n -= 4;
    }
  }

  while ( n > 0 ) {
    *dst++ = *src++;
    --n;
  }
}
```

```{raw} latex
\end{footnotesize}
```

The highlighted lines compare the size. Line 3 selects the word loop for a size
of at least four, and line 4 copies words while at least four bytes remain.
Both draw an edge at four through the class of positive sizes, because the
sizes on its two sides take different paths. Line 12 copies the remaining bytes
while the size is greater than zero, so it marks the lower edge of the class.
The buffer which holds the source marks its upper edge. A fault in a path shows
only for a size which takes this path, so the test needs a size on each side
of each edge.

Line 3 shows a second fact. The word loop runs only if `src` is aligned to
four. Otherwise the byte loop copies all bytes. The alignment of `src` does not
change the outcome, but it decides which code runs.

A test with one value per state runs one path of the class only. A test with a
state for each edge runs all paths, but then the requirement names the edges of
one implementation, and the @`/glossary/transition-map:/term` repeats the same
outcome for each of these states. The
@`/glossary/pre-condition-state-representative:/plural` solve both problems.
The state stays a class of the specification, and the test runs a list of
values at its edges.

### Property, class and value

The previous subsection used three ideas: the size, the class of positive sizes
and the sizes at its edges. Each of them has its own place in the item:

```{table}
---
class: longtable
widths: 20,40,40
---
| Level          | Holds                                          | Example of `copy()`                                   |
| -------------- | ---------------------------------------------- | ----------------------------------------------------- |
| pre-condition  | one property of an input or of the environment | `N`, the size, and `SrcAlignment`, the start of `src` |
| state          | a class of this property                       | `N` `Positive`, `SrcAlignment` `Unaligned`            |
| representative | a value of the class, at its edges             | the sizes 1, 3, 4, 5 and the largest, the offsets 1 and 3 |
```

The text of a state describes the class, so the requirement does not name the
word size. The representatives name the values, so the test runs each edge
which the implementation has.

(ActionRequirementsMerge)=

### Merge boundary states into their class

An item which covers the edges with states has a state for each of them. The
following figure shows such an item for the size of `copy()` above the same
item with representatives:

```{figure} ../images/ar-representatives-merge.*
---
alt: The size states of copy with a state per edge and with representatives
width: 100%
---
A state for each edge against one class with representatives, not to scale
```

The dashed line marks the comparisons with four of the code above. With a
state for each edge, seven states cover the size. All states from `One` to
`Long` have the same outcome. They merge into the state `Positive`, and its five
representatives take the values at the edges. `Zero` stays a state, because a
size of zero copies no byte and so has an outcome of its own.

Apply four rules when you merge:

- Merge the states of one property which split one class at the edges of the
  implementation. The class becomes the state, and the edge values become its
  representatives.

- Do not merge two states because their outcomes are equal. `Aligned` and
  `Unaligned` of `copy()` have the same outcome, but they are different classes
  of the start address.

- Never remove an input property from the requirement. The outcome of `copy()`
  does not depend on the alignment, but `SrcAlignment` stays a pre-condition.
  Line 3 selects the loop by the start address, so the test has to set it.

- Let the implementation choose the edges and the representatives, but never
  the properties. The interface and the specification of the function define
  its properties.

A merge changes the transition-map on purpose, so the diff check of
{ref}`Step 7 <ActionRequirementsStep7>` is not empty afterwards. Instead, check
that the merged state has the transition-map entries of each state which it
replaces.

### Write the representatives

A pre-condition state lists its representatives in the attribute
`representatives`. Each entry has a `name` and a `test-code`. The state
`Positive` of `copy()` reads as follows:

```{raw} latex
\begin{footnotesize}
```

```{code-block} yaml
---
linenos:
---
- name: Positive
  representatives:
  - name: One
    test-code: |
      ctx->n = 1;
  - name: Three
    test-code: |
      ctx->n = 3;
  - name: Four
    test-code: |
      ctx->n = 4;
  - name: Five
    test-code: |
      ctx->n = 5;
  - name: Max
    test-code: |
      ctx->n = sizeof( ctx->src_buf ) - ctx->offset;
  test-code: null
  text: |
    While n is greater than zero.
```

```{raw} latex
\end{footnotesize}
```

The code of the representative runs first, and then the `test-code` of the
state runs. Each representative of `Positive` sets the size, and the state has
nothing to add, so its `test-code` is `null`. The code of `Max` follows from
the limit of the buffer, which
{ref}`a later subsection <ActionRequirementsInfeasible>` explains.

Where the representatives share code, put the shared code into the state. The
representatives of `Unaligned` set the offset of `src` in its buffer. The state
then sets `src` from the offset, which each representative needs:

```{raw} latex
\begin{footnotesize}
```

```{code-block} yaml
---
linenos:
---
- name: Unaligned
  representatives:
  - name: One
    test-code: |
      ctx->offset = 1;
  - name: Three
    test-code: |
      ctx->offset = 3;
  test-code: |
    ctx->src = &ctx->src_buf[ ctx->offset ];
  text: |
    While the source starts at an address which is not aligned to four.
```

```{raw} latex
\end{footnotesize}
```

Name a representative after its value or its position in the class, such as
`One`, `Four` or `Max`. The test log appends this name to the name of the
state, as in `PositiveMax`, so the name has to identify the value. The
generator rejects a pre-condition in which such a joined name equals the name
of another state or another joined name. Only a pre-condition state has
representatives. The generator rejects them on a state of a
@`/glossary/post-condition:/term`.

### Combination of the representatives

The transition-map does not change when a state gets representatives. Each
variant of the map runs once for each representative index, up to the largest
count of representatives among its states. A state with fewer representatives
repeats its last one. As a result, each representative runs at least once per
variant, and the number of runs grows with the largest list and not with the
product of the lists.

The variant of `copy()` with the states `Unaligned` and `Positive` shows a gap
of this rule. `Positive` has five representatives, so the variant runs five
times. `Unaligned` has two and repeats the offset 3 from index 1 on. The offset
1 therefore meets only the size 1, where line 3 selects the byte loop anyway.
Suppose that line 3 tests `( (uintptr_t) src & 2 ) == 0` and so misses the
offset 1. The word loop then reads from an unaligned address, which traps on
the SPARC GR740, but no run shows it. The implementation selects its loop from
the size and the offset together, so the test has to run their values
together.

The optional item attribute `representative-products` does this:

```{raw} latex
\begin{footnotesize}
```

```{code-block} yaml
---
linenos:
---
representative-products:
- - SrcAlignment
  - N
```

```{raw} latex
\end{footnotesize}
```

Each entry of the list is a group of at least two pre-conditions. A group acts
as one composite condition. Its representatives are all combinations of the
representatives of the current states of its pre-conditions, and the last
pre-condition of the group changes fastest. A pre-condition is in at most one
group. A state without representatives counts as one value. The variant
`Unaligned`, `Positive` therefore runs 2 times 5, or 10 combinations:

```{figure} ../images/ar-representatives-grid.*
---
alt: The runs of five sizes and two offsets without and with a product
width: 100%
---
Without the product, the offset 1 meets only the size 1
```

With the product, the run of the offset 1 and the size 4 traps on the
faulty test of line 3.

Use a product only where the implementation needs the values together, and
state the reason in the rationale. The cost of a product grows with the product
of its lists, here from five to ten runs.

(ActionRequirementsInfeasible)=

### Handle an infeasible representative

The buffer of the source holds 16 bytes. `Max` takes the largest size, which is
16 for an aligned source. The variant `Unaligned`, `Positive` runs `Max` with
an offset. For the offset 3, a size of 16 reaches three bytes beyond the
buffer, so the value is infeasible in this combination.

Where the class has another feasible value, take it. The largest size which
the buffer holds after the offset is still a value of the class `Positive`, so
the run still checks the requirement. The code of `Max` therefore takes 16
minus the offset, which is 15 and 13 for the two offsets. The pre-conditions
prepare in the order of the item, so `SrcAlignment` comes before `N`, and `Max`
reads the offset which `Unaligned` set.

Where the class has no feasible value in this combination, skip the run with
`$${.:skip}` in the code of the representative. If `Max` had no substitute
value, its code would read:

```{raw} latex
\begin{footnotesize}
```

```{code-block} yaml
---
linenos:
---
- name: Max
  test-code: |
    if ( ctx->offset != 0 ) {
      $${.:skip}
      ctx->n = 1;
    } else {
      ctx->n = sizeof( ctx->src_buf );
    }
```

```{raw} latex
\end{footnotesize}
```

The code after a skip still runs, so it has to leave the test context valid.
The skip only sets a flag. The rest of the code of the representative, the code
of the state and the prepare code of the following pre-conditions run as usual.
Only then does the test leave out the action and the checks of this run. Here
the size 1 keeps the copy within the buffer.

The skip affects this run only. The other representatives of the variant still
run. At the end of a test case run, the test checks that each representative of
a state ran at least once, if the state ran. A representative which skips in
every variant of its state therefore fails the test. With a skip without a
condition, `Max` reports this line:

```{raw} latex
\begin{footnotesize}
```

```{code-block} none
---
linenos:
---
F:*:0:RUN/NA/NA/NA:tc-copy-example.c:410:representative PositiveMax did not run
```

```{raw} latex
\end{footnotesize}
```

State each skip and each substitute value in the rationale.

### Pre-condition with one state

Each pre-condition so far has at least two states. A property can also be an
input of the function although no state can split it. The bytes which `copy()`
copies are such an input. The specification copies any byte value in the same
way, so the property has one class.

The item has the pre-condition `Content` with the one state `Any` and the
representatives `Zero` and `AllOnes`, which fill the source with the bytes
0x00 and 0xFF. The two values are the edges of the range of a byte. The state
text reads "While the source holds any bytes."

A pre-condition with one state is a valid dimension, so do not invent a second
state to split it.

### Explain the edges in the rationale

The state text names the class, so a reviewer cannot see from it why the test
takes its values. The rationale gives the reason for each edge. The rationale
of `copy()` reads:

> The implementation compares the size against zero and four. The Positive
> state takes the size one and the sizes one below, at and above four. It also
> takes the largest size which the source buffer holds after the offset of the
> source.
>
> The Unaligned state takes the offsets one and three, the least and the
> greatest offset to the preceding aligned address.
>
> The representative product of SrcAlignment and N runs each size with each
> offset. The implementation selects the word loop by the size and the offset
> together.

Name each comparison of the implementation which draws an edge, and the values
which you take at it. Name each representative product with the reason why the
implementation needs its values together.

### Find the failing representative in the test log

The scope of a test run names the current state of each pre-condition. For a
state with representatives, it appends the name of the representative to the
name of the state without a separator. The colon separates the fields of the
line, so it cannot separate the two names.

Suppose that line 12 of `copy()` reads `while ( n > 1 )`. The byte loop then
leaves the last byte uncopied. The run of the offset 1 and the size `Max`
reports this line, among others:

```{raw} latex
\begin{footnotesize}
```

```{code-block} none
---
linenos:
---
F:13:0:RUN/UnalignedOne/PositiveMax/AnyAllOnes:tc-copy-example.c:582:memcmp(ctx->dst, ctx->src, ctx->n) == 0
```

```{raw} latex
\end{footnotesize}
```

The line gives the test step, the processor, the scope, the source position
and the failed check. The scope `UnalignedOne/PositiveMax/AnyAllOnes` names
`SrcAlignment` `Unaligned` with its representative `One`, `N` `Positive` with
its representative `Max` and `Content` `Any` with its representative
`AllOnes`. You can therefore reproduce the failure without a search through the
representatives.

### Relation to `memcpy()`

`copy()` follows `memcpy()` of the pre-qualified library in
`cpukit/libc/string/memcpy.c`. The real implementation differs in three points:

- It works with the size of type `long` instead of four bytes.

- It copies blocks of four words in a loop of its own before it copies single
  words.

- It runs the word loops only if both `dest` and `src` are aligned.

Each point adds edges or a property. The action requirement of `memcpy()` is
`spec/c/string/req/memcpy.yml` in the RTEMS sources, and its test is
`testsuites/validation/tc-string-memcpy.c`.

### Limits of the generator

The generator rejects an item which exceeds one of these limits:

```{table}
---
class: longtable
widths: 60,40
---
| Quantity                                            | Limit |
| --------------------------------------------------- | ----- |
| characters of the scope of a test run               | 128   |
| representatives of one state                        | 1024  |
| combinations of one representative product         | 1024  |
```

{ref}`SpecTypeActionRequirementState`,
{ref}`SpecTypeActionRequirementRepresentative` and
{ref}`SpecTypeActionRequirementItemType` define the attributes
`representatives` and `representative-products`.

(ActionRequirementsDeviceDriver)=

## Specify a device driver

A device driver is usually a state machine. The device keeps its state in its
registers and its buffers, and the driver keeps a part of it in its own data.
Each function of the driver is an event of this state machine. Its outcome
depends on the current state and on its arguments, and it moves the device to
the next state. This is the structure of an action requirement. The states of
the device become pre-condition states, the function becomes the trigger
action, and the next state becomes a post-condition. Action requirements are
therefore a perfect match for device drivers.

This section invents a small device, so that the steps stay free of the details
of a real one. It shows how you derive the action requirement from the state
machine and how the test puts the device into each state.

### A UART with a transmit FIFO

The device is a @`/glossary/uart:/term` with a transmit
@`/glossary/fifo:/term` of four characters. The driver writes a character to
the register `DATA`, and the device appends it to the FIFO. The shift register
takes the oldest character from the FIFO and sends it on the transmit line. The
flag `TXFULL` of the register `STATUS` tells the driver that the FIFO has no
free place.

```{figure} ../images/ar-uart-device.*
---
alt: The driver writes DATA and reads STATUS, the FIFO feeds the shift register
width: 100%
---
The UART with a transmit FIFO which holds two characters
```

The driver provides `uart_write()`. It does not block. It writes characters
until either all `n` characters are in the FIFO or the FIFO is full, and it
returns the count of written characters through `written`:

```{raw} latex
\begin{footnotesize}
```

```{code-block} c
---
linenos:
emphasize-lines: 8,13
---
uart_status uart_write(
  uart_device *dev, const char *buf, size_t n, size_t *written )
{
  size_t i;

  *written = 0;

  if ( !dev->is_open ) {
    return UART_NOT_OPEN;
  }

  for ( i = 0; i < n; ++i ) {
    if ( ( uart_read_status( dev->regs ) & UART_STATUS_TXFULL ) != 0 ) {
      break;
    }

    uart_write_data( dev->regs, (unsigned char) buf[ i ] );
  }

  *written = i;
  return UART_OK;
}
```

```{raw} latex
\end{footnotesize}
```

Line 8 depends on the state of the driver, and line 13 depends on the state of
the device. The fill level of the FIFO and the count `n` together decide how
many characters the call writes. The free space of the FIFO is its depth minus
its fill level.

### Derive the requirement from the state machine

Draw the state machine before you write the item. The following figure shows
the states of the device which `uart_write()` can see. The solid edges are
calls of `uart_write()`. The dashed edges belong to other functions and to the
transmitter, so this requirement does not cover them:

```{figure} ../images/ar-uart-states.*
---
alt: The states Closed, Empty, Partial and Full of the UART
width: 100%
---
The state machine of the UART as `uart_write()` sees it
```

The nodes of the diagram become the states of the pre-condition `State`. The
conditions on `n` in the labels of the solid edges become the states of the
pre-condition `Count`: `Zero` for a count of zero, `BelowFree` for a positive
count below the free space and `AtLeastFree` for a count of at least the free
space. The specification has one outcome for each of these classes. The code
takes a different path on the two sides of a count equal to the free space, so
`AtLeastFree` runs this edge through the representatives `Equal` and `Above`,
see {ref}`ActionRequirementsMerge`. The post-condition `Fifo` states the fill
level after the call. Its state `Unchanged` stands for the self-loops with a
count of zero. The post-conditions `Status` and `Written` record the return
value and the count of written characters.

The following figure shows the transition map as a grid. Each cell is an edge
of the state machine:

```{figure} ../images/ar-uart-map.*
---
alt: The transition map of uart_write as a grid of State against Count
width: 90%
---
The transition map of `uart_write()`
```

Two properties of the grid reappear in the item. The row `Closed` has one
outcome, because the driver returns before it reads the device. The cell of a
full FIFO with a count below the free space cannot occur, because the free
space is zero. It gets a skip reason, see {ref}`ActionRequirementsSkipVsNA`.
All other cells follow from three rules, so one descriptor with
`if`/`then`/`else` holds them, and a second descriptor holds the skip reason.
The pre-conditions and the transition map read as follows:

```{raw} latex
\begin{footnotesize}
```

```{code-block} yaml
---
linenos:
---
pre-conditions:
- name: State
  states:
  - name: Closed
    test-code: |
      ctx->device.is_open = false;
      ctx->model.level = 0;
    text: |
      While the device is closed.
  - name: Empty
    test-code: |
      ctx->device.is_open = true;
      ctx->model.level = 0;
    text: |
      While the device is open, while the transmit FIFO is empty.
  - name: Partial
    test-code: |
      ctx->device.is_open = true;
      ctx->model.level = UART_FIFO_DEPTH / 2;
    text: |
      While the device is open, while the transmit FIFO is neither empty nor
      full.
  - name: Full
    test-code: |
      ctx->device.is_open = true;
      ctx->model.level = UART_FIFO_DEPTH;
    text: |
      While the device is open, while the transmit FIFO is full.
  test-epilogue: null
  test-prologue: null
- name: Count
  states:
  - name: Zero
    test-code: |
      ctx->n = 0;
    text: |
      While the `n` parameter is zero.
  - name: BelowFree
    test-code: |
      ctx->n = UART_FIFO_DEPTH - ctx->model.level - 1;
    text: |
      While the `n` parameter is greater than zero and less than the free
      space of the transmit FIFO.
  - name: AtLeastFree
    representatives:
    - name: Equal
      test-code: |
        ctx->n = UART_FIFO_DEPTH - ctx->model.level;
    - name: Above
      test-code: |
        ctx->n = UART_FIFO_DEPTH - ctx->model.level + 1;
    text: |
      While the `n` parameter is greater than or equal to the free space of
      the transmit FIFO.
  test-epilogue: null
  test-prologue: null
skip-reasons:
  NoFreeSpace: |
    A full transmit FIFO has no free space, so no positive count is less than
    the free space.
transition-map:
- enabled-by: true
  post-conditions:
    Status:
    - if:
        pre-conditions:
          State: Closed
      then: NotOpen
    - else: Ok
    Written:
    - if:
      - post-conditions:
          Status: NotOpen
      - pre-conditions:
          Count: Zero
      then: Zero
    - if:
        pre-conditions:
          Count: BelowFree
      then: Count
    - else: Free
    Fifo:
    - if:
      - post-conditions:
          Status: NotOpen
      - pre-conditions:
          Count: Zero
      then: Unchanged
    - if:
        pre-conditions:
          Count: BelowFree
      then: Partial
    - else: Full
  pre-conditions:
    State: all
    Count: all
- enabled-by: true
  post-conditions: NoFreeSpace
  pre-conditions:
    State:
    - Full
    Count:
    - BelowFree
```

```{raw} latex
\end{footnotesize}
```

### Control the device from the test

A test of a driver has a problem which a test of a kernel directive does not
have. The pre-condition states live in the hardware, and the real transmitter
empties the FIFO while the test prepares the next state. The test therefore
replaces the device with a register model. A register model is test code which
behaves like the registers of the device. The driver reads and writes its
registers only through `uart_read_status()` and `uart_write_data()`, and the
test build links the model in their place. These two functions are therefore
external functions, and the test of the driver does not run their real code.
They need a test of their own on the target. `register_model_of()` returns the
model of a register block. The model keeps the fill level of the FIFO in the
test context and never transmits a character. The FIFO
therefore changes only through the trigger action:

```{raw} latex
\begin{footnotesize}
```

```{code-block} c
---
linenos:
---
uint32_t uart_read_status( uart_regs *regs )
{
  register_model *model = register_model_of( regs );

  return model->level == UART_FIFO_DEPTH ? UART_STATUS_TXFULL : 0;
}

void uart_write_data( uart_regs *regs, unsigned char c )
{
  register_model *model = register_model_of( regs );

  T_quiet_lt_sz( model->level, UART_FIFO_DEPTH );
  model->fifo[ model->level ] = c;
  ++model->level;
}
```

```{raw} latex
\end{footnotesize}
```

The model goes into `test-support`, and its state is a member of the test
context. The pre-condition `State` sets the fill level, as shown above. Each
state sets it, also `Closed`, so that no run depends on the level which the
previous run left behind. The pre-condition `Count` reads this level and sets
the count next to an edge of the free space, as shown above. The `test-action`
stores the fill level and then calls the driver. The post-conditions `Written`
and `Fifo` compare the level after the call with this level. `Fifo` also checks
that the new places of the FIFO hold the first characters of the buffer in
their order:

```{raw} latex
\begin{footnotesize}
```

```{code-block} yaml
---
linenos:
---
test-action: |
  ctx->level_before = ctx->model.level;
  ctx->status = uart_write(
    &ctx->device, ctx->buf, ctx->n, &ctx->written );
```

```{raw} latex
\end{footnotesize}
```

The model makes each state of the grid reachable, also the full FIFO, which
the real device leaves as soon as it transmits a character. In this way the
generated test runs every edge of the state machine of the driver.

The model also sets the limit of the requirement. The transmitter of the model
never removes a character during the call, so the post-condition `Written`
states the free space at the start of the call. A real transmitter can remove
a character while the driver writes, and the driver then writes more
characters. If your requirement covers this case, add a pre-condition for the
characters which the transmitter removes during the call. The model then
removes them when the driver reads the register `STATUS`. Never leave the
case to the hardware, because then the requirement claims an outcome which the
test never checks.

## Reference: The transition-map grammar

This section is a complete reference for the `pre-conditions` and
`post-conditions` blocks inside a `transition-map` descriptor. The
`rtems_timer_create()` example above only needed a fraction of this grammar;
you will need the rest as soon as a function has dependent parameters,
infeasible combinations, or effects that only apply on some paths.

### Restricting which pre-condition combinations a descriptor covers

Each entry under a descriptor's `pre-conditions` key is either the literal
`all` (every state of that pre-condition is feasible here), or a dictionary
with one key, `applicable` or `not-applicable`, whose value is a *pre-condition
state set expression* built from:

- `pre-conditions`: a dictionary of pre-condition name to state name (or a list
  of state names) -- the leaf test.
- `and`: a list of expressions, all of which must hold.
- A bare list anywhere an expression is expected means implicit `or`. This is
  the idiomatic way to combine alternative pre-condition tuples in this
  codebase -- prefer it over spelling out an explicit `or:` key.

For example, a pre-condition `Index` that is only meaningful for certain
combinations of two other pre-conditions might read:

```{raw} latex
\begin{footnotesize}
```

```{code-block} yaml
---
linenos:
---
Index:
  applicable:
  - pre-conditions:
      API: Valid
      Class: ValidMaybeObjects
      Node: Valid
  - pre-conditions:
      Index:
      - Zero
      - Invalid
```

```{raw} latex
\end{footnotesize}
```

`skip` uses the same grammar, under a `condition` key, paired with a `reason`
naming an entry in the item's `skip-reasons` dictionary -- see
{ref}`ActionRequirementsSkipVsNA` below for when to reach for it.

### Deciding each post-condition's state: `if` / `then` / `else` / `specified-by`

Each post-condition is a list of expressions evaluated top to bottom; the first
one whose `if` is true (or which has no `if` at all) wins:

- `if` + `then`: if the condition holds, the state is the literal named by
  `then`.
- `if` + `then-specified-by`: same, but the state is *copied* from the current
  state of the named pre-condition or post-condition, instead of a fixed
  literal.
- `else`: the unconditional fallback, used as the last entry after one or more
  `if` entries.
- `specified-by` on its own (no `if`/`else` at all): an unconditional copy of
  another pre-condition's or post-condition's state, used whenever the
  correspondence holds across the transition's *entire* feasible domain.

The `if` expression's leaf test can check either a `pre-conditions` state (as
above) or a `post-conditions` state -- but only a post-condition **listed
earlier** in the item's top-level `post-conditions:` list, since it must
already be resolved. `and:` combines a `pre-conditions` leaf with a
`post-conditions` leaf in a single expression, for example:

```{raw} latex
\begin{footnotesize}
```

```{code-block} yaml
---
linenos:
---
Owner:
- if:
    and:
    - pre-conditions:
        Count: Zero
    - post-conditions:
        Status: Ok
  then: Caller
- if:
    post-conditions:
      Status: Ok
  then: 'No'
- else: N/A
```

```{raw} latex
\end{footnotesize}
```

`or:` and `not:` also exist in the schema, but no item in this project actually
uses them -- the bare-list-is-`or` shorthand already covers every real case.
Reach for them only if a bare list genuinely cannot express what you need.

### A synthetic worked example combining all four techniques

```{raw} latex
\begin{footnotesize}
```

```{code-block} yaml
---
linenos:
---
- enabled-by: true
  pre-conditions:
    PreCondA: all
    PreCondB: all
    PreCondC:
      applicable:
        pre-conditions:
          PreCondA: StateU
  post-conditions:
    PostCondA:
    - if:
        pre-conditions:
          PreCondA: StateU
      then: StateU
    - if:
      - pre-conditions:
          PreCondA: StateV
          PreCondB: StateV
      - pre-conditions:
          PreCondA: StateV
          PreCondB: StateW
      then: StateV
    - else: StateW
    PostCondB:
    - specified-by: PreCondB
    PostCondC:
    - if:
        post-conditions:
          PostCondA: StateU
      then-specified-by: PreCondC
    - else: N/A
    PostCondD:
    - if:
        and:
        - pre-conditions:
            PreCondB: StateX
        - post-conditions:
            PostCondA: StateV
      then: Special
    - else: N/A
```

```{raw} latex
\end{footnotesize}
```

Reading it: `PostCondA` uses a plain `if`/`then`, then merges two different
pre-condition tuples that both yield `StateV` into one `if` (a bare list), then
falls back to `else`. `PostCondB` is an unconditional copy of `PreCondB`.
`PostCondC` chains off `PostCondA`'s already-resolved state and copies its
value from `PreCondC` when applicable, `N/A` otherwise. `PostCondD` combines a
pre-condition leaf and a post-condition leaf with `and:`. Note the ordering:
`PostCondA` is listed before `PostCondC` and `PostCondD`, because both of the
latter chain off it -- required by the dependency rule, not a stylistic choice.

(ActionRequirementsSkipVsNA)=

### Skip-reasons, `N/A`, and `Nop` are three different things

These are easy to blur together; they mean three distinct things:

- **Skip reason**: the pre-condition combination is **logically impossible** --
  it cannot occur in reality. For example, a size parameter cannot be positive
  if the pointer it describes is `NULL`. Define a descriptive entry in
  `skip-reasons`, then add a separate transition-map descriptor whose
  `pre-conditions` targets exactly the infeasible combination and whose
  `post-conditions` is the skip reason's name as a bare string (not a
  dictionary). Never use `N/A` for this case.
- **`N/A` (not applicable)**: the combination is feasible, but this *particular
  post-condition* has nothing to say about it -- typically because the object
  the post-condition describes does not exist on this path. `IdObj` above is
  the example: when `Id` is `Null`, nothing was written anywhere, so "was the
  object referenced by `id` modified" is not merely `Nop`, it is structurally
  undefined: `N/A`.
- **`Nop`**: the post-condition is still meaningful and was actively evaluated
  -- it just observed "no operation happened" as its answer (for example, an
  output buffer was not modified because a size parameter was `0`). This is a
  real state with a real state definition, not `N/A`.

Getting `N/A` and `Nop` swapped is the single most common transition-map
mistake: ask yourself "does this post-condition's concept even make sense on
this path" (→ `N/A`) versus "does it make sense, and the answer happens to be
'nothing changed'" (→ `Nop`).

A @`/glossary/skip-reason:/term` removes a combination of states from the
transition-map. In contrast, `$${.:skip}` in the code of a representative
removes one run of one value, and the combination of states stays in the map.
See {ref}`ActionRequirementsRepresentatives` for this case.

### Never merge independently-varying effects

This was already applied in Step 4 above, but it deserves restating as a
standalone rule, because it is easy to violate by accident once a directive has
more than two effects: any set of effects that can vary independently of each
other across the pre-condition space (the return status, `errno`, an output
parameter's value, an object's internal state, a resource count, which of
several callbacks fired, ...) must each be modeled as their own post-condition.
Two effects are independent the moment there exists at least one feasible
pre-condition combination where one of them takes a state the other does not
mirror. A merged post-condition still compiles, still passes its test, and
still silently throws away requirement granularity a careful author would have
written -- it just cannot be reordered, chained off, or independently reasoned
about afterwards.

(ActionRequirementsOptimizationPass)=

### Optimization pass

Once your transition-map covers every combination correctly, run this
checklist, in this order (each step can expose a new opportunity for the next
one):

1. **Flatten trivial `if`/`else`.** If an `if` branch and the trailing `else`
   resolve to the same state, drop the `if` entirely and write the state as a
   bare literal.
2. **Prefer `specified-by`.** If a post-condition's state always equals a
   pre-condition's (or another post-condition's) state across the whole
   feasible domain, replace the entire chain with a single
   `[{specified-by: X}]`.
3. **Chain off already-resolved post-conditions.** Before re-deriving a
   distinction from `pre-conditions`, check whether an earlier post-condition
   already resolved it -- branch on `post-conditions:` instead of repeating the
   logic (this is exactly what `Name` does by branching on `Status` in the
   running example; `IdObj` does the same for its `Set`/`Nop` split, once its
   own `Id: Null → N/A` case has been ruled out first).
4. **Merge same-pre-condition branches.** If two `if` branches differ only in
   one pre-condition's states and produce the same outcome, combine those
   states into a list under that one key.
5. **Merge cross-tuple branches.** If different pre-condition combinations
   produce the same outcome, combine them with a bare list under `if` (implicit
   `or`), as `PostCondA`'s second branch does in the synthetic example above.

The pass merges branches of the transition-map. It never merges two states of a
pre-condition because their outcomes are equal. A state is a class of its
property, and only the rules of {ref}`ActionRequirementsMerge` merge states.

## Checklist

Before you consider an action requirement finished:

- [ ] Read the actual C implementation; did not derive behavior from the
  interface item's prose alone.
- [ ] Every pre-condition's states are pairwise disjoint, `CamelCase`, and
  quoted where YAML would otherwise misinterpret them (`'Null'`, `'Yes'`,
  `'No'`).
- [ ] No post-condition bundles two independently-varying effects into one
  state's `text`.
- [ ] Post-conditions are ordered: status/return value, then error indication,
  then outputs in parameter order, then everything else -- except where a
  dependency forces an earlier position.
- [ ] The transition-map is a single, minimal descriptor per `enabled-by`
  variant, using `if`/`then`/`else`/`specified-by` rather than one row per
  combination.
- [ ] `N/A` is used only where a post-condition's concept does not apply on a
  feasible path, `Nop` for a meaningful "nothing happened" outcome, and a skip
  reason for logically impossible pre-condition combinations.
- [ ] Each state is a class of its property. No two states of one property
  split one class at a boundary of the implementation.
- [ ] Each input property of the function is a pre-condition, also where its
  states have equal outcomes.
- [ ] The representatives of a state cover each edge of its class which the
  implementation has, and the rationale gives the reason for each edge.
- [ ] A representative product groups only pre-conditions whose values the
  implementation needs together, and the rationale states the reason.
- [ ] A representative which is infeasible in a combination takes another value
  of its class or skips with `$${.:skip}`. The code sets a valid value also on
  the path of the skip. Each representative still runs in some variant, and the
  rationale states each skip.
- [ ] A delegation to a lower layer is stated once, either by a delegation
  requirement with a test case of its own or by a post-condition state of the
  action requirement of the directive. A delegation requirement has a
  where-list which names each input of the item of the lower layer. A
  post-condition state states a delegation only where the pre-conditions select
  the where-list.
- [ ] An input which the directive and the lower layer both read is a
  pre-condition of both.
- [ ] A result of the lower layer to which the directive reacts is a
  pre-condition of the directive, with one state for each result. The
  post-conditions of the directive state the status which it returns.
- [ ] `specwareview --filter action-compact-table` was captured before and
  after any transition-map rewrite, and the diff is empty. After a merge of
  states, the merged state has the entries of each state which it replaces.
- [ ] The format command of {ref}`Step 7 <ActionRequirementsStep7>`,
  `specverify spec`, and `specwareview` all ran clean.

With both the interface item and its action requirement in place, linked
together and validated, you have produced the complete functional specification
for the directive: the ICD content from {ref}`InterfaceItems`, and the SRS
content from this chapter.

(ActionRequirementsReuse)=

## Reuse a test from another item

This is an advanced topic. This section shows how to call an existing test from
a new item.

RTEMS implements many mechanisms once, in its SuperCore. A directive is often a
thin wrapper around a SuperCore object, for example a SuperCore mutex, a
SuperCore semaphore, or a SuperCore thread queue. An action requirement for
such an object usually already exists.

A new test for a directive that is based on such a SuperCore object can simply
reuse the existing action requirement's test. There is no need to define the
requirement and implement the test again, especially as these SuperCore tests
are often complex.

A directive which leaves a behaviour to such an object delegates it, and a
@`/glossary/delegation-requirement:/term` states the delegation, see
{ref}`DelegationRequirement`. The validation of a delegation takes one of two
forms. By default, a test case of its own calls the test of the lower item once
for each delegation. In the second form, a post-condition state of an action
requirement calls it. This section shows the mechanics of both forms. The rule
which decides between them is in {ref}`UnitVerificationTests`.

### An example across three layers

The following example spans the SuperCore, the Classic API, and the newlib API.

```{figure} ../images/spec-item-test-reuse.*
---
alt: Five items across three layers, linked by test-run and other roles
width: 70%
---
Reuse across the SuperCore, the Classic API, and the newlib API
```

The table below lists every file in the example.

```{eval-rst}
.. table::
    :class: longtable
    :widths: 29,16,41,14

    +----------------------------------------+-----------------------+---------------------------------------------------------+---------------------+
    | File                                   | Type                  | Role in the example                                     | Generated test file |
    +========================================+=======================+=========================================================+=====================+
    | score/tq/req/surrender.yml             | requirement, action   | SuperCore thread queue behaviour, reused below          | tr-tq-surrender.c   |
    +----------------------------------------+-----------------------+---------------------------------------------------------+---------------------+
    | score/sem/req/surrender.yml            | requirement, action   | SuperCore semaphore behaviour, reuses the thread queue  | tr-sem-surrender.c  |
    |                                        |                       | test                                                    |                     |
    +----------------------------------------+-----------------------+---------------------------------------------------------+---------------------+
    | rtems/sem/req/release.yml              | requirement, action   | Classic API directive, reuses the semaphore test        | tc-sem-release.c    |
    +----------------------------------------+-----------------------+---------------------------------------------------------+---------------------+
    | newlib/req/sys-lock-semaphore-post.yml | requirement, function | Newlib API directive, no test of its own                | none                |
    +----------------------------------------+-----------------------+---------------------------------------------------------+---------------------+
    | newlib/val/sys-lock.yml                | test-case             | Validates the newlib directive, reuses the semaphore    | tc-sys-lock.c       |
    |                                        |                       | test                                                    |                     |
    +----------------------------------------+-----------------------+---------------------------------------------------------+---------------------+
```

`score/tq/req/surrender` specifies the dequeue and unblock behaviour of a
SuperCore thread queue. `score/sem/req/surrender` specifies the count and
status behaviour of a SuperCore semaphore. It reuses the thread queue test for
the dequeue behaviour.

Two directives reuse the test of `score/sem/req/surrender` in turn.
`rtems/sem/req/release` covers the Classic API directive
`rtems_semaphore_release()`. `newlib/req/sys-lock-semaphore-post` covers the
newlib directive `_Semaphore_Post()`. Its validation test is in
`newlib/val/sys-lock`.

### Invoke another item's test

The item `newlib/req/sys-lock-semaphore-post` contains only the requirement
text. The following excerpt is from the real item. See the
[RTEMS license](https://www.rtems.org/license/) for the terms that apply to it,
and to every other RTEMS source quoted in this section.

```{raw} latex
\begin{footnotesize}
```

```{code-block} yaml
---
linenos:
---
links:
- role: interface-function
  uid: ../if/sys-lock-semaphore-post
- role: function-implementation
  uid: /score/sem/req/surrender
- role: requirement-refinement
  uid: sys-lock-semaphore
# ...
text: |
  The $${../if/sys-lock-semaphore-post:/name} directive shall surrender the
  semaphore as specified by $${/score/sem/req/surrender:/spec} where the semaphore
  is a $${/glossary/countingmodulosemaphore:/term} and the thread queue of the
  semaphore uses the priority discipline.
```

```{raw} latex
\end{footnotesize}
```

The `function-implementation` link points at the SuperCore item whose behaviour
the newlib directive shares. The `:spec` path in the `text` attribute returns
the full rendered requirement text of that item, so the requirement text above
avoids repetition.

Every requirement must have a test that validates it. For the requirement-only
item `newlib/req/sys-lock-semaphore-post`, that test is a check in
`newlib/val/sys-lock`, a specification item of type `test-case`. One of its
checks validates the directive:

```{raw} latex
\begin{footnotesize}
```

```{code-block} yaml
---
linenos:
---
- brief: |
    Validate the $${../if/sys-lock-semaphore-post:/name} directive.
  code: |
    ctx->tq_sem_ctx.base.surrender = SemaphorePost;
    ctx->tq_sem_ctx.base.wait = TQ_WAIT_FOREVER;
    ctx->tq_sem_ctx.variant = TQ_SEM_COUNTING_MODULO;
    SemaphoreSetCount( &ctx->tq_sem_ctx, 1 );
    $${/score/sem/req/surrender:/test-run}( &ctx->tq_sem_ctx );
  links:
  - role: validation
    uid: ../req/sys-lock-semaphore-post
```

```{raw} latex
\end{footnotesize}
```

The `role: validation` link marks this check as the test for
`newlib/req/sys-lock-semaphore-post`. The check's own `code` sets up a
`TQSemContext` for a counting modulo semaphore, and calls
`$${/score/sem/req/surrender:/test-run}( &ctx->tq_sem_ctx )`. The call runs the
whole SuperCore test. That test calls `_Semaphore_Post()` through a function
pointer stored in `TQSemContext`.

The substitution `$${<uid>:/test-run}( <args> )` calls an action requirement's
generated test function. This function exists only for an item whose
`test-header` attribute is not null. Such an item does not generate a
standalone test. It generates a test meant for other tests to call, together
with a C header file named by the `target` attribute. The `run-params`
attribute lists the parameters of the generated function. The relevant part of
`score/sem/req/surrender`:

```{raw} latex
\begin{footnotesize}
```

```{code-block} yaml
---
linenos:
---
test-header:
  run-params:
  - description: |
      is the thread queue context.
    dir: inout
    name: tq_ctx
    specifier: TQSemContext *$${.:name}
  target: testsuites/validation/tr-sem-surrender.h
```

```{raw} latex
\end{footnotesize}
```

The generated function takes one parameter, `tq_ctx`, of type `TQSemContext *`.
This is why the check above prepares a `TQSemContext` before it calls
`$${<uid>:/test-run}`.

### Write a delegation requirement

The item `newlib/req/sys-lock-semaphore-post` of the previous section is a
delegation requirement with a single delegation. Its where-list names two
inputs of the lower layer, the semaphore variant and the discipline of the
thread queue. `_Semaphore_Post()` has no parameter for them, so each clause
names a fixed value. A where-clause therefore states either a value which the
directive takes from its caller or a value which the directive fixes. To write
a delegation requirement with a test case of its own, follow these steps. The
example is `rtems/task/req/create-thread-initialize`, which delegates the
thread initialization of `rtems_task_create()` to
`score/thread/req/initialize`.

1. List the inputs of the item of the lower layer. An input is a value which
   passes between the test runner and its caller. Either the caller sets it in
   the run parameters before the call, or a handler of the caller receives it
   from the runner and passes it to the directive. For
   `score/thread/req/initialize`, the create handler receives a request with
   the name, the priority and the other thread attributes, and it calls the
   directive with them. A pre-condition which the runner prepares on its own,
   such as `FPContext` or `CreateExt`, is no input, because the directive does
   not form it.

2. Create a requirement item with `functional-type: function`. Link the
   interface of the directive with the role `interface-function` and the item
   of the lower layer with the role `function-implementation`.

3. Write the text. Name the behaviour, add `as specified by $${<uid>:/spec}`,
   and add one "where" clause for each input. A clause which you cannot write
   shows an input which the directive does not control. In that case, check
   whether the directive needs an action requirement of its own for it.

   ```{raw} latex
   \begin{footnotesize}
   ```

   ```{code-block} yaml
   ---
   linenos:
   ---
   links:
   - role: interface-function
     uid: ../if/create
   - role: function-implementation
     uid: /score/thread/req/initialize
   # ...
   text: |
     The $${../if/create:/name} directive shall initialize the thread of the
     task as specified by $${/score/thread/req/initialize:/spec} where the
     $${../if/create:/params[0]/name} parameter specifies the object name,
     where the $${../if/create:/params[1]/name} parameter specifies the
     priority, [...] where the task stack allocator provides the stack area,
     and where the task stack deallocator is the stack free handler.
   ```

   ```{raw} latex
   \end{footnotesize}
   ```

4. Count the delegations. A delegation is one combination of the ways in which
   the directive forms the inputs, such as a storage free handler which is
   present or absent. A directive which forms one input in two ways and another
   input in three ways has six delegations, because the lower layer gets
   another set of inputs in each combination.

5. Create a test case item below `val/`, or extend one. Give it one test action
   for each delegation. Each action prepares the parameters of the runner as
   the where-list states, calls `$${<uid>:/test-run}`, and links the delegation
   requirement with the role `validation`.

6. Check each input of the directive against the action requirement of the
   directive. An input which the directive reads in its own code needs a
   pre-condition there, also where the item of the lower layer varies it.

7. Check each result of the lower layer to which the directive reacts. Give
   the action requirement of the directive a pre-condition with one state for
   each result. Its post-conditions state what the directive does in each
   case, including the status which it returns. Without this pre-condition, no
   test fails when the directive keeps a lock or returns the wrong status after
   a rejection. The where-list names only inputs, so the mapping of a result to
   a status never appears in it.

### Invoke another item's test from an action requirement

Use this form only where the pre-conditions of the action requirement select
the where-list of the delegation, so that each variant which reaches the
post-condition state is a delegation. Otherwise the map of the lower layer runs
again and again with the same parameters, and the run time grows without a new
check.

`rtems/sem/req/release` is a full action requirement, with its own
pre-conditions, post-conditions, and transition-map for
`rtems_semaphore_release()`. It reuses `score/sem/req/surrender` inside one of
its own post-condition states:

```{raw} latex
\begin{footnotesize}
```

```{code-block} yaml
---
linenos:
---
- name: BinarySurrender
  test-code: |
    ctx->tq_ctx.enqueue_variant = TQ_ENQUEUE_BLOCKS;
    ctx->tq_ctx.get_owner = NULL;
    ctx->tq_sem_ctx.variant = TQ_SEM_BINARY;
    ctx->tq_sem_ctx.get_count = TQSemGetCountClassic;
    ctx->tq_sem_ctx.set_count = TQSemSetCountClassic;
    $${/score/sem/req/surrender:/test-run}( &ctx->tq_sem_ctx );
  text: |
    The calling task shall surrender the binary semaphore as specified by
    $${/score/sem/req/surrender:/spec}.
```

```{raw} latex
\end{footnotesize}
```

`rtems_semaphore_release()` uses more than one SuperCore mechanism: a SuperCore
mutex and a SuperCore semaphore. `rtems/sem/req/release` therefore carries two
`function-implementation` links, one to `score/sem/req/surrender` and one to
`score/mtx/req/surrender`. Each post-condition state reuses whichever SuperCore
item matches its pre-conditions.

The figure and the table leave `score/mtx/req/surrender` out. This example
follows only the semaphore path.

The context `ctx->tq_sem_ctx` is of type `TQSemContext`, the same type
`score/sem/req/surrender` expects. Before the `BinarySurrender` state calls
`$${/score/sem/req/surrender:/test-run}( &ctx->tq_sem_ctx )`, it assigns
`TQSemGetCountClassic` and `TQSemSetCountClassic` to two function pointers
inside that context:

```{raw} latex
\begin{footnotesize}
```

```{code-block} c
---
linenos:
---
typedef struct TQSemContext {
  TQContext base;
  TQSemVariant variant;
  uint32_t ( *get_count )( struct TQSemContext * );
  void ( *set_count )( struct TQSemContext *, uint32_t );
} TQSemContext;
```

```{raw} latex
\end{footnotesize}
```

Through this function pointer pair the test can run against a Classic API
semaphore, a POSIX semaphore, or a newlib semaphore. Each caller assigns its
own pair of adapter functions before it calls `...:/test-run`. The adapter
functions, together with `TQSemContext` and the other context types, live in a
shared header, `testsuites/validation/tx-thread-queue.h`, and its matching
source file.

### Naming conventions

A file name that starts with `tr-` holds a reusable test. Its item has a
`test-header` attribute, and another item calls it through `...:/test-run`.

A file name that starts with `tc-` holds a top-level test case. A `tc-` item
can call a lower-level `tr-` test, as `rtems/sem/req/release` does for
`score/sem/req/surrender`.

### Reuse a test in your own item

1. Find the item to reuse. Search for `run-params`, as shown below, or follow a
   `function-implementation` link from a similar item.
2. Read the item's `test-header` attribute. It gives the parameter list of the
   generated `...:/test-run` function, and the header that declares it.
3. Decide whether a delegation requirement with a test case of its own is
   enough, as for `newlib/req/sys-lock-semaphore-post`, or whether the
   pre-conditions of your item select the where-list of the delegation. Only in
   the second case, call the test from your own transition-map.
4. For a delegation requirement with a test case of its own:
   1. Add a `function-implementation` link to the requirement item. Write a
      `text` that reads `... as specified by $${<uid>:/spec}`.
   2. Extend or create a validation test item below `val/`. Add the reused
      item's `test-header` filename to its `test-local-includes`. Add a check
      with a `role: validation` link to it. Prepare the parameters in the
      check's `code`, and call `$${<uid>:/test-run}` from the same code.
5. For your own transition-map:
   1. Prepare the parameters the reused item expects, inside the relevant
      post-condition's `test-code`.
   2. Call `$${<uid>:/test-run}` with those parameters. Add the reused item's
      `test-header` target header to your `test-local-includes`.
6. Format and validate the item, as in {ref}`Step 7 <ActionRequirementsStep7>`.

### List the reusable tests

Search for every item with a reusable test by its `run-params` attribute:

```{raw} latex
\begin{footnotesize}
```

```{code-block} none
---
linenos:
---
$ grep -rl "run-params:" --include=*.yml spec
```

```{raw} latex
\end{footnotesize}
```
