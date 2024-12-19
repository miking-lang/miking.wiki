## Meeting Notes 2024-12-19

Note-taker: Oscar Eriksson

Participants: Lars Hummelgren, Oscar Eriksson, Viktor Palmkvist, Marten Voorberg, John Wikman,  Anders Ågren Thuné, Gizem Caylak

**Pull Requests**
- Didrik
  - https://github.com/miking-lang/miking/pull/883
    - We like, merge
- Oscar
  - https://github.com/miking-lang/miking/pull/871 and https://github.com/miking-lang/miking-dppl/pull/185 
    - move indent conf to *.mc, then we like, merge. In the future, we can consider adding a Github action to enforce these settings.
- Marten
  - https://github.com/miking-lang/miking/pull/882. 
    - Marten will try to rebase this beast on top of Viktor's new build system PR. If there is a problem, we have to revisit this PR. Moreover, the tests should be included in the automatic testing.

**Discussion**
Viktor presented progress on his refactoring of the miking-dppl compiler pipeline, which looks promising.

## Meeting Notes 2024-12-05

Note-taker: Lars Hummelgren

Participants: Lars Hummelgren, Didrik Munther, Oscar Eriksson, Viktor Palmkvist, Marten Voorberg, John Wikman, David Broman

**Pull Requests**
- Didrik
  - https://github.com/miking-lang/miking/pull/879
  - https://github.com/miking-lang/miking/pull/881
    - We like, merge
    - David: Approve PRs to run the workflow

**Discussion**
- https://github.com/miking-lang/miking/issues/880
  - Viktor should check the proposed solution
- Design of extensible compiler interface

## Meeting Notes 2024-11-21

Note-taker: Marten Voorberg

Attendees: John, Viktor P., David, Lars, Oscar, Gizem, Marten, Tim 

**Pull Requests**
- Viktor P. 
  - https://github.com/miking-lang/miking/pull/738 
    - John is concerned that Miking is now the only thing that is tested Miking. See also the comment on PR. A long discussion followed by a "We like" but there should be a sanity check.
   - https://github.com/miking-lang/miking/pull/876
     - We like (I love)
     - There is a performance issue when generating the entire string first before printing it. This much more performant (especially using less space). Maybe we should look at this for compilation. 
- Oscar: 
  - https://github.com/miking-lang/miking/pull/877 - We like
  - https://github.com/miking-lang/miking/pull/878 - We like but check that the flushing is necessary. 
  - https://github.com/miking-lang/miking-dppl/pull/190 - We like
## Meeting Notes 2024-11-14

Note-taker: Gizem Caylak

Participants: John Wikman, Didrik Munther, Marten Voorberg, John Wikman, Viktor Palmkvist, Anders Ågren Thuné, Gizem Caylak, Lars Hummelgren, David Broman

**Pull Requests**
- Gizem: 
  - https://github.com/miking-lang/miking-dppl/pull/188
    - We like, merge.
- Viktor
  - https://github.com/miking-lang/miking/pull/738
    - We like, but should be tested on more machines before merging.
 
**Discussions**
- Deadcode elimination in boot is not conservative: https://github.com/miking-lang/miking/issues/875

## Meeting Notes 2024-11-07

Note-taker: Marten Voorberg

Participants: John Wikman, Didrik Munther, Marten Voorberg, Oscar Eriksson, John Wikman, Viktor Palmkvist, Tim Virgoulay, Gizem Caylak, Lars Hummelgren

**Pull Requests**
- Gizem: https://github.com/miking-lang/miking/pull/872 
  - We like, but functions in `file-ext.mc` should have the `file` prefix. E.g. `readLine` should be named something like `fileReadLine`.
  - Problems occur relating to pprinting and shadowing of intrinsics. We should handle shadowing of intrinsics in the pretty printer. Probably want to make an issue for this. Oskar will make an issue about this
- Tim: https://github.com/miking-lang/miking-dppl/pull/187/files
  - The runtime is around 70s so it can be slow. It should fall under a slow test target. 
  - Tim is a little unsure about the code since he is new to Miking-DPPL. It would be good if someone else reviews the code. Viktor can help form the coding side, although he cannot help much with the probability theory.  
  - We like, but we wait for it to be reviewed by Viktor P. 
