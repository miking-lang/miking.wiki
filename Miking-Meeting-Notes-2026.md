## Meeting Notes 2026-12-10

Note-taker: Viktor Palmkvist

Participants: Tim Virgoulay, Viktor Palmkvist, Oscar Eriksson, David Turesson

PRs:
- David:
  - https://github.com/miking-lang/miking/pull/1012
    - Look into making the checking script just `sh`
    - Try building on Mac
    - Possible future feature (not in this PR): a flag that makes error messages in the compiled program not contain Info
    - Then we like
- Viktor, Tim, Erik:
  - many mi-stats PRs
    - Likely future work to look at performance
    - Edge cases will be documented, at least on the treeppl webpage, maybe on the miking one as well
    - We like, merge with just the distributions
    
Discussion:
Probably remove `vec-ext.mc` and `mat-ext.mc` (after some benchmarking), replace with new implementations in mi-stats. Leave the cblas bindings for now.


## Meeting Notes 2026-12-03

Note-taker: Oscar Eriksson

Participants: Tim Virgoulay, Viktor Palmkvist, Oscar Eriksson, David Turesson

PRs:
- Viktor:
  - https://github.com/miking-lang/miking/pull/1030
    - We like, merge
- David:
  - https://github.com/miking-lang/miking/pull/1028
    - We like, merge
  - https://github.com/miking-lang/miking-lang.github.io/pull/40
    - Change getting miking via a submodule to pulling the source directly. Test compiling and running the tests in the examples directory. Then we like, merge
- Oscar:
  - https://github.com/miking-lang/miking/pull/1031
    - Reintroduce the checkmark offset. Then we like, merge.
- Erik (via Tim):
  - https://github.com/miking-lang/miking-dppl/pull/255
    - Add relevant utests (test support and so on) in runtime-dists.mc, then we like, merge. 

## Meeting Notes 2026-11-19

Note-taker: Viktor Palmkvist

Participants: Tim Virgoulay, Erik Danielsson, Viktor Palmkvist, Oscar Eriksson

PRs:
- Gizem:
  - https://github.com/miking-lang/miking/pull/1010
    - We like
- Viktor:
  - https://github.com/miking-lang/miking-dppl/pull/253
    - We like
  - https://github.com/treeppl/treeppl/pull/179
    - We like
  - https://github.com/miking-lang/miking/pull/1027
    - Rename to `TySharedUnknown`, then we like

## Meeting Notes 2026-11-05

Note-taker: Oscar Eriksson

Participants: Tim Virgoulay, Erik Danielsson, Viktor Palmkvist, Oscar Eriksson, David Turesson

PRs:
- Viktor: 
    - https://github.com/miking-lang/miking/pull/1024
      - We like, merge
    - https://github.com/miking-lang/miking/pull/1025
      - We like, merge
- David:
    - https://github.com/miking-lang/miking/pull/1026
      - Try to make createList crash, then we like, merge. In a future PR, consider converting data to externals for non-base types.
      
We like the mi-stats repository. We will move this repo to the Tree PPL organization, and they will maintain it. The Miking organization will fork it and follow the upstream Tree PPL changes until it decides otherwise (we can of course fork it to the Tree PPL organization as well; the key thing is that the Tree PPL organization maintains it and the Miking organization follows).

After some offline discussion we decided to put mi-stats under the Miking organization with the Tree PPL organization as maintainers.

## Meeting Notes 2026-10-22

Note-taker: John Wikman

Participants: Tim Virgoulay, Erik Danielsson, John Wikman, Oscar Eriksson

PRs:
- Tim: https://github.com/miking-lang/miking-dppl/pull/252
  - Want to do some cleanup and improve error messages, then we like.

## Meeting Notes 2026-10-15

Note-taker: Viktor Palmkvist

Participants: Viktor Palmkvist, Oscar Eriksson, Tim Virgoulay, Erik Danielsson, David Broman

PRs:
- Viktor: https://github.com/miking-lang/miking/pull/1021
  - We like

## Meeting Notes 2026-10-08

Note-taker: Oscar Eriksson

Participants: Viktor Palmkvist, Oscar Eriksson, David Turesson, Tim Virgoulay, Erik Danielsson

PRs:
- Erik: https://github.com/miking-lang/miking-dppl/pull/251
  - Remove the intermediate step function, then we like, merge
