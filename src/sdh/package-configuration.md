% SPDX-License-Identifier: CC-BY-SA-4.0

% Copyright (C) 2026 embedded brains GmbH & Co. KG

(PackageConfiguration)=

# Package configuration

The evidence of a qualification, such as a test report, applies to the system
which produced it. Most pre-qualified sources of RTEMS do not depend on a
board. The @`/glossary/bsp:/term` and its build options do. A
@`/glossary/qdp:/term` is therefore configured for a board, and its test
reports and coverage results are valid for this configuration. The same package
serves several boards through several configurations. This chapter explains
which parts make up a configuration and how they relate.

The first part is the @`/glossary/target-arch:/term` and the BSP. The
architecture selects the processor port of RTEMS and the compiler libraries.
The BSP adapts RTEMS to a board. It provides the start of the system, the
memory map, the interrupt controller, the clock driver and the console. One
architecture has many BSPs, for example `sparc/gr712rc` and `sparc/gr740`. In
the specification, a BSP is an item of the {ref}`SpecTypeBuildBSPItemType`.

The second part is the set of build options of the BSP. An option adapts the
BSP to a variant of a board without a BSP of its own. Examples are the
@`/glossary/smp:/term` support, the clock frequency and the console device. A
change of an option changes the code which runs, so each set of options is a
configuration of its own. The package builds and verifies each configuration on
its own. Each option is an item of the {ref}`SpecTypeBuildOptionItemType`.

The third part is the test target which runs the validation tests of a
configuration. A simulator runs the tests without hardware and repeats a run
exactly, so it suits the daily tests. A board shows the behaviour of the real
hardware, including its timing and its errata. Each test report names the
configuration and the test target which produced it. An item of the
{ref}`SpecTypeTestRunnerItemType` describes how the package runs the tests on a
test target.

In the specification, a configuration is an item of the
{ref}`SpecTypePackageComponentItemType`. Its enabled set selects the build
options and the test target of the configuration. The {ref}`ToolSpecbuild` tool
builds the package with all its configurations. The build runs the tests
through the test runner item of each configuration. For a test target which a
command starts, such as a simulator, the {ref}`ToolSpecruntests` tool runs the
same tests by hand.

```{figure} ../images/package-configuration.*
---
alt: One package with three configurations and their test targets
width: 100%
---
One package with several configurations
```

The evidence of one configuration does not carry over to another one. A new
board therefore needs a configuration of its own, and its tests have to run
again. Where an existing BSP supports the board, the new configuration differs
in its build options and its test target. Otherwise the board needs a new BSP,
and the BSP needs its own pre-qualification.
