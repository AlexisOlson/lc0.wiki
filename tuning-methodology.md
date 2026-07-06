# Tuning methodology

*How the lc0 community tests and tunes search parameters without fooling itself: the no-early-stopping rule and pre-selection protocol, gating and publication-bias leaks, fixed-node testing and whether a tune transfers across node counts, the equilibrium-vs-tree parameter split, SPSA (Simultaneous Perturbation Stochastic Approximation)'s cost and iteration, default skepticism toward large gains, and the training-time stopper.*

## Synthesis

### Selection bias and the pre-selection protocol

The community's oldest testing rule is that judging or discarding a net on its partial results biases the outcome. In a 2018 thread, infiniteimprobabilitydrive answered that early stopping widens the bars, and that preferentially stopping conclusive-looking tests leaves a larger pool of highly uncertain ones<sup>1</sup>. jeffrey1282 named the principle plainly<sup>2</sup>.

> <sup>1</sup> “Early stopping tends to lead to larger bars (obviously). If you preferentially stop tests that look conclusive, that leads to a larger number of tests that are highly uncertain.” — **infiniteimprobabilitydrive**, [#dev-public · 2018-07-03](https://discord.com/channels/425419482568196106/425419999096733706/463770198692986880)
>
> <sup>2</sup> “yes, stopping testing early introduces selection bias” — **jeffrey1282**, [#test-discuss · 2019-04-16](https://discord.com/channels/425419482568196106/539960268982059008/567721159362084864)

The sharpest worked example came in a 2019 exchange where naphthalin dissected a tester's habit of dropping nets that performed badly in their first games. He argued that removing the nets with bad performance in the first 10 games introduces a very strong bias<sup>1</sup>, breaking out the numbers to show that the retained early games (17 wins, 4 losses) diverged sharply from the same nets' later performance (39 wins, 44 losses), and that the latter is the actual performance rather than the pooled total<sup>2</sup>. He reduced it to a coin flip<sup>3</sup>. Because such results are not valid, he held they should not be posted as test results<sup>4</sup>.

> <sup>1</sup> “ performance in the first 10 games you have a very strong bias introduced” — **naphthalin**, [#test-discuss · 2019-04-16](https://discord.com/channels/425419482568196106/539960268982059008/567685626120372234)
>
> <sup>2</sup> “(just some numbers: in the first 10 games each, you have 17 wins, 4 losses. in the remaining 40 games you have 39 wins, 44 losses. the latter ones are the actual performance, not the total 56 wins and 48 losses)” — **naphthalin**, [#test-discuss · 2019-04-16](https://discord.com/channels/425419482568196106/539960268982059008/567686819702112285)
>
> <sup>3</sup> “if you take 10 identical coins, flip for heads and tails, and after 10 flips you only keep the coins which had at least 7 heads, this will influence the overall average, and you will think that they have more than 50% heads and less than 50% tails” — **naphthalin**, [#test-discuss · 2019-04-16](https://discord.com/channels/425419482568196106/539960268982059008/567724230620479489)
>
> <sup>4</sup> “by doing it like this you deceive others and yourself as well, so this shouldn't be in #test-results because the results aren't valid” — **naphthalin**, [#test-discuss · 2019-04-16](https://discord.com/channels/425419482568196106/539960268982059008/567686329152962560)

The fix the community converged on is a predetermined selection rule and, if a pre-selection stage is used at all, a strict separation between the games that drive selection and the games that measure performance. chad8079 prescribed selecting via predetermined methods, such as always testing the latest net or every 25th net<sup>1</sup>. naphthalin allowed that pre-selecting nets is not itself problematic (though 10 games is mostly noise), provided the actual test begins only after that pre-selection and no net is cancelled once it starts<sup>2</sup>. exa65536 pinned down why: the bias arises only if the data used in the selection decision is also used in the final analysis, so pre-selecting on an initial batch and then testing the survivors from scratch, excluding the selection games, should introduce no bias<sup>3</sup>. jkiliani noted the case where gating introduces no bias by construction<sup>4</sup>.

> <sup>1</sup> “To avoid selection bias, it is best to select via predetermined methods, e.g. always test the latest net or always test every 25th net, etc.” — **chad8079**, [#test-discuss · 2019-04-07](https://discord.com/channels/425419482568196106/539960268982059008/564511167792545822)
>
> <sup>2</sup> “your method of pre-selecting nets isn't problematic (though you mostly get noise since 10 games isn't much), but you should the actual testing only after that pre-selection, and once you start there, don't cancel nets anymore” — **naphthalin**, [#test-discuss · 2019-04-16](https://discord.com/channels/425419482568196106/539960268982059008/567721975246749711)
>
> <sup>3</sup> “welllll, strictly speaking, as far as I understand it, the issue arises if the data that was used in the selection decision is also used in the final analysis.
> So if you, say, ran every net for some number of games, then threw out the ones which didn't get at least some minimum score, then tested the remaining ones entirely from scratch (not including the games used to decide what to test further), that shouldn't introduce any bias in the results? Anyone that can confirm/deny that?” — **exa65536**, [#test-discuss · 2019-03-21](https://discord.com/channels/425419482568196106/539960268982059008/558406161632854037)
>
> <sup>4</sup> “If every tested net becomes the reference for its successor net, there is no selection bias which inflates the self-play rating” — **jkiliani**, [#dev · 2018-05-04](https://discord.com/channels/425419482568196106/438088534755377204/442063528468414465)

### Gating design, self-play artifacts, and publication bias

A well-designed gate can still reintroduce bias through the self-play metric it optimizes. jkiliani warned that gating with a greater-than-zero Elo threshold adds a mostly random process to net selection because of statistical uncertainty, and bloats self-play Elo through the resulting selection bias<sup>1</sup>. The lc0-vs-lc0 self-play measurement carries its own artifact: naphthalin noted that lower cpuct had for a long time frequently helped when playing against the exact same net, pretty much regardless of scaling<sup>2</sup>, which tilps_kilm summarized as a race to the bottom for cpuct<sup>3</sup>.

> <sup>1</sup> “@jjosh gating in any form seems problematic to me for chess. Gating with >0 Elo will just add a mostly random process to net selection because of statical uncertainty and bloat self-play Elo from the selection bias, whil” — **jkiliani**, [#dev-public · 2018-09-04](https://discord.com/channels/425419482568196106/425419999096733706/486573228421021696)
>
> <sup>2</sup> “we frequently had this kind of results for a very long time that lower cpuct helps if playing against the exact same net, pretty regardless of any scaling” — **naphthalin**, [#publications-discuss · 2020-01-31](https://discord.com/channels/425419482568196106/456135840012173313/672745593466126336)
>
> <sup>3</sup> “lc0 vs lc0 often seems like a race to the bottom for cpuct” — **tilps_kilm**, [#publications-discuss · 2020-01-31](https://discord.com/channels/425419482568196106/456135840012173313/672746207390597120)

Publication bias is the second leak. naphthalin applied a concrete discount, arguing that because a tester had published the 4th result of a test they were running, at least half a standard deviation should be added for publication bias<sup>1</sup>. aartdappel independently flagged the published-results channel as suspect<sup>2</sup>.

> <sup>1</sup> “also he published the 4th result of a test he was doing, which means we should add at least half a std dev just for publication bias” — **naphthalin**, [#publications-discuss · 2020-01-31](https://discord.com/channels/425419482568196106/456135840012173313/672746321874255874)
>
> <sup>2</sup> “no test in #test-results seems to reach that CFS and I suspect that has publication bias in it” — **aartdappel**, [#dev-public · 2019-04-22](https://discord.com/channels/425419482568196106/425419999096733706/569913852360261634)

The reason the bar is set so high is chess's draw rate. jkiliani argued that strict gating, rejecting all nets that are not a statistically significant improvement, is hard for chess because such improvements are much harder to reach there than in Go due to draws<sup>1</sup>, though he considered lc0's testing capacity adequate where Leela Zero's was not, since significant tests were at least possible with patience<sup>2</sup>.

> <sup>1</sup> “Gating is not really compatible with Lc0. Gating needs to be strict, i.e. reject all nets that don't constitute a statistically significant improvement. On the other hand, statistically significant improvements in chess are much harder than in Go due to draws” — **jkiliani**, [#dev-public · 2018-10-22](https://discord.com/channels/425419482568196106/425419999096733706/504022203805859860)
>
> <sup>2</sup> “Glad to do it anyway... with Leela Zero I'd never get anywhere doing statistically significant tests, at least here it's possible with some patience” — **jkiliani**, [#dev-public · 2018-03-24](https://discord.com/channels/425419482568196106/425419999096733706/427152256987824131)

### Fixed nodes vs. time control, and whether a tune transfers

For comparability across nets and runs, the community tests at fixed node counts rather than at a fixed time control. naphthalin held that fixed nodes are better for judging the progress of nets and scaling between different runs than fixed time control<sup>1</sup>. A standing caveat is that a tune inherits the condition it was run under: naphthalin cautioned that kiudee's settings were tuned for time control, not for fixed nodes<sup>2</sup>.

> <sup>1</sup> “they are definitely better to judge progress of nets and scaling between different runs than fixed time control” — **naphthalin**, [#test-discuss · 2019-03-18](https://discord.com/channels/425419482568196106/539960268982059008/557329970553421844)
>
> <sup>2</sup> “Also don't forget that kiudee settings were tuned for TC, not for fixed nodes” — **naphthalin**, [#test-discuss · 2020-02-22](https://discord.com/channels/425419482568196106/539960268982059008/680720949288632434)

The transfer problem shows up most sharply across time controls. The default cpuct/PST (policy softmax temperature)/fpu-value settings were optimized for a mid-range of LTC (long time control). naphthalin noted the VLTC (very-long time control)-oriented tune used for TCEC (Top Chess Engine Championship) is known to be detrimental at faster time control because it was tuned for VLTC; since the defaults were optimized for mid-range LTC, they're expected to do better at STC (short time control), and STC tunes push cpuct and PST lower still<sup>1</sup>. The mismatch has a methodological cost for feature testing: because lc0's cpuct parameters are tuned for a time control one to two orders of magnitude above what is feasible inside a tune, any added feature gets abused by the tuner to buy a sharper search<sup>2</sup>.

> <sup>1</sup> “the cpuct/pst/fpuvalue tune used for TCEC is known to be detrimental at faster time control, because it was done for VLTC. The default settings were optimized for a mid range of LTC, so they're expected to perform better at STC than the VLTC tune. Even better would be to lower cpuct and PST further, which is what STC tunes are giving all the time.” — **naphthalin**, [#test-discuss · 2025-01-05](https://discord.com/channels/425419482568196106/539960268982059008/1325399347977785355)
>
> <sup>2</sup> “that's a common thing unfortunately; our cpuct parameters are optimized for a time control 1-2 order of magnitude above what's reasonable in a tune, so basically any feature you add gets abused by the tuner to get a sharper search. What you'd need to do is pick a TC, do a cpuct/pst/fpu-value tune for that with regular Leela, then use these values to do the additional tune for your params, and ultimately test your addition at longer TC against defaults + your feature” — **naphthalin**, [#test-discuss · 2026-02-16](https://discord.com/channels/425419482568196106/539960268982059008/1472999433833807993)

Whether a fixed-node tune's values hold at very high node counts is a live, unresolved disagreement. dshawul opened it with a concrete surprise, asking whether tuning cpuct and policy temp at fixed nodes is a good idea, since it was telling him his cpuct of 1.25 (2.5 in lc0 terms) was too high<sup>1</sup>, and arguing that a tune done at 10,000 to 50,000 npm should work for all time controls, because the exploration term's sqrt(N)/N factor becomes too small beyond ~10,000 nodes per move to matter<sup>2</sup>. kiudee's own tuning tool found that CPuct scaling does not play a role at low nodes (roughly 1k to 30k)<sup>3</sup>, which makes tuning at medium node counts sufficient only if linear scaling is correct<sup>4</sup>, and he flagged that tuning at high node counts could still find a different scaling that sacrifices a little Elo at medium node counts to gain at high ones<sup>5</sup>. He had raised the general worry earlier, noting his time-management tuning with borg had found optima quite specific to a particular time control, and that cpuct/pst/fpu, though less time-management-related, still shape the search tree and so could be specific to a node count<sup>6</sup>.

> <sup>1</sup> “Is tuning cpuct and policy temp at fixed nodes a good idea ? It is telling me that my cpuct of 1.25 (or 2.5 in lc0 terms)
> is kind of too high ...” — **dshawul**, [#test-discuss · 2020-12-21](https://discord.com/channels/425419482568196106/539960268982059008/790618868397244436)
>
> <sup>2</sup> “I think ZZs inital tuning with low TC (0.04s/move) does not go as far as 10000 nodes/move. But I belive if one tuned using 10000-50000 npm, it should work
> for all TCs. The exploration term with high nodes has a factor sqrt(N)/N that makes it too small for >10000 nodes per move to matter at all.” — **dshawul**, [#dev-public · 2021-03-19](https://discord.com/channels/425419482568196106/425419999096733706/822499304920055808)
>
> <sup>3</sup> “The most interesting insight of the tuning so far is that CPuct Scaling does not play a role at low nodes/move (1k - 30k)” — **kiudee**, [#test-discuss · 2019-12-22](https://discord.com/channels/425419482568196106/539960268982059008/658438322930319370)
>
> <sup>4</sup> “Thus tuning on medium numbers of nodes is sufficient **if** we assume that linear scaling is the correct thing to do” — **kiudee**, [#test-discuss · 2020-01-13](https://discord.com/channels/425419482568196106/539960268982059008/666311929400262666)
>
> <sup>5</sup> “but tuning on high node counts could still be beneficial in the sense that one might find a different scaling which sacrifices a bit of Elo for medium node counts but improves on high node counts” — **kiudee**, [#test-discuss · 2020-01-13](https://discord.com/channels/425419482568196106/539960268982059008/666312276491501588)
>
> <sup>6</sup> “Do we have an indication on how well the tunes scale to longer searches? My tuning experiments with @borg, with time-management parameters showed that the optimal parameters were quite specific to a particular time control. Of course cpuct, pst and fpu are less related to time-management, but since they control they control the shape of the search tree, they still could be specific to a certain number of nodes.” — **kiudee**, [#test-discuss · 2019-11-30](https://discord.com/channels/425419482568196106/539960268982059008/650289802633281566)

Several concrete cross-condition validation designs were proposed rather than trusting one fixed condition. borg323 suggested doing two tuning runs for cpuct-base at different longish TCs, plotting the curves, estimating a factor to fit both, and iterating<sup>1</sup>. alwayshasit1106 proposed a round robin between nets of similar STC strength but different value heads, comparing the result against the same tournament at LTC<sup>2</sup>. tilps_kilm suspected a true LTC tune might find lower fpur better<sup>3</sup>, and mooskagh, agreeing PUCT and FPU (First Play Urgency) are fine to tune, expected them to differ across time controls, so some testing is needed<sup>4</sup>.

> <sup>1</sup> “I would modify this procedure by doing two tuning runs for cpuct-base using different long(ish) tc and then plot the curves and guestimate a factor to fit both and then iterate” — **borg323**, [#dev-public · 2019-01-31](https://discord.com/channels/425419482568196106/425419999096733706/540683081401761802)
>
> <sup>2</sup> “A decent test would be like a Round Robin between nets that are similar strength @ STC, but different value heads, then comparing the results to the same tournament but at LTC” — **alwayshasit1106**, [#dev-public · 2018-07-27](https://discord.com/channels/425419482568196106/425419999096733706/472493036623101982)
>
> <sup>3</sup> “hence why I am thinking a true LTC tune might find lower fpur is better.” — **tilps_kilm**, [#dev-public · 2018-07-13](https://discord.com/channels/425419482568196106/425419999096733706/467508486243221525)
>
> <sup>4</sup> “Ok, PUCT and FPU is probably fine to tune..
> I'd expect them to be different for different time control though, so some testing is needed.” — **mooskagh**, [#dev · 2018-04-28](https://discord.com/channels/425419482568196106/438088534755377204/439901954613706753)

### The equilibrium-vs-tree parameter split

Not every search parameter can be tuned, and the reason is the policy equilibrium. naphthalin explained that tuning cpuct-at-root is not possible because it affects the policy in equilibrium: a significantly higher or lower value flattens or sharpens the policy, invalidating the tune that produced it<sup>1</sup>. The same self-invalidation applies to PST, which is why for T70/T75/T60 the team fixed cpuct-at-root and PST at values expected to produce sane equilibrium policies and tuned only cpuct and fpu-value in the tree<sup>2</sup>. He laid out the working split in more detail: npm, cpuct-at-root and PST are fixed to give proper equilibrium policies and can be nudged if the value head makes them too sharp or flat, whereas cpuct and fpu-value apply only in the tree and affect the value head's accuracy rather than the equilibrium policy, so tuning them once or twice at fixed 800 npm suffices<sup>3</sup>. He also scoped the word itself: to him, tuning suggests using kiudee's CTT (his Continuous Tuning Tool), which here is not done<sup>4</sup>.

> <sup>1</sup> “tuning cpuct-at-root isn't possible because it affects the policy in equilibrium. This means that if you tune for a net and get a significantly higher/lower value, policy will flatten/sharpen, and your tune is invalid again” — **naphthalin**, [#dev-public · 2022-03-08](https://discord.com/channels/425419482568196106/425419999096733706/950847407992758302)
>
> <sup>2</sup> “the same is true for PST; that's why lately (for T70/T75/T60) we fixed cpuct-at-root and PST at values which are expected to produce sane equilibrium policies, and tune only cpuct and fpu-value in the tree” — **naphthalin**, [#dev-public · 2022-03-08](https://discord.com/channels/425419482568196106/425419999096733706/950847710100090931)
>
> <sup>3</sup> “ Q distributions (so if a move is 0.02 worse, it still gets 10-15% or so, but if it's 0.10 worse, it only gets 2%); if they turn out to be too sharp or too flat due to the value head's opinion, cpuctatroot can be easily adjusted a bit up or down
> > - cpuct and fpu-value only apply in the tree; what we did for T74 and T60 was running a tune at fixed 800npm with fixed cpuctatroot and PST, and basically chose the tuned values for cpuct and fpu-value. Since they don't affect the equilibrium policies, only the accuracy of the value head, this doesn't have to be adjusted continuously, and it's enough to do it once or twice” — **naphthalin**, [#dev-public · 2022-02-07](https://discord.com/channels/425419482568196106/425419999096733706/940298810981232701)
>
> <sup>4</sup> “ to me suggests using kiudee's ctt, which isn't done.” — **naphthalin**, [#dev-public · 2022-02-07](https://discord.com/channels/425419482568196106/425419999096733706/940307732911775844)

The 2025 shipped update is the worked instance of the tree-only protocol. In a December 2025 dev-log entry naphthalin recorded updating the tree (not root) `--cpuct` from 1.20 to 0.65 and `--fpu-value` from 0.49 to 0.23, found as a playing-strength optimum and confirmed by a SPSA tune plus testing<sup>1</sup>. dshawul arrived at a version of the same net-invariant-versus-net-dependent split from the other direction, asking why cpuct needs tuning per net. He reasoned that policy softmax temperature and FPU plausibly do vary because nets differ, but cpuct merely sets the scale of Q versus U and, with policy normalized, need not be scaled per net<sup>2</sup>.

> <sup>1</sup> “The `--cpuct` and `--fpu-value` parameters (in the tree, not at root) were updated to the playing strength optimum found in https://discord.com/channels/425419482568196106/766262364949315614/1445757143243296768 and confirmed via a SPSA tune and some testing.
>
> New values: `--cpuct=0.65` (was `1.20`), `--fpu-value=0.23` (was `0.49`).`id910742` will be the first net partially trained on data with the new settings. 
>
> Some background on what these parameters control:
> - lower `cpuct` generally means deeper search and less exploration, leading to cleaner average evals at root while also slightly reducing the tactical strength. According to the tuning and testing, it should be net positive.
> - an important aspect of "cleaner average evals" is that too high cpuct (and to some extent too low fpuvalue) in the tree biases evals (and therefore the policy) in favour of moves with a lot of responses over moves where policy only considers one response.
>
> What we expect from the change:
> - while the general policy sharpness shouldn't change, we expect some policy reduction for opening moves with a lot of responses and vice versa, including correcting the order of e4 and e3.
> - we hope for a small increase in playing strength as well from the cleaner targets; if we don't see that (or even a little decline), we might update the values again to intermediate values.” — **naphthalin**, [#dev-log · 2025-12-12](https://discord.com/channels/425419482568196106/445928688115122176/1448966882274185379)
>
> <sup>2</sup> “Why do we need to tune CPuct for each net ? I can understand why policy softmax temperature and FPU need to be so because
> a net may have been trained to be either very expolrative or exploitative, and need to be scaled accordingly. OTOH cpuct simply determines
> the scale of Q vs U. Since policy is often normalized to sum to 1 for all nets, cpuct doesn't have to be scaled differently for each net.
> CPuct is scaled by number of nodes with A0's log-formula, so a big net that results in low nps doesn't need a different tuning.
> I am asking because I tuned cpuct params with a NNUE net using mcts search, and the values are close to @zz4032 's tunes ...” — **dshawul**, [#dev-public · 2021-03-22](https://discord.com/channels/425419482568196106/425419999096733706/823723695947907092)

The split is about search-time play, not the training loop's own targets. naphthalin distinguished match/tree parameter changes from training-parameter changes, noting a change in match parameters should affect both sides equally<sup>1</sup>. But training-facing parameters optimize a different objective: aartdappel observed the playing-strength picture does not apply perfectly to RL because some parameters, temperature obviously, have a different optimum for RL than for playing strength<sup>2</sup>, and mooskagh raised tuning cpuct-type params specifically for the 800-npm training configuration, possibly several times through training to see how the optimal value shifts over the course of training, since self-play generation params are adjusted even more rarely than playing ones<sup>3</sup>.

> <sup>1</sup> “> when you changed cpuct did you change both match and training parameters or only training?
> a change in match parameters should affect both sides equally” — **naphthalin**, [#dev-public · 2020-10-08](https://discord.com/channels/425419482568196106/425419999096733706/763920985681559592)
>
> <sup>2</sup> “I think it doesn't apply perfectly to RL because some params (like temperature obviously) have a different optimum for RL than playing strength” — **aartdappel**, [#test-discuss · 2020-04-07](https://discord.com/channels/425419482568196106/539960268982059008/697106517656207411)
>
> <sup>3</sup> “Does it maybe make sense to tune cpuct/etc params for 800 nodes/move case (or actually for our training configuration with all those kld stuff) and use those for training? Maybe even do that several times through the training to see how the optimal values change.
>
> Because we adjust selfgame generation params even rarer than for playing.” — **mooskagh**, [#dev · 2020-02-19](https://discord.com/channels/425419482568196106/438088534755377204/679651956142505991)

### SPSA as the tuning tool: adoption, cost, and iteration

The tuning algorithm itself was chosen on external precedent. bunkbail argued for SPSA over CLOP (Confident Local OPtimization, an earlier local-search tuner)<sup>1</sup>. The recurring objection is cost: zz4032 cautioned that SPSA needs a ton of games<sup>2</sup>, and separately noted that since the defaults are probably already close to the optimum, the practical question is how to feed data to the tuner to accelerate it, since SPSA-style fine-tuning works well on Fishtest<sup>3</sup>.

> <sup>1</sup> “but it was proven so many times that even with 2 parameters SPSA tunes better than CLOP on fishtest” — **bunkbail**, [#dev-public · 2018-05-19](https://discord.com/channels/425419482568196106/425419999096733706/447483956049215488)
>
> <sup>2</sup> “You already did that in Leela's code? That would be great to have. SPSA needs a ton of games, not sure it will prove useful.” — **zz4032**, [#test-discuss · 2021-05-24](https://discord.com/channels/425419482568196106/539960268982059008/846509571693871114)
>
> <sup>3</sup> “That's also something I wanted to ask you about the tuner. We know that our default are probably close to the optimum, how could we feed data to the tuner to accelerate the tuning process? One of the advantages of SPSA: fine-tuning seems to work well for Fishtest.” — **zz4032**, [#test-discuss · 2021-06-30](https://discord.com/channels/425419482568196106/539960268982059008/859833438886821910)

In practice tuning is iterative and periodic rather than one-shot. mooskagh's protocol is to tune all parameters independently, then repeat with the best first-pass values fixed to check for further improvement<sup>1</sup>, and he treated it as maintenance, asking when FPU/cpuct were last tuned and suggesting it would be useful to tweak them periodically<sup>2</sup>.

> <sup>1</sup> “As @jjosh said, I'd tune all parameters independently. And after that repeat that again (with best parameters from first attempt fixed) to check if it can be improved further.” — **mooskagh**, [#dev-public · 2018-12-23](https://discord.com/channels/425419482568196106/425419999096733706/526427196311601172)
>
> <sup>2</sup> “When did we tune params like FPU / cpuct last time? I guess it would be useful to tweak them periodically.” — **mooskagh**, [#test-discuss · 2019-11-08](https://discord.com/channels/425419482568196106/539960268982059008/642362034092244992)

### Default skepticism toward large gains, and the untested re-injection question

A large measured Elo gain is met with default suspicion rather than acceptance. mooskagh's maintainer doctrine is blunt: even a +300 Elo feature should not go into competition without testing<sup>1</sup>. tilps_kilm set the early prior, arguing the Elo gain from visit-increasing should be taken with a grain of salt<sup>2</sup>.

> <sup>1</sup> “Corrections
> 1. dtz is not tune.
> 2. Change of settings is fine even if it's +1 Elo.
> 3. Even if some feature would be +300 Elo, it should not go into competition without testing.
> 4. Whether some feature goes into the code depends not only on Elo, but also on added code complexity.” — **mooskagh**, [#dev-public · 2018-08-25](https://discord.com/channels/425419482568196106/425419999096733706/482929884692480000)
>
> <sup>2</sup> “the elo gain from visit increasing is probably something that needs to be taken with a grain of salt (especially if the tests were not run with noise enabled) - it should help the policy head improve, but probably a less significant impact on the value head - compared to the measured elo.” — **tilps_kilm**, [#dev-public · 2018-08-09](https://discord.com/channels/425419482568196106/425419999096733706/477277250811723776)

The concrete case is the T74 SPSA tune. zz4032 reported its improvement curve was weird: much of the roughly 40 Elo arrived in the first 50 to 100 iterations and little in the remaining 400 to 450<sup>1</sup>. naphthalin's fear was that this might simply be the effect of sharper policy, sharper WDL, or simulating lower cpuct<sup>2</sup>. His theoretical worry is that a SPSA-tuned net is no longer anchored in reality, no longer forced to predict training-data statistics, so there are multiple imaginable ways deviating could improve it, for both the value and policy heads<sup>3</sup>. He also cautioned against using value-tuned SPSA nets where the actual evaluations matter and not only the best moves, citing a net that ranked Bf4 first in move order while giving e4 the higher centipawn evaluation<sup>4</sup>.

> <sup>1</sup> “The improvement curve throughout T74 SPSA tuning was a bit weird, it gained a lot of the 40 Elo in the first 50-100 iterations and much less in the remaining 400-450. As if with the new training target there is a very obvious Elo gain possible that the previous training was not able to "see".” — **zz4032**, [#test-discuss · 2024-07-16](https://discord.com/channels/425419482568196106/539960268982059008/1262911974287867944)
>
> <sup>2</sup> “I'm a bit afraid that we might simply see the effect of sharper policy, sharper WDL or simulating lower cpuct like we usually see at certain time controls” — **naphthalin**, [#test-discuss · 2024-07-15](https://discord.com/channels/425419482568196106/539960268982059008/1262492535545401567)
>
> <sup>3</sup> “since the SPSA tuned net isn't anchored in "reality" (i.e.: having to predict training data statistics) anymore, there are multiple imaginable ways where deviating might improve the net, both for the value and the policy head” — **naphthalin**, [#test-discuss · 2024-07-17](https://discord.com/channels/425419482568196106/539960268982059008/1263112359824724091)
>
> <sup>4</sup> “> Using the best and latest t4 spsa network after looking at over 100 million positions Leela gives an evaluation for e4 of 71 centapawns with 59 centapawns for Bf4 yet Bf4 is first in the move order.
> oh, and I really don't recommend using the (value tuned) spsa nets for cases where you actually care about the evaluations and not only about the best moves.” — **naphthalin**, [#dev-public · 2025-02-04](https://discord.com/channels/425419482568196106/425419999096733706/1336333576714719374)

The experiment that would distinguish a genuine improvement from a confound was proposed as the way to settle it, and the crux remains open. naphthalin suggested throwing the SPSA-tuned net back into the RL loop and watching whether it loses Elo again or stabilizes at the higher level<sup>1</sup>.

> <sup>1</sup> “what would be interesting IMO is to throw the SPSA tuned net back into the RL loop, and see whether it loses Elo again (which would strongly indicate that the training data provides misleading training targets), or whether it stabilizes at the higher level (which would indicate that it learned something which wasn't in the training data before, but can still be expressed through it)” — **naphthalin**, [#test-discuss · 2024-07-17](https://discord.com/channels/425419482568196106/539960268982059008/1263111929212305408)

### Training-time stopper: replacing KLD-gain with a fixed node limit

A separate strand concerns the stopper used during self-play data generation. naphthalin strongly suggested getting rid of the KLD-gain stopper (based on KL divergence) for training and just using a node limit<sup>1</sup>, judging that KLD has nothing useful left to do there<sup>2</sup>. He reads the mechanism that keeps the training signal honest as an attempt to mix Q- and Z-learning by combining their strengths. The goal is that the training target is not overwritten by the net's own post-search evaluation so often that no true game-result signal reaches the opening positions<sup>3</sup>.

> <sup>1</sup> “I strongly suggest we get rid of the kld-divergence stopper for training, and just use a node limit” — **naphthalin**, [#test-discuss · 2025-10-01](https://discord.com/channels/425419482568196106/539960268982059008/1422889866781397043)
>
> <sup>2</sup> “has nothing useful to do there and should be removed from mainline Leela training” — **naphthalin**, [#data-gen · 2025-09-05](https://discord.com/channels/1358887954109698360/1358888134871351578/1413641325311557794)
>
> <sup>3</sup> “I'd personally consider it to be an attempt to mix Q- and Z-learning together by combining their strengths instead of their weaknesses, by making sure that the frequency of the training target being overwritten by the NN's own (post-search) evaluation doesn't happen so often that there is no more "true" game result signal reaching the opening positions.” — **naphthalin**, [#publications-discuss · 2026-05-03](https://discord.com/channels/425419482568196106/456135840012173313/1500466263489646718)

## Disagreements

### D1 — Do fixed-node tunes validated at low-to-medium node counts hold at very high node counts or other time controls? · status: held

**Crux:** whether the cpuct/PST/fpu-value settings from a fixed-node tune at low-to-medium node counts hold beyond ~10k nodes and across time controls, or whether the true optimum diverges there.

dshawul's side, that a medium-node tune should generalize because the exploration term shrinks past ~10k nodes:<sup>1</sup><sup>2</sup>

> <sup>1</sup> “The exploration term with high nodes has a factor sqrt(N)/N that makes it too small for >10000 nodes per move to matter at all.” — **dshawul**, [#dev-public · 2021-03-19](https://discord.com/channels/425419482568196106/425419999096733706/822499304920055808)
>
> <sup>2</sup> “Is tuning cpuct and policy temp at fixed nodes a good idea ?” — **dshawul**, [#test-discuss · 2020-12-21](https://discord.com/channels/425419482568196106/539960268982059008/790618868397244436)

The naphthalin-anchored testing consensus, that tunes are known to be condition-specific and must be validated at the target TC:<sup>1</sup><sup>2</sup>

> <sup>1</sup> “our cpuct parameters are optimized for a time control 1-2 order of magnitude above what's reasonable in a tune, so basically any feature you add gets abused by the tuner to get a sharper search.” — **naphthalin**, [#test-discuss · 2026-02-16](https://discord.com/channels/425419482568196106/539960268982059008/1472999433833807993)
>
> <sup>2</sup> “the cpuct/pst/fpuvalue tune used for TCEC is known to be detrimental at faster time control, because it was done for VLTC.” — **naphthalin**, [#test-discuss · 2025-01-05](https://discord.com/channels/425419482568196106/539960268982059008/1325399347977785355)

kiudee's load-bearing caveat, that medium-node tuning is sufficient only under an unproven linear-scaling assumption and high-node tuning could find a different scaling:<sup>1</sup><sup>2</sup>

> <sup>1</sup> “Thus tuning on medium numbers of nodes is sufficient **if** we assume that linear scaling is the correct thing to do” — **kiudee**, [#test-discuss · 2020-01-13](https://discord.com/channels/425419482568196106/539960268982059008/666311929400262666)
>
> <sup>2</sup> “but tuning on high node counts could still be beneficial in the sense that one might find a different scaling which sacrifices a bit of Elo for medium node counts but improves on high node counts” — **kiudee**, [#test-discuss · 2020-01-13](https://discord.com/channels/425419482568196106/539960268982059008/666312276491501588)

### D2 — Does a large SPSA-driven Elo gain reflect a genuine improvement or a sharper-policy/WDL/off-distribution confound? · status: open

**Crux:** whether a large SPSA gain is a real improvement or an artifact of sharper policy/WDL, simulated lower cpuct, or the net drifting off its trained distribution, with the settling experiment proposed but the question still open.

The skepticism side, that the gain may be a confound and an off-distribution SPSA net can be miscalibrated even while playing well:<sup>1</sup><sup>2</sup><sup>3</sup>

> <sup>1</sup> “I'm a bit afraid that we might simply see the effect of sharper policy, sharper WDL or simulating lower cpuct like we usually see at certain time controls” — **naphthalin**, [#test-discuss · 2024-07-15](https://discord.com/channels/425419482568196106/539960268982059008/1262492535545401567)
>
> <sup>2</sup> “since the SPSA tuned net isn't anchored in "reality" (i.e.: having to predict training data statistics) anymore, there are multiple imaginable ways where deviating might improve the net, both for the value and the policy head” — **naphthalin**, [#test-discuss · 2024-07-17](https://discord.com/channels/425419482568196106/539960268982059008/1263112359824724091)
>
> <sup>3</sup> “I really don't recommend using the (value tuned) spsa nets for cases where you actually care about the evaluations and not only about the best moves.” — **naphthalin**, [#dev-public · 2025-02-04](https://discord.com/channels/425419482568196106/425419999096733706/1336333576714719374)

The concrete case and the general prior:<sup>1</sup><sup>2</sup>

> <sup>1</sup> “The improvement curve throughout T74 SPSA tuning was a bit weird, it gained a lot of the 40 Elo in the first 50-100 iterations and much less in the remaining 400-450.” — **zz4032**, [#test-discuss · 2024-07-16](https://discord.com/channels/425419482568196106/539960268982059008/1262911974287867944)
>
> <sup>2</sup> “Even if some feature would be +300 Elo, it should not go into competition without testing.” — **mooskagh**, [#dev-public · 2018-08-25](https://discord.com/channels/425419482568196106/425419999096733706/482929884692480000)

The proposed settling test, re-inject the tuned net into the RL loop and see whether it loses Elo again or stabilizes:<sup>1</sup>

> <sup>1</sup> “what would be interesting IMO is to throw the SPSA tuned net back into the RL loop, and see whether it loses Elo again” — **naphthalin**, [#test-discuss · 2024-07-17](https://discord.com/channels/425419482568196106/539960268982059008/1263111929212305408)

## Related

[[puct-formula]] · [[fpu]] · [[contempt-wdl]] · [[value-uncertainty]] · [[policy-decay]] · [[search-architecture]] · [[papers]] · [[index|Home]]
