# Root move selection (and Gumbel/SH)

*How lc0 turns a finished search tree into a single move to play: the shipped max-N / temperature / max-P rule, the lower confidence bound (LCB) reorder that actually landed, and the long-running Gumbel / sequential-halving proposals that keep circling the root against a standing objection that their math assumes randomness lc0's deterministic net never supplies.*

## Formula

This anchor covers only the **shipped** root-move-selection rule at v0.31.2. lc0's final played move is chosen by visit count, not by the PUCT score that drove the search: after the search stops, `EnsureBestMoveKnown` picks the root child to play. With temperature disabled (the default) it calls `GetBestChildNoTemperature(root_node_, 0)`; with a nonzero effective temperature it instead samples via `GetBestRootChildWithTemperature`. [src:src/mcts/search.cc#L720-L723](https://github.com/LeelaChessZero/lc0/blob/v0.31.2/src/mcts/search.cc#L720-L723)

**Most-visited rule (default).** `GetBestChildNoTemperature` returns the top child from `GetBestChildrenNoTemperature`, whose ordering is: prefer a better terminal outcome (shorter proven wins, longer proven losses, tablebase-aware); otherwise prefer the **largest visit count**; ties at equal visit count break on eval (larger Q), and ties at zero visits break on prior (larger P). There is no lower-confidence-bound (LCB) term in the released selection code at this tag. [src:src/mcts/search.cc#L740-L745](https://github.com/LeelaChessZero/lc0/blob/v0.31.2/src/mcts/search.cc#L740-L745)

```
// non-terminal children:
if (a.GetN() != b.GetN()) return a.GetN() > b.GetN();          // most visits
if (a.GetQ(...) != b.GetQ(...)) return a.GetQ(...) > b.GetQ(...); // then eval
return a.GetP() > b.GetP();                                      // then prior
```

[src:src/mcts/search.cc#L805-L813](https://github.com/LeelaChessZero/lc0/blob/v0.31.2/src/mcts/search.cc#L805-L813)

**Temperature branch.** When temperature is active, the root child is drawn with probability proportional to `((N + TempVisitOffset) / max_N)^(1/T)`, after discarding moves whose eval falls more than `TempValueCutoff/50` below the best (`GetBestRootChildWithTemperature`). Effective T is reduced across the game by the cutoff and decay parameters in `EnsureBestMoveKnown`. Temperature is a training/exploration knob; all temperature defaults ship at zero (off) for play. [src:src/mcts/search.cc#L698-L722](https://github.com/LeelaChessZero/lc0/blob/v0.31.2/src/mcts/search.cc#L698-L722)

### Shipped defaults (v0.31.2, `params.cc`)

| param | flag | default |
|---|---|---|
| `kTemperatureId` | `--temperature` | `0.0` (off) [src:src/mcts/params.cc#L505](https://github.com/LeelaChessZero/lc0/blob/v0.31.2/src/mcts/params.cc#L505) |
| `kTempDecayMovesId` | `--tempdecay-moves` | `0` [src:src/mcts/params.cc#L506](https://github.com/LeelaChessZero/lc0/blob/v0.31.2/src/mcts/params.cc#L506) |
| `kTempDecayDelayMovesId` | `--tempdecay-delay-moves` | `0` [src:src/mcts/params.cc#L507](https://github.com/LeelaChessZero/lc0/blob/v0.31.2/src/mcts/params.cc#L507) |
| `kTemperatureCutoffMoveId` | `--temp-cutoff-move` | `0` [src:src/mcts/params.cc#L508](https://github.com/LeelaChessZero/lc0/blob/v0.31.2/src/mcts/params.cc#L508) |
| `kTemperatureEndgameId` | `--temp-endgame` | `0.0` [src:src/mcts/params.cc#L509](https://github.com/LeelaChessZero/lc0/blob/v0.31.2/src/mcts/params.cc#L509) |
| `kTemperatureWinpctCutoffId` | `--temp-value-cutoff` | `100.0` [src:src/mcts/params.cc#L510](https://github.com/LeelaChessZero/lc0/blob/v0.31.2/src/mcts/params.cc#L510) |
| `kTemperatureVisitOffsetId` | `--temp-visit-offset` | `0.0` [src:src/mcts/params.cc#L511](https://github.com/LeelaChessZero/lc0/blob/v0.31.2/src/mcts/params.cc#L511) |

Gumbel / sequential-halving root selection is **not** implemented at this tag; it is a proposal discussed in the synthesis, not part of the shipped rule above.

General MCTS background on final move selection by visit count vs value: [ext:cpw-mcts](https://www.chessprogramming.org/Monte-Carlo_Tree_Search).

## Synthesis

### Origin: temperature root selection, inherited from AlphaGo Zero

lc0's root move-to-play rule began as a direct port of the AlphaGo Zero recipe. In lc0's first weeks, jkiliani traced the rule to a formula in the AlphaGo Zero paper<sup>1</sup>, and reported the next day that fractional-temperature selection was working, with the decay schedule next<sup>2</sup>. Years later, naphthalin's GitHub design doc still listed that same base of two strategies, most-visits and temperature<sup>3</sup>. That baseline is the mechanism everything later on this page reacts to.

> <sup>1</sup> “The Alphago Zero paper specifies temperature for root move selection, by a formula” — **jkiliani**, [#dev-public · 2018-04-06](https://discord.com/channels/425419482568196106/425419999096733706/431887996673851392)
>
> <sup>2</sup> “The root move selection by fractional temperature itself appears to work now, I'm now going to implement the decay schedule. We should be ready for testing tomorrow” — **jkiliani**, [#dev-public · 2018-04-07](https://discord.com/channels/425419482568196106/425419999096733706/432281952083771422)
>
> <sup>3</sup> “1. `Selection of move to play.` Currently, we're using two strategies: most visits, and with temperature. There are other strategies of interest like sampling according to NN policies which are yet to be implemented.” — **Naphthalin**, [Issue #1734](https://github.com/LeelaChessZero/lc0/issues/1734)

### The current mechanism: max-N, temperature, and the max-P fallback

The most complete plain-language spec of the shipped rule is mooskagh's, written around PR #1732. He stepped through it: max-N selection, the max-P fallback when all child N are zero, and how a nonzero temperature randomizes the pick while P gets no such treatment<sup>1</sup>. This is exactly what the shipped v0.31.2 code does above, max-N by default, ties broken on Q then P, with the temperature branch a separate sampler.

> <sup>1</sup> “Regarding <https://github.com/LeelaChessZero/lc0/pull/1732>.
>
> 1. Currently we pick the move to play by picking the highest child **N**.
> 2. If all child **N** are zero, we pick the move with the highest **P**.
> 3. Actually, if the "temperature" (**𝜏**) is not 0, we don't always pick the highest **N**, but rather randomly (e.g. if **𝜏**=1, then probability is proportional to the **N**)
> 4. But we don't have the same "temperature" logic for **P**.
>
> 5. In #1732 a new flag `RandomByP` is introduced, to make Lc0 always pick moves proportional to **P**, and ignore the search. This is needed for **Maia mode**, where there's no search but we want randomness.
>
> 6. My preferred approach would be to:
> 6.1. Do not introduce new flag.
> 6.2. Instead to extend "temperature" logic to **P** when all **N**=0.
> It feels like a natural extension of the temperature logic, requires no new parameters, allows fine tuning of P-randomness (as we already have complex settings for it, including variable temperature during the game).
>
> 7. **danegraphics**, the author of the #1732, argues that
> 7.1. It would be hidden undiscoverable functionality and it's better to have a separate flag.
> 7.2. Also, there is a `--policy-softmax-temp` parameter, which is although irrelevant (affects MCTS visits rather than move selection), may misleadingly appear related because it has words "policy" and "temperature" in it.
>
>
> **What do you think?**” — **mooskagh**, [#dev-public · 2022-04-22](https://discord.com/channels/425419482568196106/425419999096733706/967110887783665765)

The precise scope of that final pick was probed by a user asking whether alpha-beta run on the finished tree's leaf nodes would pick the same move as max-visits<sup>1</sup>. naphthalin's reply supplied the formalization the rest of the page leans on: max-N and max-Q are the two endpoints of a single LCB-percentile continuum, 0% giving max-N and 50% giving max-Q<sup>2</sup>. That continuum is the pivot into LCB below.

> <sup>1</sup> “At the end of Leela's turn, she has some tree. Given this tree, she picks the next node with the most visits. However, if one were to instead do AB on only the leaf nodes of that tree, would it usually pick the same move as her? 
>
> And if instead the tree wasn't made with PUCT, but instead made purely from policy (ignore node value and visit counts when choosing which node to explore next), would AB from that tree's leaf nodes lead to the same result as picking the move with the highest average value?” — **Deleted User**, [#dev-public · 2024-03-13](https://discord.com/channels/425419482568196106/425419999096733706/1217497593832280115)
>
> <sup>2</sup> “there is an interpolation of "pick max N" and "pick max Q" through constructing some sort of distribution from the eval tree, and select the highest LCB of a move, with any percentile between 50% (= max Q) to 0% (= max N)” — **naphthalin**, [#dev-public · 2024-03-13](https://discord.com/channels/425419482568196106/425419999096733706/1217502526232858706)

A live design debate rode on the max-P fallback specifically. PR #1732 introduced a `RandomByP` flag to pick moves proportional to P and ignore the search, needed for Maia mode where randomness is wanted without a search. mooskagh preferred to fold that into the existing machinery rather than add a flag, extending temperature to P when all N are zero. On GitHub he restated it, favoring a temperature-based pick on P inside `GetBestRootChildWithTemperature` and arguing users already reach for temperature whenever they want randomness, search or not<sup>1</sup>. danegraphics, the PR author, countered that folding it in would be hidden, undiscoverable functionality better served by a separate flag, and could be confused with the unrelated `--policy-softmax-temp` parameter. This is disagreement D2 below; the full mooskagh message spelling out both sides is quoted once above, in the "current mechanism" paragraph.

> <sup>1</sup> “The more I think about it, the more I like the idea of integrating it into `GetBestRootChildWithTemperature` :), just to do a temperature-based pick based on **P** instead of **N** if all **N**=0.
>
> It's not hidden actually, to me it looks like it should be the expected way for users.
> Users know that when they need randomness, they tune temperature parameters, and there should be no difference whether there is a search or not (or e.g. if search is enabled but didn't happen due to low time budget).
> So having separate ways to enable randomness in different modes looks confusing.” — **mooskagh**, [PR #1732](https://github.com/LeelaChessZero/lc0/pull/1732)

### The problem: budget misallocated to promising-but-under-visited moves

The failure mode that motivates every allocation-aware alternative is a promising line that never gets enough nodes to confirm it. hanse6165 posted a concrete real-game trace: with net T74, smart-pruning was rejected because a low-visit child (n=281, expected Q −0.10) looked better than the max-N child (n=6138, expected Q −0.27), yet the promising line then got a single extra node while the max-visited move absorbed roughly 6350 more, so it was played without ever being explored enough to judge<sup>1</sup>. Once a move is flagged promising too late, max-N selection can play it on faith or bury it, either way without spending the budget to settle it.

> <sup>1</sup> “I just wanted to share something I found while debugging Q based move selection. In this position: 
>
> `position startpos moves e2e4 c7c5 g1f3 d7d6 d2d4 c5d4 f3d4 d8c7 c2c4 a7a6 b1c3 e7e6 c1e3 b8c6 f1e2 f8e7 e1g1 g8f6 a1c1 e8g8 h2h3 f8e8 f2f4 c6d4 d1d4 b7b6 b2b4 a8b8 f1d1 h7h6 a2a3 f6d7 d4d3 e8f8 e3f2 f8d8 g1h1 b8a8 d3e3 c8b7 c3a4 d8c8 e4e5 a8b8 e5d6 e7d6 d1d4 b7c6 a4c3 d7f6 c1d1 d6e7 h1g1 c8e8 d4d3 c7b7 e3g3 c6e4 d3d2 a6a5 f2d4 b8d8 g1h2 e4g6 b4b5 e7a3 e2f3 b7e7 d4b6 d8d2 d1d2 e8c8 f3e2 a3b4 d2d1 f6h5 g3 e3`
>
> And this time:
>
> `go wtime 996 btime 870 winc 350 binc 350`
>
> using net final T74 (744706), Leela wants to stop search early (smart pruning), but my patch rejects this, since there is another promising move:
>
> `0926 15:31:44.093028 140611610601216 ../../src/mcts/stoppers/stoppers.cc:289] ratio evaluated/budgeted=0.366683 Rejected smart pruning since child (3) is the child with largest n=6138, but has lower Expected Q=-0.265181(raw Q=-0.263162) than child (8) which has Expected Q=-0.100636(raw Q=-0.0466782) and n=281`
>
> So far so good, but the point is that after this the promising line gets only a single more node, while the move with the most visits got an extra `12688-6138=6350` nodes.
>
> `0926 15:31:44.555751 140611610601216 ../../src/mcts/stoppers/stoppers.cc:289] ratio evaluated/budgeted=0.998871 Rejected smart pruning since child (3) is the child with largest n=12688, but has lower Expected Q=-0.261123(raw Q=-0.260115) than child (8) which has Expected Q=-0.104133(raw Q=-0.0491195) and n=282`
> `0926 15:31:44.556822 140611610601216 ../../src/mcts/stoppers/stoppers.cc:127] Stopping search: Ran out of time.`
>
> Since the promising line was still promising and the most visited line didn't change much, the promising but unexplored line was played, but it would of course have been much better to spend more nodes exploring it once it was detected as promising. Perhaps it was in fact worse than the most visited line, but without spending nodes on it Lc0 will never know.” — **hanse6165**, [#dev-public · 2021-09-26](https://discord.com/channels/425419482568196106/425419999096733706/891686260312248391)

Two alternative selection ideas from the corpus bracket that problem. vujazzman proposed changing only the post-search pick: fix a visit bound N, then minimax the Q values at the leaves of the subtree of nodes with at least N visits<sup>1</sup>. naphthalin, clarifying a related scheme, drew the scoping distinction that recurs throughout, Q-based move selection but regular search<sup>2</sup>. These proposals change only the final pick, not the underlying [[PUCT|puct-formula]] search.

> <sup>1</sup> “The first change is only for move selection after the search tree has been constructed.  Choose a bound ahead of time N (say 1M), and consider the subtree of nodes with at least N visits. Choose the best move based on minimaxing the Q values at the leaves of this tree.” — **vujazzman**, [#dev-public · 2019-05-21](https://discord.com/channels/425419482568196106/425419999096733706/580272399904145408)
>
> <sup>2</sup> “As I understood the wording, it's a q based move selection, but regular search” — **naphthalin**, [#dev-public · 2021-01-01](https://discord.com/channels/425419482568196106/425419999096733706/794539135305646130)

### LCB move ordering: the mechanism lc0 actually shipped

Of everything on this page, LCB is the one that landed and stuck. The scope was clear from the start: _killerducky noted early that even an LCB sort differs from final move selection<sup>1</sup>, and jjjjio put the boundary in one line, LCB only for the move to play, never the tree search<sup>2</sup>. kiudee pointed the discussion at the sibling leela-zero pull request for LCB-based root selection<sup>3</sup>, which lc0's own attempt mirrored: Ttl's PR noted it matched that PR except for one missing feature, avoiding pruning the best-LCB move in time management<sup>4</sup>. The current tunable form arrived with naphthalin's PR exposing LCB move ordering for VerboseMoveStats and `GetBestChildren`, off by setting `LCBPercentile: 0`<sup>5</sup>. LCB reorders or selects the final move and never touches in-tree PUCT selection. That is the shipped scope, and it matches naphthalin's later max-N-to-max-Q continuum.

> <sup>1</sup> “except even LCB sort will be different from final move selection” — **_killerducky**, [#dev-public · 2018-04-20](https://discord.com/channels/425419482568196106/425419999096733706/436960454393462814)
>
> <sup>2</sup> “it uses LCB only to pick the move to play, not during the tree search” — **jjjjio**, [#dev-public · 2019-03-22](https://discord.com/channels/425419482568196106/425419999096733706/558662432789102602)
>
> <sup>3</sup> “Moving the discussion from #general : 
> This is the pull request regarding root move selection based on the estimated lower confidence bounds: https://github.com/leela-zero/leela-zero/pull/2290” — **kiudee**, [#dev-public · 2019-06-20](https://discord.com/channels/425419482568196106/425419999096733706/591342610388484100)
>
> <sup>4</sup> “Same as https://github.com/leela-zero/leela-zero/pull/2290. Some features still missing from the LZ PR: ~minimum visit ratio~ and avoiding pruning of the best LCB move in time management.” — **Ttl**, [PR #817](https://github.com/LeelaChessZero/lc0/pull/817)
>
> <sup>5</sup> “Lower Confidence Bound (LCB) move ordering both for VerboseMoveStats and for GetBestChildren; can be configured, and turned off by setting `LCBPercentile: 0`” — **Naphthalin**, [PR #1543](https://github.com/LeelaChessZero/lc0/pull/1543)

### Reaching for theory: best-arm identification and simple regret

Before Gumbel/SH (Sequential Halving) existed as a named recipe, the community reached for best-arm-identification (BAI) framing to justify treating the root differently from in-tree value estimation. In a root-selection thread with naphthalin, kiudee argued for a proper BAI algorithm if root selection was to be touched at all<sup>1</sup>. oscardssmith gave the sharpest formalization, that simple regret reduces value error while BAI reduces policy error, so at the root only the branch picked matters, not the eval<sup>2</sup>. kiudee also floated a concrete mechanism, diverting a fixed percentage of visits from the top move to the runner-up<sup>3</sup>.

> <sup>1</sup> “If we mess with the selection at root, then we should use a proper best arm identification algorithm” — **kiudee**, [#dev-public · 2019-08-14](https://discord.com/channels/425419482568196106/425419999096733706/611198741088829510)
>
> <sup>2</sup> “@Naphthalin the difference between bai and simple regret is that simple regret is trying to reduce value error, while BAI is reducing policy. At root we don't care about the eval as long as we pick the best branch. In tr” — **oscardssmith**, [#dev-public · 2019-08-14](https://discord.com/channels/425419482568196106/425419999096733706/611218234619723796)
>
> <sup>3</sup> “One idea used in best-arm identification is to simply divert β percent of visits from the top move to the next move.” — **kiudee**, [#dev-public · 2020-02-13](https://discord.com/channels/425419482568196106/425419999096733706/677629710104264742)

naphthalin both supplied the paper framing and flagged its limit. He quoted a BAI-MCTS paper on summarizing deeper tree levels into depth-one confidence intervals and running arm identification at the root<sup>1</sup>, then gave the caveat that resurfaces years later: these approaches suffer once subtree results are averaged<sup>2</sup>. That clash between BAI's assumptions and lc0's averaged subtree values is disagreement D1 below, and foreshadows the deterministic-pipeline objection at the end of the page.

> <sup>1</sup> “"We develop new algorithms for trees of arbitrary depth, that op-
> erate by summarizing all deeper levels of the tree into confidence intervals at depth
> one, and applying a best arm identification procedure at the root" o” — **naphthalin**, [#dev-public · 2019-02-19](https://discord.com/channels/425419482568196106/425419999096733706/547408816120266752)
>
> <sup>2</sup> “there are several "best arm identification" / "simple regret minimization" approaches out there, but they instantly suffer from not working well with averaging results for a subtree” — **naphthalin**, [#dev-public · 2020-07-31](https://discord.com/channels/425419482568196106/425419999096733706/738884808213659789)

### The Gumbel-max trick: what it computes, and whether it beats PUCT

The named recipe entered through beizhou, who traced it to the paper Policy Improvement by Planning with Gumbel and gave its job at the root<sup>1</sup>. karelpeeters stated the trick itself at formula level: argmax over a Gumbel perturbation plus the logits equals sampling from the policy directly<sup>2</sup>.

> <sup>1</sup> “This algorithm is from the paper titled "Policy Improvement by Planning with Gumbel". It is used to select actions to search at the root node.” — **beizhou**, [#publications-discuss · 2022-06-12](https://discord.com/channels/425419482568196106/456135840012173313/985653955596025967)
>
> <sup>2</sup> “To be extra clear, argmax_a(g(a) + logits(a)) is the same as sampling from π directly, that's what the Gumbel trick is.” — **karelpeeters**, [#publications-discuss · 2022-06-13](https://discord.com/channels/425419482568196106/456135840012173313/985874099777720370)

naphthalin set the bar Gumbel would have to clear to beat PUCT, in two linked 2022 statements: an improvement only if a per-node-better stochastic exploration strategy were found<sup>1</sup>; and that a stochastic policy is exactly what supplies that stochasticity, removing the harm of determinism at low node counts, so the missing piece is a stochastic policy proven better than PUCT<sup>2</sup>. He later gave the integration story: the Gumbel-max trick lets lc0 keep its current logic, slightly randomizing the Q+U score instead of rolling dice one move at a time<sup>3</sup>. By 2025 his conclusion was that the paper's regime does not describe chess, since low node counts and many actions are not chess problems<sup>4</sup>.

> <sup>1</sup> “Gumbel would be an improvement if we  found a stochastic exploration strategy which per node is better than PUCT” — **naphthalin**, [#publications-discuss · 2022-08-26](https://discord.com/channels/425419482568196106/456135840012173313/1012707318699401298)
>
> <sup>2</sup> “which is exactly what a stochastic policy can do -- provide stochasticity, removing the detrimental effect of determinism at low node counts” — **naphthalin**, [#publications-discuss · 2022-08-26](https://discord.com/channels/425419482568196106/456135840012173313/1012721664519307357)
>
> <sup>3</sup> “> I guess you'd need to transform the list of scores into probabilities (softmax?).
> luckily, that's what we can use the Gumbel Max trick for 🙂 instead of rolling dice (or creating RNG) to pick the moves one at a time, we can use the same logic as we're using now, but effectively slightly randomize what is now the Q+U score, and still pick the highest scoring nodes, maybe even multiple times” — **naphthalin**, [#dev · 2023-01-21](https://discord.com/channels/425419482568196106/438088534755377204/1066477581844627526)
>
> <sup>4</sup> “though the issue they're attempting to solve there is better sampling at root with very low node counts and a lot of actions, neither of which is an issue for chess.” — **naphthalin**, [#publications-discuss · 2025-01-13](https://discord.com/channels/425419482568196106/456135840012173313/1328423760788721704)

karelpeeters was skeptical for a different reason. He read the paper's main point as learning even with very few visited nodes in self-play<sup>1</sup>, then asked whether that regime leaves any tree search at all: with Gumbel and very low node counts the MCTS look-ahead that smooths value-estimation noise is gone, leaving something closer to older RL<sup>2</sup>. Two skeptics of Gumbel's headline motivation, then: naphthalin that the low-node, many-action regime does not fit chess, karelpeeters that the regime dissolves the tree search itself. This is disagreement D3 below.

> <sup>1</sup> “Isn't the main point of the Gumbel paper that you can still learn even with very few visited nodes during selfplay?” — **karelpeeters**, [#publications-discuss · 2022-08-26](https://discord.com/channels/425419482568196106/456135840012173313/1012712219340967997)
>
> <sup>2</sup> “I still don't really get why it even works, I thought the whole innovation from A0 was that MCTS can look a couple of moves into the future and as such smooth out value estimation noise (and as a bonus more easily learn things like tactics). Now with Gumbel and very low node counts there is no tree search at all any more and it's a lot more similar to standard/older RL techniques.” — **karelpeeters**, [#publications-discuss · 2022-08-26](https://discord.com/channels/425419482568196106/456135840012173313/1012855919928950845)

### Sequential Halving: the companion allocation mechanism, and friction with lc0

Sequential Halving (SH) is the budget-allocation half of the Gumbel MuZero recipe. 0x57696c6c named it as the companion<sup>1</sup>, and kiudee surfaced the paper authors' openreview clarification that SH with Gumbel is still the piece designed for simple-regret minimization<sup>2</sup>, tying it back to oscardssmith's simple-regret framing. karelpeeters located the low-budget gains elsewhere, mostly in the Gumbel part, which runs as low as two visits per move in self-play<sup>3</sup>. Which half of the paired mechanism does the work is disagreement D4 below.

> <sup>1</sup> “What about sequential halving? (from the Gumbel MuZero paper)” — **0x57696c6c**, [#publications-discuss · 2023-08-14](https://discord.com/channels/425419482568196106/456135840012173313/1140790985333411960)
>
> <sup>2</sup> “The discussion on openreview is also illuminating:
> “You are absolutely right that Equation 11 is another method to obtain a policy improvement. We hope that the community will use the presented methods for more things. Grill et al. (2020) used a similar policy. In Figure 2, Equation 11 is used by the "MPO MuZero" baseline. The Sequential Halving with Gumbel is still better designed for the minimization of the simple regret.”” — **kiudee**, [#publications-discuss · 2022-02-08](https://discord.com/channels/425419482568196106/456135840012173313/940592282292355082)
>
> <sup>3</sup> “I think the big advantage for low node budgets is more in the gumbel part of the paper, they go as low as 2 visits/move in selfplay.” — **karelpeeters**, [#publications-discuss · 2022-02-08](https://discord.com/channels/425419482568196106/456135840012173313/940611087915692103)

The engineering friction of grafting SH onto lc0 was flagged concretely. tilps_kilm wondered whether SH could be tried without Gumbel noise, decoupling the allocation schedule from the sampling<sup>1</sup>, and separately flagged its interaction with tree reuse<sup>2</sup>. beizhou worked through the phase mechanics and flagged an apparent contradiction between SH giving every candidate an equal chance within a phase and Algorithm 1 selecting the action to search by argmax<sup>3</sup>.

> <sup>1</sup> “that being said - I wonder whether we could try sequential halving without gumbel noise” — **tilps_kilm**, [#dev-public · 2021-12-21](https://discord.com/channels/425419482568196106/425419999096733706/923043559718924288)
>
> <sup>2</sup> “sequential halving interaction with tree reuse is certainly confusing” — **tilps_kilm**, [#dev-public · 2021-12-21](https://discord.com/channels/425419482568196106/425419999096733706/923044156790702150)
>
> <sup>3</sup> “My understanding is that at the root node, we use the Sequential Halving to select the action that will be executed in the environment. In each phase of the Sequential Halving, all the candidate actions have equal chances to be chosen. However, the Algorithm 1 shows that the action to search is selected by the argmax. This is quite confusing!” — **beizhou**, [#publications-discuss · 2022-06-12](https://discord.com/channels/425419482568196106/456135840012173313/985655666117050368)

### The idea keeps recurring (2025–2026), against a deterministic-pipeline objection

Gumbel/SH-flavored proposals for lc0's root resurfaced independently through 2025 and 2026. 0x57696c6c asked again why Leela uses PUCT rather than the Gumbel MuZero formula<sup>1</sup>. naphthalin restated his wish for a probabilistic node distribution built from the repeated Gumbel-max trick, fitted to lc0's PUCT score machinery<sup>2</sup>, noted that one paper's reference PUCT formula omits cpuct scaling<sup>3</sup>, and kept low expectations for PUCT-variant tuning in general, worth trying after the search refactor but unlikely to move the systematic issues much<sup>4</sup>. tilps_kilm reframed it in 2026 as standard move selection with a distribution of offsets added to the root Q values during search, on top of the usual Q and M (moves-left) effects<sup>5</sup>. menkib_84631 independently re-proposed a Gumbel-flavored online policy adjustment, roughly softmax of prior plus a function of child Q<sup>6</sup>.

> <sup>1</sup> “Does Leela use PUCT? Why not use the formula used by Gumbel Muzero [1] inspired by [2]?
>
> [1]: [Policy improvement by planning with Gumbel](https://openreview.net/forum?id=bERaNdoegnO)
> [2]: [Monte-Carlo tree search as reg” — **0x57696c6c**, [#publications-discuss · 2025-01-13](https://discord.com/channels/425419482568196106/456135840012173313/1328422206811799605)
>
> <sup>2</sup> “One thing I would really like to see is implementing a probabilistic node distribution through the (repeated) Gumbel max trick to fit in with our PUCT score stuff” — **naphthalin**, [#variegated-court · 2025-12-04](https://discord.com/channels/425419482568196106/1001823037097783378/1446111759470694572)
>
> <sup>3</sup> “I skimmed over it, and it seems the PUCT formula it uses as a reference is without cpuct scaling” — **naphthalin**, [#publications-discuss · 2026-01-01](https://discord.com/channels/425419482568196106/456135840012173313/1456362881120473250)
>
> <sup>4</sup> “it might still be somewhat interesting to try different PUCT versions (once the search algorithm refactorization has happened), but I also don't have high hopes about it improving any of the systematic PUCT issues by any substantial margin.” — **naphthalin**, [#publications-discuss · 2026-01-01](https://discord.com/channels/425419482568196106/456135840012173313/1456363768710824145)
>
> <sup>5</sup> “I think the idea is to perform standard move selection, but during search the root nodes q values have a distribution of offsets applied to them regardless of the actual search q averaging. Or another way to look at it, the utility has a distribution of offsets added as an additional term on top of q and m effects.” — **tilps_kilm**, [#dev-public · 2026-02-13](https://discord.com/channels/425419482568196106/425419999096733706/1472047749221322927)
>
> <sup>6</sup> “As for policy decay. How about online adjustment to the policy based on Gumbel idea which is basically softmax(prior + f(Q(child)))?” — **menkib_84631**, [#variegated-court · 2026-02-25](https://discord.com/channels/425419482568196106/1001823037097783378/1476330642705743922)

Against that multi-year run, sauce1337 raised the sharpest 2026 objection in two parts. The headline: BAI-style approaches may not be worth it on lc0's basically deterministic pipeline, reporting only on some injected stochastic proxy and adding complexity without minimax-like guarantees<sup>1</sup>. The elaboration turns on the network's error being an unknown bias rather than sample noise: you cannot draw i.i.d. samples by re-running the NN, search shifts estimates by discovering new information rather than by noise canceling, and lc0's deterministic leaf eval removes the randomness most BAI papers assume<sup>2</sup>. That is the same clash naphthalin flagged years earlier about BAI and averaging, now stated as a deterministic-eval objection, disagreement D5 below.

> <sup>1</sup> “isn't stuff like BAI not really worth it since lc0's pipeline is basically deterministic? so it would just tell us info about some injected stochastic proxy objective. seems like it would just add complexity without giving any minimax-like guarantees” — **sauce1337**, [#dev-public · 2026-01-18](https://discord.com/channels/425419482568196106/425419999096733706/1462520126548082689)
>
> <sup>2</sup> “that's the unknown bias/error of the network's output though, not sample noise. for example, you *can't* run the NN on the same position multiple times and get different i.i.d. samples around some fixed mean (which is what most BAI papers are dealing with).
>
> doing search changes what you compute (you explore different lines), so estimates can shift due to newly discovered information like some tactic or blunder that the NN's bias didn't catch earlier, not due to randomness canceling out. it's more like the mean is changing rather than finding the true mean of the position. 
>
> maybe it would work in normal MCTS that uses random rollouts, but since lc0 replaces those with a deterministic NN leaf eval, it removes that source of randomness. so you're just left with deterministic leaf values, deterministic backup rules, and deterministic selection of which node to explore next.” — **sauce1337**, [#dev-public · 2026-01-18](https://discord.com/channels/425419482568196106/425419999096733706/1462526062465388737)

The direction remains a live research topic outside lc0 too. tdzr pointed to the ReSCALE paper, which swaps Dirichlet noise and PUCT selection for Gumbel sampling and sequential halving to restore monotonic scaling<sup>1</sup>. It enters here only as corroboration that the community's recurring discussion mirrors an active outside direction, not as a standalone verdict.

> <sup>1</sup> “In this paper, we present ReSCALE, an adaptation of Gumbel AlphaZero MCTS that replaces Dirichlet noise and PUCT selection with Gumbel sampling and Sequential Halving, restoring monotonic scaling without changes to the model or its training.” — **tdzr**, [#publications-discuss · 2026-03-24](https://discord.com/channels/425419482568196106/456135840012173313/1486203240055046295)

## Disagreements

### D1 — kiudee/oscardssmith ↔ naphthalin · status: held

**Crux:** does the best-arm-identification / simple-regret framing actually fit lc0's search tree, or does it break on lc0's averaging of subtree results?

The BAI/simple-regret case for treating the root as an arm-identification problem:<sup>1</sup><sup>2</sup>

> <sup>1</sup> “If we mess with the selection at root, then we should use a proper best arm identification algorithm” — **kiudee**, [#dev-public · 2019-08-14](https://discord.com/channels/425419482568196106/425419999096733706/611198741088829510)
>
> <sup>2</sup> “the difference between bai and simple regret is that simple regret is trying to reduce value error, while BAI is reducing policy.” — **oscardssmith**, [#dev-public · 2019-08-14](https://discord.com/channels/425419482568196106/425419999096733706/611218234619723796)

naphthalin's caveat that these approaches instantly suffer with subtree averaging:<sup>1</sup>

> <sup>1</sup> “there are several "best arm identification" / "simple regret minimization" approaches out there, but they instantly suffer from not working well with averaging results for a subtree” — **naphthalin**, [#dev-public · 2020-07-31](https://discord.com/channels/425419482568196106/425419999096733706/738884808213659789)

### D2 — mooskagh ↔ danegraphics · status: open

**Crux:** should P-based fallback selection (Maia-mode randomness) be folded into the existing temperature machinery, or kept as a separate explicit `RandomByP` flag?

mooskagh's fold-it-in preference, on Discord and GitHub:<sup>1</sup><sup>2</sup>

> <sup>1</sup> “It feels like a natural extension of the temperature logic, requires no new parameters, allows fine tuning of P-randomness (as we already have complex settings for it, including variable temperature during the game).” — **mooskagh**, [#dev-public · 2022-04-22](https://discord.com/channels/425419482568196106/425419999096733706/967110887783665765)
>
> <sup>2</sup> “The more I think about it, the more I like the idea of integrating it into `GetBestRootChildWithTemperature` :), just to do a temperature-based pick based on **P** instead of **N** if all **N**=0.” — **mooskagh**, [PR #1732](https://github.com/LeelaChessZero/lc0/pull/1732)

danegraphics' separate-flag counter (hidden/undiscoverable; `--policy-softmax-temp` confusion) is known only via mooskagh's relay, in the same Discord message quoted above.

### D3 — naphthalin ↔ karelpeeters · status: held

**Crux:** does Gumbel's headline motivation (very low node counts, many actions) actually describe chess, and does that low-node regime leave any real tree search at all?

karelpeeters' probe of the low-node motivation and his doubt that any tree search remains:<sup>1</sup><sup>2</sup>

> <sup>1</sup> “Isn't the main point of the Gumbel paper that you can still learn even with very few visited nodes during selfplay?” — **karelpeeters**, [#publications-discuss · 2022-08-26](https://discord.com/channels/425419482568196106/456135840012173313/1012712219340967997)
>
> <sup>2</sup> “Now with Gumbel and very low node counts there is no tree search at all any more and it's a lot more similar to standard/older RL techniques.” — **karelpeeters**, [#publications-discuss · 2022-08-26](https://discord.com/channels/425419482568196106/456135840012173313/1012855919928950845)

naphthalin's claim that the regime is simply inapplicable to chess:<sup>1</sup>

> <sup>1</sup> “though the issue they're attempting to solve there is better sampling at root with very low node counts and a lot of actions, neither of which is an issue for chess.” — **naphthalin**, [#publications-discuss · 2025-01-13](https://discord.com/channels/425419482568196106/456135840012173313/1328423760788721704)

### D4 — karelpeeters ↔ kiudee (paper authors) · status: open

**Crux:** which half of the Gumbel + Sequential-Halving pair is responsible for the low-budget gains, the Gumbel sampling term or SH's allocation schedule?

The paper authors' openreview position crediting SH with the simple-regret guarantee, via kiudee:<sup>1</sup>

> <sup>1</sup> “The Sequential Halving with Gumbel is still better designed for the minimization of the simple regret.” — **kiudee**, [#publications-discuss · 2022-02-08](https://discord.com/channels/425419482568196106/456135840012173313/940592282292355082)

karelpeeters attributing the low-node-budget advantage mainly to the Gumbel part:<sup>1</sup>

> <sup>1</sup> “I think the big advantage for low node budgets is more in the gumbel part of the paper, they go as low as 2 visits/move in selfplay.” — **karelpeeters**, [#publications-discuss · 2022-02-08](https://discord.com/channels/425419482568196106/456135840012173313/940611087915692103)

### D5 — the recurring Gumbel/SH proposals ↔ sauce1337 · status: held

**Crux:** do BAI/Gumbel/SH stochastic-sampling guarantees transfer to lc0 at all, given its NN leaf evaluation is deterministic rather than i.i.d.-noisy?

naphthalin's early framing of BAI applied at the root, echoed by tdzr's citation that the direction is live research elsewhere:<sup>1</sup><sup>2</sup>

> <sup>1</sup> “applying a best arm identification procedure at the root” — **naphthalin**, [#dev-public · 2019-02-19](https://discord.com/channels/425419482568196106/425419999096733706/547408816120266752)
>
> <sup>2</sup> “In this paper, we present ReSCALE, an adaptation of Gumbel AlphaZero MCTS that replaces Dirichlet noise and PUCT selection with Gumbel sampling and Sequential Halving, restoring monotonic scaling without changes to the model or its training.” — **tdzr**, [#publications-discuss · 2026-03-24](https://discord.com/channels/425419482568196106/456135840012173313/1486203240055046295)

sauce1337's explicit deterministic-pipeline objection, headline and full technical elaboration:<sup>1</sup><sup>2</sup>

> <sup>1</sup> “isn't stuff like BAI not really worth it since lc0's pipeline is basically deterministic?” — **sauce1337**, [#dev-public · 2026-01-18](https://discord.com/channels/425419482568196106/425419999096733706/1462520126548082689)
>
> <sup>2</sup> “since lc0 replaces those with a deterministic NN leaf eval, it removes that source of randomness.” — **sauce1337**, [#dev-public · 2026-01-18](https://discord.com/channels/425419482568196106/425419999096733706/1462526062465388737)

## Related

[[puct-formula]] · [[fpu]] · [[policy-decay]] · [[value-uncertainty]] · [[papers]] · [[index|Home]]