- Viktor:
  - https://github.com/miking-lang/miking/pull/1014
    - We like, merge
  - https://github.com/miking-lang/miking-dppl/pull/250
    - We like, merge
  - https://github.com/miking-lang/miking/pull/1015
    - Check the comment and possibly crash on ill-formed "matrices", then we like, merge
  - https://github.com/miking-lang/miking/pull/1019
    - We like, merge
  - https://github.com/miking-lang/miking/pull/1018
    - We like, merge
  - https://github.com/miking-lang/miking/pull/1016
    - Change to TmVar"Special" and at the same time revisit recursive bodies with type instantiations, then we like
  - https://github.com/miking-lang/miking/pull/1020 (draft)
    - We are all positive about the changed type errors.
  - https://github.com/miking-lang/miking/pull/1017
    - We like, merge 

## Meeting Notes 2026-10-01

Note-taker: Viktor Palmkvist

Participants: Viktor Palmkvist, Oscar Eriksson, David Turesson

PRs:
- Oscar: https://github.com/miking-lang/miking/pull/1013
  - Check what the difference would be if using a cons-list for the stack trace
  - Then we like

## Meeting Notes 2026-09-24

Note-taker: Viktor Palmkvist

Participants: Viktor Palmkvist, John Wikman, David Broman, Tim Virgoulay, Erik Danielsson, David Turesson

PRs:

- Updates for https://github.com/miking-lang/miking/pull/1007:
    - For info fields we always want to supply _something_, but for syntactic sugar it'll not uphold the info-reparse invariant. We're leaning towards explicitly marking `Info` that does not explicitly connected to syntax, but there's some space here to figure out the right way to do it.
    - We decided to disallow writing `= |` without the space.

## Meeting Notes 2026-09-17

Note-taker: Viktor Palmkvist

Participants: Viktor Palmkvist, John Wikman, David Broman, Tim Virgoulay, Oscar Eriksson, Erik Danielsson, David Turesson

*Discussion:*

David T demoed the new JS backend, also discussion on how we might use it for bootstrapping later, in particular how to avoid mega-diffs when the JS version of the compiler is committed.

Also a bit of looking at a faster interpreter for Miking, originally by Oscar, also interesting.

## Meeting Notes 2026-09-10

Note-taker: Viktor Palmkvist

Participants: Viktor Palmkvist, John Wikman, David Broman, Tim Virgoulay, Oscar Eriksson, Erik Danielsson, David Turesson, Zirong Chen

*PRs*
- Viktor
  - https://github.com/miking-lang/miking-dppl/pull/248
    - Change coreppl extension to `.dppl` (double-check with Gizem)
    - Oscar will look at the AD part
    - then we like
- David T
  - https://github.com/miking-lang/miking/pull/1007
    - double check that bootstrapping works
    - then we like


## Meeting Notes 2026-08-27

Note-taker: Oscar Eriksson

Participants: Viktor Palmkvist, John Wikman, David Broman, Tim Virgoulay, Anders Ågren Thuné, Oscar Eriksson

*PRs*
- Tim
  - https://github.com/miking-lang/miking-dppl/pull/245
    - We like, merge
- Viktor
  - https://github.com/miking-lang/miking/pull/1001
    - We like, merge
  - https://github.com/miking-lang/miking/pull/1002
    - We like, merge
  - https://github.com/miking-lang/miking/pull/1006
    - We like, merge
  - https://github.com/miking-lang/miking-dppl/pull/246
    - We like, merge
  - https://github.com/miking-lang/miking/pull/1009
    - We like, merge
  - https://github.com/miking-lang/miking-dppl/pull/242
    - We like, merge
  - https://github.com/miking-lang/miking/pull/1003
    - We like, merge
  - https://github.com/miking-lang/miking/pull/1008
    - We like, merge
  - https://github.com/miking-lang/miking/pull/1004
    - We like, merge
  - https://github.com/miking-lang/miking-dppl/pull/247
    - We like, merge
  - https://github.com/miking-lang/miking-dppl/pull/239
    - We like, merge
  - https://github.com/miking-lang/miking-dppl/pull/243
    - We like, merge
  - https://github.com/miking-lang/miking-dppl/pull/241
    - We like, merge
  - https://github.com/miking-lang/miking-dppl/pull/240
    - We like, merge

*draft PRs*
  - https://github.com/miking-lang/miking/pull/1005
    - Look at the sem name in pattern error messages
    - We like the changes and think it is time to merge this and also remove the optional flag ASAP.

## Meeting Notes 2026-06-04

