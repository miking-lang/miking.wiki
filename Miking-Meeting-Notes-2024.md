## Meeting Notes 2024-01-18

Note-taker: Lars Hummelgren

Participants: Anders Ågren Thuné, Oscar Eriksson, Linnea Stjerna, Lars Hummelgren, David Broman, John Wikman, Gizem Çaylak

**Pull requests**

- Gizem
  - https://github.com/miking-lang/miking-dppl/pull/149
    - Use utests to catch wrong return codes, then we like
  - https://github.com/miking-lang/miking/pull/820
    - We like
- Oscar
  - https://github.com/miking-lang/miking/pull/819
    - We had a long discussion on the syntax
    - Ultimately, we decided to postpone the decision to next week

## Meeting Notes 2024-01-11

Note-taker: Oscar Eriksson

**Pull requests**

Participants: Anders Ågren Thuné, Oscar Eriksson, Linnea Stjerna, Lars Hummelgren, David Broman, John Wikman

- Linnea:
  - https://github.com/miking-lang/miking/pull/817
    - We like
  - https://github.com/miking-lang/mi-ocaml/pull/3
    - We like, depends on #817
  - https://github.com/miking-lang/mi-ocaml/pull/4
    - We like, depends on #3
- Oscar:
  - https://github.com/miking-lang/miking/pull/815
    - We like
  - https://github.com/miking-lang/miking/pull/816
    - We like
  - https://github.com/miking-lang/miking/pull/818
    - Separate out negative number literals, we like on that part, see motivation below. We will discuss the tuple projection label at a later meeting.
    
    
**Discussion**

We add negative number literals because:
1. We can then match on negative integers (right now we can only match on positive integers).
2. We do not have to re-discover negative numbers after transformations, such as constant folding or partial evaluation, and translate these to applications of `negi` or `negf` on positive numbers before, e.g., pretty printing.
3. There is no ambiguity between negative number literals and applications of negation operations `negi` and `negf`.