- Viktor P: https://github.com/miking-lang/miking/pull/873
  - Dune removed from `mi`. It is however still used when using `boot`. This means there is one less dependency after bootstrapping. 
  - We like, but check that performance is not affected or improved.
- Didrik: https://github.com/miking-lang/miking/pull/868
  - The same stuff as 872 about prefixing applies. 
  - We like, but a prefix should be added.


## Meeting Notes 2024-10-31

Note-taker: Lars Hummelgren

Participants: John Wikman, Didrik Munther, David Broman, Lars Hummelgren, Anders Ågren Thuné, Marten Voorberg, Benjamin Driscoll

**Pull Requests**
- Didrik
  - https://github.com/miking-lang/miking/pull/868
    - Update `readBytes` to return a sequence of integers instead of a String, because using strings may lead to issues with the encoding.
    - Add a timeout to `readBytesBuffered`.

**Discussion**
- Result of a long discussion on syntax:
  - `syn` is used for extensible sum and product types.
  - `erec` is used specifically when we want product types, for convenience.
  - `sem` and `cosem` are used for deconstruction and construction of types.

## Meeting Notes 2024-10-24

Note-taker: John Wikman

Participants: John Wikman, Anders Ågren Thuné, David Broman, Marten Voorberg, Lars Hummelgren, Didrik Munther, Oscar Eriksson

**Pull-Requests:**
- Lars
  - https://github.com/miking-lang/miking-dppl/pull/182
    - We like, but consider to refactor the runtime in the future
- Didrik
  - https://github.com/miking-lang/miking/pull/868
    -  Put on hold, review again when we have more time
- Oscar
  - **NOTE: Oscar's miking PRs should be merged before miking-dppl PRs**
  - https://github.com/miking-lang/miking/pull/869
    -  We like
  - https://github.com/miking-lang/miking/pull/870
    -  We like
  - https://github.com/miking-lang/miking-dppl/pull/183
    -  We like, but check the name on smap first
  - https://github.com/miking-lang/miking-dppl/pull/186
    -  We like
  - https://github.com/miking-lang/miking-dppl/pull/184
    -  We like

## Meeting Notes 2024-10-03

Note-taker: Marten Voorberg

Participants: John Wikman, Anders Ågren Thuné, David Broman, Marten Voorberg, Gizem Çaylak

**Pull-Requests:**
- Marten
  - https://github.com/miking-lang/miking/pull/865
    - MacOS tests fail due to time-out. We like. 
- John
  - https://github.com/miking-lang/miking-docker/pull/17/files
    - We like
  - https://github.com/miking-lang/miking/pull/866
    - We like, but there should be a test case that uses the function in question.

## Meeting Notes 2024-09-26

Note-taker: Lars Hummelgren

Participants: Lars Hummelgren, John Wikman, Anders Ågren Thuné, David Broman, Marten Voorberg, Didrik Munther, Gizem Çaylak, Oscar Eriksson, Benjamin Driscoll

**Pull Requests**
- Gizem
  - https://github.com/miking-lang/miking-dppl/pull/178
    - Includes PR #177 which should be closed
    - Rename files in `PaperFigures`, explain what they are doing, and move them
    - After that, we like
- Oscar
  - https://github.com/miking-lang/miking-dppl/pull/179
    - We like
  - https://github.com/miking-lang/miking-dppl/pull/180
    - We like
  - https://github.com/miking-lang/miking-dppl/pull/181
    - We like

## Meeting Notes 2024-09-19

Note-taker: Oscar Eriksson

Participants: John Wikman, David Broman, Oscar Eriksson, Didrik Munther, and Marten Voorberg 

**Pull Requests**
- Marten
   - https://github.com/miking-lang/miking/pull/859
      - We like, merge
   - https://github.com/miking-lang/miking/pull/860
      - We like, merge
   - https://github.com/miking-lang/miking/pull/863
      - Add documentation to tuple operations, then we like merge
- John
   - https://github.com/miking-lang/miking/pull/864
      - We like, merge
   - https://github.com/miking-lang/miking-dppl/pull/176
      - We like, merge

**Discussions**
We should add an external `file-ext.mc` that reads a bounded number of bytes from stdin.

## Meeting Notes 2024-08-29

Note-taker: Marten Voorberg

Participants: Lars Hummelgren, John Wikman, Gizem Çaylak and Marten Voorberg 

**Pull Requests**