Note-taker: Viktor Palmkvist

Participants: Viktor Palmkvist, John Wikman, David Broman, David Turesson, Oscar Eriksson

*PRs*
- Viktor
  - https://github.com/miking-lang/miking/pull/995
    - We like
  - https://github.com/miking-lang/miking/pull/996
    - We like
  - https://github.com/miking-lang/miking/pull/997
    - We like
  - https://github.com/miking-lang/miking/pull/998
    - We like
- Oscar
  - https://github.com/miking-lang/miking-dppl/pull/237
    - We like

## Meeting Notes 2026-05-28

Note-taker: John Wikman

Participants: Viktor Palmkvist, John Wikman, David Broman, David Turesson, Tim Virgoulay

*PRs*

- Viktor
  - https://github.com/miking-lang/miking/pull/992
     - We like
  - https://github.com/miking-lang/miking/pull/993
     - Use sysWithTempdir, then we like
  - https://github.com/miking-lang/miking/pull/994
     - We like
  - https://github.com/miking-lang/miking-dppl/pull/232
     - We like, but check with Oscar first
  - https://github.com/miking-lang/miking-dppl/pull/233
     - We like
  - https://github.com/miking-lang/miking-dppl/pull/234
     - First check with treeppl, then we like
  - https://github.com/miking-lang/miking-dppl/pull/235
     - We like
  - https://github.com/miking-lang/miking-dppl/pull/236
     - We like

## Meeting Notes 2026-05-21

Note-taker: John Wikman

Participants: Viktor Palmkvist, John Wikman

*PRs*

- Viktor
  - https://github.com/miking-lang/miking-lang.github.io/pull/39
    Change "recent mac" to "Apple Silicon mac", then we like
  - https://github.com/miking-lang/miking-dppl/pull/231
    We like
  - https://github.com/miking-lang/miking-dppl/pull/230
    We like
    - TODO: While this fixes an important bugs, but there might still be bugs in other places. Looks if for similar bugs in other places and try to construct a test case that reproduces the bug.

## Meeting Notes 2026-05-07

Note-taker: John Wikman

Participants: David Broman, Tim Virgoulay, Viktor Palmkvist, Oscar Eriksson, John Wikman

*PRs*

- Viktor
  - https://github.com/miking-lang/miking/pull/989
    We like
  - https://github.com/miking-lang/miking/pull/990
    We like
  - https://github.com/miking-lang/miking/pull/991
    We like, but Viktor needs to fix this first
  - https://github.com/miking-lang/miking-dppl/pull/227
    We like
  - https://github.com/miking-lang/miking-dppl/pull/228
    We like, but Viktor will first check if we can use the reset state functionality
  - https://github.com/miking-lang/miking-dppl/pull/229
    We like
- Oscar
  - https://github.com/miking-lang/miking/pull/988
    We like


## Meeting Notes 2026-04-16

Note-taker: David Broman

Participants: David Broman, Tim Virgoulay, Viktor Palmkvist, Oscar Eriksson, John Wikman

*PRs*

- https://github.com/miking-lang/miking/pull/982
  We like
- https://github.com/miking-lang/miking/pull/983
  Add utests and documentation, then we like
- https://github.com/miking-lang/miking/pull/984
  We like
- https://github.com/miking-lang/miking/pull/988
  We like
- https://github.com/miking-lang/miking-dppl/pull/226
  We like
- https://github.com/miking-lang/miking/pull/986
  Run tests, and we like
  


## Meeting Notes 2026-03-26

Note-taker: Oscar Eriksson

Participants: Lars Hummelgren, Tim Virgoulay, Viktor Palmkvist, Oscar Eriksson, John Wikman

**Discussion**

Viktor showed his WIP on refactoring the test-spec generation to use semantic functions. The current problem is that the pattern analysis becomes too expensive when compiling the code.

Viktor discussed his ideas that sems and cosems should be the same thing. It looks promising!

## Meeting Notes 2026-03-12

Note-taker: Lars Hummelgren

Participants: Lars Hummelgren, Tim Virgoulay, Viktor Palmkvist, Oscar Eriksson, John Wikman, David Broman

**Discussion**
- Status of #975 (https://github.com/miking-lang/miking/pull/975)
  - Not really ready with respect to previous comments
  - Merge anyway because it's self-contained, and leave fixes to later PRs
- Moving CorePPL command-line flags into the infer constructs
  - Make CorePPL an actual core language
  - Have library functions/higher-level languages that provide a nicer interface
