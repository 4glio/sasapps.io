---
title: 'Mutation Testing SAS Macros - Would Your Tests Notice a Bug?'
date: 2026-12-06T09:00:00.000Z
layout: POST
path: /sasjs-core-mutation-testing
description: A passing test proves less than it appears to. Mutation testing breaks a macro on purpose, one line at a time, to see whether its tests notice. What a mutation is, which ones are worth trying on a SAS macro, and the assertions that catch them.
category: SASjs
featuredImage: ../assets/sasjs-core-mutation-testing.jpeg
tags:
  - SAS
  - SASjs
  - Open Source
  - Macros
  - Testing
---

![A macro, one mutated line, and the test that catches it](../assets/sasjs-core-mutation-testing.jpeg)

A test that passes tells you the macro ran and nothing fell over. It tells you much less about whether the test would have failed had the macro been wrong. Mutation testing checks that directly: change one line of the macro on purpose, run its tests, and see whether any of them fails. This post explains the technique using macros from [SASjs Core](https://github.com/sasjs/core), lists the changes worth making to a SAS macro, and shows the assertions that catch them. It is for anyone who writes SAS macros and tests them, with [sasjs test](https://cli.sasjs.io/test/) or anything else.

## A test that passes for the wrong macro

[mf_existvar](https://core.sasjs.io/mf__existvar_8sas.html) is documented as returning 0 if a variable does not exist, "and the position of the var if it does". This is the line that returns the position:

```sas
    %sysfunc(varnum(&dsid,&var))
```

A reasonable test for it, written with [mp_assert](https://core.sasjs.io/mp__assert_8sas.html):

```sas
%mp_assert(
  iftrue=(%mf_existvar(sashelp.class,age)>0),
  desc=Checking that an existing variable is found,
  outds=work.test_results
)
```

It passes. Now break the macro, so that it returns 1 for any variable that exists:

```sas
    %eval(%sysfunc(varnum(&dsid,&var))>0)
```

The test still passes. The macro no longer does what its documentation says, and nothing noticed. An assertion that does notice asks for the position itself, and `age` is the third column of `sashelp.class`:

```sas
%mp_assert(
  iftrue=(%mf_existvar(sashelp.class,age)=3),
  desc=Checking that the position of the variable is returned,
  outds=work.test_results
)
```

That is one round of mutation testing: a deliberate change, a test run, and a new assertion.

## The vocabulary

The deliberate change is a mutation, and the macro with the change applied is a mutant. If any test fails against a mutant, the mutant is killed. If every test still passes, it survived, and a survivor usually points at an assertion nobody wrote. Some survivors are equivalent mutants: the change cannot alter behaviour for any input the macro accepts, so no test could kill it.

## Why a passing test is not enough

Coverage tells you which lines ran. A line can run in every test without anything checking its result, as `varnum` did above. Mutation testing works from the other end: it takes one line and finds out whether any assertion depends on it.

That matters in SAS macro code because macro bugs are often quiet. A macro that overwrites the caller's macro variable, leaves a dataset open, or returns the wrong value when a table is missing puts nothing in the log. A test that only checks the usual case passes either way.

## Mutations worth trying on a SAS macro

A good mutation is small and stays inside what the macro is documented to do. It should look like a mistake a developer could really make:

* Change a default: `dlm=%str( )` becomes `dlm=%str(,)`.
* Invert a condition: `%if &vtype=&typefilter` becomes `%if &vtype ne &typefilter`.
* Ignore a parameter: `attrn(&dsid,&attr)` becomes `attrn(&dsid,NLOBS)`.
* Change what the failure path returns: the `-1` for a dataset that cannot be opened becomes `0`.
* Remove a normalisation: `%upcase(&typefilter)` becomes `&typefilter`.
* Drop one name from the `%local` statement.
* Replace `%sysfunc(close(&dsid))` with a constant, so the dataset is never closed.

Avoid changes that stop the macro compiling. A syntax error fails every test, which says nothing about the tests.

The last two in the list often survive even a careful test, for reasons the next two sections explain.

## Scope leaks: give the caller something to lose

[mp_assertscope](https://core.sasjs.io/mp__assertscope_8sas.html) takes a snapshot of the global macro variables before a call and compares it afterwards. A macro that has lost a name from its `%local` statement can still pass that check, because of a macro language rule: `%let` inside a macro only writes to an outer variable if one of that name already exists, and otherwise creates a local one. In a session with no `rc`, a macro that forgot to declare `rc` leaks nothing. In a job that has its own `rc`, the same macro overwrites it.

So give the caller variables with the same names as the macro's locals before taking the snapshot:

```sas
%let dsid=keep me;
%let rc=keep me;

%mp_assertscope(SNAPSHOT)
%put scope check:%mf_existvar(sashelp.class,age);
%mp_assertscope(COMPARE,
  desc=Checking that mf_existvar does not leak scope,
  outds=work.test_results
)
```

The call also has to reach the code that uses those variables. A loop counter is only at risk if the test takes the branch with the loop in it.

## Open datasets: try to rename the table

Replace `%sysfunc(close(&dsid))` with a constant and the macro leaves its dataset open. Often nothing fails, because an open dataset only gets in the way when something later needs it exclusively. A dataset that is still open cannot be renamed, and the `rename` function reports through its return code instead of the log, so one assertion is enough:

```sas
data work.existvar_handles;
  x=1;
run;

%put handle check:%mf_existvar(work.existvar_handles,x);

%mp_assert(
  iftrue=(%sysfunc(rename(work.existvar_handles,existvar_released,data))=0),
  desc=Checking that the dataset is released after a variable lookup,
  outds=work.test_results
)
```

## Edge cases: would a broken macro give the same answer?

An assertion is only useful if a broken macro would give a different answer. Suppose a test checks that the type filter of `mf_getvarcount` is case insensitive by passing a lowercase `typefilter=c` against a table of numeric columns, and expecting 0. Zero is also what a filter that matches nothing returns, so removing the `%upcase` changes nothing the test can see. Pointing the same call at a table that has character columns fixes it:

```sas
%mp_assert(
  iftrue=(%mf_getvarcount(sashelp.class,typefilter=c)=2),
  desc=Checking that the type filter is case insensitive,
  outds=work.test_results
)
```

`sashelp.class` has two character columns, so the real macro returns 2 and the mutant returns 0.

The same applies to the paths a test rarely takes: the dataset that will not open, the key that is not there, the view where a table was expected. Each needs an expected value that only a correct macro produces.

## A fixed bug is a ready-made mutation

Take a loop that looks for the first unused libref:

```sas
  %do x = 0 %to &maxtries;
    %if %sysfunc(libref(&prefix&x)) ne 0 %then %do;
      &prefix&x
      %return;
    %end;
    %let x = %eval(&x + 1);
  %end;
```

An iterative `%do` already increments `x`, so the extra `%let` makes the search try only every other candidate. A test that asks for one libref in a clean session passes, because the first candidate is free.

Once the line is removed, putting it back is a mutation with a known outcome. If the test still passes with the bug restored, the test is not exercising the search, and it needs a case where earlier candidates are already assigned.

## Survivors you leave alone

A survivor is not automatically a gap. Changing `%if &nvars>0` to `%if &nvars>=0` in front of a loop from 1 to `&nvars` cannot matter, because with zero columns the loop has nothing to iterate over either way. Removing a name from `%local` changes nothing if the macro never assigns that variable. Note why each one is equivalent, so that nobody investigates it twice.

## Running a mutation by hand

1. Run the macro's test and confirm that it passes. A test that is already failing cannot show anything.
2. Make one change to a copy of the macro, in a scratch location that no real job reads from.
3. Make sure the test runs the changed copy. SAS compiles an autocall macro once per session, so start a fresh session. If your macros are compiled into the program, as `sasjs compile` does, rebuild first.
4. Run the test. A failure means the mutant was killed, and a pass means it survived.
5. Put the macro back. For a survivor, write the assertion, then check that it passes on the real macro and fails on the mutant.

One change at a time matters. With two changes in place, a failing test does not tell you which one it caught.

## Automating it

Doing this by hand gets tedious after a few mutations. SASjs Core has a [small runner](https://github.com/sasjs/core/tree/main/mutation) that takes a list of find and replace changes, applies them one at a time in a temporary copy of the project, and runs the matching test on a real SAS server from a scratch app location. Its README covers how to run it safely.

## What it costs

Each mutant is a complete run of the test on a SAS server, so mutation testing is slow. It suits an occasional audit of a macro that many jobs depend on, not a check on every commit.

It also only measures the tests. Killing every mutant shows that the tests would notice those particular changes, and says nothing about a bug nobody thought to simulate.

The scope mutation is a good one to start with: drop one name from a `%local` statement, seed the caller, and run the test. The macros used here are all in SASjs Core, and there is more about the library in our [tour of it](/sasjs-core-macros/).

<!--
Image prompt (the brief the published cover was generated from, using google/gemini-3-pro-image):

Generate a 16:9 landscape illustration for a B2B developer blog cover, 1200x627.

Style: isometric projection, flat-shaded 3D with smooth soft gradients and no outlines, in the visual language of a modern analytics product hero image. Solid, very dark desaturated teal background (#0d1f22) with no texture or pattern. Vibrant lime green (#8ac640) is the primary accent and teal-cyan (#00a5d7) the secondary. Thin, semi-translucent frosted glass panels with rounded corners, floating at slightly different heights and casting soft diffuse drop shadows. Clean, minimal, corporate-tech, medium-low detail, no photorealism.

Scene: two frosted glass code editor panels float side by side above a dark slab, seen from the same isometric angle. Each panel shows the same short stack of code lines, drawn as plain rounded horizontal bars in lime, cyan and pale grey - abstract bars only, not readable words. The two panels are identical except for one thing: on the right-hand panel a single line in the middle of the stack glows warm amber and sits slightly out of alignment, as if it has been swapped for a different one. Beneath each panel a row of four small round test indicators rests on the slab. Under the left panel all four are lime green discs with a tick. Under the right panel three are lime green discs with a tick and one is a red disc with a cross, placed directly below the amber line. A thin dotted amber line drops from the amber code line to the red disc.

No text, no letters, no numbers, no logos, no watermarks.

Keep both panels and both rows of indicators inside the central square of the image (safe for a 1:1 crop). The outer left and right thirds are plain dark background only.
-->

<!--
Source LinkedIn post:

Your SAS macro tests pass. Would they still pass if the macro was wrong?

Mutation testing answers that. Change one line of the macro on purpose, run its tests, and see whether anything fails. If nothing does, you have found an assertion nobody wrote.

Mutations worth trying on a SAS macro:

→ Drop one name from the %local statement
→ Replace close() with a constant
→ Change what the failure path returns
→ Remove an %upcase
→ Ignore a parameter

⚡ Macro bugs are often quiet. A leaked macro variable or a dataset left open puts nothing in the log, and a test that only checks the usual case passes either way.

The post works through each one with SASjs Core macros and sashelp.class, and shows the assertion that catches it.

Read it ✅ https://sasapps.io/sasjs-core-mutation-testing/

#SAS #SASjs #OpenSource #Testing
-->
