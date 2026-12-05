---
title: 'Mutation Testing SAS Macros - Would Your Tests Notice a Bug?'
date: 2026-12-06T09:00:00.000Z
layout: POST
path: /sasjs-core-mutation-testing
description: A passing test proves less than it appears to. SASjs Core now has a mutation harness that breaks a macro in one reviewed place and checks that its test goes red. Thirty mutations across five macros exposed sixteen gaps in the tests, and not one macro needed changing.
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

A test that runs and passes tells you the macro did not fall over. It does not tell you the test would have failed had the macro been wrong. Mutation testing measures exactly that: break the code on purpose, in one small place, and see whether the suite goes red. [SASjs Core](https://github.com/sasjs/core) now carries a [mutation harness](https://github.com/sasjs/core/tree/main/mutation) for its macro tests, and this post covers what a mutation looks like in a SAS macro library, how the harness runs one against a real SAS server, and what the first thirty found. It is written for anyone who maintains SAS macros and tests them with [sasjs test](https://cli.sasjs.io/test/).

## Killed, survived, equivalent

A deliberately broken copy of a macro is a mutant. If a test fails against it, the mutant is killed. If every test still passes, it survived - and a survivor usually points at an assertion nobody wrote. The exception is an equivalent mutant: a change that cannot alter behaviour for any input the macro accepts, which no test could ever catch.

Take [mf_existvar](https://core.sasjs.io/mf__existvar_8sas.html), documented as returning 0 if a variable does not exist "and the position of the var if it does". The line that does the work:

```sas
  %else %do;
    %sysfunc(varnum(&dsid,&var))
    %let rc=%sysfunc(close(&dsid));
  %end;
```

A mutation that turns that position into a plain 1:

```json
{
  "id": "existvar-position-lost",
  "macro": "mf_existvar",
  "test": "mf_existvar",
  "expected": "killed",
  "description": "A variable that exists returns 1 instead of its position",
  "find": "%sysfunc(varnum(&dsid,&var))",
  "replace": "%eval(%sysfunc(varnum(&dsid,&var))>0)"
}
```

The test at the time asserted `%mf_existvar(sashelp.class,age)>0`. The real macro satisfies that, and so does the mutant, so the mutant survived: half of the documented contract was untested. The assertion that kills it checks the third column of a three column fixture:

```sas
%mp_assert(
  iftrue=(%mf_existvar(work.existvar_order,var_c)=3),
  desc=Checking that the position of the variable is returned,
  outds=work.test_results
)
```

## A mutation is a reviewed find-and-replace

The harness is not a mutation engine that generates changes by rule. Every entry in [mutations.json](https://github.com/sasjs/core/blob/main/mutation/mutations.json) is an explicit definition that went through code review: one exact `find` and `replace` on one macro, the test that should notice, a one-sentence `description` of the behaviour it breaks, and the outcome the reviewer `expected`. The `find` text must match the macro source exactly once. No match means the macro has changed and the definition is stale; two matches would change a site the reviewer never looked at. Either way the change is refused, not applied.

## What the runner does

[run.mjs](https://github.com/sasjs/core/blob/main/mutation/run.mjs) works in a temporary copy of the repo, so the working tree is never modified, and against a real SAS environment. For each definition it:

1. Reads the unmutated macro from the repo and applies the change to the copy, so one mutation can never leak into the next.
2. Runs `sasjs cb` to compile and build.
3. Reads the compiled test program back and compares counts with the unmutated build: one occurrence of the original text must have become one occurrence of the replacement. A plain "contains the replacement" check proves nothing, because text such as `dlm=%str(,)` already sits in a macro's own documentation examples.
4. Deploys to an isolated app location (`<appLoc>-mutation` by default; it refuses to run against the target's own) and runs the named test.
5. Restores the macro and moves on.

An unmutated baseline runs first and must pass - a suite that is already red cannot demonstrate anything. The target must already be authenticated:

```bash
sasjs auth login -t server
node mutation/run.mjs --target server
```

Each row of the report gives the outcome, the reviewed expectation, how many tests execute that macro, and the time taken. These are the `mf_existvar` rows from the run recorded in [pull request 593](https://github.com/sasjs/core/pull/593):

```text
existvar-position-lost       killed    killed       9 test(s)  38.4s
  mf_existvar: failed: Checking that the position of the variable is returned
existvar-unopenable-value    killed    killed       9 test(s)  34.0s
  mf_existvar: failed: Checking a dataset that cannot be opened returns 0
existvar-handle-leak         killed    killed       9 test(s)  33.5s
  mf_existvar: failed: Checking that the dataset is released after a variable lookup
existvar-handle-leak-novar   killed    killed       9 test(s)  33.9s
  mf_existvar: failed: Checking final err condition
existvar-scope-leak          killed    killed       9 test(s)  35.3s
  mf_existvar: failed: Checking that mf_existvar does not leak scope
```

There are four outcomes, not two. A mutation that will not compile, or never reaches the compiled program, is `invalid`; a failed deploy or a timeout is an `error`. Neither says anything about the tests, so neither is counted as a kill. The exit code is non-zero whenever an outcome differs from the reviewed expectation.

## What thirty mutations found

The thirty definitions cover five base macros. The counts are for each test as it stood when its mutations were first run:

| Macro | Killed | Survived |
|---|---:|---:|
| `mf_getvarlist` | 4 | 4 |
| `mf_getkeyvalue` | 3 | 5 |
| `mf_getattrn` | 2 | 2 |
| `mf_existvar` | 1 | 4 |
| `mf_getvarcount` | 2 | 3 |
| Total | 12 | 18 |

Two of the eighteen survivors were equivalent - one each in `mf_getvarlist` and `mf_getkeyvalue`, covered below - which leaves sixteen real gaps. All sixteen are now closed: across the recorded runs the same thirty definitions give 28 killed and 2 expected survivors. No macro was changed along the way. In all sixteen cases the unmodified macro passes the new assertion - it already behaved that way, and nothing was checking. The gaps fell into three groups.

**Scope leaks (5).** Every macro survived losing one name from its `%local` statement, including the three whose tests already ran [mp_assertscope](https://core.sasjs.io/mp__assertscope_8sas.html). The main reason is a macro language rule: `%let` inside a macro only writes to an outer variable if one of that name already exists, otherwise it quietly creates a local. A snapshot of a session that has no `rc` shows nothing leaking. The fix is to give the caller variables with the same names as the macro's locals before taking the snapshot, and to make sure the call reaches the code that uses them - the `mf_getvarcount` check had to pass a type filter before its loop counter was exercised at all:

```sas
%let dsid=keep me;
%let rc=keep me;

%mp_assertscope(SNAPSHOT)
%put scope check:%mf_existvar(work.existvar_order,var_a);
%mp_assertscope(COMPARE,
  desc=Checking that mf_existvar does not leak scope,
  outds=work.test_results
)
```

**Dataset handles left open (4).** Replacing `%sysfunc(close(&dsid))` with a constant went unnoticed in four macros, because no test went back to a table that code path had opened. A dataset that is still open cannot be renamed, and `rename()` reports through its return code instead of the log, so the check is one assertion:

```sas
%put handle check:%mf_existvar(work.existvar_handles,x);

%mp_assert(
  iftrue=(%sysfunc(rename(work.existvar_handles,existvar_released,data))=0),
  desc=Checking that the dataset is released after a variable lookup,
  outds=work.test_results
)
```

**Unasserted edges of the contract (7).** The rest were behaviours at the edges of each contract that no assertion pinned down: `quote=single` returning double quotes, a `libds` parameter that was ignored in favour of the default, a missing key returning a placeholder instead of nothing. One is worth remembering. The `mf_getvarcount` test did pass a lowercase `typefilter=c`, but against a table of numeric columns where the expected answer was 0 - which is also what a filter that matches nothing returns. Remove the `%upcase` and it still passed.

## The two survivors that stay

A survivor is not automatically a defect. In `mf_getvarlist`, changing `%if &nvars>0` to `%if &nvars>=0` cannot matter: with zero columns the loop has nothing to iterate over either way. In `mf_getkeyvalue`, the `ds` variable is declared `%local` and never assigned or read, so dropping the declaration changes nothing. Both are recorded as `"expected": "survived"` with a note saying why, so the report shows a genuine gap as a mismatch instead of burying it among known ones.

## What it is not

* **Not a gate.** The mutations never run in CI, which has no SAS server. CI runs the harness's own 26 unit tests, one of which checks that every definition still matches its macro exactly once - so editing a macro cannot silently leave a stale definition behind.
* **Not fast.** Every definition is compiled, built, deployed and tested separately, and each compile builds the whole library. The recorded runs took between 29 and 43 seconds per definition.
* **Not the whole picture by default.** A definition names one test, but `mf_getattrn` is executed by 52. The runner works that out from the compiled programs - the ones containing `%macro mf_getattrn(` - and `--all-covering` runs them all.
* **Not proof the macros are correct.** It says whether the tests would notice certain changes, and nothing more.

## Trying it on your own macros

The harness is written for the layout of the core repo, but the runner and its helper library come to under 800 lines of Node with no dependencies beyond the SASjs CLI, and the [README](https://github.com/sasjs/core/blob/main/mutation/README.md) sets out the safety rules - above all, never point it at an app location that something real uses. The background is in [issue 560](https://github.com/sasjs/core/issues/560), and the harness arrived in [pull request 590](https://github.com/sasjs/core/pull/590).

You do not need the tooling to borrow the idea. Pick a macro, change one line by hand, and run its test. If it still passes, you have found your next assertion. For the library these tests protect, see our [tour of SASjs Core](/sasjs-core-macros/).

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

We broke five SASjs Core macros on purpose - 30 small, reviewed changes, one at a time, each run against a real SAS server - to see whether the tests would notice.

→ 12 were caught
→ 18 sailed straight through
→ 2 of those could never be caught (equivalent mutants)
→ 16 were real gaps, and all 16 are now closed

⚡ Not one macro needed changing. Each already behaved correctly on these points - nothing was checking.

The three things the tests missed:

• Scope leaks - a dropped %local is invisible unless the caller already has a variable of that name
• Dataset handles left open after a read
• Return values on the edges of the contract - the position, the empty result, the lowercase option

The harness is open source in sasjs/core, with the rules for running it safely.

Full walkthrough with SAS examples ✅ https://sasapps.io/sasjs-core-mutation-testing/

#SAS #SASjs #OpenSource #Testing
-->
