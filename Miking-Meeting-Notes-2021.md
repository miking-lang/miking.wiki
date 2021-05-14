***
## Meeting Notes 2021-01-14
Note-taker: Daniel Lundén

Pull Requests
- https://github.com/miking-lang/miking/pull/233. We like, merge.

Discussions
- We will use prefix syntax for patterns.
- Use the keywords andp, orp, notp. These will be binary. Syntactic sugar for variadic versions could be an option if needed.
- PatSeqEdge = concatp , PatSeqTot = [].

TODO
- Move meeting notes to GitHub

Postponed discussions
- Something about sequences (Lars, Oscar, David).
- Performance problems in pprint.

***
## Meeting Notes 2021-01-19
Note-taker: Linnea Ingmar

- We looked at performance issues (see this thread). We came up with a plan with
  a few things to try: 1) avoid some iterations through the environment by
  essentially merging pprintEnvLookup and pprintEnvFree, and 2) replace the
 AssocMaps in the environment by HashMaps.
- Lars and Oscar briefly talked about the Rope data structure (to be used as
  the internal sequence data structure).
- The meeting trailed off into a discussion about universal collection types.
  Viktor will maybe write down some ideas somewhere.


***
## Meeting Notes 2021-01-26
Note-taker: Lars Hummelgren

Pull Requests

https://github.com/miking-lang/miking/pull/234
- Update README
- Fix cyclic references in printing
- Then we like, merge

Discussions
- Status of release tasks
1. Not relevant anymore, we will use Boot parsing library instead
2. A list of requirements have been established
3. -
4. Will start working on this next week
5. For the release, make sure that the Boot version is in good shape
6. Plan on compilation of records & data types to OCaml
7. -
8. -
9. Wait until next release
10. -
11. -

Type annotations
- We discussed whether to add type tags to every AST node or use let ascriptions
- Lars will add type tags to AST nodes

Discussion on container types
- Sequences
  - Immutable
  - Uses ropes internally
  - Bigarrays when element type is ints and floats
  - Arrays otherwise
- Tensors
  - Mutable
  - Supports variable number of dimensions (1-16)
  - Only supports ints and floats for now

***
## Meeting Notes 2021-01-28
Note-taker: Oscar Eriksson

* Drafts
** https://github.com/miking-lang/miking/pull/235
Brings down the time from 20s to 4s.
Looking at the performance plot for `expr2str` it seems that the runtime
complexity is quadratic, we expected it to be O(nlogn). Linnea will run another test to check this.

The next steps:
Guarantee uniqueness in the current scope only (free variables still need to be unique globally).
** https://github.com/miking-lang/miking/pull/236

Looks good but probably attach types to each node and not just let expressions.