- Viktor:
  - https://github.com/miking-lang/miking-dppl/pull/224
  - https://github.com/miking-lang/miking/pull/981
  - We like, merge

## Meeting Notes 2026-03-05

Note-taker: David Broman

Participants: John Wikman, Lars Hummelgren, Viktor Palmkvist, David Broman, Oscar Eriksson

*PRs*
- Viktor: 978, 979, 980
  - We like

## Meeting Notes 2026-02-26

Note-taker: Oscar Eriksson

Participants: John Wikman, Lars Hummelgren, Viktor Palmkvist, David Broman

*Discussion*

We discussed Viktor's proposal for a composable invariant validator via attribute grammars.

## Meeting Notes 2026-02-19

Note-taker: Viktor Palmkvist

Participants: John Wikman, Lars Hummelgren, Tim Virgoulay, Oscar Eriksson, Martin Zivojinovic

*PRs*
- Martin: https://github.com/miking-lang/miking/pull/975
  - Update to use `Name` instead of `String` for name resolution.
  - Ensure constructors are not duplicated in later language fragment (`TyUnknown` in `MExprPrettyPrint`).
  - Then we like.
- John: https://github.com/miking-lang/miking-docker/pull/18
  - Double-check it runs on arm mac, then we like.
- Viktor: https://github.com/miking-lang/miking/pull/976
  - We like.
- Tim: https://github.com/miking-lang/miking-dppl/pull/222
  - We like.
- Tim: https://github.com/miking-lang/miking-dppl/pull/223
  - Fix generated default function to actually do a global move given latest changes.
  - Ensure the non-cps version is up-to-date.
  - Rename test file to `resampleBehavior.mc`.
  - Change line 291 to say `mcmc`, not `mcmc-lw`.
  - Then wait for corresponding fix in treeppl.
  - Then we like.

## Meeting Notes 2026-02-12

Note-taker: Viktor Palmkvist

Participants: John Wikman, Lars Hummelgren, Tim Virgoulay, David Broman, Anders Ågren Thuné, Oscar Eriksson

*Discussion*
- We decided to remove the constraint programming library for now,
  since testing it is difficult. We will add an issue pointing to the
  old implementation for the eventuality of someone wanting the same
  functionality.
- `TmOpaque`. Lots of discussion, some progress on the concept, but
  not quite enough to _fully_ nail down the design.

## Meeting Notes 2026-01-29

Note-taker: John Wikman

Participants: John Wikman, Lars Hummelgren, Viktor Palmkvist, Tim Virgoulay, Anders Ågren Thuné

**PRs**
- Viktor
  - https://github.com/miking-lang/miking/pull/969 (Gizem)
    - Change name to "treeInferenceCategorical", then we like.
  - https://github.com/miking-lang/miking-dppl/pull/220 (Gizem)
    - Need to be updated to follow the naming of miking-lang/miking#969
    - Then we like.
  - https://github.com/miking-lang/miking-dppl/pull/221
    - We wait.

**Previous PRs**
- Tim
  - https://github.com/miking-lang/miking-dppl/pull/217
    - Merge after #220


## Meeting Notes 2026-01-22

Note-taker: Oscar Eriksson

Participants: John Wikman, David Broman, Lars Hummelgren, Oscar Eriksson, Viktor Palmkvist, Tim Virgoulay

**PRs**
- Viktor
  - https://github.com/miking-lang/miking/pull/964
    - We like, merge
  - https://github.com/miking-lang/miking/pull/966
    - We like, merge
  - https://github.com/miking-lang/miking/pull/970
    - Add one test, then we'll like, merge
  - https://github.com/miking-lang/miking/pull/971
    - We like, merge
  - https://github.com/miking-lang/miking/pull/972
    - We like, merge
  - https://github.com/miking-lang/miking/pull/973
    - We like, merge
  - https://github.com/miking-lang/miking/pull/974
    - Use consistent naming with here and there, then we like, merge
  - https://github.com/miking-lang/miking/pull/965
    - Add a small example, add info-ty fields to lambdas, and add an AST builder that omits them. We like, merge
- Tim
  - https://github.com/miking-lang/miking-dppl/pull/216
    - We like, merge
  - https://github.com/miking-lang/miking-dppl/pull/217
    - Add a comment in the relevant places that says distributions should be in alphabetical order. We like but potentially wait until #220 is merged. 

**Discussions**