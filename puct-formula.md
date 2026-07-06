# PUCT formula & exploration term

*How lc0's PUCT (Predictor + UCT) selection rule (argmax over Q plus a policy-multiplied exploration bonus) behaves, where it breaks on big trees, and the knobs hung off it: cpuct and its scaling, the root/tree split, and LCB (lower confidence bound) move selection.*

## Formula

lc0's classic search expands, at each node, the child edge that maximizes **Q + U** ([src:search.cc#L477](https://github.com/LeelaChessZero/lc0/blob/v0.31.2/src/mcts/search.cc#L477)):

```math
U(a) = cpuct(N) · P(a) · √(Σ_b N_b) / (1 + N(a))
```

Here **P(a)** is the network's policy prior for the edge, **N(a)** its visit count, and **Σ_b N_b** the parent's summed child visits ([src:node.h#L405-L408](https://github.com/LeelaChessZero/lc0/blob/v0.31.2/src/mcts/node.h#L405-L408)). **Q(a)** is the edge's running value, win-loss plus the draw share; an unvisited edge is scored with an FPU (First Play Urgency)-derived value instead, by default a reduction from the parent eval ([src:search.cc#L467](https://github.com/LeelaChessZero/lc0/blob/v0.31.2/src/mcts/search.cc#L467), [src:node.h#L167](https://github.com/LeelaChessZero/lc0/blob/v0.31.2/src/mcts/node.h#L167); mechanics in [[fpu]]). The policy enters U as a *multiplier*, not an additive term, which is the structural fact the Synthesis below turns on.

The exploration constant is not fixed; it grows with the parent's visit count:

```math
cpuct(N) = cpuct_init + cpuct_factor · ln((N + cpuct_base) / cpuct_base)
```

([src:search.cc#L452-L457](https://github.com/LeelaChessZero/lc0/blob/v0.31.2/src/mcts/search.cc#L452-L457)). Under the shipped defaults cpuct climbs from about 1.75 at the start of a search to around 15 by a million visits, the visit-scaled growth the above-10k-node dispute (D2) turns on.

**Shipped defaults** (pinned to `LeelaChessZero/lc0@v0.31.2`):

| parameter | UCI flag | default |
|---|---|---|
| cpuct_init | `--cpuct` | 1.745 |
| cpuct_base | `--cpuct-base` | 38739 |
| cpuct_factor | `--cpuct-factor` | 3.894 |
| FPU reduction | `--fpu-value` | 0.330 |

(cpuct block [src:params.cc#L497-L503](https://github.com/LeelaChessZero/lc0/blob/v0.31.2/src/mcts/params.cc#L497-L503); FPU at [src:params.cc#L519](https://github.com/LeelaChessZero/lc0/blob/v0.31.2/src/mcts/params.cc#L519)). The root shares these constants by default (`RootHasOwnCpuctParams=false`); separate root values exist and matter almost entirely for RL (reinforcement-learning) self-play rather than match search, covered in the sections below on the root/tree split.

*General MCTS, UCT (Upper Confidence bounds applied to Trees), and PUCT theory, the textbook rule this instantiates, is out of scope here; for it see [chessprogramming wiki: MCTS](https://www.chessprogramming.org/Monte-Carlo_Tree_Search) and [Wikipedia: MCTS](https://en.wikipedia.org/wiki/Monte_Carlo_tree_search). This page covers lc0's specific form and the discussion around it.*

## Synthesis

### The selection rule, and why the policy weight is multiplicative

At every node in the tree, the next visit goes to the child move with the highest score Q + U, where Q is the running value estimate and U is an exploration term that is always multiplied by the network's policy prior for that move<sup>1</sup>. The constant cpuct scales this policy-weighted bonus — a reading present in the project's earliest discussions<sup>2</sup>. That period was one when the tuned constant was still entangled with implementation choices as basic as whether the value head ranged over 0..1 or −1..1<sup>3</sup>.

> <sup>1</sup> “the next visit goes to the move with the highest Q + U score. Q being the eval and U is the exploration term. basically U term is always multiplied by the policy” — **aartdappel**, [#test-discuss · 2019-05-17](https://discord.com/channels/425419482568196106/539960268982059008/578883251121422347)
>
> <sup>2</sup> “PUCT is what scales U, which is P, no?” — **mooskagh**, [#dev-public · 2018-04-06](https://discord.com/channels/425419482568196106/425419999096733706/431808080682942464)
>
> <sup>3</sup> “PUCT set to 0.85,  with value head value Q scaled to 0..1 instead of -1..1, right?” — **mooskagh**, [#dev-public · 2018-04-06](https://discord.com/channels/425419482568196106/425419999096733706/431800840664121344)

The multiplicative placement of the policy is the central structural fact. Because the policy multiplies the exploration bonus rather than adding to it, the bonus disproportionately profits moves with a high initial prior but a bad value, at the expense of low-prior moves<sup>1</sup>. naphthalin's analysis of the formula pushed this to a structural conclusion: whenever two moves' Q values differ even slightly, the policies amplify that difference, which is why the trained policies end up extremely sharp<sup>2</sup>. As of mid-2019 the missing opening diversity was, on his own account, a problem the project had not yet solved<sup>3</sup>. Whether the formula is actually the *cause* of that diversity problem is contested; see D1 below.

> <sup>1</sup> “The main issue with cpuct scaling IMO is that it profits moves with high initial P but bad value head much more than moves with low P, due to the multiplicative nature of the PUCT exploration term.” — **naphthalin**, [#dev · 2022-10-31](https://discord.com/channels/425419482568196106/438088534755377204/1036591750921334835)
>
> <sup>2</sup> “So whenever Q_1 and Q_2 are different even by the slighest bit, this difference will be amplified by the policies and we get our usual extremely sharp policies.” — **naphthalin**, [issue #913](https://github.com/LeelaChessZero/lc0/issues/913)
>
> <sup>3</sup> “and i guess it would be very interesting to try this in a lc0 test run as well, since at least the missing opening diversity is a problem we didn't solve yet” — **naphthalin**, [#dev-public · 2019-07-31](https://discord.com/channels/425419482568196106/425419999096733706/606096122779533312)

The multiplicative shape is not treated as a pure defect: the developers explicitly wanted to keep its focusing effect at small node counts, where concentrating visits on the best continuation is the desired behavior<sup>1</sup>.

> <sup>1</sup> “we want to keep its multiplicative effect for small node counts to focus on the best continuation” — **naphthalin**, [#dev-public · 2022-01-11](https://discord.com/channels/425419482568196106/425419999096733706/930530085851791430)

### The formula reform that was abandoned — and the PST fix that replaced it

The difference between classical UCB (Upper Confidence Bound) and PUCT comes down to the denominator of the exploration term, N versus the square root of N, as dshawul put it when a reform was under debate<sup>1</sup>, and naphthalin argued that had AlphaZero used the UCB denominator, no policy-softmax-temperature correction would ever have been needed<sup>2</sup>. A pull request implementing a changed formula was analyzed and recommended for closure: its premise had been achieved instead through training with policy softmax temperature (PST) above 1.0, and actually using the modified formula in search put too much weight on lower nodes because of the different powers involved<sup>3</sup>. naphthalin's closing note on the original issue records the outcome: the analysis in the issue stood, but PST of 1.2 (later 1.4 for T70) solved the problem with no known downsides and no code changes<sup>4</sup>.

> <sup>1</sup> “UCB and PUCT differ by the denominator N vs sqrt(N).” — **dshawul**, [#dev-public · 2019-11-19](https://discord.com/channels/425419482568196106/425419999096733706/646412457698656277)
>
> <sup>2</sup> “if A0 had used the UCB denominator sqrt(N) instead of the N of PUCT, we wouldn't need PST” — **naphthalin**, [#dev-public · 2019-11-19](https://discord.com/channels/425419482568196106/425419999096733706/646413242226442268)
>
> <sup>3</sup> “The main premise of this PR was implemented by using PST > 1.0 in training which had the expected change in behavior discussed in #913 and #918. Actually using this formula in search puts too much weight on lower nodes due to the different powers involved. I recommend to close this PR, and point to it when discussing changes on the deepmind PUCT formula (e.g. trying to implement the original PUCT formula).” — **naphthalin**, [PR #918](https://github.com/LeelaChessZero/lc0/pull/918)
>
> <sup>4</sup> “The analysis in this issue is still correct; however using `--policy-softmax-temp=1.2` since T58/T60 midrun (resp. 1.4 for T70) solved the issue without any known downsides nor code changes.” — **naphthalin**, [issue #913 (closing comment)](https://github.com/LeelaChessZero/lc0/issues/913)

The fix had a second-order effect on the training loop. With PST above 1 in training, policy noise was no longer needed for regularizing the policy of good and decent moves, a role policy noise had shared with exploration in AlphaZero<sup>1</sup>. exa65536 endorsed the underlying goal, that the influence of the initial policy output should shrink as visits grow, and judged PST closer to the right knob for it than cpuct scaling, while flagging that the curve shape and generalization to longer time controls remained open questions<sup>2</sup>.

> <sup>1</sup> “in Alphazero, policy noise had a double role: exploration and policy regularization, and going any lower than 25% would have made the overly sharp policy even worse. With PST > 1 in training, it only really increases the policy of bad moves by a small bit, and isn't needed anymore for regularizing policy of good/decent moves.” — **naphthalin**, [#dev · 2026-05-27](https://discord.com/channels/425419482568196106/438088534755377204/1509296303899672828)
>
> <sup>2</sup> “my view: We certainly should be reducing the influence of initial policy output as the number of visits to a node increases. 
> Questions which remain are A. is PST the knob to be turning to get this effect and B. conditional on the answer to A being yes, is this the right way to manipulate PST (that is, right curve shape/parameters)
> my opinions on those questions:
> A. It's certainly closer to right way of getting that effect than cpuct scaling, and since it gains elo that's enough for me.
> B. The parameters have been tuned, and I'll take as a given that the tuning procedure is effective (though that is an area of reasonable doubt, and I'd kinda like to see the vs-T70-parameters test even though we already have the versus-tuned-parameters test), so the remaining question is the curve shape. That would mostly matter with respect to longer time control - high CFS at LTC is generally prohibitively expensive, but perhaps some less-sensitive non-regression tests? Specifically, at a longer time control than the parameters were tuned for, to check if they generalize.
>
> But I'm not recommending running more tests without more consensus on what tests to run or that positive test results would result in a merge.” — **exa65536**, [#dev-public · 2020-04-23](https://discord.com/channels/425419482568196106/425419999096733706/703037891118366731)

### Starvation: temporarily-bad moves, low-policy moves, and downward spikes

The best-documented failure mode of the rule is visit starvation. The issue #1410 case study documents it in detail: a move that pulls ahead by only about 0.02 in Q starves its rival so thoroughly that the split reaches 50M visits against 621k before the rival is touched again<sup>1</sup>. The same interaction shows up with temperature: a low-policy move that starts out good and is then refuted has its exploration stopped immediately while its average value remains deceptively good, which naphthalin identifies as the reason temperature value-cutoff settings above about 3 produce occasional atrocious blunders<sup>2</sup>. Volatility interacts with this asymmetrically: a downward spike in a move's evaluation at high node counts can delay further exploration almost indefinitely, and the larger the magnitude of the fluctuation, the worse the effect<sup>3</sup>.

> <sup>1</sup> “Initially, `Nec1` is preferred over `Ndc1`, but then the latter pulls ahead by ~0.02 Q difference, and starves the move completely. Only when the eval of `Ndc1` is starting to drop slightly, `Nec1` is touched again; at this point it's 50M visits on `Ndc1` and 621k visits on `Nec1`.” — **naphthalin**, [issue #1410](https://github.com/LeelaChessZero/lc0/issues/1410)
>
> <sup>2</sup> “There is an intricacy of PUCT interacting with temperature: if a low policy move starts out good and is then refuted, its exploration is stopped immediately and the average value remains very good. That is also the reason why tempvaluecutoff above 3 or so will see atrocious blunders from time to time.” — **naphthalin**, [#data-gen · 2025-06-08](https://discord.com/channels/1358887954109698360/1358888134871351578/1381286585143656479)
>
> <sup>3</sup> “Volatility at high node counts for a move is bad for PUCT if it causes a 'downwards spike', as that can delay further exploration almost indefinitely; the higher the magnitude of these random fluctuations, the worse.” — **naphthalin**, [#dev-public · 2023-07-24](https://discord.com/channels/425419482568196106/425419999096733706/1133064223912628338)

Others reached the same diagnosis independently. transinfinitum noted that the policy remains a multiplicative factor in U no matter how many visits a node accumulates, which handicaps moves the network initially underrated<sup>1</sup>. dshawul agreed on the underlying arithmetic (see D2 for his sharper disagreement): no cpuct-scaling formula alone lets U close a Q gap, even where the candidate formulas differ in cpuct by as much as a factor of two.

> <sup>1</sup> “Policy is a multiplicative factor in the U term in the Q+U score to choose which nodes to expand. However, as the node gets more visits the policy value isn't as important and can handicap moves that the net initially thought were bad but changed its mind with more exploration.” — **transinfinitum**, [#test-discuss · 2020-03-28](https://discord.com/channels/425419482568196106/539960268982059008/693562899083558993)

### cpuct scaling and the two visit regimes

naphthalin's position is that the exploration term matters enormously because the parent and the top move absorb most visits while lower-Q moves get nearly nothing<sup>1</sup>. On his account, scaling cpuct has a nearly linear effect on visits to inferior moves in the large-tree regime, so doubling cpuct means roughly twice the expected visits on all bad moves for large trees<sup>2</sup>. The moves that profit most from scaled-up exploration, though, are high-policy moves the search already knows do not work, while the critical moves are most often low-policy moves that turn out substantially better than expected<sup>3</sup>. Whether any of this still matters above roughly 10k nodes is the standing dispute recorded as D2 below.

> <sup>1</sup> “and this exploration term really, really matters because while the parent and the top move get a lot of visits, moves with lower Q get nearly nothing” — **naphthalin**, [#dev-public · 2021-03-19](https://discord.com/channels/425419482568196106/425419999096733706/822509870460174336)
>
> <sup>2</sup> “In the regime of 2.), scaling cpuct has a nearly linear effect on the expected amount of visits on inferior moves, so doubling cpuct means twice the expected visits on all bad moves for large trees.” — **naphthalin**, [#dev · 2022-10-31](https://discord.com/channels/425419482568196106/438088534755377204/1036590104111743106)
>
> <sup>3</sup> “the main issue with cpuct scaling however remains, which is that the moves which benefit the most are moves with good policy which search already know don't work, while most often the critical moves are low policy moves which turn out to be substantially better than expected” — **naphthalin**, [#dev-public · 2023-04-24](https://discord.com/channels/425419482568196106/425419999096733706/1099987783327699055)

cpuct is not the only lever on tree width: jkiliani drew the early distinction that cfg_puct (the historical config name for the same cpuct constant discussed above) narrows or broadens the search tree as a whole while FPU prunes it at the edges, preventing bad-looking nodes from being expanded at all<sup>1</sup>, and flagged from the start that cfg_puct tuning needed rethinking once FPU entered the picture<sup>2</sup>. The FPU side of that interaction belongs to [[fpu]].

> <sup>1</sup> “cfg_puct acts to narrow or broaden the search tree as a whole. FPU acts to prune it at the edges, i.e. prevent bad nodes from being expanded at all” — **jkiliani**, [#dev-public · 2018-04-03](https://discord.com/channels/425419482568196106/425419999096733706/430741658070548482)
>
> <sup>2</sup> “I think with the discussion of FPU, we need to give some general thought if our cfg_puct is well tuned for Leela Chess” — **jkiliani**, [#dev-public · 2018-03-25](https://discord.com/channels/425419482568196106/425419999096733706/427406396854763520)

### Eval drift breaks PUCT

A subtler failure requires no starvation story at all. Whenever the top move along the principal variation trends persistently upward in eval, even a full batch of extra visits cannot pull its Q + U below the second move, so the search cannot rotate away from it<sup>1</sup>. naphthalin's verdict on this case: a slight upward trend in the top move (or worse, in all reasonable moves, as with a draw that one side overestimates until deeper search drops it to zero) breaks PUCT so fundamentally that it is unclear whether it is fixable<sup>2</sup>. This eval-drift breakdown is a distinct contributor from the effective-sample-size effect: naphthalin notes that N_eff is not the only thing that breaks the rule, and that even setting it aside, the Q volatility on its own is too much<sup>3</sup>. The N_eff and uncertainty thread is developed separately in [[value-uncertainty]].

> <sup>1</sup> “This is expected behavior whenever the top move in some position (along the PV) has an upwards trend in eval, and even adding a full batch size to the (already big) N isn't enough to bring its Q+U below the 2nd highest” — **naphthalin**, [#dev-public · 2025-09-13](https://discord.com/channels/425419482568196106/425419999096733706/1416515882338881658)
>
> <sup>2</sup> “The top move (or even worse, all reasonable moves) in a position having a slight upwards trend (e.g. a draw which is overestimated by one side but drops to 0 with deeper search) breaks PUCT so fundamentally that it's unclear whether it is fixable” — **naphthalin**, [#dev-public · 2025-09-13](https://discord.com/channels/425419482568196106/425419999096733706/1416519526832406661)
>
> <sup>3</sup> “the N_eff part isn't the only reason PUCT breaks down; even without it, the Q volatility is too much.” — **naphthalin**, [#dev-public · 2026-01-20](https://discord.com/channels/425419482568196106/425419999096733706/1463314277610946571)

### Proposed remedies: uncertainty-scaled cpuct

The engineering answer to Q volatility has been to make cpuct respond to value uncertainty. dje8313 observed that the uncertainty-scaling feature in Ceres appears similar to KataGo's Dynamic Variance-Scaled cPUCT<sup>1</sup>. After implementing dynamic variance-scaled cpuct, danielmonroe reported no Elo gain from an attempted tune, so the approach remains unvalidated on the lc0 side<sup>2</sup>. harish6645 sketched a related idea from the other direction: increase exploration based on how far a move's observed Q has deviated from its initial policy-derived estimate, applied only once a move has accumulated at least 50 visits, though he himself asked whether it could ever help the very-low-policy moves that never reach 50 visits<sup>3</sup>.

> <sup>1</sup> “The uncertainty scaling feature in Ceres appears similar to the  "Dynamic Variance-Scaled cPUCT"  in Katago” — **dje8313**, [#dev-public · 2021-10-24](https://discord.com/channels/425419482568196106/425419999096733706/901786101352661032)
>
> <sup>2</sup> “I have implemented this (https://github.com/lightvector/KataGo/blob/master/docs/KataGoMethods.md#dynamic-variance-scaled-cpuct) but there was no Elo gain after attempting a tune, not sure if this is what you mean” — **danielmonroe**, [#dev-public · 2025-06-22](https://discord.com/channels/425419482568196106/425419999096733706/1386446041980735611)
>
> <sup>3</sup> “Oh yeah this is also amazing.. Based on uncertainty of the priors increase exploration...Initial estimate will be that of policy from the network and after some number of visits compute the deviation of Q from the original Q..
> So this gets applied if only N>=50..
> Will it still help with moves with very low policy that rarely get visited so N<50 so its never used?(maybe I'm mistaken though;))
> Though it seems like it'll definitely help selectively explore highly uncertain moves and with sibling slots of 5 with 4% and this seem to work in tandem well;)(if there are moves greater than policy difference of 10% and are promising means the initial policy estimate will be slightly off but later on will be better implying higher std deviation and will be explored better!?)
> Correct me if I'm wrong in my understanding;)” — **harish6645**, [#dev-public · 2021-10-23](https://discord.com/channels/425419482568196106/425419999096733706/901441141973614622)

### Small trees versus big trees

naphthalin's verdict is that PUCT actually does a pretty good job at exploring small trees, and the issue is big trees<sup>1</sup>. The verdict rests on a deliberate tradeoff: conservative exploration makes the visit average a usable value estimate, at the cost of thin coverage on alternative lines, which Leela then misses and is slow to rediscover<sup>2</sup>. The small-tree side of this reshaped his own priors: across his experiments, small (N under 100) trees proved much more important than he had originally thought, and the alternative selection strategies he tried were staged to take over only after roughly 50 to 100 nodes of ordinary PUCT<sup>3</sup>.

> <sup>1</sup> “PUCT is actually doing a pretty good job at exploring small trees. The issue is big trees.” — **naphthalin**, [#dev-public · 2024-02-28](https://discord.com/channels/425419482568196106/425419999096733706/1212500739629518878)
>
> <sup>2</sup> “PUCT by design is exploring conservatively, so we can use the average of all visits as the value. This however means that alternative lines don't get many visits, so Leela misses lines from time to time, and it takes ages to spot them from further apart” — **naphthalin**, [#dev-public · 2024-02-28](https://discord.com/channels/425419482568196106/425419999096733706/1212518115431288883)
>
> <sup>3</sup> “I like that line of thinking -- and would like to add the challenge to explicitly find something along these lines which works at least as well as PUCT for small (N<100) trees. Basically, with all my experiments I found that small trees are much more important than I originally thought, and resorted to only switching to whatever alternative strategy after some N nodes of PUCT (I think I used 50 or 100).” — **naphthalin**, [#dev-public · 2026-01-21](https://discord.com/channels/425419482568196106/425419999096733706/1463548308898189335)

### Root versus tree: simple regret and cumulative regret

In bandit-literature terms, the root and the interior of the tree are solving different problems: at the root only simple regret matters (finding the single best move), while deeper in the tree the objective is cumulative regret, which means that testing at low node counts effectively measures simple regret deeper in the tree, the wrong quantity for long-time-control play<sup>1</sup>. naphthalin has held this framing for years, placing lc0 in 2020 still in the regime of cumulative-regret optimization<sup>2</sup> and describing the design in 2022 as the best approximation possible, within PUCT, to simple regret at the root and cumulative regret in the tree<sup>3</sup>.

> <sup>1</sup> “in the bandit literature, there is a distinction between cumulative regret and simple regret. For MCTS, at root it's only about simple regret, while deeper in the tree it's only about cumulative regret. Testing with low(er) nodes will basically test the simple regret deeper in the tree, where we in reality care about cumulative regret for LTC.” — **naphthalin**, [#test-discuss · 2026-04-22](https://discord.com/channels/425419482568196106/539960268982059008/1496507750065246361)
>
> <sup>2</sup> “we still are in the regime of cumulative regret optimization though” — **naphthalin**, [#dev-public · 2020-07-31](https://discord.com/channels/425419482568196106/425419999096733706/738884374598254613)
>
> <sup>3</sup> “it's also the best possible approximation for simple regret at root vs cumulative regret in the tree possible through PUCT” — **naphthalin**, [#dev-public · 2022-03-08](https://discord.com/channels/425419482568196106/425419999096733706/950847944112881754)

Several people stated the same split independently between 2018 and 2021. trevor4599 traced it (simple regret at root, cumulative regret inside the tree) to a paper's reasoning in 2018 — the paper itself is not identified in the source material<sup>1</sup>. exa65536 stated the distinction twice in 2020, in two different channels: the root is fundamentally different because there the search cares only about finding the single best move, whereas elsewhere it wants the most accurate Q it can get<sup>2</sup>, a difference he attributed to the usual simple-versus-cumulative-regret reasons<sup>3</sup>. kiudee built a 2021 tuning project around this dual objective: improving simple-regret convergence at the root while pushing in-tree selection toward cumulative-regret minimization without causing blind spots<sup>4</sup>. A 2024 aside from naphthalin sharpens what the root objective means operationally: Leela plays the move with the most visits, and he asked whether alpha-beta run over the leaf nodes of that same tree would usually pick the same move<sup>5</sup>.

> <sup>1</sup> “This paper’s reasoning is why I’ve thought simple regret at root, cumulative regret inside the tree...” — **trevor4599**, [#dev-public · 2018-11-29](https://discord.com/channels/425419482568196106/425419999096733706/517782420951662605)
>
> <sup>2</sup> “Root is fundamentally different from other locations in the tree - at root, we care only about finding the single best move, whereas elsewhere in the tree we want the most accurate Q value we can” — **exa65536**, [#dev-public · 2020-03-14](https://discord.com/channels/425419482568196106/425419999096733706/688565933144539145)
>
> <sup>3</sup> “there's possibly a theoretical difference between root and deeper in the tree here, for the usual simple vs cumulative regret reasons” — **exa65536**, [#dev · 2020-05-12](https://discord.com/channels/425419482568196106/438088534755377204/709871564832899152)
>
> <sup>4</sup> “The goal is to (1) improve simple regret convergence in the root node (and yes we have tree reuse … :/ ) (2) make the selection policy in the rest of the tree more focused towards cumulative regret minimization without causing blindspots” — **kiudee**, [#test-discuss · 2021-08-17](https://discord.com/channels/425419482568196106/539960268982059008/877270378874015834)
>
> <sup>5</sup> “Given this tree, she picks the next node with the most visits. However, if one were to instead do AB on only the leaf nodes of that tree, would it usually pick the same mo” — **naphthalin**, [#dev-public · 2024-03-13](https://discord.com/channels/425419482568196106/425419999096733706/1217502526232858706)

### cpuct at root: an RL knob, not a match knob

The question of whether the root should share cpuct with the rest of the tree dates to the engine's first months: jkiliani asked in March 2018 whether using the same cfg_puct at the noised root as at deeper nodes with FPU reduction was correct<sup>1</sup>, and observed that Leela Zero's lower tuned value was likely tied to its 1600-playout tuning target<sup>2</sup>. naphthalin's later resolution splits the knob's two roles: cpuct at root, in combination with PST, creates the theoretical equilibrium policies, while the function of cpuct in the tree is to give evals that are as accurate as possible<sup>3</sup>. By his 2025 accounting the split is 90% about self-play training (root cpuct contributes to the sharpness of the policy training targets, tree cpuct to the biasedness of evals and tactical capability), with the remaining 10% edge cases<sup>4</sup>. Stated most flatly, the cpuct-at-root mechanism applies exclusively to RL, where the generated policy will afterwards be fed back into PUCT to generate new training data<sup>5</sup>. Match play deliberately does not use the split: tree reuse relies to some extent on root/tree self-similarity, and the difference is negligible at high node counts anyway because of cpuct scaling<sup>6</sup>.

> <sup>1</sup> “And whether using the same cfg_puct at the noised root node as for deeper nodes (with FPU reduction) is correct.” — **jkiliani**, [#dev-public · 2018-03-26](https://discord.com/channels/425419482568196106/425419999096733706/427728377630162945)
>
> <sup>2</sup> “Leela Zero was tuned for 1600 playouts, which may explain why their tuned cfg_puct was lower” — **jkiliani**, [#dev-public · 2018-04-01](https://discord.com/channels/425419482568196106/425419999096733706/430035563400134666)
>
> <sup>3</sup> “basically, cpuct at root in combination with pst creates the theoretical equilibrium policies (which would be too sharp with either low cpuct-at-root or pst closer to 1.0), while the function of cpuct in the tree is to give as accurate evals as possible” — **naphthalin**, [#dev-public · 2020-07-10](https://discord.com/channels/425419482568196106/425419999096733706/731271749580357745)
>
> <sup>4</sup> “Separate cpuct for root is 90% for self-play training where cpuctatroot contributes to the sharpness of the policy training targets while cpuct in the tree contributes to the biasedness of the evals and the tactical capabilities. The other 10% are edge case uses like crem described.” — **naphthalin**, [#dev · 2025-09-21](https://discord.com/channels/425419482568196106/438088534755377204/1419434346154168373)
>
> <sup>5</sup> “the cpuctatroot thing applies exclusively to RL, i.e. a situation where your generated policy will then afterwards be used in PUCT to generate new training data.” — **naphthalin**, [#general · 2025-11-05](https://discord.com/channels/1358887954109698360/1358887955585962307/1435706872597450823)
>
> <sup>6</sup> “The second detail is a root-tree-split of cpuct in training, because of the general 'simple/cumulative regret optimization' being different between root and tree, and because cpuct at root also influences the wideness of the policy distribution. We don't use that split in matches however, as tree reuse relies to some extent on the self-similarity, and the difference at high nodes is negligible anyway due to cpuct scaling.” — **naphthalin**, [#publications-discuss · 2022-08-02](https://discord.com/channels/425419482568196106/456135840012173313/1004006191095099402)

### LCB move selection at low node counts

A final selection-side lever sits at the end of the search: choosing the move to play by lower confidence bound rather than raw visit count. When LCB infrastructure landed, naphthalin expected that tuning the LCB percentile could improve play, with the bigger effect at low nodes<sup>1</sup>. By 2026 his judgment had narrowed: because time management already spends extra time precisely on moves where highest N and highest Q disagree, using LCB for move selection would very rarely make a difference to the move actually played<sup>2</sup>.

> <sup>1</sup> “Especially `--no-analyse-mode --update-interval=0` and tuning `--lcb-percentile` could improve play, with a bigger expected effect on low nodes.” — **naphthalin**, [PR #1543](https://github.com/LeelaChessZero/lc0/pull/1543)
>
> <sup>2</sup> “since the time manage spends extra time on moves where highest N and Q disagree, using LCB for move selection would only very rarely make a difference anyway.” — **naphthalin**, [#dev-public · 2026-02-25](https://discord.com/channels/425419482568196106/425419999096733706/1476327990966222868)

## Disagreements

### D1 — naphthalin ↔ Tilps · status: held

**Crux:** does the multiplicative PUCT formula *cause* lc0's lack of opening diversity?

naphthalin's side is the Q-amplification argument from the same issue:<sup>1</sup>

> <sup>1</sup> “whenever Q_1 and Q_2 are different even by the slighest bit, this difference will be amplified by the policies and we get our usual extremely sharp policies.” — **naphthalin**, [issue #913](https://github.com/LeelaChessZero/lc0/issues/913)

Tilps' dissent points at DeepMind's own training runs:<sup>1</sup>

> <sup>1</sup> “Also given deepmind graphs show decent opening diversity in their run - it seems the original assumption that the formula causes our lack of opening diversity seems on shaky ground.” — **Tilps**, [issue #913](https://github.com/LeelaChessZero/lc0/issues/913)

### D2 — naphthalin ↔ dshawul · status: held

**Crux:** does cpuct scaling still matter above ~10k nodes, or is the exploration term, carrying a factor of √N/N, then negligible against Q?

dshawul's position, stated across one 2021 thread<sup>1</sup><sup>2</sup>, grounds itself in the history of the scaling term: DeepMind added log scaling to increase exploration at higher visits, and on his reading any benefit at very high nodes comes from the different cpuct the formulas imply in lower subtrees, not at the high-N root<sup>3</sup>. He holds that U cannot overcome a Q gap regardless of which published scaling formula is used<sup>4</sup>.

> <sup>1</sup> “The exploration term for >10000 nodes is so small as to not matter much” — **dshawul**, [#dev-public · 2021-03-19](https://discord.com/channels/425419482568196106/425419999096733706/822492073936027709)
>
> <sup>2</sup> “The exploration term with high nodes has a factor sqrt(N)/N that makes it too small for >10000 nodes per move to matter at all.” — **dshawul**, [#dev-public · 2021-03-19](https://discord.com/channels/425419482568196106/425419999096733706/822499304920055808)
>
> <sup>3</sup> “I am not sure what Q has anything to do with it. The cpuct scaling is for the exploration term that does not have Q.
> DeepMind thought they need to increase exploration at higher visits and added the log scaling.
> At very high nodes this exploration term hardly matters, so the benefit is coming from using different cpuct formulas at lower subtrees.” — **dshawul**, [#dev-public · 2021-03-19](https://discord.com/channels/425419482568196106/425419999096733706/822509506960293939)
>
> <sup>4</sup> “But the point is U will not get close to over coming Q with just a different cpuct scaling forumla (A0,kiudee or zz tune) because
> the exploration term is low, despite the formulas giving cpuct differences as high as 2!” — **dshawul**, [#dev-public · 2021-03-19](https://discord.com/channels/425419482568196106/425419999096733706/822510518505439252)

naphthalin's mechanism-level position is the two-regime model in the Synthesis above, under which cpuct scaling has a nearly linear effect on visits to inferior moves in large trees. On the specific numeric point, however, he conceded ground:<sup>1</sup>

> <sup>1</sup> “the plot clearly shows that at 10k nodes, the cpuct value in our tuning has moved only a tiny bit, which is close to irrelevant. If you're saying "the exploration term above 10k nodes doesn't matter anyway because” — **naphthalin**, [#dev-public · 2021-03-19](https://discord.com/channels/425419482568196106/425419999096733706/822504962156003381)

### D3 — naphthalin ↔ oscardssmith · status: held

**Crux:** can UCT plus a learned Q (action) head replace PUCT/policy selection, with stability invariant to N and cpuct?

oscardssmith's side:<sup>1</sup>

> <sup>1</sup> “except that it is stable no matter what n, cpuct you use” — **oscardssmith**, [#dev-public · 2020-06-19](https://discord.com/channels/425419482568196106/425419999096733706/723553030330646668)

This page's evidence set contains no verbatim naphthalin counter-quote on this crux; the disagreements registry paraphrases his recorded objection as: the proposal assumes search and training do not move the evals, which is a strong assumption (registry paraphrase; no in-corpus quote).

### D4 — naphthalin ↔ mooskagh · status: held

**Crux:** is the √N exponent in the exploration term a genuine mathematical property, or an artifact of tuning?

mooskagh's side:<sup>1</sup>

> <sup>1</sup> “Although I still suspect that sqrt was picked because of some mathematical property rather than arbitrarily.” — **mooskagh**, [#dev-public · 2023-04-24](https://discord.com/channels/425419482568196106/425419999096733706/1099992364384264313)

No direct naphthalin quote in this evidence set argues the opposite side of this specific crux; the nearest in-corpus material is the N-versus-√N denominator discussion cited in the Synthesis above, which is adjacent background rather than an answer to whether √N was a deliberate mathematical choice (registry-derived note; no in-corpus counter-quote).

## Related

[[policy-decay]] · [[fpu]] · [[value-uncertainty]] · [[root-selection-gumbel]] · [[papers]] · [[index|Home]]