Ready to be merged:
- https://github.com/miking-lang/miking/pull/858/files
- https://github.com/miking-lang/miking/pull/857
- https://github.com/miking-lang/miking-dppl/pull/175

Marten:
- https://github.com/miking-lang/miking/pull/856/files
  We like, but clarify docstring wrt changing size
  Add more test cases (e.g. empty set)
- https://github.com/miking-lang/miking/pull/858/files
  We like.

Gizem: 
- https://github.com/miking-lang/miking/pull/857
  We like.
- https://github.com/miking-lang/miking-dppl/pull/175
  We like.

## Meeting Notes 2024-08-22

Note-taker: Gizem Caylak

Participants: David Broman, Lars Hummelgren, John Wikman, Gizem Çaylak, Marten Voorberg, Yang 

**Discussions**
- Yang is a new member of Miking 🥳
- Wait until someone decides to work on it: https://github.com/miking-lang/miking/issues/832

## Meeting Notes 2024-08-15

Note-taker: Lars Hummelgren

Participants: Viktor Palmkvist, David Broman, Lars Hummelgren, Oscar Eriksson, John Wikman, Gizem Çaylak, Marten Voorberg, Anders Ågren Thuné

**Pull Requests**
- PRs ready to be merged:
    - https://github.com/miking-lang/miking/pull/852
    - https://github.com/miking-lang/miking/pull/853 
    - https://github.com/miking-lang/miking-dppl/pull/173
    - https://github.com/miking-lang/miking-dppl/pull/169 
- Viktor
    - https://github.com/miking-lang/miking/pull/854
        - We like, merge
    - https://github.com/miking-lang/miking/pull/855
        - Document new functions, add tests, add versions without keys
        - Then we like, merge
- Revisited old PRs ready to be merged:
    - https://github.com/miking-lang/miking/pull/848
    - https://github.com/miking-lang/miking/pull/833
        - Sanity check pretty-printed output, double-check that it is tested, merge if it looks good

## Meeting Notes 2024-08-08

Note-taker: Oscar Eriksson

Participants: Viktor Palmkvist, Lars Hummelgren, Oscar Eriksson, Anders Ågren Thuné, Marten Voorberg, David Broman

**Pull Requests**
- Viktor:
    - https://github.com/miking-lang/miking/pull/852
       - We like, merge
    - https://github.com/miking-lang/miking/pull/853
       - We like, merge after tests pass

## Meeting Notes 2024-05-30

Note-taker: Gizem Caylak

Participants: Viktor Palmkvist, Lars Hummelgren, Gizem Caylak, Oscar Eriksson, Anders Ågren Thuné, Marten Voorberg, David Broman, John Wikman

**Pull Requests**
- Anders: 
    - https://github.com/miking-lang/miking/pull/845
	- We liked, merge
- David:  
    - https://github.com/miking-lang/miking/pull/846
        - Change empty -> emptyPA
	- Look into the type error, and then we liked merge. 
- Lars:  
    - https://github.com/miking-lang/miking/pull/847
	- We liked, merge
- Martin:  
    - https://github.com/miking-lang/miking/pull/842
        - Resolve Viktor's comments
        - We liked, but PRs for other repos should be up; then ping David and merge all PRs
- Viktor: Look at the documentation for debugging
    - https://github.com/miking-lang/miking/pull/848
	- We liked, merge
    - https://github.com/miking-lang/miking/pull/793
	- We liked, merge
    - https://github.com/miking-lang/miking-dppl/pull/169
	- We liked, merge
- Gizem: 
    - https://github.com/miking-lang/miking-dppl/pull/173
        - We liked, merge

## Meeting Notes 2024-05-23

Note-taker: Viktor Palmkvist

Participants: Viktor Palmkvist, Lars Hummelgren, Gizem Caylak, Oscar Eriksson, Anders Ågren Thuné, Marten Voorberg, David Broman

**Pull Requests**
- Viktor: https://github.com/miking-lang/miking/pull/841
	- Flag for exit code if anything failed
	- Flag to move logs to a given directory when things fail
	- After that we like
- Gizem: https://github.com/miking-lang/miking-dppl/pull/167
	- We like. There's a known bug and lack of documentation, but both of those will get a new PR.
- Lars: https://github.com/miking-lang/miking/pull/843
	- We like

## Meeting Notes 2024-05-02

Note-taker: Gizem Caylak

