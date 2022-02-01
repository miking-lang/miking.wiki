## Meeting Notes 2022-02-01
Note-taker: Oscar Eriksson

Participants: Linnea Ingmar, Lars Hummelgren, Gizem Caylak, Viktor Palmkvist, David Broman, Oscar Eriksson.

**Pull requests**
- Lars
  - https://github.com/miking-lang/miking/pull/536
    - We like, merge.
  - https://github.com/miking-lang/miking/pull/537
    - We like, merge.

**Discussion**
We again discussed the semantics of sequence intrinsic (summarized here
https://github.com/miking-lang/miking/issues/531). The conclusion is that
we like it but it needs more testing.

## Meeting Notes 2022-01-27
Note-taker: Gizem Caylak

Participants: Linnea Ingmar, Lars Hummelgren, Gizem Caylak, Viktor Palmkvist

**Pull requests**
- Linnea
  - https://github.com/miking-lang/miking/pull/535
    - We liked, merge.

**Discussion**
- We discussed https://github.com/miking-lang/miking/issues/531 and came to a suggestion but suggestion should be made an issue.


## Meeting Notes 2022-01-25
Note-taker: Daniel Lundén

Participants: Daniel Lundén, Viktor Palmkvist, Anders Ågren Thuné, Lars Hummelgren, Gizem Caylak, Linnea Ingmar, Oscar Eriksson, David Broman

**Pull requests**
- https://github.com/miking-lang/miking/pull/533. We should make the `end` when defining `lang`s compulsary. Lars adds this to the parser and fixes any remaining parse conflicts. Lars also adds type checking of certain files as part of `test-all` to test the new functionality introduced by the PR. Viktor will also check the things Lars adds.
- https://github.com/miking-lang/miking/pull/534. We like. Merge after Viktor adds some tests.
- https://github.com/miking-lang/miking/pull/526. We like. Merge after Linnea updates the PR description slightly and adds a microbenchmark.

**Discussions**
- We discussed compiler performance issues discovered by Linnea and Lars.
- We discussed adding unique symbols to the AST as a substitute for ANF (which is currently used for this purpose).


## Meeting Notes 2022-01-20
Note-taker: Gizem Caylak

Participants: Linnea Ingmar, Lars Hummelgren, Oscar Eriksson, Gizem Caylak, Daniel Lundén

**Pull requests**
- Gizem
  - https://github.com/miking-lang/miking/pull/528
    - We like, merge.
- Lars
  - https://github.com/miking-lang/miking/pull/533
    - We liked but let Viktor have a look at it.

**Discussion**
- It would be good if everyone read the issue https://github.com/miking-lang/miking/issues/531 and we can discuss it later

## Meeting Notes 2022-01-18
Note-taker: Lars Hummelgren

Participants: Linnea Ingmar, Lars Hummelgren, Viktor Palmkvist, Oscar Eriksson, Anders Ågren Thuné, David Broman, Daniel Lundén

**Pull requests**
- Linnea
  - https://github.com/miking-lang/miking/pull/532
    - We like.
- Daniel
  - https://github.com/miking-lang/miking-dppl/pull/82
    - Fix return value in `main.mc` when given empty arguments.
    - Then we like.
  - https://github.com/miking-lang/miking-benchmarks/pull/36
    - We like.

## Meeting Notes 2022-01-11
Note-taker: Viktor Palmkvist

Participants: Viktor Palmkvist, Anders Ågren Thuné, Lars Hummelgren, Gizem Caylak, Linnea Ingmar, David Broman, Oscar Eriksson

**Pull requests**
- Lars: https://github.com/miking-lang/miking/pull/520
  - This discovers some undefined behavior in the compiler. Lars will write up the possible edge cases and bring up as a discussion for a later meeting.
  - We like
- Lars: https://github.com/miking-lang/miking/pull/525
  - We like
- Lars: https://github.com/miking-lang/miking/pull/527
  - We like
- Oscar: https://github.com/miking-lang/miking/pull/524
  - We like
- Linnea: https://github.com/miking-lang/miking/pull/529
  - We like

**Discussion**
- Viktor: create an issue to rename the `smap` functions to not use snake case.

**Pull requests postponed**
- Anders: https://github.com/miking-lang/miking/pull/510
- Daniel: https://github.com/miking-lang/miking-benchmarks/pull/36
- Gizem: https://github.com/miking-lang/miking/pull/528
