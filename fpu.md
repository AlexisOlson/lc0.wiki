# FPU (First Play Urgency)

*The placeholder eval lc0 gives an as-yet-unvisited move — the parent's Q, discounted more as sibling moves get explored, by default — and the decade of definitions, dissent, tuning saga, and redesign attempts that have gathered around that one number.*

## Formula

First Play Urgency (FPU) is the value lc0 substitutes for the missing Q of an as-yet-unvisited child when scoring it for PUCT (Predictor + UCT) selection, i.e. the assumed eval of a move the search has not yet tried. It is computed once per parent by `GetFpu` and applied to every unvisited edge of that parent.

lc0 supports two strategies, chosen by `fpu-strategy` (default `reduction`):

**reduction** (default). The assumed eval is the parent's own eval, reduced in proportion to how much policy mass has already been explored:

```
FPU = -node->GetQ(-draw_score) - value * std::sqrt(node->GetVisitedPolicy())
```

where `value` = `fpu-value`, `-node->GetQ(-draw_score)` is the parent's Q taken from the side-to-move (child) perspective, and `node->GetVisitedPolicy()` is the summed policy prior of the parent's already-visited children. Written plainly, `FPU = Q_parent - fpu_value * sqrt(P_visited)`: the more visited policy mass, the deeper the reduction, so unvisited siblings look progressively worse as their explored neighbours accumulate visits. [src:src/mcts/search.cc#L436-L440](https://github.com/LeelaChessZero/lc0/blob/v0.31.2/src/mcts/search.cc#L436-L440)

**absolute**. The assumed eval is `fpu-value` itself, independent of parent Q or visited policy. [src:src/mcts/search.cc#L437-L438](https://github.com/LeelaChessZero/lc0/blob/v0.31.2/src/mcts/search.cc#L437-L438)

**Root override.** The same `GetFpu` runs at the root with `is_root_node = true`, drawing `fpu-strategy-at-root` and `fpu-value-at-root` instead. `fpu-strategy-at-root` defaults to `same` (inherit the non-root strategy), while `fpu-value-at-root` defaults to `1.0`. [src:src/mcts/params.cc#L521-L522](https://github.com/LeelaChessZero/lc0/blob/v0.31.2/src/mcts/params.cc#L521-L522)

### Shipped defaults (v0.31.2, `params.cc`)

| param | flag | default |
|---|---|---|
| `kFpuStrategyId` | `--fpu-strategy` | `reduction` [src:src/mcts/params.cc#L518](https://github.com/LeelaChessZero/lc0/blob/v0.31.2/src/mcts/params.cc#L518) |
| `kFpuValueId` | `--fpu-value` | `0.330` [src:src/mcts/params.cc#L519](https://github.com/LeelaChessZero/lc0/blob/v0.31.2/src/mcts/params.cc#L519) |
| `kFpuStrategyAtRootId` | `--fpu-strategy-at-root` | `same` [src:src/mcts/params.cc#L521](https://github.com/LeelaChessZero/lc0/blob/v0.31.2/src/mcts/params.cc#L521) |
| `kFpuValueAtRootId` | `--fpu-value-at-root` | `1.0` [src:src/mcts/params.cc#L522](https://github.com/LeelaChessZero/lc0/blob/v0.31.2/src/mcts/params.cc#L522) |

General MCTS background on first-play-urgency and the exploration term it feeds: [ext:cpw-uct](https://www.chessprogramming.org/UCT).

## Synthesis

### Definition: what is FPU, and what does it claim to be?

The earliest community definitions frame FPU operationally. _killerducky framed FPU reduction as delaying the first look at bad-looking moves<sup>1</sup>. jkiliani gave the canonical acronym expansion<sup>2</sup>, and jouleskin1249's newcomer explanation stated the value plainly<sup>3</sup>. jkiliani also distinguished two early variants, a static parent-eval FPU versus a dynamic one modified by already-expanded children<sup>4</sup>.

> <sup>1</sup> “FPU Reduction -- Reduces the "First Play Urgency" -- you delay exploring bad moves for the first time” — **_killerducky**, [#dev-public · 2018-04-01](https://discord.com/channels/425419482568196106/425419999096733706/430034948607442945)
>
> <sup>2</sup> “FPU stands for first play urgency, i.e. the priority of expanding a node for the first time (meaning getting the NN eval on it)” — **jkiliani**, [#dev-public · 2018-04-19](https://discord.com/channels/425419482568196106/425419999096733706/436661363666976780)
>
> <sup>3</sup> “it's First Play Urgency
> (why urgency??)
> It's eval to use for nodes for which eval is not yet known.
> Currently it's (eval of parent node - "FPU reduction")” — **jouleskin1249**, [#dev-public · 2018-05-23](https://discord.com/channels/425419482568196106/425419999096733706/448808711398490123)
>
> <sup>4</sup> “Static parent eval FPU means that we use the neural net evaluation of the parent node as first play urgency. Dynamic parent eval FPU means that we use the parent node evaluation, which is its own neural net eval modified by other children that are already expanded” — **jkiliani**, [#dev-public · 2018-04-12](https://discord.com/channels/425419482568196106/425419999096733706/433861706071146497)

Underneath these operational definitions sits a conceptual fork the page keeps returning to. tilps held that FPU is an estimate for the Q of the unexplored move<sup>1</sup>, abused in practice but still fundamentally that<sup>2</sup>. naphthalin pushed back, asking whether the policy is not already such an estimate<sup>3</sup>. tilps' reply drew the distinction he holds to: policy estimates how many visits a move should get<sup>4</sup>, related to Q but not in an absolute way<sup>5</sup>. This is disagreement D1 below.

> <sup>1</sup> “fpu is an estimate for the q of the unexplored value” — **tilps_kilm**, [#dev-public · 2019-09-19](https://discord.com/channels/425419482568196106/425419999096733706/624195316677214248)
>
> <sup>2</sup> “we abuse it - but that is still what it is” — **tilps_kilm**, [#dev-public · 2019-09-19](https://discord.com/channels/425419482568196106/425419999096733706/624195368955019264)
>
> <sup>3</sup> “but isn't the policy already something like an estimate for this?” — **naphthalin**, [#dev-public · 2019-09-19](https://discord.com/channels/425419482568196106/425419999096733706/624195484302442507)
>
> <sup>4</sup> “policy is an estimate of how many visits a given option should get” — **tilps_kilm**, [#dev-public · 2019-09-19](https://discord.com/channels/425419482568196106/425419999096733706/624195640460574720)
>
> <sup>5</sup> “which is of course somewhat related to the q, but not in an absolute way.” — **tilps_kilm**, [#dev-public · 2019-09-19](https://discord.com/channels/425419482568196106/425419999096733706/624195715513581578)

### Origins: the zero-init bug and the original Q+U formula

FPU's earliest form was a bug fix. mooskagh recorded the original defect, an assumed eval of 0.0 for unvisited nodes instead of the parent's, which skewed exploration by game state<sup>1</sup>. Copying the parent eval became the fix, and he later wrote out the full Q+U selection rule with the FPU reduction as its last term<sup>2</sup>. mooskagh also flagged a scale mismatch: the value head runs −1 to 1 in lc0 but 0 to 1 in lczero, so cpuct (the PUCT exploration-rate constant) and FPU reduction are effectively doubled in lc0<sup>3</sup>.

> <sup>1</sup> “Bug is that I assumed eval of 0.0 for unvisited nodes, instead of copying from parent. That way if lc0 is winning, it tends to explore deep, and if it loses, it explores wide.” — **mooskagh**, [#dev-public · 2018-04-10](https://discord.com/channels/425419482568196106/425419999096733706/433344965914001426)
>
> <sup>2</sup> “Full formula for Q+U is  `Q + Cpuct * P * sqrt(N parent) / N - FPU_reduction * sqrt(sum(visited_P))`.” — **mooskagh**, [#dev-public · 2018-12-10](https://discord.com/channels/425419482568196106/425419999096733706/521755227788148738)
>
> <sup>3</sup> “value head returns values from -1 to 1 in lc0, and from 0 to 1 in lczero.  Cpuct and FPU reduction are doubled in lc0.” — **mooskagh**, [#dev-public · 2018-06-03](https://discord.com/channels/425419482568196106/425419999096733706/452757810636390421)

### fpu-strategy: reduction vs. absolute, and the AlphaZero-style split

The split into two strategies was introduced deliberately to allow reproducing AlphaZero-style FPU. mooskagh proposed a flag for AlphaZero-style FPU, split into a method plus a parameter value, and noted it would break compatibility with the older `--fpu-reduction` flag<sup>1</sup>. _killerducky contributed to the flag-naming design, suggesting an absolute-init value could imply the absolute method without a separate flag<sup>2</sup>. mooskagh's reference config for AlphaZero-style play set FPU to −1 via `--fpu-strategy=absolute`<sup>3</sup>.

> <sup>1</sup> “I'll also add flag to RC2 to have alphazero-style FPU.
> I want to make it `--fpu-method={reduction,absolute}`, `--fpu-parameter=<value>`.
> But that will break backwards compatibility  (what was `--fpu-reduction=1.2` will become `--fpu-method=reduction` (default for now), `--fpu-parameter=1.2`)” — **mooskagh**, [#dev · 2018-12-07](https://discord.com/channels/425419482568196106/438088534755377204/520651206859685892)
>
> <sup>2</sup> “or what borg says, maybe --fpu-init-absolute=value.   Setting it implies --fpu-init-method=absolute so you don't need separate flag for it” — **_killerducky**, [#dev · 2018-12-07](https://discord.com/channels/425419482568196106/438088534755377204/520653738013097996)
>
> <sup>3</sup> “Randomization as in play a0 vs sf8:
> `--temperature=10.0 --temp-cutoff-move=16 --temp-value-cutoff=1.0`
> FPU set to -1:
> `--fpu-strategy=absolute`  (--fpu-value=-1.0 is already a default)
> Default Cpuct is already close in rc2 to what a0 was used, but to make it exact:
> `--cpuct=2.5` (current default is 3.0.  --cpuct-base=19652 and --cpuct-factor=2 are already a default)” — **mooskagh**, [#dev-public · 2018-12-08](https://discord.com/channels/425419482568196106/425419999096733706/520914106190921749)

Empirically, though, the paper-faithful choice lost. jjjjio's cross-check (2018-12-08) noted that match results — LuckyDay's, and separately Leela Zero Go's own testing — reached the same conclusion, that fpu reduction beats absolute<sup>2</sup>. Separately, when fpu-strategy=absolute was rolled into a live training run, dtracers reported (2018-12-20) that the change — confirmed in the same thread as the switch to FPU=-1 — caused a major regression<sup>1</sup>. This is disagreement D2 below.

> <sup>1</sup> “I mean the fpu change kinda caused a major regression” — **dtracers**, [#dev-public · 2018-12-20](https://discord.com/channels/425419482568196106/425419999096733706/525380259223175178)
>
> <sup>2</sup> “also regarding the fpu absolute LuckyDay posted match results earlier that reached the same conclusion that fpu reduction is better. Testing at Leela Zero Go also reached the same result” — **jjjjio**, [#dev-public · 2018-12-08](https://discord.com/channels/425419482568196106/425419999096733706/520991768263786520)

### The root/noise exemption

FPU reduction is deliberately skipped at a Dirichlet-noised root (the exploration noise mixed into root policy). mooskagh posted the gating code and, in the same message, questioned whether the guard should use `&&` rather than `||`, catching a live logic bug against the comment's stated intent<sup>1</sup>. _killerducky restated crem's rule for it<sup>2</sup>, and jkiliani tied it back to the phenomenon under discussion<sup>3</sup>.

> <sup>1</sup> “```cpp
>     // Lower the expected eval for moves that are likely not the best.
>     // Do not do this if we have introduced noise at this node exactly
>     // to explore more.
>     if (!is_root || !cfg_noise) {
>         fpu_reduction = cfg_fpu_reduction * std::sqrt(total_visited_policy);
>     }
> ```
> Should'nt it be && instead or ||. At least reading comment suggests so.” — **mooskagh**, [#dev-public · 2018-04-11](https://discord.com/channels/425419482568196106/425419999096733706/433561009857363988)
>
> <sup>2</sup> “crem: If it *is* the root, only do FPU reduction when noise is off” — **_killerducky**, [#dev-public · 2018-04-11](https://discord.com/channels/425419482568196106/425419999096733706/433562731971477504)
>
> <sup>3</sup> “The phenomenon discussed here is actually the reason that we don't use FPU reduction (the regular type) on a noised root” — **jkiliani**, [#dev-public · 2018-05-01](https://discord.com/channels/425419482568196106/425419999096733706/440925511753924628)

### Mechanism: FPU as a minimum-explored-policy threshold

naphthalin's formal reading recasts the whole (fpu, cpuct, N) combination as a single policy cutoff. He read the current interpretation of FPU as a function of how many parent visits precede a node's first visit<sup>1</sup>, expressed as N = (fpu/p · cpuct)² or p = fpu/(cpuct·√N)<sup>2</sup>: too high a ratio and only high-policy moves ever get explored, too low and noise gets explored and drags the eval down<sup>3</sup>. His worked example puts numbers on it: 10k nodes, cpuct 2.0, fpu 0.4 gives a minimum explored policy of 0.2%<sup>4</sup>. He recommended the single-cutoff translation precisely because it is easier to interpret<sup>5</sup>.

> <sup>1</sup> “yeah of course, but in a relative way. They way our current interpretation of fpu works is basically giving a function of how many parent visits we need for the first visit of a node” — **naphthalin**, [#dev-public · 2019-09-19](https://discord.com/channels/425419482568196106/425419999096733706/624196123686338570)
>
> <sup>2</sup> “with `N=(fpu/p(s,a) * cpuct)²` or `p(s,a) = fpu/(cpuct*sqrt(N) )`” — **naphthalin**, [#dev-public · 2019-09-19](https://discord.com/channels/425419482568196106/425419999096733706/624196372102381570)
>
> <sup>3</sup> “if fpu is too high, even at relatively high number of parent nodes only high policy moves are explored; if fpu is too low, too much noise will be explored, pulling down the eval” — **naphthalin**, [#test-discuss · 2020-07-04](https://discord.com/channels/425419482568196106/539960268982059008/729097278178066532)
>
> <sup>4</sup> “so at 10k nodes and cpuct 2.0, with fpu 0.4 we have minimum policy 0.2%” — **naphthalin**, [#dev-public · 2020-03-14](https://discord.com/channels/425419482568196106/425419999096733706/688568894767628339)
>
> <sup>5</sup> “Sry, I didn't want to lecture you. I just recommend translating the (fpu, cpuct, N) combination into a single policy-cutoff, as I find that much easier to interpret” — **naphthalin**, [#test-discuss · 2019-12-17](https://discord.com/channels/425419482568196106/539960268982059008/656452708240195604)

### Moving Q+U into logit space, and where FPU sits relative to it (PR925/956)

When Q+U was rewritten to operate in logit space, FPU was deliberately kept outside the transform. The PR925 body (quoting naphthalin) motivated moving the Q+U addition into logit space so the combined quantity behaves as an effective Q in [−1,1], with Q mapped to a logit, the exploration term and FPU added there, and a tanh mapping back<sup>1</sup>. naphthalin stated the precise consequence: FPU has to be applied separately, outside the logit<sup>2</sup>. His reason was that FPU shares PUCT's exploration nature, so like cpuct it is neither bounded to [−1,1] nor naturally in logit space<sup>3</sup> (the @Tilps addressed in the quote is tilps_kilm); the two are built to counteract each other for unvisited moves so every move eventually gets a first visit, which is why only Q takes the logit<sup>4</sup>. Reviewing transinfinitum's implementation, naphthalin confirmed that replacing Q with logit(Q) handles both absolute and relative FPU, provided logit(Q_parent) is used<sup>5</sup>. transinfinitum then submitted the PR956 patch fixing Q_init's interaction with logit-Q<sup>6</sup>.

> <sup>1</sup> “So the originally proposed idea was to effectively reduce cpuct at higher Q. However, especially with including fpu and for symmetry reasons it is better to replace Q+U by something which behaves as an effective Q, which means being always in [-1,1] where -1 and 1 mean definite results. This is done by doing the addition of Q and U in the logit space which is in our case the proper way of thinking about odds of winning/losing. To do this, Q is transformed back into logit (which is what the NN calculates somewhere), adding the exploration term and FPU, and transforming it back by a tanh to get a winrate.” — **AlexisOlson**, [PR #925](https://github.com/LeelaChessZero/lc0/pull/925)
>
> <sup>2</sup> “only that we now have to apply FPU separately, since we want to calculate ``tanh(U + logit(Q) - FPU)`` and not ``tanh(U + logit(Q-FPU) )``” — **naphthalin**, [#dev-public · 2019-08-19](https://discord.com/channels/425419482568196106/425419999096733706/613011525858230272)
>
> <sup>3</sup> “@Tilps because fpu has the same nature as puct in affecting exploration and thus neither being bounded to [-1,1] or naturally living in the logit space” — **naphthalin**, [#dev-public · 2019-09-19](https://discord.com/channels/425419482568196106/425419999096733706/624189021819764736)
>
> <sup>4</sup> “Second, our implementation of fpu and puct is in a way that they counteract each other for unvisited moves, making sure that every move will get their first visit after enough nodes. Thus fpu and puct should be treated the same, resulting in only Q being transformed by logit, not the other two” — **naphthalin**, [#dev-public · 2019-09-19](https://discord.com/channels/425419482568196106/425419999096733706/624193713262034964)
>
> <sup>5</sup> “@TransInfinitum As far as I understood your implementation, since you replace ``Q`` by ``logit(Q)``, both absolute and relative fpu should be handled correctly, but we really need the ``logit(Q_parent)`` there. Nice find! For relative fpu, the fpu value can even be an arbitrary real number, not bounded to [-1,1].” — **naphthalin**, [#dev-public · 2019-09-20](https://discord.com/channels/425419482568196106/425419999096733706/624554235513536542)
>
> <sup>6</sup> “PR925 had Q_init the same for LogitQ on or off. I.e. Q_init = -Q_parent + fpu. After reading the discussions here, I've submitted a patch for PR925 that does Q_init = f^{-1}(-Q_parent) + fpu (or at least that's what it's intended to do).
> <https://github.com/LeelaChessZero/lc0/pull/956>” — **transinfinitum**, [#dev-public · 2019-09-20](https://discord.com/channels/425419482568196106/425419999096733706/624646608256237579)

### Why FPU needs per-net retuning (unlike cpuct)

Unlike cpuct, FPU's optimal value tracks the sharpness of a given net's policy. albertsilver's CLOP (a black-box parameter-tuning tool) tuning gave an early concrete instance: with PUCT fixed at 3.1, jointly tuning FPU and policy softmax landed on 0.47 and 1.95, lifting his corrected WAC (Win At Chess, a tactical test suite) tactical score from 127/200 to 148/200<sup>1</sup>. dshawul spelled out the general reason cpuct need not be tuned per net while FPU must<sup>2</sup>, and naphthalin compressed the direction into a rule of thumb<sup>3</sup>.

> <sup>1</sup> “In my various CLOP tests at varying time controls, the PUCT value was always 3.1 or so, so I did not bother testing it again. Instead I took my same 60s+1s, with PUCT set at 3.1 already, and ran CLOP on just FPU and Policy Softmax. After 380 games (these take time) it was telling me the mean values were FPU 0.47 and Policy SOftmax at ... 1.95. This was really strange to me, but I decided to test it on my corrected WAC set. The plain default values gave 127/200 (about level with the best scores so far. With those current CLOP value however... it scored 148/200!!!” — **albertsilver**, [#dev-public · 2018-06-03](https://discord.com/channels/425419482568196106/425419999096733706/452880233243213837)
>
> <sup>2</sup> “Why do we need to tune CPuct for each net ? I can understand why policy softmax temperature and FPU need to be so because
> a net may have been trained to be either very expolrative or exploitative, and need to be scaled accordingly. OTOH cpuct simply determines
> the scale of Q vs U. Since policy is often normalized to sum to 1 for all nets, cpuct doesn't have to be scaled differently for each net.
> CPuct is scaled by number of nodes with A0's log-formula, so a big net that results in low nps doesn't need a different tuning.” — **dshawul**, [#dev-public · 2021-03-22](https://discord.com/channels/425419482568196106/425419999096733706/823723695947907092)
>
> <sup>3</sup> “if anything, sharper policy means lower fpu-value” — **naphthalin**, [#dev-public · 2022-02-02](https://discord.com/channels/425419482568196106/425419999096733706/938449964164612116)

### The 2021 fpu-value saga: diagnosis, the reduction, the overshoot, and the tuned correction

The 2021 episode is a concrete case of that per-net fact, and it ran as a single corrective arc. kovasus's diagnosis started it: from positions Leela mis-evaluated at low node counts, he traced T60's fpu 0.3 against T74/T75's 0.23 and found that lowering it toward 0.2 fixed the faulty evals<sup>1</sup>. naphthalin ported the reduced fpu-value from T75 to T60, logging `--fpu-value=0.23` alongside cpuct-at-root<sup>2</sup>, and explained publicly why the higher value cost T60 the tactical sequences T75 caught, while noting the cpuct-at-root change was separately sharpening T60's flat opening policy<sup>3</sup>.

> <sup>1</sup> “I have analysed multiple positions where leela nets are wrongly evaluate positions with low node search, and i tried out different training params, and i noticed that for t74/t75 we use 0.23 fpu in training games where with t60 we use 0.3 where the nets are having sharper policies, and as i tried different value it seems that lower fpu value 0.2 is generally better than using the default 0.3 params, where 0.3 leaves wrong evaluations 0.2 seems to correct these faulties” — **kovasus**, [#dev-public · 2021-09-14](https://discord.com/channels/425419482568196106/425419999096733706/887447526985334856)
>
> <sup>2</sup> “**T60**: ported several T75 settings to training and match settings, especially the reduced `fpu-value`.
> Full changes: `"--cpuct=1.32", "--cpuct-at-root=1.9", "--resign-percentage=2.0", "--fpu-value=0.23"` (610077)” — **naphthalin**, [#dev-log · 2021-09-18](https://discord.com/channels/425419482568196106/445928688115122176/888778667579306045)
>
> <sup>3</sup> “to give some context to the meaning of the T60 changes:
> - `fpu-value`: several people including Kovax investigated why T75 seems to fair better in some tactical positions T60 misses completely, and realized that T60 uses a higher fpu-value in training, which means it takes longer to explore sequences with non top policies for the first time. From exemplary evidence it seems as if `fpu-value` slightly lower than the current 0.23 could be even better, but we need some stronger evidence before making that further change, and preferably test in on T75 first where the value/policy-focus experiments are still ongoing.
> - `cpuct-at-root`: if you compare opening policies for T60 and T74/T75, you'll see that T60's policies might be considered a bit too flat for white, putting too much weight on moves which lose the advantage.” — **naphthalin**, [#dev-public · 2021-09-18](https://discord.com/channels/425419482568196106/425419999096733706/888786905947312160)

The reduction then overshot. The analogous change on T75 came out between Elo-neutral and slightly positive, but the tune suggested the T60 cut had gone too far, opening a significant Elo gap against the retuned values<sup>1</sup>. naphthalin put the real need for retuning mostly down to the sharper policy from the cpuct-at-root reduction, not the in-tree cpuct/fpu changes<sup>2</sup>. He had flagged the uncertainty earlier, confident in the direction but not the magnitude<sup>3</sup>, and the correction reversed course: the tuned T60 dev-log raised fpu-value from 0.23 to 0.28 and lowered cpuct from 1.32 to 0.96<sup>4</sup>, noting the earlier reduction had rested on much thinner reasoning<sup>5</sup>. Thanking glbchess for the tests, naphthalin concluded his earlier intuition to reduce fpu-value, drawn from an older T70 tune, had been the wrong direction<sup>6</sup>.

> <sup>1</sup> “apply the values from Kovax' tune which were done specifically for a T60 net post cpuct-at-root change (so already with the slightly sharper policy). When we tested exactly this for T75 in the latest phase, the change was somewhere between Elo neutral and a small positive effect (SP-CC has latest T75 as strongest result for example), but the tune suggested a relatively low gain for T75 (because the old training values were already pretty close in performance), while for T60 it suggests that the decrease in fpu was too much, and the current training values have quite a significant Elo performance gap to the tune” — **naphthalin**, [#dev-public · 2021-10-27](https://discord.com/channels/425419482568196106/425419999096733706/902850798235570237)
>
> <sup>2</sup> “the biggest reason for the retune is the slightly sharper policy from the cpuct at root reduction; the cpuct/fpu changes for the tree shouldn't have a major effect on the optimal values” — **naphthalin**, [#test-discuss · 2021-11-03](https://discord.com/channels/425419482568196106/539960268982059008/905428936375304243)
>
> <sup>3</sup> “And while I'm confident in the direction of the needed fpu-value change, I am a lot less confident about how much we should reduce it, and I don't feel too much like just reducing it incrementally and trying to read tea leaves” — **naphthalin**, [#dev-public · 2021-10-05](https://discord.com/channels/425419482568196106/425419999096733706/894915799666548747)
>
> <sup>4</sup> “**T60**: Changing cpuct and fpu-value to tuned values which should give more accurate evals and less bias. Old values were `--cpuct=1.32 --fpu-value=0.23`, new values are `--cpuct=0.96 --fpu-value=0.28`. (PE: 610323)” — **naphthalin**, [#dev-log · 2021-10-27](https://discord.com/channels/425419482568196106/445928688115122176/902895129751339079)
>
> <sup>5</sup> “given that the last change (fpu-value reduction) was based on a lot less thorough reasoning, so the current training values stand on a much lower justification foundation than the change to tuned values 🙂” — **naphthalin**, [#dev-public · 2021-10-27](https://discord.com/channels/425419482568196106/425419999096733706/902852145609601055)
>
> <sup>6</sup> “@glbchess thanks a lot for the tests, which are more confirmation on that my intuition about reducing fpu-value based on an older T70 tune was in fact faulty, and proved to be the wrong direction.” — **naphthalin**, [#test-discuss · 2021-11-01](https://discord.com/channels/425419482568196106/539960268982059008/904739490252337172)

### The e3-over-e4 canary

A policy head ranking `1. e3` above `1. e4` recurs as a reliable canary for one specific miscalibration. naphthalin's T80 dev-log stated the mechanism and the symptom in one breath: too low an `fpuvalue : cpuct` ratio scores moves with many mediocre replies disproportionately high, most likely why T80 policy ranked `1. e3` over `1. e4`, and the fix raised fpu-value to 0.49 and lowered cpuct to 1.20<sup>1</sup>. In a 2025 exchange he reconfirmed the misranking as an indicator that the tree's cpuct/fpuvalue are off, which prompted the tune<sup>2</sup>.

> <sup>1</sup> “**T80**: change in training params to reduce a tree search bias we already encountered in prior runs. `--cpuct=1.20` (was `1.32`), `--fpu-value=0.49` (was `0.26`)... *Short explanation: The ratio `fpuvalue : cpuct` controls how early/late new moves are considered in search instead of exploring promising moves deeper. If the ratio is too low (which currently is the case), moves with many direct mediocre responses are evaluated disproportionally high while moves with one clear response are evaluated lower as they should be. This most likely is the reason why T80 nets' policy head places `1. e3` above `1. e4`, and we expect the change to correct this.*” — **naphthalin**, [#dev-log · 2025-01-29](https://discord.com/channels/425419482568196106/445928688115122176/1334127264970965013)
>
> <sup>2</sup> “the 1. e4 is an indicator that the cpuct/fpuvalue in the tree are off, which is why we did the #tune-results tune, and after some additional testing the settings will be updated” — **naphthalin**, [#dev-public · 2025-12-06](https://discord.com/channels/425419482568196106/425419999096733706/1446840385425903779)

### FPU boost: exploring more when the top move looks bad (2024–2025)

danielmonroe's experimental fpu boost targets a failure mode distinct from the 2021 saga. He added a boost to the policy of unvisited moves at nodes with negative eval that are winning at root, roughly 10% of nodes, and with the multiplier set arbitrarily to 2.5 reported large node-to-solution gains on puzzles Leela had struggled with, including 25k→1k and 100k+→7k<sup>1</sup>. The 2025 status update pointed to an fpuboostidea1 branch, almost Elo-neutral at short time control but aimed at very-long-time-control tactical misses, with a call for community testing<sup>2</sup>.

> <sup>1</sup> “Just added support for an experimental "fpu boost" idea where the policy for unvisited moves is boosted when a node has negative eval but is winning at root. This happens for only ~10% of nodes with the same side to move as is winning at root, so the negative effect of increasing exploration at those nodes shouldn't be too large. Setting the multiplier to 2.5 (arbitrarily chosen), I am getting the following improvements in nodes to find the solution to some puzzles leela had trouble with:
>
> rnb3k1/pp1q1pbp/4N1p1/8/4r3/4B3/PP2B1PP/2RQ1RK1 w - - 2 16: 25k -> 1k
> 6rk/1r1bqpnn/p2p4/P1pP4/2P1P2R/3N2QP/2B4K/6R1 w - - 4 48: 70k -> 7k
> r1bqk2r/1p2npp1/p2b3p/2np3Q/3N4/3B1N2/PPP2PPP/R1B1R1K1 w kq - 4 12: 100k+ -> 7k ( from ccc against torch)” — **danielmonroe**, [#dev · 2024-04-23](https://discord.com/channels/425419482568196106/438088534755377204/1232465186162606166)
>
> <sup>2</sup> “https://github.com/Ergodice/lc0/tree/fpuboostidea1 this small fpu boost is almost elo neutral at stc but should help with tactics that leela misses at vltc, if any of you have tactics that leela misses I'd ask that you run both versions on them” — **danielmonroe**, [#dev-public · 2025-02-28](https://discord.com/channels/425419482568196106/425419999096733706/1345124229162471607)

### From policy-scaled interpolation to FpuRelative: predicting Q instead of assuming it

The recurring ambition is to make FPU's placeholder an actual estimate rather than a tuned constant, and 2025's FpuRelative is the latest of three attempts at it. oscardssmith's PR816 description relayed a secondhand, hedged claim: "They apparently gain 500 elo at 800 nodes."<sup>1</sup> (kk2796 — kevink2796 on Discord — the code's actual author, retracted the figure the same day in the same thread after tracing his initial gain to a corrupted test environment — his Arena GUI had silently tested the new code against a stale net.) kevink2796 explained its method, interpolating each edge's FPU between −1 and parent-Q by where the edge's policy sits between 0% and the max policy, and checked the assumption with a 10,000-node depth-first walk against each node's true value-head Q<sup>2</sup>. mooskagh's 2021 PR tried to drop visited policy by predicting Q from the parent's Q and the ratio of an edge's P to the max edge's P, but reported it looking negative over 10 fixed-node games, the eval drifting toward the losing side<sup>3</sup>. The 2025 idea, condensed by kiudee from a call with naphthalin, was to replace FpuValue with an initial Q estimate from the policy, hoping to cut biased subtree Q values and maybe the `1. e3` problem<sup>4</sup>. naphthalin's mechanism: because policy is trained on self-play search data, the policy head acts as a compressed relative Q distribution, so from two moves' P% one can compute their expected Q difference<sup>5</sup>, proposed as a new `FpuRelative` strategy whose value is that predicted Q difference rather than a static value scaled by visited policy<sup>6</sup>. The corpus captures this as a January 2025 design discussion, not a merged implementation; whether the approach coincides with Danihelka et al.'s completed-Q values (from the Gumbel MCTS paper) is not settled here, the two are never directly compared. See [[root-selection-gumbel]] and [[papers]].

> <sup>1</sup> “They apparently gain 500 elo at 800 nodes.” — **oscardssmith**, [PR #816](https://github.com/LeelaChessZero/lc0/pull/816)
>
> <sup>2</sup> “I've been slowly plugging away at PR816 - the idea of setting FPU of each edge to a value between -1 and parent-Q, interpolated according to where that edge's policy lies between 0% and the max-policy of all edges.  A key assumption was that this interpolation approach would provide a rough, but plausible, initial estimate of the Q value of each unvisited node.   I decided to check that assumption by forcing a depth-first tree walk of 10,000 nodes from starting position, recording all policy&value-head results, then comparing interpolated-fpu values of each edge to its node's Q (value-head result).” — **kevink2796**, [#dev-public · 2019-04-02](https://discord.com/channels/425419482568196106/425419999096733706/562821286632357892)
>
> <sup>3</sup> “This is my attempt to get rid of visited policy by trying to predict the Q from parent's Q and ratio between edge's P and max edge's P of the same node.
>
>
>
> In a scientific sample of 10 games of fixed 10000 nodes looks negative (all draws, but eval was drifting towards the losing side).” — **mooskagh**, [PR #1590](https://github.com/LeelaChessZero/lc0/pull/1590)
>
> <sup>4</sup> “@Naphthalin and I had a voice call and discussed a bit about the current state of training & search. Here is a condensed version of what we discussed:\n- Investigate replacing FpuValue by an initial Q value estimate that we obtain from the policy. This should reduce the biased Q values we often get for certain subtrees. This could hopefully also solve the problem of the network favoring 1. e3.” — **kiudee**, [#dev-public · 2025-01-24](https://discord.com/channels/425419482568196106/425419999096733706/1332304499301290076)
>
> <sup>5</sup> “The short version is: due to the way policy is trained on self-play search data, the policy head basically acts as a compressed relative Q distribution. By turning this around, from knowing the P% of the best move and the move in question, we can calculate the expected Q difference between them.” — **naphthalin**, [#dev-public · 2025-01-24](https://discord.com/channels/425419482568196106/425419999096733706/1332333731352018995)
>
> <sup>6</sup> “yes, exactly -- implement a new `FpuRelative` strategy where the value isn't a static value scaled by the already visited policy, but instead the predicted Q difference.” — **naphthalin**, [#dev-public · 2025-01-24](https://discord.com/channels/425419482568196106/425419999096733706/1332367550146936843)

### Dissent: is FPU-as-exploitation-bias even right for chess?

videodr0me holds the strongest standing critique of FPU's premise for chess. His objection: Gelly proposed FPU to discourage early exploration and reward early exploitation, which may suit Go but worsens MCTS's trouble with chess's shallow traps, and such pruning tends to look great in self-play because the blind does not punish the blind<sup>1</sup>. For orientation, _bluss's neutral recap describes what FPU reduction does mechanically<sup>2</sup>, and eddhuan sharpens a boundary often blurred in tuning talk, that FPU and cpuct do different jobs<sup>3</sup>. This standing critique is disagreement D3 below, presented unresolved.

> <sup>1</sup> “I am critical of fpu for chess in general. It was proposed by Gelly to discourage early exploration (which vanilla MCTS does by expanding all unvisited childs first) and encourage early exploitation early on (being more selective as siblings are assigned pseudo scores and are expanded later).... this might be fantastic for go.... but for chess with the shallow traps, it makes MCTS problems with those even worse. At least i would have advocated for a softer release. It is also quite common for such pruning to be great in self play - the blind doesn't punisch the blind.” — **videodr0me**, [#dev-public · 2018-05-10](https://discord.com/channels/425419482568196106/425419999096733706/444108886295838731)
>
> <sup>2</sup> “A short recap of what FPU reduction does: It makes the evaluation of nodes that have not been visited yet worse by a flat reduction. This results in less exploration of unvisited and often bad nodes, while significantly increasing the exploitation of visited nodes, and in consequence, the search depth.” — **_bluss**, [#dev-public · 2018-05-31](https://discord.com/channels/425419482568196106/425419999096733706/451853165789446155)
>
> <sup>3</sup> “FPU is very different from c_puct. c_puct controls the exploration/exploitation balance for all nodes that have a policy > 0.0f, while FPU is about balancing new nodes vs already expanded nodes.” — **eddhuan**, [#dev-public · 2018-06-03](https://discord.com/channels/425419482568196106/425419999096733706/452909195369381898)

## Disagreements

### D1 — tilps ↔ naphthalin · status: held

**Crux:** is FPU literally an estimate of the unvisited node's Q, or just a convenient exploration counterweight that happens to be Q-shaped, with policy already covering the estimation role?

tilps' side, FPU is the Q estimate even if abused:<sup>1</sup><sup>2</sup>

> <sup>1</sup> “fpu is an estimate for the q of the unexplored value” — **tilps_kilm**, [#dev-public · 2019-09-19](https://discord.com/channels/425419482568196106/425419999096733706/624195316677214248)
>
> <sup>2</sup> “we abuse it - but that is still what it is” — **tilps_kilm**, [#dev-public · 2019-09-19](https://discord.com/channels/425419482568196106/425419999096733706/624195368955019264)

naphthalin's challenge, and tilps' distinction between policy and Q:<sup>1</sup><sup>2</sup><sup>3</sup>

> <sup>1</sup> “but isn't the policy already something like an estimate for this?” — **naphthalin**, [#dev-public · 2019-09-19](https://discord.com/channels/425419482568196106/425419999096733706/624195484302442507)
>
> <sup>2</sup> “policy is an estimate of how many visits a given option should get” — **tilps_kilm**, [#dev-public · 2019-09-19](https://discord.com/channels/425419482568196106/425419999096733706/624195640460574720)
>
> <sup>3</sup> “which is of course somewhat related to the q, but not in an absolute way.” — **tilps_kilm**, [#dev-public · 2019-09-19](https://discord.com/channels/425419482568196106/425419999096733706/624195715513581578)

### D2 — paper-faithful `absolute` ↔ empirical `reduction` · status: resolved(evidence)

**Crux:** fpu-strategy=absolute (AlphaZero-paper-faithful, FPU=−1) versus fpu-strategy=reduction (parent-eval minus a flat reduction). Reduction won empirically, in lc0 and cross-checked in Leela Zero Go, despite being the less paper-faithful choice.

The absolute strategy as shipped for AlphaZero reproduction:<sup>1</sup>

> <sup>1</sup> “FPU set to -1:
> `--fpu-strategy=absolute`  (--fpu-value=-1.0 is already a default)” — **mooskagh**, [#dev-public · 2018-12-08](https://discord.com/channels/425419482568196106/425419999096733706/520914106190921749)

The empirical verdict for reduction, cross-project corroboration and the absolute rollout's regression:<sup>2</sup><sup>1</sup>

> <sup>1</sup> “I mean the fpu change kinda caused a major regression” — **dtracers**, [#dev-public · 2018-12-20](https://discord.com/channels/425419482568196106/425419999096733706/525380259223175178)
>
> <sup>2</sup> “also regarding the fpu absolute LuckyDay posted match results earlier that reached the same conclusion that fpu reduction is better.” — **jjjjio**, [#dev-public · 2018-12-08](https://discord.com/channels/425419482568196106/425419999096733706/520991768263786520)

### D3 — videodr0me ↔ the FPU-for-chess consensus · status: held

**Crux:** is FPU's Go-derived exploit-early bias appropriate for chess's shallow tactical traps, or does it worsen them while looking fine only because self-play opponents share the blind spot?

videodr0me's critique:<sup>1</sup>

> <sup>1</sup> “I am critical of fpu for chess in general.” — **videodr0me**, [#dev-public · 2018-05-10](https://discord.com/channels/425419482568196106/425419999096733706/444108886295838731)

The mechanism it targets, in _bluss's neutral recap:<sup>1</sup>

> <sup>1</sup> “It makes the evaluation of nodes that have not been visited yet worse by a flat reduction.” — **_bluss**, [#dev-public · 2018-05-31](https://discord.com/channels/425419482568196106/425419999096733706/451853165789446155)

eddhuan's role-distinction bracketing the critique:<sup>1</sup>

> <sup>1</sup> “c_puct controls the exploration/exploitation balance for all nodes that have a policy > 0.0f, while FPU is about balancing new nodes vs already expanded nodes.” — **eddhuan**, [#dev-public · 2018-06-03](https://discord.com/channels/425419482568196106/425419999096733706/452909195369381898)

## Related

[[puct-formula]] · [[policy-decay]] · [[value-uncertainty]] · [[root-selection-gumbel]] · [[papers]] · [[index|Home]]
