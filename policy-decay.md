# Policy decay

*The long-running proposal that a move's policy prior should flatten toward a ceiling as visits accumulate, so that late in a search only Q governs exploration effort, and the eight-year, still-unresolved effort to build it without breaking PUCT (Predictor + UCT).*

## Synthesis

### Why policy needs to change with node count

The core observation is that policy is not doing one job but several, and the job changes with how deep the search runs. naphthalin laid out three distinct roles for it:<sup>1</sup>. lc0's usual lever for the long-term role, scaling cpuct (the PUCT exploration-rate constant) with node count, is, in his reading, a bad approximation to what it should do:<sup>2</sup>. He put the failure mode concretely:<sup>3</sup>.

> <sup>1</sup> “policy takes on multiple roles:
> > 1.) for small number of nodes, explore only the correct moves deeper to give accurate evals,
> > 2.) provide a move ordering for widening the search iteratively,
> > 3.) control the exploration efforts on all moves long term.” — **naphthalin**, [#dev-public · 2022-01-11](https://discord.com/channels/425419482568196106/425419999096733706/930515361391054888)
>
> <sup>2</sup> “I believe the issue lies in cpuct scaling being a bad approximation to what we want it to do, as it doesn't really "broaden" the search in the way we would like policy to decay with longer search” — **naphthalin**, [#test-discuss · 2021-12-13](https://discord.com/channels/425419482568196106/539960268982059008/920097131564527657)
>
> <sup>3</sup> “cpuct scaling is better than no scaling.
> - cpuct scaling in total can be translated into increasing the policy sum 
> - we believe cpuct scaling indeed benefits the high policy moves too much, and the low policy moves too little” — **naphthalin**, [#dev-public · 2022-01-11](https://discord.com/channels/425419482568196106/425419999096733706/930520001369227275)

The fullest single statement of the target follows from treating policy's two effects separately. naphthalin argued the search should keep policy's multiplicative effect at small node counts but treat it as a delay-exploration heuristic in the long run, flattening every prior toward the same ceiling:<sup>1</sup>.

> <sup>1</sup> “Now on the actual `positive policy decay` concept: IMO, this whole argument leads us to a different interpretation of policy: we want to keep its multiplicative effect for small node counts to focus on the best continuations only; but for exploration, we want to treat it as a "delay exploration by x" heuristic. This IMO means that the proper way of dealing with the long term effect of policy is to make the policy flat at `N -> infty`, while keeping the short term effect intact. Together with "U should increase when a move isn't visited" and "U should decrease when a move is visited and gives the same eval" (the two central assumptions of all UCT/UCB strategies), this means that without additional cpuct scaling, all P have to increase, slowly enough, to the same value. The smallest such value is 1 or 100%, and "slow enough" means "at slower than linearly in number of child visits"; with this you arrive at something like I did in PR1173” — **naphthalin**, [#dev-public · 2022-01-11](https://discord.com/channels/425419482568196106/425419999096733706/930530085851791430)

### 2019: an early skeptic and the first hand-tuned attempt

The idea predates any named implementation, and it drew a skeptic before it drew code. oscardssmith's early verdict:<sup>1</sup>. He nonetheless built the community's first ad hoc version, an option called alpha that he asked others to check<sup>2</sup>, and later posted a hand-tuned starting point<sup>3</sup>. In the same period sibirica proposed fixing the shape of the decay empirically, by sweeping functions of nodes<sup>4</sup>, and floated a specific functional form<sup>5</sup>. aartdappel reported an early testing signal<sup>6</sup>.

> <sup>1</sup> “I think policy decay is over-complicated” — **oscardssmith**, [#dev-public · 2019-02-18](https://discord.com/channels/425419482568196106/425419999096733706/547162034861506597)
>
> <sup>2</sup> “I just pushed an update that theoretically makes an option called alpha to control policy decay. Can someone double check that I did it right? this is my first time with this code” — **oscardssmith**, [#dev-public · 2019-02-19](https://discord.com/channels/425419482568196106/425419999096733706/547547498319970317)
>
> <sup>3</sup> “first guess at params is `cpuct=.4, policy-decay=2000, PolicyTemperature=1`” — **oscardssmith**, [#dev-public · 2019-03-26](https://discord.com/channels/425419482568196106/425419999096733706/560178492705079297)
>
> <sup>4</sup> “The easy solution is just test some CLOP of various policy decay functions of nodes” — **sibirica**, [#dev-public · 2019-02-18](https://discord.com/channels/425419482568196106/425419999096733706/547161868054036500)
>
> <sup>5</sup> “So would policy scaling make this decay like 1/ln(nodes) or something?” — **sibirica**, [#dev-public · 2019-02-18](https://discord.com/channels/425419482568196106/425419999096733706/547159148727500820)
>
> <sup>6</sup> “current policy decay method oscarssmith and me are working on seems promising” — **aartdappel**, [#test-discuss · 2019-03-27](https://discord.com/channels/425419482568196106/539960268982059008/560530019450093568)

### Naming the constraint: what makes decay 'positive'

'Positive' is not decoration; it names a hard monotonicity constraint — gathered here as a thematic aside rather than in chronological order, since naphthalin's clearest statements of it span 2024–2026. naphthalin states it as a condition that must hold for PUCT:<sup>1</sup>. The PR2093 body states the same condition<sup>2</sup>. What 'positive' rules out is the naive version:<sup>3</sup>.

> <sup>1</sup> “for PUCT it's absolutely crucial that `cpuct(N) * sqrt(N) * P%` is never decreasing” — **naphthalin**, [#dev-public · 2026-02-14](https://discord.com/channels/425419482568196106/425419999096733706/1472298436249518175)
>
> <sup>2</sup> “ is needed, otherwise search inconsistencies like #1150 happen.” — **Naphthalin**, [PR #2093](https://github.com/LeelaChessZero/lc0/pull/2093)
>
> <sup>3</sup> “doing the policy scaling that way can result in U of moves decreasing without being visited if done wrong, hence the phrasing "positive policy decay"” — **naphthalin**, [#dev-public · 2024-01-18](https://discord.com/channels/425419482568196106/425419999096733706/1197590206413549618)

That distinction matters because a different, temperature-style approach was being discussed under nearly the same words. PR1150 (farmersrice) made policy temperature dynamic and unique per node, with negative decay values then appearing superior:<sup>1</sup>. In 2019-2020 the two ideas were talked about as one bundled target: jjosh treated them as inseparable<sup>2</sup>, and tdzr2370 asked what the tuning was even for<sup>3</sup>.

> <sup>1</sup> “Currently policy temperature is static. These changes will make policy temperature dynamic and unique for each node. The policy temperature of edges originating from a node is `i - c * log2(1 + v)`... For negative values of decay, which currently appear to be superior to positive values, the idea is that over time, the initial policies become useless and we should be guided more by the values we've obtained from the search” — **farmersrice**, [PR #1150](https://github.com/LeelaChessZero/lc0/pull/1150)
>
> <sup>2</sup> “no use tuning policy softmax without a decay now then” — **jjosh**, [#test-discuss · 2019-03-27](https://discord.com/channels/425419482568196106/539960268982059008/560530192700014592)
>
> <sup>3</sup> “What's the main idea behind tuning "policy temp decay" anyway?” — **tdzr2370**, [#test-discuss · 2020-03-28](https://discord.com/channels/425419482568196106/539960268982059008/693562297100140645)

### PR1173/1288 (2020): the first working implementation

PR1173 gave the constraint a concrete form. Its body treats the priors as softmax logits and adds a visit-dependent logarithmic term before recomputing the softmax:<sup>1</sup>. It interacted awkwardly with PUCT's depth behaviour, which naphthalin flagged when he pointed testers to it:<sup>2</sup>. transinfinitum reported the first stable tune of the PR1288 variant<sup>3</sup>. By this point oscardssmith's earlier skepticism had softened into a qualified endorsement:<sup>4</sup>.

> <sup>1</sup> “As policies are the output of a softmax layer, it makes sense to think of the "true" policies as logits. This PR adds a logarithmic term `c * log(1 + a * N_b)` to the logit of the policy dependent on the visits already spent on a move and recomputes the softmax.” — **naphthalin**, [PR #1173](https://github.com/LeelaChessZero/lc0/pull/1173)
>
> <sup>2</sup> “there is PR1173/PR1288 to scale the policies of moves which have been explored a bit; you can try that one, but the PUCT formula doesn't really interact well with the top move increasing with higher depth” — **naphthalin**, [#test-discuss · 2020-07-23](https://discord.com/channels/425419482568196106/539960268982059008/735875103044272149)
>
> <sup>3</sup> “I finally got a stable tune of PR1288.” — **transinfinitum**, [#test-discuss · 2020-07-23](https://discord.com/channels/425419482568196106/539960268982059008/735913372070969445)
>
> <sup>4</sup> “I think we all agree that it's not ellegent or "correct", but I think it's a step closer than cpuct scaling” — **oscardssmith**, [#dev-public · 2020-04-23](https://discord.com/channels/425419482568196106/425419999096733706/703029944602853416)

### 2023 revival: LTC tuning evidence

The idea came back not from theory but from a repeated tuning pattern. With PST (policy softmax temperature) near its ceiling, naphthalin read the pattern as evidence for revisiting positive policy decay and asked for joint effort:<sup>1</sup>. He also clarified the mechanism relative to PR1150:<sup>2</sup>. Tying it to the tuning data, he named the LTC (long time control) tunes' preference for higher PST as the trigger:<sup>3</sup>.

> <sup>1</sup> “I don't think we can increase PST much further. However, I find this pretty strong evidence for revisiting the "positive policy decay" approach, and I would love to see some joint effort in that direction.” — **naphthalin**, [#test-discuss · 2023-02-09](https://discord.com/channels/425419482568196106/539960268982059008/1073183006702973008)
>
> <sup>2</sup> “recomputing softmax is one way, but that might not be necessary. PR1173 does it without the softmax recalculation, and instead uses positive decay following a logistic curve for each policy individually” — **naphthalin**, [#test-discuss · 2023-02-09](https://discord.com/channels/425419482568196106/539960268982059008/1073245377781837974)
>
> <sup>3</sup> “this, together with the observation that our attempts at LTC tunes always picked higher PST, strongly suggests that we should look into "positive policy decay", which is basically the combination of increasing cpuct and pst with higher nodes at the same time, but done carefully in a way that the U term of unvisited moves never decreases” — **naphthalin**, [#dev-public · 2023-04-24](https://discord.com/channels/425419482568196106/425419999096733706/1099988800077307915)

### 2024: the target picture crystallizes

By 2024 the destination was stated plainly. naphthalin described the first step as positive policy decay<sup>1</sup>. He also pointed back to the existing route:<sup>2</sup>.

> <sup>1</sup> “, where all `p(s,a)` go to 100% with higher node counts, and only Q decides how much effort is spent on them; the policy itself then only guides the initial exploration” — **naphthalin**, [#variegated-court · 2024-12-01](https://discord.com/channels/425419482568196106/1001823037097783378/1312767411610587266)
>
> <sup>2</sup> “I think the positive policy decay is rather easy to achieve, I originally opened https://github.com/LeelaChessZero/lc0/pull/1173 for it” — **naphthalin**, [#dev-public · 2024-01-18](https://discord.com/channels/425419482568196106/425419999096733706/1197593402422870016)

### PR2093 (2025): what it set out to do, and what it actually does

PR2093 was the next serious implementation, and what it does in practice differs from what it set out to do. Its body described the mechanism as a term decaying to 0 with more nodes:<sup>1</sup>. In testing it instead behaved as a soft-capped flat multiplier:<sup>2</sup>. zz4032's empirical check corroborated this:<sup>3</sup>. naphthalin's verdict was against shipping it:<sup>4</sup>. Around the same testing, danielmonroe reported a policy-decay-4 parameter set exposing the new knobs<sup>5</sup>, and a bug on that branch where low-policy moves were getting first visits<sup>6</sup>.

> <sup>1</sup> “ term, decaying to 0 with more nodes.” — **Naphthalin**, [PR #2093](https://github.com/LeelaChessZero/lc0/pull/2093)
>
> <sup>2</sup> “I unfortunately found out that the parametrization I'm using here basically acts like a (soft-capped) flat multiplier, while the intention was to phase out policy altogether once a (policy dependent) amount of visits was reached.” — **Naphthalin**, [PR #2093](https://github.com/LeelaChessZero/lc0/pull/2093)
>
> <sup>3</sup> “Looks like it wants to turn it policy decay effect off with `PolicyDecayFactor: 1e-06`. Policy values are almost identical to initial ones at 100Knodes.” — **zz4032**, [PR #2093](https://github.com/LeelaChessZero/lc0/pull/2093)
>
> <sup>4</sup> “While I'm happy to see efforts into looking at policy decay again, in the current form unfortunately it doesn't behave different enough from cpuct scaling, and acts as an almost multiplier. This also means that tuning will likely only get confused from the ill-defined landscape, especially if cpuct scaling and policy decay are included both in the tune. I don't believe it should be used in TCEC in its current form, and efforts should instead go into a better formula which behaves better.” — **naphthalin**, [#variegated-court · 2026-02-25](https://discord.com/channels/425419482568196106/1001823037097783378/1476230004995129396)
>
> <sup>5</sup> “based on current testing policy-decay-4 with the settings here Threads=2 Hash=1 CPuct=1.43 FpuValue=0.325 PolicyTemperature=1.285 CPuctFactor=2.1 CPuctBase=45000 PolicyDecayFactor=0.00042 PolicyDecayExponent=0.17 UsePoli” — **danielmonroe**, [#dev-public · 2025-03-12](https://discord.com/channels/425419482568196106/425419999096733706/1349582906363744318)
>
> <sup>6</sup> “getting a weird bug on my policy-decay-4 branch where when you search from here 4N1N1/5r2/p5k1/4n1q1/7p/1Q3b2/PPP5/1K2R3 b - - 1 1 and follow the line shown a bunch of very low policy moves are given first visits, any th” — **danielmonroe**, [#dev-public · 2025-03-17](https://discord.com/channels/425419482568196106/425419999096733706/1351064427134451752)

### 2025: the STC/LTC unification motive, and open skepticism

The push behind PR2093 was to collapse two tuning regimes into one. naphthalin explained the motive, a single tune covering STC (short time control) and LTC:<sup>1</sup>. Through late 2025 the community treated the effort with open skepticism. danielmonroe cautioned against shipping it<sup>2</sup>. Even the enabled status was uncertain: borg323 was unsure it was on<sup>3</sup>, and plutie confirmed it was not<sup>4</sup>. zz4032, planning a T74 tune (a specific network generation), called it the latest and best version of the concept<sup>5</sup>, while menkib_84631 gave a mixed read<sup>6</sup>. naphthalin later checked whether a competition-bound branch excluded it<sup>7</sup>.

> <sup>1</sup> “we're currently testing a tune which uses "positive policy decay" in order to allow one tune for STC and LTC at the same time over at https://bench.plutie.ca/index/” — **naphthalin**, [#test-discuss · 2025-01-05](https://discord.com/channels/425419482568196106/539960268982059008/1325425604979589121)
>
> <sup>2</sup> “we really shouldn't be sending policy decay to events considering that it's barely been testing” — **danielmonroe**, [#dev · 2025-02-28](https://discord.com/channels/425419482568196106/438088534755377204/1345250011071512576)
>
> <sup>3</sup> “I think there is also policy decay (PR2093) but I'm not sure whether it is enabled.” — **borg323**, [#test-discuss · 2025-10-13](https://discord.com/channels/425419482568196106/539960268982059008/1427517242458771516)
>
> <sup>4</sup> “it isn't enabled there (cpuct was ~1.4 with policy decay, iirc)” — **plutie**, [#test-discuss · 2025-10-14](https://discord.com/channels/425419482568196106/539960268982059008/1427521884907503667)
>
> <sup>5</sup> “Has PR2093 (positive policy decay) <https://github.com/LeelaChessZero/lc0/pull/2093> already been tuned or tried in tournaments? I'm going to try tuning it with T74. I can see there were PRs with similar ideas in the past, I guess this is the latest and best version of the concept.” — **zz4032**, [#test-discuss · 2025-10-21](https://discord.com/channels/425419482568196106/539960268982059008/1430271902143742054)
>
> <sup>6</sup> “I have seen recent comments that policy decay haven't been working in testing. I think there are positions where it would help. I don't know what it would require to work well over all positions” — **menkib_84631**, [#test-discuss · 2025-10-21](https://discord.com/channels/425419482568196106/539960268982059008/1430272988036599969)
>
> <sup>7</sup> “The branch we're sending doesn't have positive policy decay, does it?” — **naphthalin**, [#variegated-court · 2025-11-09](https://discord.com/channels/425419482568196106/1001823037097783378/1437213206530625651)

### 2026: still unresolved, at a new time control

Into 2026 the same pattern repeated one level down, at ultra-bullet. naphthalin again recognized a fresh proposal as the same idea<sup>1</sup>. menkib_84631 ran a local ultra-bullet tune and asked whether to test it at longer time controls<sup>2</sup>, then qualified the result:<sup>3</sup>. In parallel, naphthalin noted a tune wanting to turn policy decay off, with a caveat:<sup>4</sup>. As of April 2026 kovasus described it as still an active tuning target<sup>5</sup>.

> <sup>1</sup> “that's basically positive policy decay 🙂” — **naphthalin**, [#dev-public · 2026-02-14](https://discord.com/channels/425419482568196106/425419999096733706/1472292553658208346)
>
> <sup>2</sup> “I'm running a local ultra-bullet tune for policy decay. Policy decay may offer some gains. Should we test it on longer time controls?” — **menkib_84631**, [#variegated-court · 2026-02-24](https://discord.com/channels/425419482568196106/1001823037097783378/1475971787723505714)
>
> <sup>3</sup> “There is a signal that policy decay would improve ultra bullet against SF. Exact improvement is unkown because model is overstiamting gains based on a few lucky match results.” — **menkib_84631**, [#variegated-court · 2026-02-26](https://discord.com/channels/425419482568196106/1001823037097783378/1476578767446081677)
>
> <sup>4</sup> “btw, this tune wants to turn off policy decay completely, but it also doesn't have enough nodes anyway for judging that.” — **naphthalin**, [#variegated-court · 2026-02-26](https://discord.com/channels/425419482568196106/1001823037097783378/1476696892514500619)
>
> <sup>5</sup> “There are various tunes are under going, since now there is a fix for using uncertaininty heads and other features like policy decay.” — **kovasus**, [#test-discuss · 2026-04-17](https://discord.com/channels/425419482568196106/539960268982059008/1494688744819920937)

### The open theoretical challenge

Beneath the whole effort sits an unanswered objection to its premise. To one of naphthalin's routine restatements that 'PUCT needs positive policy decay,'<sup>1</sup> lightvector raised a formula-invariance objection, that scaling both the Q and policy terms by `N(a)+1` would give identical search yet no one would then call the policy's strength growing:<sup>2</sup>. No reply to this challenge follows in the corpus.

> <sup>1</sup> “Obligatory "PUCT needs positive policy decay" comment” — **naphthalin**, [#dev-public · 2025-06-04](https://discord.com/channels/425419482568196106/425419999096733706/1379698025760555110)
>
> <sup>2</sup> “. In the limit of large visits, the relative sensitivity of the PUCT value to policy rather than Q diminishes to 0. Are we talking about a real effect here, rather than just an artifact of the way the formula is written?” — **lightvector**, [#dev-public · 2025-06-04](https://discord.com/channels/425419482568196106/425419999096733706/1379698055938445443)

## Disagreements

### D1 — lightvector ↔ naphthalin's framing · status: open

**Crux:** is 'positive policy decay' describing a real search effect, or just an artifact of how the PUCT formula is written, since scaling both the Q and policy terms by `N(a)+1` would produce identical search behaviour?

naphthalin's standing framing that PUCT needs positive policy decay:<sup>1</sup>

> <sup>1</sup> “Obligatory "PUCT needs positive policy decay" comment” — **naphthalin**, [#dev-public · 2025-06-04](https://discord.com/channels/425419482568196106/425419999096733706/1379698025760555110)

lightvector's formula-invariance objection, unanswered in the record:<sup>1</sup>

> <sup>1</sup> “Are we talking about a real effect here, rather than just an artifact of the way the formula is written?” — **lightvector**, [#dev-public · 2025-06-04](https://discord.com/channels/425419482568196106/425419999096733706/1379698055938445443)

### D2 — oscardssmith ↔ naphthalin · status: held

**Crux:** is policy decay worth its mechanism complexity, or over-engineering relative to a simpler knob like cpuct scaling?

oscardssmith's early over-complicated verdict:<sup>1</sup>

> <sup>1</sup> “I think policy decay is over-complicated” — **oscardssmith**, [#dev-public · 2019-02-18](https://discord.com/channels/425419482568196106/425419999096733706/547162034861506597)

naphthalin's case that cpuct scaling is a crude, ill-targeted proxy for what policy decay should do:<sup>1</sup><sup>2</sup>

> <sup>1</sup> “I believe the issue lies in cpuct scaling being a bad approximation to what we want it to do, as it doesn't really "broaden" the search in the way we would like policy to decay with longer search” — **naphthalin**, [#test-discuss · 2021-12-13](https://discord.com/channels/425419482568196106/539960268982059008/920097131564527657)
>
> <sup>2</sup> “cpuct scaling is better than no scaling.” — **naphthalin**, [#dev-public · 2022-01-11](https://discord.com/channels/425419482568196106/425419999096733706/930520001369227275)

### D3 — empirical tuning ↔ theoretical necessity · status: held

**Crux:** across independent tuning rounds the empirical result keeps converging on turning policy decay off or excluding it, in tension with the theoretical case for its necessity and the caution against shipping it prematurely.

naphthalin's theoretical case for necessity:<sup>1</sup>

> <sup>1</sup> “this, together with the observation that our attempts at LTC tunes always picked higher PST, strongly suggests that we should look into "positive policy decay", which is basically the combination of increasing cpuct and pst with higher nodes at the same time, but done carefully in a way that the U term of unvisited moves never decreases” — **naphthalin**, [#dev-public · 2023-04-24](https://discord.com/channels/425419482568196106/425419999096733706/1099988800077307915)

the recurring empirical pull toward off or excluded, from danielmonroe's caution, plutie's not-enabled confirmation, the competition-branch exclusion check, and the 2026 tune wanting it off:<sup>1</sup><sup>2</sup><sup>3</sup><sup>4</sup>

> <sup>1</sup> “we really shouldn't be sending policy decay to events considering that it's barely been testing” — **danielmonroe**, [#dev · 2025-02-28](https://discord.com/channels/425419482568196106/438088534755377204/1345250011071512576)
>
> <sup>2</sup> “it isn't enabled there (cpuct was ~1.4 with policy decay, iirc)” — **plutie**, [#test-discuss · 2025-10-14](https://discord.com/channels/425419482568196106/539960268982059008/1427521884907503667)
>
> <sup>3</sup> “The branch we're sending doesn't have positive policy decay, does it?” — **naphthalin**, [#variegated-court · 2025-11-09](https://discord.com/channels/425419482568196106/1001823037097783378/1437213206530625651)
>
> <sup>4</sup> “btw, this tune wants to turn off policy decay completely, but it also doesn't have enough nodes anyway for judging that.” — **naphthalin**, [#variegated-court · 2026-02-26](https://discord.com/channels/425419482568196106/1001823037097783378/1476696892514500619)

### D4 — 'latest and best version' ↔ flat-multiplier finding · status: resolved(evidence)

**Crux:** PR2093 was framed going in as the latest and best version of positive policy decay, but its shipped parametrization was found to behave like a flat multiplier rather than the intended visit-dependent phase-out, too close to cpuct scaling to justify TCEC (Top Chess Engine Championship) use.

zz4032's framing and setup:<sup>1</sup>

> <sup>1</sup> “I guess this is the latest and best version of the concept.” — **zz4032**, [#test-discuss · 2025-10-21](https://discord.com/channels/425419482568196106/539960268982059008/1430271902143742054)

the settling evidence, from zz4032's 100k-node observation, naphthalin's own flat-multiplier finding, and his TCEC verdict:<sup>1</sup><sup>2</sup><sup>3</sup>

> <sup>1</sup> “Policy values are almost identical to initial ones at 100Knodes.” — **zz4032**, [PR #2093](https://github.com/LeelaChessZero/lc0/pull/2093)
>
> <sup>2</sup> “I unfortunately found out that the parametrization I'm using here basically acts like a (soft-capped) flat multiplier, while the intention was to phase out policy altogether once a (policy dependent) amount of visits was reached.” — **Naphthalin**, [PR #2093](https://github.com/LeelaChessZero/lc0/pull/2093)
>
> <sup>3</sup> “I don't believe it should be used in TCEC in its current form, and efforts should instead go into a better formula which behaves better.” — **naphthalin**, [#variegated-court · 2026-02-25](https://discord.com/channels/425419482568196106/1001823037097783378/1476230004995129396)

## Related

[[puct-formula]] · [[fpu]] · [[root-selection-gumbel]] · [[papers]] · [[index|Home]]
