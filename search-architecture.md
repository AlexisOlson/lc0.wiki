# Search architecture

*Why lc0's search has been hard to experiment with for seven years running: PUCT (Predictor + UCT) is hardcoded and duplicated across the tree walk, issue #1734 proposes prying the search *heuristic* apart into swappable classes, and a separate, older thread asks whether the single-parent tree should become a DAG (a directed acyclic graph) at all.*

## Synthesis

### The monolith: PUCT hardcoded across the search code

The recurring community diagnosis is not a shortage of search ideas but a code structure that makes trying them expensive. The earliest concrete evidence is videodr0me's 2018 observation that the PUCT formula is computed independently in several places and could be consolidated into one function<sup>1</sup>.

> <sup>1</sup> “1) the PUCT formula is calculated at least in three different places: PickNodeToExtend, PrefetchIntoCache, SendMoveStats  and maybe somewhere else. This could be consolidated into one fuction/method” — **videodr0me**, [#dev-public · 2018-06-05](https://discord.com/channels/425419482568196106/425419999096733706/453690507428888576)

naphthalin later named the symptom this coupling produces: strategy-specific parameters that cannot be combined<sup>1</sup>. When he filed issue #1734 in 2022, the issue framed this as rendering casual experiments unfeasible and forcing contributors to keep experimental branches mergeable with master<sup>2</sup>.

> <sup>1</sup> “in fact, one of the underlying issues leading me to #1734 is exactly that implementing different strategies for certain parts require adding parameters, which then aren't to be used together because they are specific for one specific strategy” — **naphthalin**, [#dev-public · 2022-04-22](https://discord.com/channels/425419482568196106/425419999096733706/967126053258678322)
>
> <sup>2</sup> “This effectively renders casual experiments unfeasible, and on top requires a major effort in maintaining branches mergeable with `master`, which increases the difficulty of contributing to Leela's search.” — **Naphthalin**, [Issue #1734](https://github.com/LeelaChessZero/lc0/issues/1734)

The diagnosis proved durable and shared well beyond its author. In 2024 transinfinitum named the same difficulty as one of the main problems with improving search, pointing back to #1734<sup>1</sup>. By 2025 borg323 stated the rewrite's objective in the same terms<sup>2</sup>. And as late as November 2025 naphthalin was still asking that the PUCT-specific parts be modularized along the lines of #1734<sup>3</sup>, an indication the monolith persists even mid-rewrite.

> <sup>1</sup> “One of the main problems with improving search right now is that it is so difficult to tinker with (see PR1734: https://github.com/LeelaChessZero/lc0/issues/1734 ).” — **transinfinitum**, [#dev-public · 2024-02-25](https://discord.com/channels/425419482568196106/425419999096733706/1211473141986238484)
>
> <sup>2</sup> “The rewrite so far was focusing on the lc0 interfaces to allow parallel search implementations and make them cleaner. The search rewrite objective is to make the search itself more modular to allow easier experimentation.” — **borg323**, [#dev-public · 2025-04-13](https://discord.com/channels/425419482568196106/425419999096733706/1360958783106580643)
>
> <sup>3</sup> “About the code duplication in search: It would be great if we could at least modularize the PUCT specific parts, something along the lines of issue 1734” — **naphthalin**, [#variegated-court · 2025-11-11](https://discord.com/channels/425419482568196106/1001823037097783378/1437818580195344424)

### Issue #1734: four swappable classes, and the recalculation loop's double life

naphthalin announced the first write-up of #1734 in April 2022, asking for comments before collecting the code sections each part would touch<sup>1</sup>. The subject of the proposal is the search *heuristic*, not the shape of the tree. Its aim is modularization so that combinations of search-algorithm changes can be tested<sup>2</sup>. Naphthalin's write-up enumerates four such classes: move-to-play selection, move-to-explore (PUCT), result propagation, and node-value recalculation<sup>3</sup>. This page follows two of those threads in depth — the PUCT-formula replacement and the recalculation loop; move-to-play selection strategies and result-propagation strategies are catalogued in the issue itself but not expanded on this page.

> <sup>1</sup> “I finished my first write-up of <https://github.com/LeelaChessZero/lc0/issues/1734>, and would be thankful for comments on the conceptual side. Next step is then to collect the code sections touched by the different parts.” — **naphthalin**, [#dev · 2022-04-24](https://discord.com/channels/425419482568196106/438088534755377204/967797953806893066)
>
> <sup>2</sup> “1734 is about the modularization in order to test combinations of search algorithm changes” — **naphthalin**, [#variegated-court · 2026-03-08](https://discord.com/channels/425419482568196106/1001823037097783378/1480156467318227076)
>
> <sup>3</sup> “I have identified the following aspects of Lc0's search code which IMO would profit from being extracted... 1. Selection of move to play. Currently, we're using two strategies: most visits, and with temperature... 2. Selection of move to explore. Currently, this uses PUCT... 3. Result propagation. Currently, this follows the general MCTS principle of averaging all outcomes... 4. Node value recalculation. This doesn't yet exist, but in the case of leaving averaging behind... this would need to be added, and multiple strategies are possible.” — **naphthalin**, [GitHub Issue #1734](https://github.com/LeelaChessZero/lc0/issues/1734) (2022-04-20)

Making the PUCT formula replaceable is one such swappable piece, and because the search need not know where a node's scores come from, the same replaceability also admits stochastic exploration strategies<sup>1</sup>. A separate piece is the node-recalculation loop, which naphthalin ties explicitly to #1734<sup>2</sup>. This is a search-heuristic refactor, covering the exploration formula and the machinery that propagates and recalculates node values. It does not itself propose turning the single-parent tree into a DAG; the DAG/transposition question is a distinct thread with its own earlier history (next section).

> <sup>1</sup> “so, implementing issue 1734 by making the PUCT formula replaceable actually also allows stochastic exploration, since the search doesn't need to know where the nodes' scores come from” — **naphthalin**, [#dev · 2023-01-21](https://discord.com/channels/425419482568196106/438088534755377204/1066477829077864488)
>
> <sup>2</sup> “which requires some sort of "recalculation loop" as described in issue 1734” — **naphthalin**, [#dev-public · 2022-09-19](https://discord.com/channels/425419482568196106/425419999096733706/1021393663382786128)

That recalculation-loop piece has a double life. As early as March 2021 naphthalin listed a node recalculation loop among the architectural changes a search feature would need<sup>1</sup>, and by December 2021 he had tied it to transposition reuse, pairing an update-just-the-path-you-came propagation strategy with a recalculation loop<sup>2</sup>. Both predate the April 2022 write-up; the September 2022 message then folds the same term into #1734's framing. This crossover is disagreement D3 below.

> <sup>1</sup> “Change 2 needs some "uncertainty head" in the NN, change 3 a "node recalculation loop".” — **naphthalin**, [#dev-public · 2021-03-19](https://discord.com/channels/425419482568196106/425419999096733706/822632387321266187)
>
> <sup>2</sup> “I personally am strongly in favour of the "update just the path you came" update propagation strategy, and instead employ a recalculation loop for nodes to profit from knowledge which has been accumulated to the child in question since the last visit to this path through transposition lines” — **naphthalin**, [#dev-public · 2021-12-08](https://discord.com/channels/425419482568196106/425419999096733706/918099389166276648)

The blocker relationship shows up in naphthalin's own sequencing: #1734 has to be addressed first, a task he does not feel qualified for, before his soft-minimax features can follow<sup>1</sup>.

> <sup>1</sup> “quick reminder: issue 1734 needs to be addressed first (and I don't feel qualified for that task); after that, I'll happily add in the soft minimax features.” — **naphthalin**, [#dev-public · 2023-07-17](https://discord.com/channels/425419482568196106/425419999096733706/1130546122901958806)

### The parallel structural thread: tree vs DAG, transpositions, and repetition

oscardssmith opened the structural question in 2018: why does lc0 store nodes in a tree rather than a directed acyclic graph, given how many lines are permutations and the smaller memory a DAG would use<sup>1</sup>. mooskagh's terse counterpoint named the obstacle that would recur for years<sup>2</sup>: repetition and history dependence break the assumption that identical positions are interchangeable. This is disagreement D1 below.

> <sup>1</sup> “unrelated question: Is there a reason we store nodes in a tree rather than a directed acyclic graph?
> It seems like a DAG would do better given how many lines are permuations
> and it would have smaller memory impact too” — **oscardssmith**, [#dev · 2018-10-27](https://discord.com/channels/425419482568196106/438088534755377204/505864722915000320)
>
> <sup>2</sup> “The problem is that game search tree is not a DAG” — **mooskagh**, [#dev · 2018-11-08](https://discord.com/channels/425419482568196106/438088534755377204/510160992425082880)

The most complete statement of what a DAG would cost comes from naphthalin's 2021 enumeration of three obstacles at once: the result-backup strategy, the NN-cache lifetime of a multi-parent node, and history-dependent draws by repetition<sup>1</sup>.

> <sup>1</sup> “a DAG implementation needs a different result backup strategy than the "only update the path to the new leaf node" strategy. The MCGS graph paper shows one possibility to ensure tree consistency with the averaging strategy, but it still relies on the search reaching the transposition node often enough as it only does a small portion of the Q update per iteration per visit.
> - tree reuse is always a big hassle in Lc0, but it's a feature we can't simply ignore because it is too useful. The current NN cache has no problems with throwing old entries away; however, with transposition tables we would need to know when to keep a NN cache entry and when to release it, as a Node (subtree) can have multiple parents (paths to it), and we only want to throw it away if all parents are gone. Currently, when deleting a node, we can simply delete all child nodes as well.
> - draws by repetition are history dependent in chess; a DAG implementation can't reflect that. We therefore would need a good heuristic for 2fold/3fold draw heuristics which don't fail us in critical situations.” — **naphthalin**, [#dev-public · 2021-04-30](https://discord.com/channels/425419482568196106/425419999096733706/837696981391900773)

On backup, the favoured direction is to update only the traversed path rather than propagate a result to every parent, leaning on the recalculation loop to pick up accumulated knowledge. naphthalin describes the MCGS (Monte Carlo Graph Search) correction-update as the mechanism<sup>1</sup>.

> <sup>1</sup> “MCGS is a good approach; if the current subtree value differs too much from the value we stored in the edge, we do a "correction" update by giving a much stronger signal than a single update would give, and if the difference is small enough, we actually traverse into the subtree.” — **naphthalin**, [#dev-public · 2021-04-30](https://discord.com/channels/425419482568196106/425419999096733706/837710124582699019)

The repetition/transposition hazard drew concrete proposals. fischerandom named the semantic trap of naive transposition merging: a transposition table may correctly find that a later line reaches an earlier position, but the search must not treat the two lines as the same<sup>1</sup>. oscardssmith's early candidate fix was to split the DAG node when a path-dependent (2-move) situation is detected<sup>2</sup>. tilps_kilm cited Stockfish's is_draw method as a reference point for the repetition heuristic, not as an engine-strength comparison<sup>3</sup>. This exact-versus-pragmatic tension is disagreement D4 below.

> <sup>1</sup> “If using a transport table (TT), then in line “B” _after_ 2. e4 the transport table finds the transposition to line “A”. All good. However, the search algorithm must not think that “B” is the same as “A”. That would be a” — **fischerandom**, [#dev-public · 2019-07-24](https://discord.com/channels/425419482568196106/425419999096733706/603653987727835169)
>
> <sup>2</sup> “I think the solution there is to split the dag if 2 move situations are found” — **oscardssmith**, [#dev-public · 2019-02-22](https://discord.com/channels/425419482568196106/425419999096733706/548625688391843864)
>
> <sup>3</sup> “stockfish is_draw method is kind of interesting - it treats 2 fold repetition as draw, if the 2 repeats are both found during the search, only requiring 3 fold if two of the repetitions happened before search starts expanding the tree.” — **tilps_kilm**, [#dev-public · 2018-04-06](https://discord.com/channels/425419482568196106/425419999096733706/431736023546986497)

The tension is not merely theoretical. danielmonroe asked whether search regards positions that differ only in their plies-until-the-50-move-rule as distinct<sup>1</sup>, then implemented a feature that reuses evals from transpositions with close but unequal rule-50 plies, reporting +20% nodes/second on startpos and over +50% on transposition-heavy endgames<sup>2</sup>. Separately, a community fork attempted DAG backpropagation directly, working the tree-to-DAG problem outside the official rewrite<sup>3</sup>.

> <sup>1</sup> “Does search regard positions with different plies until 50 move rule as distinct?” — **danielmonroe**, [#dev-public · 2023-04-12](https://discord.com/channels/425419482568196106/425419999096733706/1095601187807563786)
>
> <sup>2</sup> “I've implemented a search feature which reuses evals from transpositions with close but unequal rule 50 plies. Right now the first 64 rule 50 ply values are partitioned into 8 groups of size 8. Right now I am seeing +20% nodes/second on startpos and over +50% nodes/second on endgames heavy in transpositions” — **danielmonroe**, [#dev · 2023-07-14](https://discord.com/channels/425419482568196106/438088534755377204/1129408923326226545)
>
> <sup>3</sup> “My first naive attempt to make backpropagation work when we move from tree to DAG can be found at https://github.com/Etcaqab/lc0/commits/parentless-backpropagation (diff against PR1639 skipping some cosmetic changes at h” — **Deleted User**, [#dev-public · 2021-12-08](https://discord.com/channels/425419482568196106/425419999096733706/918240883147694180)

### The rewrite in practice: dag-preview ships, PUCT modularization lags

The 2025 rewrite delivered the DAG half and the heuristic-modularization half at different speeds. In April 2025 borg323 solicited community crash-and-bug testing of a `dag-preview` build now merged into master and downloadable as a CI artifact<sup>1</sup>. mooskagh described what had landed: `dag-preview` is one of several selectable search algorithms alongside `classic`, `valuehead`, and `policyhead`, and it keeps the `preview` label because it still mishandles threefold repetitions<sup>2</sup>. That flaw ties straight back to the repetition hazard the DAG thread had flagged for years.

> <sup>1</sup> “Now it is my turn to ask for some tests, again looking for crashes and bugs, but this time with `dag-preview` instead of `classic`. This is now merged in master if you build from source, an artifact can be downloaded from <https://ci.appveyor.com/project/LeelaChessZero/lc0/builds/51907449>.” — **borg323**, [#dev-log · 2025-04-17](https://discord.com/channels/425419482568196106/445928688115122176/1362630965607796956)
>
> <sup>2</sup> “In thе `master` branch (and in <https://ci.appveyor.com/project/LeelaChessZero/lc0/builds/51907449>), we now have `dag-preview` search algorithm (in additional to classic, valuehead and policyhead)
> - To activate it, rename the binary to something that contains `dag-preview`, for example `lc0-dag-preview.exe`. Try running it without GUI and confirm that it prints `Running engine with search algorithm=dag-preview`.
> - It's a DAG algorithm that lived in a separate branch up to now. It still has its problems (mishandling of threefold repetitions, recently discovered issue with handling running out of memory), that's why it has "`preview`" in its name.” — **mooskagh**, [#dev-log · 2025-04-18](https://discord.com/channels/425419482568196106/445928688115122176/1362698488550260777)

The community read `dag-preview` as delivered through the rewrite rather than as an independent effort. skylerstarking asked whether it was the pre-existing out-of-branch implementation reworked for the ongoing search rewrite, or a more total rewrite of the DAG<sup>1</sup>; alphazero971 answered that the DAG is MCGS and that `dag-preview` had not yet fully switched to the new API that master already uses<sup>2</sup>.

> <sup>1</sup> “So is the DAG preview mentioned in dev-log essentially the same implementation we’ve had for a while outside of the main branch, just reworked to compatible with the ongoing search rewrite, or is it a more total rewrite of the DAG implementation itself?” — **skylerstarking**, [#dev-public · 2025-04-18](https://discord.com/channels/425419482568196106/425419999096733706/1362753075802280078)
>
> <sup>2</sup> “dag is mcgs, iirc `dag-preview` is dag but not fully switched to the new api which has already been done with master I think” — **alphazero971**, [#dev-public · 2025-04-30](https://discord.com/channels/425419482568196106/425419999096733706/1367248257222443031)

On the heuristic-modularization half, naphthalin repeatedly framed the rewrite as the enabler of deferred experiments. He called making the search heuristic replaceable an important motivation for the rewrite<sup>1</sup>, expected it to make experimenting with different eval-aggregation schemes possible<sup>2</sup>, and named a concrete downstream plan: a Contempt variant using asymmetric search, to be written once the rewrite makes such strategies easier<sup>3</sup>. borg323 had warned already in 2022 that the DAG prototype would be very unlikely to merge without a complete rewrite<sup>4</sup>, and in mid-2025 naphthalin confirmed that any such search modification was still too cumbersome to experiment with pre-modularization<sup>5</sup>.

> <sup>1</sup> “... which is why making the search heuristic replaceable is an important motivation for the rewrite as well.” — **naphthalin**, [#dev-public · 2024-12-25](https://discord.com/channels/425419482568196106/425419999096733706/1321530939607617599)
>
> <sup>2</sup> “Which is exactly why experimenting with different eval aggregation schemes will hopefully be possible after the rewrite 🙂” — **naphthalin**, [#dev-public · 2024-12-25](https://discord.com/channels/425419482568196106/425419999096733706/1321530256984903811)
>
> <sup>3</sup> “once we have the engine rewrite and an easier way to implement asymmetric search strategies, I definitely intend to write a version using Contempt which only allows "normal" moves for the non-perspective side” — **naphthalin**, [#dev-public · 2025-01-30](https://discord.com/channels/425419482568196106/425419999096733706/1334537767421607999)
>
> <sup>4</sup> “The current version is a prototype, too early for performance tests. Moreover, I would be very surprised if it gets merged without a complete rewrite.” — **borg323**, [#dev-public · 2022-04-29](https://discord.com/channels/425419482568196106/425419999096733706/969516162847240192)
>
> <sup>5</sup> “any sort of search modification like that is too cumbersome to experiment with right now (i.e. pre modularization rewrite)” — **naphthalin**, [#odds-bots · 2025-07-28](https://discord.com/channels/425419482568196106/1393640639274422352/1399412930792914975)

The status reports show the two halves lagging apart. In May 2025 borg323 reported the DAG code still not considered stable, hence the `dag-preview` name, with classic/dag code still duplicated, mainly in the stoppers (the components that decide when to end a search) and search parameters<sup>1</sup>. By November 2025 he had cleared the low-hanging classic/dag duplication (options and stoppers) but floated keeping search contempt as a separate maintained search rather than merging it, judging a separate tree easier to maintain long-term (disagreement D2 below)<sup>2</sup>. Earlier that same window, in October 2025, he had noted that selfplay was still hardcoded to use classic search even in v0.32, so the swappability goal was not yet complete everywhere<sup>3</sup>.

> <sup>1</sup> “the dag code is not considered stable, which is why is is under the name `dag-preview` (will change in a future release). I still have some issues reported that need to be evaluated and addressed, and I expect a lot more as we move towards a release (see point 4).
> 1. Reduce code duplication between dag and classic: This is mainly for stoppers and search parameters. The stoppers code is nearly identical, but requires access to the `Node` in a very central spot to get some constants for the memory size estimation.” — **borg323**, [#dev-log · 2025-05-30](https://discord.com/channels/425419482568196106/445928688115122176/1377970807409610883)
>
> <sup>2</sup> “I think I did all the low hanging fruit for classic/dag duplication (that is the options and stoppers) but maybe I missed something. Everything else would need careful design to avoid being slower. I think I can do search contempt with more code reuse and anyway I'm not sure we need to merge it: a tree with it as a separate search will be easier to maintain long term.” — **borg323**, [#variegated-court · 2025-11-11](https://discord.com/channels/425419482568196106/1001823037097783378/1437828434972639437)
>
> <sup>3</sup> “Selfplay is hardcoded to use classic search, so it shouldn't make a difference if the executable is renamed. However it is very likely that nobody tested value/policy only mode after the rewrite (in v0.32).” — **borg323**, [#test-discuss · 2025-10-19](https://discord.com/channels/425419482568196106/539960268982059008/1429448417595359353)

### Payoff: what swappable search heuristics unlock

The concrete reason the refactor matters beyond code hygiene is that it is the prerequisite for testing exploration strategies other than PUCT. The prior work predates the issue: in 2019 naphthalin pointed to his betaMCTS branch, a soft transition from averaging toward minimax<sup>1</sup> (see [[backup-operators]] for the full betaMCTS thread), roughly three years before #1734 formally named the modularization problem. On the stochastic side, he named the condition under which a Gumbel-style method would pay off<sup>2</sup>. The follow-on experiment that tests exactly that on a Python toy with a swappable heuristic is covered in [[root-selection-gumbel]] (Track B).

> <sup>1</sup> “@TransInfinitum you might want to take a look at my betaMCTS branch for leela zero 😃 i didn't write it down otherwise, but it's a soft transition from averaging to minimax with a few nice theoretical properties” — **naphthalin**, [#dev-public · 2019-08-22](https://discord.com/channels/425419482568196106/425419999096733706/614081387108237313)
>
> <sup>2</sup> “Gumbel would be an improvement if we  found a stochastic exploration strategy which per node is better than PUCT” — **naphthalin**, [#publications-discuss · 2022-08-26](https://discord.com/channels/425419482568196106/456135840012173313/1012707318699401298)

## Disagreements

*Status: `held` = an active tension neither side has resolved; `open` = still being actively decided; `resolved(evidence)` = the chronology settles it. The "(naph seed)" annotation on D2 marks a disagreement whose two sides are both drawn from the same author at different times, not two people in dialogue.*

### D1 — oscardssmith ↔ mooskagh · status: held

**Crux:** should lc0's single-parent search tree become a DAG to reuse transpositions, or does chess's repetition/history-dependence make that unsound?

The DAG proposal:<sup>1</sup>

> <sup>1</sup> “Is there a reason we store nodes in a tree rather than a directed acyclic graph?” — **oscardssmith**, [#dev · 2018-10-27](https://discord.com/channels/425419482568196106/438088534755377204/505864722915000320)

The counterpoint naming the obstacle:<sup>1</sup>

> <sup>1</sup> “The problem is that game search tree is not a DAG” — **mooskagh**, [#dev · 2018-11-08](https://discord.com/channels/425419482568196106/438088534755377204/510160992425082880)

### D2 — converge classic/dag ↔ keep them separate · borg323 (naph seed) · status: open

**Crux:** once `dag-preview` exists alongside `classic`, should the rewrite converge them into one unified class hierarchy, or is keeping them as separate maintained search implementations the more sustainable long-term design?

The modularity/parallel-implementations objective:<sup>1</sup>

> <sup>1</sup> “The search rewrite objective is to make the search itself more modular to allow easier experimentation.” — **borg323**, [#dev-public · 2025-04-13](https://discord.com/channels/425419482568196106/425419999096733706/1360958783106580643)

The keep-separate position:<sup>1</sup>

> <sup>1</sup> “I'm not sure we need to merge it: a tree with it as a separate search will be easier to maintain long term.” — **borg323**, [#variegated-court · 2025-11-11](https://discord.com/channels/425419482568196106/1001823037097783378/1437828434972639437)

### D3 — recalculation loop: DAG/transposition origin ↔ #1734 deliverable · status: resolved(evidence)

**Crux:** is the recalculation loop fundamentally a DAG/transposition mechanism (its 2021 origin) or a #1734 PUCT-refactor deliverable (its later home)? The chronology settles that it originated in the transposition thread and was later folded into #1734's framing.

The 2021 precursors, in the transposition context:<sup>1</sup><sup>2</sup>

> <sup>1</sup> “Change 2 needs some "uncertainty head" in the NN, change 3 a "node recalculation loop".” — **naphthalin**, [#dev-public · 2021-03-19](https://discord.com/channels/425419482568196106/425419999096733706/822632387321266187)
>
> <sup>2</sup> “employ a recalculation loop for nodes to profit from knowledge which has been accumulated to the child in question since the last visit to this path through transposition lines” — **naphthalin**, [#dev-public · 2021-12-08](https://discord.com/channels/425419482568196106/425419999096733706/918099389166276648)

The later fold into #1734:<sup>1</sup>

> <sup>1</sup> “which requires some sort of "recalculation loop" as described in issue 1734” — **naphthalin**, [#dev-public · 2022-09-19](https://discord.com/channels/425419482568196106/425419999096733706/1021393663382786128)

### D4 — exact semantic separation ↔ pragmatic repetition heuristic · status: held

**Crux:** how much history-fidelity should a transposition-merging DAG sacrifice for efficiency: exact separation of strategically distinct lines, or a pragmatic 2-fold/3-fold-style heuristic?

The exact-separation hazard:<sup>1</sup>

> <sup>1</sup> “the search algorithm must not think that “B” is the same as “A”.” — **fischerandom**, [#dev-public · 2019-07-24](https://discord.com/channels/425419482568196106/425419999096733706/603653987727835169)

The pragmatic candidates, node-splitting and a Stockfish-style rule:<sup>1</sup><sup>2</sup>

> <sup>1</sup> “I think the solution there is to split the dag if 2 move situations are found” — **oscardssmith**, [#dev-public · 2019-02-22](https://discord.com/channels/425419482568196106/425419999096733706/548625688391843864)
>
> <sup>2</sup> “stockfish is_draw method is kind of interesting - it treats 2 fold repetition as draw” — **tilps_kilm**, [#dev-public · 2018-04-06](https://discord.com/channels/425419482568196106/425419999096733706/431736023546986497)

## Related

[[puct-formula]] · [[fpu]] · [[backup-operators]] · [[contempt-wdl]] · [[policy-decay]] · [[root-selection-gumbel]] · [[papers]] · [[index|Home]]
