
## Meeting 2020-02-25
Summary on the recursion part of the meeting today:
- Have a semantic function for a single generic step, and a semantic function for a generic fold
- `smap : (focus -> a) -> term -> term[focus -> a]` (The square brackets mean substitution, but we haven't really solved how this looks in the type system, since we don't have a typesystem) (For the example, replace `term` with `Statement` and `focus` with `Expression`)
- `sfold : (b -> a -> b) -> b -> term[focus -> a] -> b`
- concretely, we will initially implement these as `sem smap_term_focus` and `sem sfold_term_focus`
- with these we can write, e.g., bottom-up fold as `foldbu f = smap (foldbu f) >>> f` (using `>>>` for left-to-right function composition), or counting the number of nodes as `countNodes = foldbu (sfold (+) 1)`