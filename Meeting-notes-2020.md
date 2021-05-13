## Meeting Notes 2020-02-19
Note-taker: Daniel Lundén 

1. Reviewing policy:
   - Write in Slack when PR ready, ask for review.
2. New PRs:
   - [Accept] #36 Pretty printer for MExpr.
   - [Accept] #43 Replace environment with a context and add float arithmetic.
3. Recursion schemes:
   - Read up and discuss on future meeting (Viktor lead?)
4. Term equivalence:
   - Write separate eq checks for own types.
   - Have as a semantic function (+ ordering).
5. k-CFA:
   - Seems like a good idea in general, will discuss further on future meeting (Daniel lead?)
6. Mutability:
   - Implement everything with immutable data structures for now.
7. Syntactic sugar (record with):
   - To be continued. Merge operator?
8. Default values, types:
   - Will be discussed on Slack.

### Upcoming meetings
2020-02-25, 13:00-15:00
- Recursion schemes
- k-CFA (edited) 


***
## Meeting Notes 2020-02-25
Note-taker: Viktor Palmkvist
Summary on the recursion part of the meeting today:
- Have a semantic function for a single generic step, and a semantic function for a generic fold
- `smap : (focus -> a) -> term -> term[focus -> a]` (The square brackets mean substitution, but we haven't really solved how this looks in the type system, since we don't have a typesystem) (For the example, replace `term` with `Statement` and `focus` with `Expression`)
- `sfold : (b -> a -> b) -> b -> term[focus -> a] -> b`
- concretely, we will initially implement these as `sem smap_term_focus` and `sem sfold_term_focus`
- with these we can write, e.g., bottom-up fold as `foldbu f = smap (foldbu f) >>> f` (using `>>>` for left-to-right function composition), or counting the number of nodes as `countNodes = foldbu (sfold (+) 1)`

***

##
