# Backup operators

*How lc0 propagates a leaf evaluation back up the tree (plain incremental averaging), why that operator is co-adapted with PUCT (Predictor + UCT) rather than freely swappable, and the decade of attempts to replace it that keep failing on the same constraint.*

## Formula

Scope: how lc0 propagates a leaf evaluation back up the path at the pinned release `v0.31.2`. The search code lives under `src/mcts/` at this tag.

**Backup rule (incremental running average).** On each visit, a node stores three running averages: `wl_` (the win/loss expectation, i.e. W minus L), `d_` (draw probability), and `m_` (expected plies remaining). A backup of value `v`, draw `d`, moves-left `m` with `multivisit` visits updates each in place before N is incremented [src:src/mcts/node.cc#L356-L365](https://github.com/LeelaChessZero/lc0/blob/v0.31.2/src/mcts/node.cc#L356-L365):

```
wl_ += multivisit * (v  - wl_) / (n_ + multivisit);
d_  += multivisit * (d  - d_ ) / (n_ + multivisit);
m_  += multivisit * (m  - m_ ) / (n_ + multivisit);
n_  += multivisit;
n_in_flight_ -= multivisit;
```

For a single visit (`multivisit == 1`) this reduces to the standard incremental mean `wl_ += (v - wl_) / (n_ + 1)`, equivalent to `wl_new = (n*wl_old + v) / (n + 1)`. The virtual-loss reservation taken during selection is released by the `n_in_flight_ -= multivisit` line in the same call.

**Q is derived, not stored.** The scalar Q used by selection is computed on read from the stored WL and D as `Q = wl_ + draw_score * d_` [src:src/mcts/node.h#L167](https://github.com/LeelaChessZero/lc0/blob/v0.31.2/src/mcts/node.h#L167). Backup therefore maintains WL/D/M averages; Q is a view over them parameterized by the caller's draw score.

**Propagation to the root, with side-to-move sign flip.** `DoBackupUpdateSingleNode` walks from the evaluated leaf up to (and including) the root's actual root node, calling `FinalizeScoreUpdate` at each ancestor and negating the value at every ply so each node sees the score from its own side to move; `m` is incremented by one per level [src:src/mcts/search.cc#L2316-L2351](https://github.com/LeelaChessZero/lc0/blob/v0.31.2/src/mcts/search.cc#L2316-L2351). The per-node update call is [src:src/mcts/search.cc#L2326](https://github.com/LeelaChessZero/lc0/blob/v0.31.2/src/mcts/search.cc#L2326).

**Terminal / proven-bound correction.** When a descendant becomes terminal, ancestors already carrying stale visits are corrected by `AdjustForTerminal`, which folds a delta into the average over the existing N without changing N [src:src/mcts/node.cc#L368-L373](https://github.com/LeelaChessZero/lc0/blob/v0.31.2/src/mcts/node.cc#L368-L373). This path is gated by `StickyEndgames` (see defaults).

### Shipped defaults (params.cc @ v0.31.2)

The incremental-average rule itself has no tunable coefficient; the two flags that alter the backup loop's behavior are:

| Param | UCI flag | Default | Effect on backup |
|---|---|---|---|
| Sticky endgames | `StickyEndgames` | `true` [src:src/mcts/params.cc#L534](https://github.com/LeelaChessZero/lc0/blob/v0.31.2/src/mcts/params.cc#L534) | Propagate proven terminal bounds up the tree during backup (enables the `AdjustForTerminal` correction path) |
| Solid tree threshold | `SolidTreeThreshold` | `100` [src:src/mcts/params.cc#L575](https://github.com/LeelaChessZero/lc0/blob/v0.31.2/src/mcts/params.cc#L575) | Visit count at which a node's children are converted to a solid contiguous array during backup (memory layout, not scoring) |

Theory pointer (general MCTS backpropagation / running-average value backup): [ext:cpw-mcts](https://www.chessprogramming.org/Monte-Carlo_Tree_Search#Backpropagation).

## Synthesis

The following traces how lc0 developers have argued about and tried to replace this backup rule, drawn from Discord and GitHub discussion.

### Averaging as backup operator: a co-adapted pair with PUCT

The backup operator lc0 actually ships (the incremental average of the anchor above) is defended not as theoretically optimal but as the half of a matched pair that happens to work. naphthalin frames PUCT itself as handcrafted for trainability, an engineers' solution without theoretical backing<sup>1</sup>, one that works best so far precisely because of the eval-is-average-of-subtree inheritance from MCTS<sup>2</sup>. The two halves lean on each other: PUCT keeps averaging honest by exploring conservatively, so the average is led heavily by the best line, and any attempt to use a different search heuristic while still relying on simple averaging is doomed<sup>3</sup>. The dependency runs the other way too. Accurate-enough evaluations require PUCT together with very conservative exploration parameters, because exploring too much damages the eval accuracy, whereas a more minimax-like behaviour would permit broader exploration<sup>4</sup>.

> <sup>1</sup> “keep in mind that PUCT was handcrafted with "trainability" in mind and is an engineers' solution without theoretical backing” — **naphthalin**, [#dev-public · 2020-07-31](https://discord.com/channels/425419482568196106/425419999096733706/738883102855790653)
>
> <sup>2</sup> “ inherited from MCTS” — **naphthalin**, [#dev-public · 2020-07-31](https://discord.com/channels/425419482568196106/425419999096733706/738883259894595604)
>
> <sup>3</sup> “ by having a very conservative exploration strategy, which mostly explores the currently best moves, so the average is led heavily by the best line. As long as we rely on simple averaging, any attempt of using a different search heuristic is doomed and will fail” — **naphthalin**, [#dev-public · 2020-08-11](https://discord.com/channels/425419482568196106/425419999096733706/742702547877494794)
>
> <sup>4</sup> “while PUCT is conservative in how it explores lines (because exploring too much damages the accuracy of the eval), a more minimax-like behaviour would allow more exploration.” — **naphthalin**, [#dev-public · 2022-05-10](https://discord.com/channels/425419482568196106/425419999096733706/973544077754765342)

The pairing is stated as a mutual fit rather than a coincidence. naphthalin holds that PUCT and eval averaging are a very good fit for each other, while broader or more speculative exploration produces false evals in the tree under averaging<sup>1</sup>, and that decaying evals, soft minimax, and similar alternatives to pure averaging will almost certainly interact badly with PUCT as a search heuristic<sup>2</sup>. The sharpest statement of the co-adaptation is Issue #1734: non-incremental changes in Q interact badly with PUCT, which relies on incremental updates to spread visits (semi-)reliably, and neither a recalculation loop nor a PUCT replacement is likely to help without the other<sup>3</sup>. His own betaMCTS branch, PR #963, is the cautionary case: it failed because it does not interact well with PUCT, though he still believes something like it is a crucial step forward<sup>4</sup>. The conservatism is not free, and he still flags its scaling cost<sup>5</sup>.

> <sup>1</sup> “PUCT and eval averaging are a very good fit for each other. PUCT with soft minimax tends to fail (I tried to make that work for quite some time), and more speculative or generally broader exploration create false evals in the tree with averaging” — **naphthalin**, [#dev-public · 2024-12-25](https://discord.com/channels/425419482568196106/425419999096733706/1321544823936782377)
>
> <sup>2</sup> “Decaying evals, soft minimax, ... are all potential good alternatives to the pure averaging, but all these alternatives almost certainly will have bad interactions with PUCT as a search heuristic” — **naphthalin**, [#dev-public · 2024-12-25](https://discord.com/channels/425419482568196106/425419999096733706/1321530794514190346)
>
> <sup>3</sup> “a big caveat is that this can lead to non-incremental changes in Q, which interacts badly with PUCT, as the latter relies on incremental updates in order for the PUCT score to (semi-)reliably spread the visits across moves. **This means that likely neither a recalculation loop nor a replacement for PUCT will lead to an improvement without the other, and they need to be tested together.**” — **naphthalin**, [Issue #1734](https://github.com/LeelaChessZero/lc0/issues/1734)
>
> <sup>4</sup> “I recommend you take a look at https://github.com/LeelaChessZero/lc0/pull/963 which ultimately failed since it doesn't interact well with PUCT, but I still believe something like this is a crucial step forward.” — **naphthalin**, [#dev-public · 2024-03-13](https://discord.com/channels/425419482568196106/425419999096733706/1217503405598048276)
>
> <sup>5</sup> “generally speaking, wasting a few visits on bad moves is much cheaper than delaying the exploration of potentially relevant moves when we're talking about scaling.” — **naphthalin**, [#dev · 2026-05-28](https://discord.com/channels/425419482568196106/438088534755377204/1509446793098690652)

### A side effect: the winner-takes-it-all bias

A direct consequence of that conservatism is a self-reinforcing overestimation of whatever line already gets the most search. naphthalin describes the parameter settings as perpetuating a winner-takes-it-all effect: the more a node is searched at the root, the more its evaluation is overestimated<sup>1</sup>. He treats it as recurring rather than a one-off: more focused policies could easily increase the same effect, in a way hard to distinguish from other causes<sup>2</sup>. By 2021 the bias had become a standing bar for further tuning: he wanted evidence that any change to the relevant parameters improves the bias situation<sup>3</sup>.

> <sup>1</sup> “the current values somehow perpetuate the "winner takes it all": the more a node is searched at root, the more its evaluation is overestimated.” — **naphthalin**, [#dev · 2020-06-26](https://discord.com/channels/425419482568196106/438088534755377204/726110753760870430)
>
> <sup>2</sup> “it could easily be the case that the more focused policies lead to an increased "winner takes it all" effect, which is hard to distinguish from other causes” — **naphthalin**, [#test-discuss · 2020-07-02](https://discord.com/channels/425419482568196106/539960268982059008/728305008654680185)
>
> <sup>3</sup> “if we touch these params again, I want to see evidence that this improves the bias situation further, because that's what allows policy of newly discovered acceptable moves to grow and overcome the winner-takes-it-all” — **naphthalin**, [#test-discuss · 2021-08-28](https://discord.com/channels/425419482568196106/539960268982059008/881291100013330442)

### Averaging assumes independence and normality that don't hold

A second, distinct theoretical crack sits under the averaging step, in the statistical assumptions the averaging implicitly makes. oscardssmith flagged it early, noting the implicit assumption of normality and independence, both probably wrong<sup>1</sup>. naphthalin later made the failure specific: the assumption of two independent normal distributions does not hold for lc0, especially with transpositions linking nodes<sup>2</sup>. He reported it first-hand: starting from exactly that kind of distribution-combining approach fails horribly<sup>3</sup>. The normality half of the assumption drew a later central-limit-theorem discussion<sup>4</sup>.

> <sup>1</sup> “it might not matter that much since we are maing an implicit assumption of normality and independence, which are both probably wrong” — **oscardssmith**, [#dev-public · 2019-03-22](https://discord.com/channels/425419482568196106/425419999096733706/558850022100303906)
>
> <sup>2</sup> “there is the important assumption "two **independent** normal distributions". This doesn't apply for us, and potentially breaks things, especially with transpositions.” — **naphthalin**, [#dev-public · 2021-09-26](https://discord.com/channels/425419482568196106/425419999096733706/891616815510335528)
>
> <sup>3</sup> “I started exactly with this kind of approach, and it fails horribly, because the independence assumption produces very strange (and obviously wrong) things very quickly.” — **naphthalin**, [#dev · 2023-01-21](https://discord.com/channels/425419482568196106/438088534755377204/1066452490356273322)
>
> <sup>4</sup> “There is a general mathematics theorem that say that the probability law followed by the sum of n experiments (what ever this experiment is, even more complex than the previous X_i) converges to the normal law when n t” — **naphthalin**, [#test-discuss · 2024-06-27](https://discord.com/channels/425419482568196106/539960268982059008/1255828117210267750)

### Early calls to replace the operator, and concrete half-measures (2018–2019)

The barrier to experimenting with the operator does not appear to have been implementation cost. mooskagh's account suggests why: he believed the heavy, mutex-locked work is picking a node to extend, where U+Q must be computed along the whole path, whereas backup touches only a couple of variables<sup>1</sup>. Calls to change it came early. oscardssmith disliked averaging as the backup operator<sup>2</sup> and named replacing it as a necessary first step<sup>3</sup>.

> <sup>1</sup> “Mutexes are also locked when picking node to extend (and I think that's where the most mutex-locked time is spent). Because for that we need to compute U+Q for all edges along the way.
> While for backup it's just 2 variable update along the path.” — **mooskagh**, [#dev · 2018-11-05](https://discord.com/channels/425419482568196106/438088534755377204/508988351697780737)
>
> <sup>2</sup> “this is why I don't like using avg as a backup operator. It messes with stuff way too much, and prevents lots of things that would make leela stronger” — **oscardssmith**, [#dev-public · 2019-02-14](https://discord.com/channels/425419482568196106/425419999096733706/545489256865595412)
>
> <sup>3</sup> “I think a necessary first step is to change the backup operator” — **oscardssmith**, [#dev-public · 2019-02-14](https://discord.com/channels/425419482568196106/425419999096733706/545490642613043201)

Several concrete half-replacements followed. dshawul ran a node-count-gated scheme: averaging below 800 nodes, minimax above, and minimax by default in late endgames<sup>1</sup>. transinfinitum surfaced a paper describing a soft transition from average to max backup based on visit count<sup>2</sup>, which fersbery tied to a concrete change, PR #243<sup>3</sup>. fersbery later opened a second attempt, PR #1041, a weighted-average Q backup operator in which newer values carry higher weight<sup>4</sup>; naphthalin noted he had already run his own experiments weighting moves differently by that point<sup>5</sup>. The recency-weighted idea was eventually closed out: naphthalin reported that averaging only recent nodes had been tested in a PR and is not a good idea<sup>6</sup>, and ghostway gave the reason it tends to fail<sup>7</sup>.

> <sup>1</sup> “The backup operator i am currently using is average for <800 nodes, minmax if node has >800 nodes.
> It also defaults to minmax in late endgames.” — **dshawul**, [#dev-public · 2019-06-06](https://discord.com/channels/425419482568196106/425419999096733706/586194306268790794)
>
> <sup>2</sup> “I was reading a paper the other day that talked about a soft transition from average to max backup operator based on number of visits. I'll see if I can find it again.” — **transinfinitum**, [#dev-public · 2019-06-15](https://discord.com/channels/425419482568196106/425419999096733706/589568851738361870)
>
> <sup>3</sup> “<https://github.com/LeelaChessZero/lc0/pull/243> is a soft transition from average to max backup operator based on number of visits” — **fersbery**, [#dev-public · 2019-06-15](https://discord.com/channels/425419482568196106/425419999096733706/589572878941421599)
>
> <sup>4</sup> “hey guys, just created a PR for "weighted average Q backup operator": https://github.com/LeelaChessZero/lc0/pull/1041 the idea being this is similar to the averaging lc0 uses, but newer values have a higher weight” — **fersbery**, [#dev · 2019-12-16](https://discord.com/channels/425419482568196106/438088534755377204/656307301610684434)
>
> <sup>5</sup> “judging from my experiments with weighting moves differently in the backup operator, I would assume that for each situation you have in mind which gets solved faster by this” — **naphthalin**, [#test-discuss · 2019-12-17](https://discord.com/channels/425419482568196106/539960268982059008/656519350743859200)
>
> <sup>6</sup> “"average of only recent nodes" was also tested in a PR, and is not a good idea” — **naphthalin**, [#Addressing slow updates · 2023-07-17](https://discord.com/channels/425419482568196106/1130547382875082973/1130560796930359408)
>
> <sup>7</sup> “Average of only recent nodes, I'd imagine, would be too unstable when you also don't want to deprive nodes from visits” — **ghostway**, [#Addressing slow updates · 2023-07-20](https://discord.com/channels/425419482568196106/1130547382875082973/1131457745602756710)

### betaMCTS: naphthalin's soft-minimax program

naphthalin's own long-running project was betaMCTS, a branch he introduced as a soft transition from averaging to minimax<sup>1</sup>, later landing as PR #963<sup>2</sup>. His own definition: betaMCTS replaces the averaging with weighted sums, an example of what he calls soft minimax<sup>3</sup>. The reason for soft rather than true minimax is that NN evals can be faulty, which makes hard minimax fragile<sup>4</sup>.

> <sup>1</sup> “you might want to take a look at my betaMCTS branch for leela zero 😃 i didn't write it down otherwise, but it's a soft transition from averaging to minimax with a few nice theoretical properties” — **naphthalin**, [#dev-public · 2019-08-22](https://discord.com/channels/425419482568196106/425419999096733706/614081387108237313)
>
> <sup>2</sup> “actually, my PR 963 betaMCTS tries to gradually move from MCTS to Minimax” — **naphthalin**, [#dev-public · 2019-11-17](https://discord.com/channels/425419482568196106/425419999096733706/645731398317113363)
>
> <sup>3</sup> “MCTS usually refers to "explore the search tree with some search heuristic, and average the scores in each node". My betaMCTS replaces the averaging with weighted sums, and is an example for what I'd call "soft minimax".” — **naphthalin**, [#dev-public · 2021-12-26](https://discord.com/channels/425419482568196106/425419999096733706/924715865788805131)
>
> <sup>4</sup> “we have to take into account that NN evals can be faulty etc, that's why I am strongly favouring a soft minimax over a true minimax” — **naphthalin**, [#dev-public · 2022-10-17](https://discord.com/channels/425419482568196106/425419999096733706/1031668858542620692)

The candid result is that the combination underperformed. naphthalin didn't treat betaMCTS's underperformance as a priority to fix, precisely because a fix would mean accepting PUCT as the ceiling he was trying to escape<sup>1</sup>. An outside observer, dreamlightglitter, read the whole effort as slow-moving and recurring: the same soft-minimax conversation returning months apart<sup>2</sup>. Whether a soft-minimax backup is even necessary is contested by a peer's counterexample, carried into disagreement D2 below.

> <sup>1</sup> “so, I don't want to necessarily fix that PUCT + betaMCTS is worse than PUCT at the same conservative settings, as I don't want stick to PUCT 🙂 (or, be stuck with)” — **naphthalin**, [#dev-public · 2020-08-03](https://discord.com/channels/425419482568196106/425419999096733706/739824533393113128)
>
> <sup>2</sup> “There were talkings about soft-minimax, then a few months later, we're talking about the same thing, and we know the current PUCT isn't ideal, but changing it while maintaining the "stability" of PUCT is hard” — **dreamlightglitter**, [#dev-public · 2023-07-22](https://discord.com/channels/425419482568196106/425419999096733706/1132511084872470688)

### Disagreement: does the minimax+averaging combination actually help? (the Allie exchange)

The most direct challenge to naphthalin's position is empirical and named. gonzochess75 pressed him on Allie (a MCTS+minimax hybrid engine), which mixes minimax and averaging with no visit threshold between them. He asked how, if that mix inherits the bad aspects of both, hundreds of thousands of fixed-node and regular-time-control tests show the combination beating either alone<sup>1</sup>. naphthalin's answer was exactly the inheritance claim gonzochess75 was pushing against<sup>2</sup>. He held that an empirical edge does not settle the principle<sup>3</sup> and pointed to concrete positions where the two backups visibly disagree: in perpetual checks or one-sided fortresses a minimax eval should read 0.00 while PUCT will be very one-sided<sup>4</sup>. This is disagreement D1 below, held.

> <sup>1</sup> “There is no threshold in Allie beyond which the minimax + averaging changes... but @Naphthalin if you think what Allie does inherits the bad aspects of both then how do you explain that the result in hundreds of thousands of both fixed node and regular tc tests shows the combination superior to either one alone?” — **gonzochess75**, [#dev-public · 2020-08-12](https://discord.com/channels/425419482568196106/425419999096733706/743094068099416124)
>
> <sup>2</sup> “but I think you then inherit the bad aspects of both, not the good ones” — **naphthalin**, [#dev-public · 2020-08-12](https://discord.com/channels/425419482568196106/425419999096733706/743091816265416704)
>
> <sup>3</sup> “just because mixing A and B together somehow ends up slightly better than A alone doesn't mean the mixing is done the right way” — **naphthalin**, [#dev-public · 2020-08-12](https://discord.com/channels/425419482568196106/425419999096733706/743141383392722954)
>
> <sup>4</sup> “e.g. look at the evals in perpetual checks or one-sided fortresses; minimax eval should display 0.00 here while PUCT will be very one-sided” — **naphthalin**, [#dev-public · 2020-08-12](https://discord.com/channels/425419482568196106/425419999096733706/743141624426528840)

### Why half-replacements keep failing: PUCT needs small, incremental Q changes

The recurring explanation for every failed attempt above is a single constraint. naphthalin states it directly: PUCT relies on incremental Q changes to behave deterministically as intended, a strong constraint on trying small changes here and there<sup>1</sup>. Any minimax-style recalculation breaks it, and the asymmetry matters: PUCT dislikes sudden changes in Q, especially downward<sup>2</sup>. lightvector floated a different framing, that the crux might be memorylessness rather than jump size, since PUCT is agnostic to the history of a node's earlier Q values<sup>3</sup>.

> <sup>1</sup> “I think the interaction of PUCT relying on incremental Q changes in moves to still perform as intended in a deterministic fashion is a strong constraint in trying "small changes here and there"” — **naphthalin**, [#dev-public · 2021-03-20](https://discord.com/channels/425419482568196106/425419999096733706/822811844753621002)
>
> <sup>2</sup> “The remaining issue however is how to get this working together with PUCT, or how to replace it, because PUCT doesn't like sudden changes in Q, especially not downwards.” — **naphthalin**, [#Addressing slow updates · 2023-08-25](https://discord.com/channels/425419482568196106/1130547382875082973/1144682245114826752)
>
> <sup>3</sup> “it's not the dynamism of jumps itself that matters, right? Since PUCT is agnostic to the history of the Q values of the nodes at any earlier point in the search.” — **lightvector**, [#dev-public · 2023-07-24](https://discord.com/channels/425419482568196106/425419999096733706/1133059222725197884)

A concrete recent test case is danielmonroe's 2023 boosting proposal. He reported that some of minimax's benefit can be had by choosing a best edge and multiplying its weight in the average by a factor 1 + (delta q)/c, with c a small constant around 0.05<sup>1</sup>, while noting a competing constraint, that you also want to retain the initial evaluation in the average<sup>2</sup>, and his own worry that the approach can loosely be seen as a minimax whose evaluations are each produced by running the AlphaZero process for some number of nodes<sup>3</sup>. The quantitative verdict was roughly neutral-to-negative: zz4032's tuning of the boosting branch estimated about -4 Elo, and tuning CPuct (the PUCT exploration constant) and FpuValue (see [[fpu]]) on its base about -28 Elo<sup>4</sup>. A recurring alternative to wholesale replacement is a node-count split: naphthalin's own experiments left him thinking PUCT does a very good job of giving a conservative average at low node counts<sup>5</sup>, motivating a gate by ordinary node count, pure averaging below some N and soft minimax above it<sup>6</sup>, which echoes dshawul's 2019 threshold scheme. mooskagh restated the general pattern in 2025: attempts to divert visits locally within one node usually make things worse<sup>7</sup>.

> <sup>1</sup> “After some preliminary experiments I found that you can get the benefits of minimax by choosing a “best” edge and multiplying its weight in the average by a factor 1 + (delta q)/c with c a constant, maybe 0.05.” — **danielmonroe**, [#Addressing slow updates · 2023-07-18](https://discord.com/channels/425419482568196106/1130547382875082973/1131014597101486261)
>
> <sup>2</sup> “another problem is that you want to retain the initial evaluation in the average” — **danielmonroe**, [#Addressing slow updates · 2023-08-25](https://discord.com/channels/425419482568196106/1130547382875082973/1144683748433076315)
>
> <sup>3</sup> “My worry about this approach is that it loosely can be thought of as a minimax where each “evaluation” is arrived at by running the AlphaZero process for some number of nodes (less than x times y)” — **danielmonroe**, [#Addressing slow updates · 2023-08-25](https://discord.com/channels/425419482568196106/1130547382875082973/1144701709319405690)
>
> <sup>4</sup> “Estimated Elo in my tuning of `boosting`  branch above had `Estimated Elo: -4.1133 +- 19.9297` . Now tuning only CPuct and FpuValue of the base of it ( `dag-update-test` ) and it shows `Estimated Elo: -28.5592 +- 4.9715`” — **zz4032**, [#test-discuss · 2023-08-28](https://discord.com/channels/425419482568196106/539960268982059008/1145605695136350290)
>
> <sup>5</sup> “from my experiments I was under the impression that PUCT is doing a very good job at giving a conservative average at low nodes” — **naphthalin**, [#Addressing slow updates · 2023-08-25](https://discord.com/channels/425419482568196106/1130547382875082973/1144684116021886995)
>
> <sup>6</sup> “just usual node count, i.e. a node with <N visits should use pure averaging, while a node with >= N visits should be some form of soft minimax from its children” — **naphthalin**, [#Addressing slow updates · 2023-08-25](https://discord.com/channels/425419482568196106/1130547382875082973/1144688958828200097)
>
> <sup>7</sup> “it's intuitive that picking any nodes to eval instead of having wasted NN compute is worth it.
> But in fact, attempts to divert visits locally (within one node) usually makes it worse.” — **mooskagh**, [#dev-public · 2025-09-17](https://discord.com/channels/425419482568196106/425419999096733706/1417795267067121734)

### LCB move selection: the piece that shipped

While replacing the operator kept failing, one separable idea did ship, precisely because it touches only the final move choice and not the incremental backup. jkiliani drew the distinction early: an upper confidence bound during the search, a lower confidence bound for selecting the move at the end<sup>1</sup>. naphthalin noted the idea of using LCB instead of raw N for move selection had been floating around for a while<sup>2</sup>, aimed at a specific behavior: allowing a conservative LCB selection to pick a move that does not have the most visits when its eval is much better than the most-visited move's<sup>3</sup>. It landed as the cheap middle ground: PR #1543 implements an LCB formula with no measurable slowdown<sup>4</sup>, bundled with but separable from two other features, since the tune covered PR #1543's three additions: LCB, analyse mode, and soft-minimax eval<sup>5</sup>. By 2026 naphthalin observed that LCB rarely changes the outcome anyway, because the time manager already spends extra time on moves where highest N and highest Q disagree<sup>6</sup>.

> <sup>1</sup> “About LCB: We use upper confidence bound during the search, and that's not going to change. The lower confidence bound is for selecting the move in the end of the search” — **jkiliani**, [#dev-public · 2018-04-30](https://discord.com/channels/425419482568196106/425419999096733706/440457579211259904)
>
> <sup>2</sup> “the idea of using LCB instead of N for move selection is floating around for a while already” — **naphthalin**, [#test-discuss · 2020-09-01](https://discord.com/channels/425419482568196106/539960268982059008/750471227830698064)
>
> <sup>3</sup> “we should implement a rather conservative LCB move selection which allows to select a move which doesn't have the most visits if its eval is much better than the move with most visits” — **naphthalin**, [#test-discuss · 2020-11-03](https://discord.com/channels/425419482568196106/539960268982059008/773306900916731974)
>
> <sup>4</sup> “middle ground of the two is LCB move selection; PR1543 implements one formula for that which is actually pretty cheap (i.e. no measurable slowdown).” — **naphthalin**, [#dev-public · 2021-03-20](https://discord.com/channels/425419482568196106/425419999096733706/822803368447705098)
>
> <sup>5</sup> “no, the tune was done on PR1543 which just has the 3 additional features LCB, analyse mode, soft minimax eval” — **naphthalin**, [#test-discuss · 2021-04-22](https://discord.com/channels/425419482568196106/539960268982059008/834912878553333770)
>
> <sup>6</sup> “since the time manage spends extra time on moves where highest N and Q disagree, using LCB for move selection would only very rarely make a difference anyway.” — **naphthalin**, [#dev-public · 2026-02-25](https://discord.com/channels/425419482568196106/425419999096733706/1476327990966222868)

### 2026: relevance-weighted eval recalculation, the current frontier

The search for a working replacement is still live. naphthalin's 2026 proposal recalculates the parent eval by assigning each child a relevance score relative to the parent's current estimate and taking a weighted sum<sup>1</sup>. He had found one betaMCTS diagnostic, the effective N — meant to increase the deeper a node is searched — insightful there, but it did not work under PUCT, partly because there is no longer any guarantee that it rises as the search explores deeper<sup>2</sup>. menkib_84631 raised an immediate concern, that the effective N may not take enough impact from exploring a bad move to prove there is no better alternative<sup>3</sup>. This is disagreement D3 below, open.

> <sup>1</sup> “The key part is the eval recalculation, by assigning a "relevance" score to each child node relative to the current estimation of the parent, and recalculate the parent eval as a weighted sum.” — **naphthalin**, [#dev-public · 2026-01-19](https://discord.com/channels/425419482568196106/425419999096733706/1462827665869504512)
>
> <sup>2</sup> “which is why I found the "effective N" so insightful with betaMCTS. It just didn't work with PUCT, partially because there is no more guarantee that it actually goes up with exploring deeper 🙂” — **naphthalin**, [#dev-public · 2026-01-19](https://discord.com/channels/425419482568196106/425419999096733706/1462845492718207076)
>
> <sup>3</sup> “Maybe effective N doesn't take enough impact from exploring a bad move to prove that there isn't better alternative.” — **menkib_84631**, [#dev-public · 2026-01-19](https://discord.com/channels/425419482568196106/425419999096733706/1462847337742467194)

## Disagreements

### D1 — gonzochess75 ↔ naphthalin · status: held

**Crux:** does the minimax+averaging combination (as in Allie) actually outperform either backup operator alone, or does a large empirical edge fail to prove the mixing is principled?

gonzochess75's challenge:<sup>1</sup>

> <sup>1</sup> “how do you explain that the result in hundreds of thousands of both fixed node and regular tc tests shows the combination superior to either one alone?” — **gonzochess75**, [#dev-public · 2020-08-12](https://discord.com/channels/425419482568196106/425419999096733706/743094068099416124)

naphthalin's reply, that mixing inherits the bad aspects of both, that an empirical edge does not prove correctness, and that the evals visibly disagree in some positions:<sup>1</sup><sup>2</sup><sup>3</sup>

> <sup>1</sup> “but I think you then inherit the bad aspects of both, not the good ones” — **naphthalin**, [#dev-public · 2020-08-12](https://discord.com/channels/425419482568196106/425419999096733706/743091816265416704)
>
> <sup>2</sup> “just because mixing A and B together somehow ends up slightly better than A alone doesn't mean the mixing is done the right way” — **naphthalin**, [#dev-public · 2020-08-12](https://discord.com/channels/425419482568196106/425419999096733706/743141383392722954)
>
> <sup>3</sup> “e.g. look at the evals in perpetual checks or one-sided fortresses; minimax eval should display 0.00 here while PUCT will be very one-sided” — **naphthalin**, [#dev-public · 2020-08-12](https://discord.com/channels/425419482568196106/425419999096733706/743141624426528840)

### D2 — hanse6165 ↔ naphthalin · status: open

**Crux:** is a soft-minimax backup (betaMCTS) actually necessary for Elo gains, given that Ceres (another lc0-family engine) reportedly gains without one?

hanse6165's counterexample:<sup>1</sup>

> <sup>1</sup> “OK, but in Ceres it gains Elo without a soft minimax backup, so betaMCTS is not required, right?” — **hanse6165**, [#dev-public · 2021-10-26](https://discord.com/channels/425419482568196106/425419999096733706/902547069141667890)

naphthalin's matched-settings admission that betaMCTS-on-PUCT underperformed plain PUCT:<sup>1</sup>

> <sup>1</sup> “PUCT + betaMCTS is worse than PUCT at the same conservative settings” — **naphthalin**, [#dev-public · 2020-08-03](https://discord.com/channels/425419482568196106/425419999096733706/739824533393113128)

### D3 — naphthalin ↔ menkib_84631 · status: open

**Crux:** does the 2026 relevance-weighted eval recalculation solve the effective-N problem betaMCTS surfaced, or does it just relocate the same weakness?

naphthalin, on effective N as a betaMCTS diagnostic that breaks under PUCT:<sup>1</sup>

> <sup>1</sup> “It just didn't work with PUCT, partially because there is no more guarantee that it actually goes up with exploring deeper” — **naphthalin**, [#dev-public · 2026-01-19](https://discord.com/channels/425419482568196106/425419999096733706/1462845492718207076)

menkib_84631's pushback:<sup>1</sup>

> <sup>1</sup> “Maybe effective N doesn't take enough impact from exploring a bad move to prove that there isn't better alternative.” — **menkib_84631**, [#dev-public · 2026-01-19](https://discord.com/channels/425419482568196106/425419999096733706/1462847337742467194)

## Related

[[puct-formula]] · [[fpu]] · *naphthalin* · [[disagreements]] · [[index|Home]]