Participants: Viktor Palmkvist, Lars Hummelgren, John Wikman, David Broman, Oscar Eriksson, Anders Ågren Thuné, Gizem Caylak, Didrik Munther

**Pull Requests**
- Oscar
  - https://github.com/miking-lang/miking-dppl/pull/166
    - We like.
  - https://github.com/miking-lang/miking/pull/839
    - We like.

## Meeting Notes 2024-04-25

Note-taker: Oscar Eriksson

Participants: Viktor Palmkvist, Lars Hummelgren, John Wikman, David Broman, Marten Voorberg, David Broman (last half)

**Pull Requests**
- Viktor
  - https://github.com/miking-lang/miking/pull/836
    - We like
  - https://github.com/miking-lang/mi-ocaml/pull/5
    - We like
- Marten
  - https://github.com/miking-lang/miking/pull/838
    - We like, David needs enable the github action pipeline.

**Discussion**

We discussed Martins proposed extensions to the MLang syntax.

## Meeting Notes 2024-04-18

Note-taker: John Wikman

Participants: Viktor Palmkvist, Lars Hummelgren, John Wikman, David Broman, Marten Voorberg, Anders Ågren Thuné, Gizem Çaylak, Oscar Eriksson

**Pull Requests**
- Lars
  - https://github.com/miking-lang/miking/pull/835
    - We like
- Oscar
  - https://github.com/miking-lang/miking/pull/831
    - Concerned about the performance of cmpf. Should look at implementing this as an external in the future.
    - Oscar should add a OPT comment for cmpf, then we like.
    - Should be merged together with https://github.com/miking-lang/miking-dppl/pull/161
  - https://github.com/miking-lang/miking/pull/834
    - We like
  - https://github.com/miking-lang/miking-dppl/pull/158
    - Already approved, but should be merged after https://github.com/miking-lang/miking/pull/831
  - https://github.com/miking-lang/miking-dppl/pull/161
    - We like
- Gizem
  - https://github.com/miking-lang/miking-dppl/pull/164
    - Add description from PR as documentation in the repository.
    - We like, but make new PR with the documentation.

**Discussion**
- We want to have a hard requirement on documentation
  - Always require a comment at the top of the file, which describes the file
  - We should continue this discussion at a further time to get a agree on a list of requirements for comments.

## Meeting Notes 2024-04-11

Note-taker: John Wikman

Participants: Viktor Palmkvist, Lars Hummelgren, Gizem Çaylak, John Wikman, David Broman, Marten Voorberg

**Pull Requests**
- Gizem
  - https://github.com/miking-lang/miking-dppl/pull/163
    - This also includes https://github.com/miking-lang/miking-dppl/pull/162.
    - We like
- Oscar
  - https://github.com/miking-lang/miking-dppl/pull/162
    - Not necessary to merge this anymore due to Gizem's PR.
  - https://github.com/miking-lang/miking-dppl/pull/157
    - Oscar should explain this to David, don't merge this now.
  - https://github.com/miking-lang/miking/pull/831
  - https://github.com/miking-lang/miking/pull/834
    - These 2 above are on hold until Oscar is present

## Meeting Notes 2024-04-04

Note-taker: Lars Hummelgren

Participants: Oscar Eriksson, John Wikman, Anders Ågren Thuné, Marten Voorberg, Lars Hummelgren, Didrik Munther, Gizem Çaylak

**Pull Requests**
- Oscar
  - https://github.com/miking-lang/miking/pull/831
    - Rename comparison function to `cmpf`
    - Move the code to the same place as the `cmpfApprox` function (in `math.mc`)
    - Add test cases
    - Then, we like
  - https://github.com/miking-lang/miking-dppl/pull/157
    - We like
  - https://github.com/miking-lang/miking-dppl/pull/158
    - Depends on #831 in Miking
    - In the future, it might be nice to put the implementation in the Miking repo
    - We like
- John
  - https://github.com/miking-lang/miking-docker/pull/15
  - https://github.com/miking-lang/miking-docker/pull/16
  - https://github.com/miking-lang/miking/pull/833
    - We like

## Meeting Notes 2024-03-21

Note-taker: Viktor Palmkvist

Participants: David Broman, Viktor Senderov, Gizem Caylak, Oscar Eriksson, John Wikman, Anders Ågren Thuné, Marten Voorberg, Lars Hummelgren

**PRs**
- Viktor S: https://github.com/miking-lang/miking/pull/829
	- Create issue in treeppl and reference in the fix, since the error is *probably* there, then we like.
- Viktor S: https://github.com/miking-lang/miking-dppl/pull/154
	- Handle the `n` parameter in the function, even if there's no command line parameter to specify it, remove changelog for now, then we like.
- Oscar: https://github.com/miking-lang/miking/pull/828
	- Wait with changing copyright, add complexity documentation for the added functions, then we like
- Oscar: https://github.com/miking-lang/miking-dppl/pull/155
	- Check for commented out code, and create an issue specifying the dependencies that created the weird parameter order type error problem, and talk with Gizem. After that ping David and we like.
- Lars: https://github.com/miking-lang/miking/pull/827
	- We like

**Discussion**
- Changelog: is this a thing we want to have, given the extra work? At what point would we commit to keeping such a thing updated?

## Meeting Notes 2024-03-14

Note-taker: Oscar Eriksson

Participants: Gizem Çaylak, Viktor Palmkvist, Lars Hummelgren, Oscar Eriksson, John Wikman, Marten Voorberg

**Pull requests**
- Gizem: https://github.com/miking-lang/miking-dppl/pull/152 (draft)
    - We discussed the PR and like the draft after adding `--prune` versions of all coreppl-to-mexpr tests run with `make test`.

**Discussion**
For the task force working on MLang parsing to make progress, we propose the following steps going forward.
- Extend bootparser with MLang
- Extend symbolize with MLang
- Extend type-checker (check that compositions are valid)
- Add generation of MExpr from MLang

At a later stage, we need to port some or all things related to externals from boot.

## Meeting Notes 2024-03-07

Note-taker: John Wikman

Participants: Gizem Çaylak, David Broman, Viktor Palmkvist, Lars Hummelgren, Oscar Eriksson, John Wikman, Anders Ågren Thuné

**Pull requests**
- Gizem: https://github.com/miking-lang/miking-dppl/pull/152
    - We like

**Discussion**
 - John:
    - Externals system, recap and discussed next steps
    - David will open a GitHub issue with some initial ideas and requirements
 - David:
    - Miking paper next steps
    - Issue for previous deadline was that we could not boostrap the compiler with the type system implementation at that time
    - Discussed using the effects system
    - Proposal is to go ahead with the effects system

## Meeting Notes 2024-02-29

Note-taker: Viktor Palmkvist

Participants: Anders Ågren Thuné, John Wikman, Oscar Eriksson, Lars Hummelgren, Linnea Stjerna

**Pull requests**
- Anders: https://github.com/miking-lang/miking/pull/807
	- Needs integration into automatic testing, then we like

**Other**
We'd like a short reference description on the documentation site, but we don't think the PR should be blocked on that.

## Meeting Notes 2024-02-15

Note-taker: Anders Ågren Thuné

Participants: Anders Ågren Thuné, Lars Hummelgren, Viktor Palmkvist, John Wikman, David Broman

**Pull requests**
None

**Discussion**
We discussed the tuple projection issue, and decided to adopt John's [first suggestion](https://github.com/miking-lang/miking/pull/819#issuecomment-1900087424) since it would be self-consistent and remove one case of syntactic sugar.

We decided to not adopt his third suggestion for now.

We discussed how to prevent breakage in dependent projects.  We talked about adopting proper versioning and (hopefully stable) releases that third-party projects can depend on.


## Meeting Notes 2024-02-08

Note-taker: Viktor Palmkvist

Participants: Anders Ågren Thuné, Oscar Eriksson, Linnea Stjerna, Lars Hummelgren, David Broman, John Wikman, Gizem Çaylak

**Pull requests**
- Anders: https://github.com/miking-lang/miking/pull/822
	- We like
- Oscar: https://github.com/miking-lang/miking/pull/821
	- Change to use `Result` rather than `Either`, then we like
	- CorePPL needs a corresponding change (@Gizem will do it), the other repos seem to be fine.

**Discussion**
We discussed the tuple projection issue, and we are leaning towards John's [first suggestion](https://github.com/miking-lang/miking/pull/819#issuecomment-1900087424) since it would be self-consistent and remove one case of syntactic sugar.

We're kind of liking his third suggestion, in the same post, independently of the first, but that can be a separate discussion.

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