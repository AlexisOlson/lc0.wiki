# Contempt and WDL rescaling

*How lc0's Contempt reprices the whole WDL (Win/Draw/Loss) estimate instead of avoiding draws — the drawscore prehistory, the WDL-rescale transform and its calibration knobs, the expected-score-vs-game-pair Elo tradeoff, and contempt's footprint across the rest of search.*

## Formula

lc0 stores each evaluation as a `(v, d)` pair, where `v = W - L` and `d` is the draw probability. Contempt and analysis sharpening/softening are implemented as a single **WDL rescale transform** that maps this pair into a logistic WDL model, rescales that model's sharpness and location, and maps it back. The transform lives in `WDLRescale` [src:src/mcts/search.cc#L224-L256](https://github.com/LeelaChessZero/lc0/blob/v0.31.2/src/mcts/search.cc#L224-L256).

**The transform.** With `w = (1 + v - d)/2` and `l = (1 - v - d)/2`:

- `a = log(1/l - 1)`, `b = log(1/w - 1)`

- `s = 2/(a + b)` (sharpness / width of the WDL distribution)

- `mu = (a - b)/(a + b)` (location)

then rescale using two precomputed constants `ratio` and `diff`, plus a per-side `sign`:

- `s_new = s * ratio`

- `mu_new = mu + sign * s*s * diff`

- `w_new = logistic((-1 + mu_new)/s_new)`, `l_new = logistic((-1 - mu_new)/s_new)`

- `v = w_new - l_new`, `d = 1 - w_new - l_new`

`s` is clamped to `WDLMaxS` (default 1.4) to guard against overly broad NN distributions [src:src/mcts/search.cc#L242-L243](https://github.com/LeelaChessZero/lc0/blob/v0.31.2/src/mcts/search.cc#L242-L243). The transform is a no-op unless the WDL is well inside `(0,1)` (an `eps = 0.0001` guard) [src:src/mcts/search.cc#L234-L237](https://github.com/LeelaChessZero/lc0/blob/v0.31.2/src/mcts/search.cc#L234-L237).

**`ratio` and `diff` (the `WDLRescaleParams`).** These are a `{ratio, diff}` struct [src:src/mcts/params.h#L44-L51](https://github.com/LeelaChessZero/lc0/blob/v0.31.2/src/mcts/params.h#L44-L51) computed once at `SearchParams` construction from the contempt settings [src:src/mcts/params.cc#L660-L672](https://github.com/LeelaChessZero/lc0/blob/v0.31.2/src/mcts/params.cc#L660-L672). The **Accurate** model is used when `WDLCalibrationElo == 0` (the default) [src:src/mcts/params.cc#L93-L116](https://github.com/LeelaChessZero/lc0/blob/v0.31.2/src/mcts/params.cc#L93-L116); otherwise the **Simplified** Elo-based model runs [src:src/mcts/params.cc#L138-L175](https://github.com/LeelaChessZero/lc0/blob/v0.31.2/src/mcts/params.cc#L138-L175). Both derive `ratio` from a target-vs-reference draw-rate scale and fold contempt into `diff`, clamping contempt to `+/- ContemptMaxValue` (default 420) [src:src/mcts/params.cc#L114-L115](https://github.com/LeelaChessZero/lc0/blob/v0.31.2/src/mcts/params.cc#L114-L115). With the shipped defaults (empty `Contempt`, `WDLDrawRateTarget = 0`) the Accurate model returns `ratio = 1`, `diff = 0`, so WDL passes through unchanged; the rescale is skipped entirely when `ratio == 1` and `diff == 0` [src:src/mcts/search.cc#L2223-L2226](https://github.com/LeelaChessZero/lc0/blob/v0.31.2/src/mcts/search.cc#L2223-L2226).

**Contempt sign by side.** In backup, `diff` is applied with a per-node sign so contempt is asymmetric by side to move: `sign = (root_stm ^ (depth & 1)) ? 1 : -1`, where `root_stm = (ContemptMode == BLACK) == (root side to move is black)` [src:src/mcts/search.cc#L2227-L2234](https://github.com/LeelaChessZero/lc0/blob/v0.31.2/src/mcts/search.cc#L2227-L2234). `ContemptMode = disable` forces `diff = 0` (contempt off) at the call site [src:src/mcts/search.cc#L2230-L2233](https://github.com/LeelaChessZero/lc0/blob/v0.31.2/src/mcts/search.cc#L2230-L2233). For the reported centipawn/WDL eval (not the internal search value), `diff` is additionally scaled by `WDLEvalObjectivity` [src:src/mcts/search.cc#L503-L507](https://github.com/LeelaChessZero/lc0/blob/v0.31.2/src/mcts/search.cc#L503-L507).

**Contempt value resolution.** The scalar contempt (a simulated Elo advantage) is resolved by `GetContempt`: the `Contempt` option is a comma-separated list of `[name=]value` entries whose name is matched against `UCI_Opponent`, falling back to a nameless value or to `UCI_RatingAdv` [src:src/mcts/params.cc#L58-L88](https://github.com/LeelaChessZero/lc0/blob/v0.31.2/src/mcts/params.cc#L58-L88).

### Shipped defaults

Values as registered in `params.cc` [src:src/mcts/params.cc#L558-L573](https://github.com/LeelaChessZero/lc0/blob/v0.31.2/src/mcts/params.cc#L558-L573).

| param | UCI flag | default |
|---|---|---|
| Draw score (white POV) | `DrawScore` | `0.0` |
| Contempt mode | `ContemptMode` | `play` |
| Contempt value | `Contempt` | `""` (empty; falls back to `UCI_RatingAdv`) |
| Contempt cap | `ContemptMaxValue` | `420.0` |
| Calibration Elo | `WDLCalibrationElo` | `0.0` (0 selects the Accurate model) |
| Contempt attenuation | `WDLContemptAttenuation` | `1.0` |
| Max sharpness `s` | `WDLMaxS` | `1.4` |
| Eval objectivity | `WDLEvalObjectivity` | `1.0` |
| Draw-rate target | `WDLDrawRateTarget` | `0.0` (0 = no sharpening) |
| Draw-rate reference | `WDLDrawRateReference` | `0.5` |
| Book-exit bias | `WDLBookExitBias` | `0.65` |

At these defaults the whole transform is inert (`ratio = 1`, `diff = 0`): contempt and WDL rescaling change nothing until `Contempt`/`UCI_RatingAdv`, a nonzero `WDLDrawRateTarget`, or `WDLCalibrationElo` is set.

For the general logistic (Elo-to-win-probability) model this rescaling assumes, see [ext:cpw-pawn-advantage-win-elo](https://www.chessprogramming.org/Pawn_Advantage,_Win_Percentage,_and_Elo).

## Synthesis

### Before WDL rescale: the drawscore era and the road not taken

The mechanism that predated WDL rescale was a scalar draw-score knob applied to the backed-up value. In the founder-era design, mooskagh made the draw score configurable across a fixed range, motivated by human-tournament situations where a draw can be worth as much as a loss<sup>1</sup>. jhorthos7771 put the mechanics plainly, nudging the backed-up value by a constant times the draw probability<sup>2</sup>. Several variants were attempted. tilps_kilm recalled one using a different drawScore constant on odd versus even ply<sup>3</sup>, and another applying a negative drawScore for the opponent<sup>4</sup>. jjjjio implemented the Q/D propagation in a drawscore fork<sup>5</sup> and reported the verdict from testing it<sup>6</sup>.

> <sup>1</sup> “The draw "score" would be configurable from -1 and 1. If draw score is set to -1.0 then yes. It may be milder though, like -0.5.
> But there are surely e.g. situations in human tournaments when draw is equal to loss.” — **mooskagh**, [#dev-public · 2018-04-19](https://discord.com/channels/425419482568196106/425419999096733706/436460607332548619)
>
> <sup>2</sup> “so that is the equivalent of ``Q = Q + aD`` where a is the drawScore parameter” — **jhorthos7771**, [#dev-public · 2019-09-13](https://discord.com/channels/425419482568196106/425419999096733706/622232979145752596)
>
> <sup>3</sup> “there were a few different attempts at this - one of them at least used a different drawScore constant depending on odd or even ply” — **tilps_kilm**, [#dev-public · 2019-09-13](https://discord.com/channels/425419482568196106/425419999096733706/622234337001078814)
>
> <sup>4</sup> “the other was to use negative drawScore for the opponent” — **tilps_kilm**, [#dev-public · 2019-09-13](https://discord.com/channels/425419482568196106/425419999096733706/622241946726957096)
>
> <sup>5</sup> “I implemented the Q, D propagation in: https://github.com/Ttl/lc0/tree/drawscore” — **jjjjio**, [#dev · 2019-01-11](https://discord.com/channels/425419482568196106/438088534755377204/533259361536180224)
>
> <sup>6</sup> “it works, but adjusting drawscore seems to be useless as it just loses more” — **jjjjio**, [#dev · 2019-01-11](https://discord.com/channels/425419482568196106/438088534755377204/533259550132928527)

Alongside the drawscore experiments ran a parallel line of proposals that were never pursued to production. tilps_kilm sketched an early conceptual bridge, noting that given the contempt rule and node count one could carry just Q and D and derive W and L from them<sup>1</sup>. jjosh proposed conditioning the net itself on a draw-score input plane so a single net and pipeline could serve any contempt setting, even a Stockfish-style dynamic strategy<sup>2</sup>; oscardssmith discussed the same 'contempt pane' input approach<sup>3</sup> and doubted that training-time asymmetric contempt without such a plane would make it into a test run<sup>4</sup>. The community named the framing it was importing: exa65536 cast it as the difference between static and dynamic contempt<sup>5</sup>, and cucumber03859 described Stockfish's dynamic contempt, which raises contempt as its eval rises to push harder for a win<sup>6</sup>. As late as 2022, mooskagh was still turning over two-sided settings, reasoning that the opponent's assumed behaviour should make contempt more symmetric if the opponent is expected to play drawishly<sup>7</sup>.

> <sup>1</sup> “I was thinking you could just have Q and D.  Given knowledge of the contempt rule and n, you can derive W and L from those 2” — **tilps_kilm**, [#dev-public · 2018-12-30](https://discord.com/channels/425419482568196106/425419999096733706/528911644672393216)
>
> <sup>2</sup> “Just had a really interesting contempt idea. We obviously cant train a net with 40% score for draws and one for 60% and one for 50% to even get 3 settings of contempt.
> However, we could make a net that has an extra input with draw score that takes one of those values as the input from the training server, and then is scored according to that input in training towards the value head. This way one net and training pipeline could work with any input, without requiring any value head changes. And could even do dynamic contempt strategy like stockfish has where contempt goes up as your eval goes up.” — **jjosh**, [#dev · 2018-08-07](https://discord.com/channels/425419482568196106/438088534755377204/476587598647656487)
>
> <sup>3</sup> “that would give us an all zero contempt pane” — **oscardssmith**, [#dev-public · 2018-11-27](https://discord.com/channels/425419482568196106/425419999096733706/517091469354598431)
>
> <sup>4</sup> “asymmetric training (without a contempt pane) could plausibly end up in test40, but I doubt it” — **oscardssmith**, [#dev-public · 2018-11-27](https://discord.com/channels/425419482568196106/425419999096733706/517095679798149130)
>
> <sup>5</sup> “it's sorta the difference between static and dynamic contempt” — **exa65536**, [#dev-public · 2019-09-14](https://discord.com/channels/425419482568196106/425419999096733706/622513329155473429)
>
> <sup>6</sup> “stockfish has a concept called dynamic contempt, where when its eval is high, it increases contempt to make SF push harder for a win.” — **cucumber03859**, [#dev-public · 2019-09-14](https://discord.com/channels/425419482568196106/425419999096733706/622451748878942230)
>
> <sup>7</sup> “As far as I understand the second number is what "other engine is trying to do", so if we expect opponent to have "drawish settings", it should be more symmetric.” — **mooskagh**, [#variegated-court · 2022-07-27](https://discord.com/channels/425419482568196106/1001823037097783378/1001903267674079252)

### What Contempt actually computes: WDL repricing, not draw avoidance

Contempt as shipped in PR #1791 is a categorically different mechanism from that drawscore knob: it reprices the whole WDL estimate by opponent-inaccuracy expectation, and any suppression of draws is an incidental side effect rather than its goal. naphthalin motivated the change directly against the old approach, whose drawscore basis ignores the Elo difference in the training-game WDL<sup>1</sup>. He located the recurring misreading in the intuition contempt inherits from traditional draw-avoidance, and pushed back on it, arguing the mechanism does more than that intuition supposes<sup>2</sup>. Its stated purpose is to give search a more realistic expected value to optimize<sup>3</sup>. Mechanically he described the adjustment as roughly a centipawn eval plus a contempt-times-sharpness term, which will not pick clearly worse moves except at very high Contempt<sup>4</sup>.

> <sup>1</sup> “The current contempt implementation is based on drawscore, which works to some extent but is ultimately flawed because the WDL distribution (especially the draw rate) coming from training games doesn't take the Elo difference into account, and ultimately the stronger side is avoiding not only short draws, but also positions Leela can likely hold against herself.” — **naphthalin**, [PR #1791](https://github.com/LeelaChessZero/lc0/pull/1791)
>
> <sup>2</sup> “I certainly see how that makes sense from a certain intuitive understanding of what contempt does. However, I am under the impression that this intuitive understanding has certain shortcomings, and is more based on the intuitive of traditional 'draw avoidance' contempt than on the actual implementation.” — **naphthalin**, [#test-discuss · 2024-01-21](https://discord.com/channels/425419482568196106/539960268982059008/1198773122816544880)
>
> <sup>3</sup> “The whole purpose of the 'contempt' implementation is that it offers the search a more realistic WDL and therefore a more realistic expected value to optimize for.” — **naphthalin**, [#test-discuss · 2024-01-21](https://discord.com/channels/425419482568196106/539960268982059008/1198775050942296125)
>
> <sup>4</sup> “no; it adjusts the WDL for each position based on some mathematical model which is basically equivalent to `centipawn eval + contempt * complexity` where complexity means positional sharpness. It will never pick clearly worse moves unless with very high Contempt, and it won't pick worse moves if they don't increase the complexity/sharpness of the position.” — **naphthalin**, [#variegated-court · 2024-09-03](https://discord.com/channels/425419482568196106/1001823037097783378/1280451486530404436)

### Mechanism internals: the (eval, uncertainty) reparametrization and its knobs

In a 2025 restatement, naphthalin recast the rescale as a reparametrization from the WDL to an `(eval, uncertainty)` pair, while noting that the uncertainty one would really want, in `eval` itself, is not extractable from training data<sup>1</sup>. The practical knobs each tune a different piece of that reparametrization. `WDLContemptAttenuation` scales the raw Elo-gap difference down to a more conservative value<sup>2</sup>, and `WDLCalibrationElo` has a broad performance maximum rather than a sharp optimum<sup>3</sup>. Its scope was a live question: masterkni5 assumed `WDLCalibrationElo` only matters when contempt is also in use<sup>4</sup>, and naphthalin probed what the parameter actually represents, resisting the intuition that it simply predicts no-temp (zero-temperature, i.e. undiluted by exploration noise) training-game WDL and pointing out that net size and calibration Elo are not interchangeable<sup>5</sup>.

> <sup>1</sup> “what the WDL Rescale/Contempt implementation does is taking the WDL, and translating it into a `(eval, uncertainty)` pair, reflecting the expected uncertainty (under training conditions). The one we'd really be interested in is the uncertainty in `eval` itself, but I don't see how we could extract it from training data.” — **naphthalin**, [#dev · 2025-04-07](https://discord.com/channels/425419482568196106/438088534755377204/1358818601880129668)
>
> <sup>2</sup> “that's basically what `WDLContemptAttenuation` is supposed to do: take the difference, and scale it down a bit to get a conservative value.” — **naphthalin**, [#test-discuss · 2023-06-03](https://discord.com/channels/425419482568196106/539960268982059008/1114627522265624636)
>
> <sup>3</sup> “the exact number again isn't as important, as it is somehow relative to the WDLCalibrationElo used together with it, and we have seen from tunes that there is a relatively broad performance maximum for calibration Elo” — **naphthalin**, [#test-discuss · 2023-12-11](https://discord.com/channels/425419482568196106/539960268982059008/1183763722607525948)
>
> <sup>4</sup> “i assume WDLCalibrationElo only matters if you're using contempt with it” — **masterkni5**, [#test-discuss · 2023-04-25](https://discord.com/channels/425419482568196106/539960268982059008/1100494146160054283)
>
> <sup>5</sup> “2.) "WDLCalibrationElo tries to get a node to predict the WDL of no temp training games".
> I'm not even exactly sure I understood where that intuition of yours come from. Obviously, the different size nets have vastly 800 node playing strength, but not because their training games are more precise, but because they're better at capturing nuances from the training data. Especially in the case where we have big nets being trained on smaller net's training data, I'm not sure what the "correct" Elo even would be in that case -- the no temp Elo of the smaller RL net, or the hypothetical no temp Elo of the bigger SL net?” — **naphthalin**, [#test-discuss · 2023-04-28](https://discord.com/channels/425419482568196106/539960268982059008/1101626106462871594)

Miscalibration of a related knob can badly distort the effective contempt strength. Checking T79 (a large lc0 training run) locally, naphthalin found the contempt effect had been running at roughly three times its intended strength until the correct `WDLDrawRateReference` and `WDLCalibrationElo` were supplied<sup>1</sup>. The knobs were paired in match-testing configs. glbchess laid out a positive-contempt config with `Contempt=70` and `ContemptMode=play`<sup>2</sup> and a full negative-contempt set combining `Contempt=-120`, `WDLDrawRateReference=0.47`, and `WDLCalibrationElo=3200`<sup>3</sup>. Rolling the system into other branches produced its own friction: danielmonroe flagged that a DAG-update branch — DAG being lc0's in-progress directed-acyclic-graph search-tree rework — lacking the default-contempt-to-0 patch required setting `contempt=0` explicitly<sup>4</sup>.

> <sup>1</sup> “FWIW, I checked T79 locally. `WDLDrawRateReference` should be 0.47; and with using `WDLCalibrationElo: 3200` and `go nodes 5000` in the startpos.
>
> With 0 contempt, I get a startpos eval of +0.26
> With 70 contempt (your test, so other settings missing), I get +1.15
> With 70 contempt and the two added settings, I get +0.59
>
> Which means that the contempt effect was basically 3x what it is supposed to be” — **naphthalin**, [#test-discuss · 2023-12-11](https://discord.com/channels/425419482568196106/539960268982059008/1183758033608769619)
>
> <sup>2</sup> “I want to try this with Chad's book (see above for match parameters, latest lines in the table):
> ```json
> {
>     "name": "Contempt",
>     "value": "70"
> },
> {
>     "name": "ContemptMode",
>     "value": "play"
> },
> {
>     "name":” — **glbchess**, [#test-discuss · 2023-12-09](https://discord.com/channels/425419482568196106/539960268982059008/1183175615180967966)
>
> <sup>3</sup> “Contempt=-120, ContemptMode=play, WDLContemptAttenuation=1, WDLEvalObjectivity=0, WDLDrawRateReference=0.47, ScoreType=WDL_mu, WDLCalibrationElo=3200” — **glbchess**, [#test-discuss · 2024-01-23](https://discord.com/channels/425419482568196106/539960268982059008/1199394226425827469)
>
> <sup>4</sup> “this branch doesn't have a patch in dag-update which sets contempt to 0 by default (if I understand correctly contempt cannot be empty). Try setting contempt=0” — **danielmonroe**, [#test-discuss · 2023-07-23](https://discord.com/channels/425419482568196106/539960268982059008/1132745905121009747)

### The Elo tradeoff, and why balanced openings are where it shines

Contempt trades idealized game-pair Elo — the Elo computed from paired games with reversed colors on the same opening, used in engine testing to cancel opening-specific variance — for a better real expected score, and ordinary balanced openings are exactly where that trade pays off. naphthalin's reading is that contempt improves the expected score, and thus the performance Elo, while he would be very surprised to see any implementation gain idealized game-pair Elo<sup>1</sup>. He described watching it work in a match<sup>2</sup>. The near-zero-benefit case is narrow, not the general balanced-opening condition: he expected only a very small positive effect, if any, with perfect UHO (Unbalanced/"Unfair" Human Openings) openings<sup>3</sup>, explaining that with perfect +1.00 exits the individual results are independent, so any expected-score gain would also be a game-pair-ratio gain<sup>4</sup>. Real balanced openings are not perfect, fully independent +1.00 exits, so — unlike naphthalin's idealized zero-benefit limit — they retain enough asymmetry for a better-informed WDL estimate to bias play toward a higher expected score.

> <sup>1</sup> “that's the interesting part though -- I would be extremely surprised if there is any contempt implementation which gains idealized game pair Elo. My interpretation of what 'contempt' is supposed to do is to simply improve the expected score, and thus the performance Elo. Ideally, this doesn't happen at the cost of game pair ratio, while realistically it probably does.” — **naphthalin**, [#test-discuss · 2023-12-13](https://discord.com/channels/425419482568196106/539960268982059008/1184651125538955274)
>
> <sup>2</sup> “nice to see (imperfect) contempt in action: sacrificing game pair ratio for a better expected score” — **naphthalin**, [#test-discuss · 2024-01-23](https://discord.com/channels/425419482568196106/539960268982059008/1199284653429899335)
>
> <sup>3</sup> “while it isn't 100% clear mathematically, I expect that contempt only has a very small positive effect with perfect UHO openings, if any at all” — **naphthalin**, [#test-discuss · 2024-01-23](https://discord.com/channels/425419482568196106/539960268982059008/1199395928570871918)
>
> <sup>4</sup> “I think it can be explained along the lines that contempt makes Leela objectively a bit weaker (as judged by the pair ratio Elo) but improves expected score, but if the openings are perfect +1.00 exits, it can't improve the expected score because individual results are independent and improving the expected score would also mean improve the game pair ratio.” — **naphthalin**, [#test-discuss · 2024-01-24](https://discord.com/channels/425419482568196106/539960268982059008/1199668510683570176)

### Where the symmetric model breaks: the formula at large Elo gaps

The contempt-versus-Elo-difference formula's symmetry assumption breaks down at large Elo gaps. In 2026 naphthalin flagged this as active work, saying he was looking into better modeling of Contempt at high Elo differences because the formula is currently a bit too symmetric in some regards, applying otherwise mainly in very asymmetric positions such as one side answering a check with the wrong move<sup>1</sup>. Community testing had reached the same shape two years earlier: glbchess judged the quadratic fit inappropriate at that scale, argued the response curve is not symmetric, and estimated the optimum around -90<sup>2</sup>. The empirical asymmetric-curve finding thus anticipated the model author's own later admission of the same limitation.

> <sup>1</sup> “that's actually something I'm currently looking into for better modeling Contempt at high Elo differences (because the formula right now is a bit too symmetric in some regards), but outside that it only applies in very asymmetric positions I think (like, one side responding with the wrong move out of check, or the other side randomly stopping the perpetual check)” — **naphthalin**, [#dev-public · 2026-01-19](https://discord.com/channels/425419482568196106/425419999096733706/1462853417830580306)
>
> <sup>2</sup> “I think that the quadratic fit is inappropriate at this scale and that the shape of the curve is not symmetric. I also suppose that the optimum is around -90.” — **glbchess**, [#test-discuss · 2024-04-12](https://discord.com/channels/425419482568196106/539960268982059008/1228497301404778569)

### Contempt's footprint elsewhere in search: PUCT averaging, fortresses, and cpuct/FPU coupling

Because [[PUCT|puct-formula]] backs up a raw average rather than best-Q, any non-optimal exploration, contempt's asymmetric WDL bias included, skews the reported expected score. naphthalin stated the general form: under PUCT with raw averaging, any non-best exploration strategy biases the expected score<sup>1</sup>. The community had probed the same averaging dynamic long before, from other angles. hace_x framed the value-averaging oscillation between winning lines as a random walk, a 'drunkard's walk'<sup>2</sup>. tilps_kilm pushed the harder methodological question of whether raw-averaging the value head across recent and best moves is even the right target compared with a 'best Q' weighted over the best move's subtree<sup>3</sup>. Fortresses are a related mis-judgment case: tilps_kilm attributed fortress mishandling not to the net being unable to evaluate them but to its inbuilt level of contempt baked in by training temperature<sup>4</sup>, and j.h.ellis's earlier framing of a fortress scored incorrectly as a win captured the training-data pathology that motivates a calibrated model at all<sup>5</sup>. It is also why contempt keeps being flagged as a reason to retune cpuct/FPU: naphthalin listed contempt through imprecise play among the factors that would justify changing cpuct in the tree<sup>6</sup> and separately suggested that with contempt one may also need to decrease [[fpu-value|fpu]]<sup>7</sup>, while kiudee had asked whether contempt would impact nps by interacting with cpuct/fpu/pst<sup>8</sup>.

> <sup>1</sup> “for match play, WDL Rescale/Contempt effectively does that. However, keep in mind that with PUCT + raw averaging, any "non-best" exploration strategy biases the expected score.” — **naphthalin**, [#dev-public · 2026-02-12](https://discord.com/channels/425419482568196106/425419999096733706/1471587659599056947)
>
> <sup>2</sup> “can the averaging issue be simply explained as follows: Lc0 sees different wins in its search-tree. A mate somewhere in a leaf, a terminal TB position in another branch, causing lc0 to move from one winning strategy, for example the mate, to another (the winning TB position) and back to the mate-line. 
> This way, winning the game is as a real random walk also known as "the Drunkard's Walk'.” — **hace_x**, [#dev · 2019-07-14](https://discord.com/channels/425419482568196106/438088534755377204/600015860798849025)
>
> <sup>3</sup> “Why would averaging the raw value head output across previous 5 moves and 5 best moves from current position - be better than 'best Q' - the weighted average over all the nodes searched of the best move.” — **tilps_kilm**, [#publications-discuss · 2022-07-08](https://discord.com/channels/425419482568196106/456135840012173313/994941155571675256)
>
> <sup>4</sup> “the problem with fortresses isn't that the net can't look at them and decide if they are winning or not - its just its imbuilt level of contempt based on the training temperature.” — **tilps_kilm**, [#dev · 2020-04-14](https://discord.com/channels/425419482568196106/438088534755377204/699608645431722014)
>
> <sup>5</sup> “let's say you have a fortress... which you score incorrectly as a win.... half the games are adjudicated as wins, half are played out to the draw.... what does the network learn there?” — **j.h.ellis**, [#dev-public · 2018-04-19](https://discord.com/channels/425419482568196106/425419999096733706/436636889504546816)
>
> <sup>6</sup> “as cpuct and fpu in the tree have the function of exploring relevant moves to give reasonable evals, anything which influences this (e.g. sharper policies through training or pst, a less experienced net where values are still closer, contempt through imprecise play) would justify changing cpuct in the tree” — **naphthalin**, [#dev-public · 2020-07-12](https://discord.com/channels/425419482568196106/425419999096733706/731832240807346229)
>
> <sup>7</sup> “it could well be that with contempt, we also need to decrease fpu-value” — **naphthalin**, [#variegated-court · 2022-07-29](https://discord.com/channels/425419482568196106/1001823037097783378/1002565261259452487)
>
> <sup>8</sup> “Are we expecting contempt to impact nps due to interacting with cpuct/fpu/pst?” — **kiudee**, [#test-discuss · 2021-02-15](https://discord.com/channels/425419482568196106/539960268982059008/810781436441002014)

### Twofold-draw scoring and the road not taken: a no-progress heuristic

PR #1375's twofold-draw scoring shipped as the theoretically sound fix for perpetual-check pathologies. naphthalin described it as doing mainly two and a half things: solving certain perpetual checks such as the 'rabid rook perpetual', and using nodes more efficiently when a two-fold repetition is available<sup>1</sup>, and the PR body framed it as the theoretically sound implementation that avoids delusional evals<sup>2</sup>. Since 2025 he has consistently argued the real future direction is generalizing it rather than blunt-forcing draws<sup>3</sup>. He is explicit about the alternative he rejects, a blunt dampening of Q, preferring instead to extend the twofold-repetition-draw logic so a slower path to the same position counts as playing into a draw<sup>4</sup>. The threads remain live in practice: sauce1337 tied repetition-avoidance behaviour back to drawscore/contempt settings, noting default contempt often does not even activate from a drawn position<sup>5</sup>, and menkib_84631's in-progress `dag_repetition_rework` branch carries a self-noted possible over-drawish failure mode from twofold repetitions<sup>6</sup>.

> <sup>1</sup> “twofold draws does mainly two and a half things: - solving certain types of perpetual checks, most famously the 'rabid rook perpetual' type - more efficient node use whenever there is the option to go for a two-fold repetition first (+ therefore better usage of our smartpruning, as we don't have 2 moves which are nearly identical because they lead to the same position with/without a repetition first)” — **naphthalin**, [#test-discuss · 2020-08-28](https://discord.com/channels/425419482568196106/539960268982059008/748884682854236210)
>
> <sup>2</sup> “score twofold repetitions when their first repetition is at root or in the tree, but not when it happened in history. This is the theoretically sound implementation, avoiding delusional evals, making this the preferred implementation.” — **naphthalin**, [PR #1375](https://github.com/LeelaChessZero/lc0/pull/1375)
>
> <sup>3</sup> “the real benefit of fixing the repetition draw detection would be to extend it to a more general 'no progress' detection” — **naphthalin**, [#dev-public · 2025-08-27](https://discord.com/channels/425419482568196106/425419999096733706/1410386451992023171)
>
> <sup>4</sup> “but I believe ultimately this has to be addressed in search, through a 'no-progress' heuristic. I'm personally skeptical about a blunt dampening of Q, and would much prefer to see a 'if a position can be reached faster, reaching it slower can likely be treated as a repetition draw' implementation at some point.” — **naphthalin**, [#dev-public · 2025-10-23](https://discord.com/channels/425419482568196106/425419999096733706/1430882203067355218)
>
> <sup>5</sup> “I don't see how it could possibly avoid early repetition. even by default it doesn't usually affect search until one side is about to win (meaning it doesn't even activate from a drawn position). If you want to avoid draws you should change drawscore or contempt or something.” — **sauce1337**, [#odds-bots · 2026-01-26](https://discord.com/channels/425419482568196106/1393640639274422352/1465535065361612851)
>
> <sup>6</sup> “I made a branch `dag_repetition_rework` that is a draft idea for repetition handling. I have no idea if it has any issues. A possible problem would be making some branches too drawish because of twofold repetitions.” — **menkib_84631**, [#dev-public · 2025-09-24](https://discord.com/channels/425419482568196106/425419999096733706/1420522964994101361)

### Search contempt: a distinct sibling mechanism

Positional WDL Contempt and (tactical) search Contempt are structurally separate mechanisms. naphthalin drew the distinction directly: positional WDL Contempt affects the eval and is already priced in wherever evals are used, whereas the tactical search Contempt rests on asymmetric exploration strategies defined on top of the 'optimal' exploration strategy<sup>1</sup>. He expected search contempt with a regular Leela net to already work, given how close Leela's policy head is to human preferences<sup>2</sup>, and pointed to his own experimental branch usable for analysis, though still fixed on which side is assumed stronger<sup>3</sup>.

> <sup>1</sup> “(positional) WDL Contempt directly affects the eval, so is already priced in with any approach working with evals; it's just a bit more relevant how to overcome the policy bias than usual. Other forms of contempt like the (tactical) search Contempt are based on asymmetric exploration strategies, so they need to be defined on top of the 'optimal' exploration strategy anyway.” — **naphthalin**, [#dev-public · 2026-01-19](https://discord.com/channels/425419482568196106/425419999096733706/1462845178967621861)
>
> <sup>2</sup> “I think search contempt with a regular Leela net should already work, given how similar Leela's policy head is to human preferences” — **naphthalin**, [#variegated-court · 2025-03-27](https://discord.com/channels/425419482568196106/1001823037097783378/1354784066943320207)
>
> <sup>3</sup> “<https://github.com/Naphthalin/lc0/tree/search-contempt> this is a branch which can be used for analysis as well, though it is still fixed which side is assumed to be stronger and which is limited” — **naphthalin**, [#publications-discuss · 2025-04-12](https://discord.com/channels/425419482568196106/456135840012173313/1360724339988889842)

### Productized extremes: piece-odds bots and where Contempt stops combining

naphthalin's assessment splits into two distinct threads rather than a single reversal. On a regular Lc0 net combined with Contempt to emulate piece odds, his position has been consistent: in the PR #1791 body he reported that with appropriate contempt settings the net's play at moderate piece odds was surprisingly consistent, manually tested at knight odds against volunteers rated 1700 to 2700<sup>1</sup>, and as late as 2026 he still recommends "using a regular Leela net with moderate to extreme Contempt" to get most of the benefit without the downsides<sup>6</sup>. What did change is his confidence in the separately fine-tuned "odds nets" behind the productized bot family: PR #2079 already flagged that the color-to-move input plane still lets the net think white is the stronger player<sup>2</sup>, and by 2025 he was 90% confident those odds nets would not work with Contempt in a meaningful way, and 99% confident they do not work well near the starting position<sup>3</sup>, adding that their full strength is only reached through additional features not in regular Lc0, such as search contempt, and that their suggestions are abysmal and erratic in regular openings because of how the fine-tuning works<sup>4</sup> — a skepticism about a distinct, later mechanism, not a walk-back of the earlier PR #1791 finding. He judged Leela piece-odds recommendations even less indicative of real human play than Stockfish's<sup>5</sup>.

> <sup>1</sup> “However, despite the fact that Lc0 in training only ever trains against herself, when using appropriate contempt settings with this PR, her play at moderate piece odds is surprisingly consistent. I manually tested knight odds (both colors) and a few other combinations with several volunteers rated between 1700 and 2700 in rapid on lichess with a recent T80 network...” — **naphthalin**, [PR #1791](https://github.com/LeelaChessZero/lc0/pull/1791)
>
> <sup>2</sup> “this asymmetry will make use of the color to move input plane... the NN still thinks white is the stronger player” — **naphthalin**, [PR #2079](https://github.com/LeelaChessZero/lc0/pull/2079)
>
> <sup>3</sup> “I'm 90% confident that the odds nets won't work with Contempt in a meaningful way, and 99% that they don't work well near the starting position.” — **naphthalin**, [#odds-bots · 2025-10-01](https://discord.com/channels/425419482568196106/1393640639274422352/1422863405815037972)
>
> <sup>4</sup> “it's also worth noting - that the 'full strength' is only achieved through additional features which aren't included in regular Lc0, like search contempt, - and that the performance & suggestions will be abysmal and erratic in regular openings because of the way the fine-tuning of the odds nets works” — **naphthalin**, [#odds-bots · 2025-12-22](https://discord.com/channels/425419482568196106/1393640639274422352/1452788670649339924)
>
> <sup>5</sup> “philosophically I'd say getting recommendations from Leela piece odds is even worse than getting recommendations from SF; neither will give an indicator to actual human games might actually go from there.” — **naphthalin**, [#odds-bots · 2026-02-05](https://discord.com/channels/425419482568196106/1393640639274422352/1469011326465736767)
>
> <sup>6</sup> “I personally think that using a regular Leela net with moderate to extreme Contempt gets you most of the benefits without the downsides.” — **naphthalin**, [#odds-bots · 2026-02-05](https://discord.com/channels/425419482568196106/1393640639274422352/1469011654212718593)

The productized odds-bot family nonetheless demonstrates extreme effective strength. naphthalin recommended the three-member Leela piece-odds bot family on lichess<sup>1</sup> and reported the knight-odds bot reaching over 2500 FIDE performance at rapid, likely infeasible for any human<sup>2</sup>; mooskagh asked for a single lichess-team link across the knight, queen, and piece-odds accounts<sup>3</sup>, and rr2596 independently observed the knight-odds bot scoring 95% against an average opponent near 2523, a 3000+ performance<sup>4</sup>. Even that has practical limits: hissha_71559 noted that although Leela loves the King's Gambit when giving odds, it is not very good when the opponent has prepared with an engine<sup>5</sup>.

> <sup>1</sup> “I personally like it (in fact, a lot) and would love to see it become more relevant again. For now, depending on your rating, I can recommend the 3 members of the Leela piece odds bot family on lichess” — **naphthalin**, [#publications-discuss · 2024-02-05](https://discord.com/channels/425419482568196106/456135840012173313/1204142787356795001)
>
> <sup>2</sup> “Meanwhile, with the lichess knight odds bot, we're looking at >2500 FIDE performance at rapid TC, which is likely infeasible for any human player” — **naphthalin**, [#publications-discuss · 2024-02-05](https://discord.com/channels/425419482568196106/456135840012173313/1204144364079554590)
>
> <sup>3</sup> “Is there a "lichess team" for the odds bot? In order to have one link instead of four: https://lichess.org/@/LeelaKnightOdds https://lichess.org/@/LeelaQueenOdds https://lichess.org/@/LeelaPieceOdds” — **mooskagh**, [#variegated-court · 2025-02-28](https://discord.com/channels/425419482568196106/1001823037097783378/1345031851773005824)
>
> <sup>4</sup> “Today I looked Leela knight odds lichess bot. In bullet games it has 95 percent score against average lichess elo of 2523.  More than 3000 elo performance with knight odds” — **rr2596**, [#test-discuss · 2024-03-08](https://discord.com/channels/425419482568196106/539960268982059008/1215649986726076496)
>
> <sup>5</sup> “Although Leela loves to play the King's Gambit when giving odds, it isn't very good when the opponent has prepared with an engine.” — **hissha_71559**, [#general · 2025-05-29](https://discord.com/channels/1358887954109698360/1358887955585962307/1377777745177739315)

### Live and dynamic calibration: kibitzing recipes, ContemptMode, and integration friction

Beyond static match settings, naphthalin sketched a live recipe feeding real-time rating and time-control estimates into the calibration per move. He gave a concrete `setoption` sequence keying `WDLCalibrationElo` and `Contempt` to per-move Elo estimates before each `go`<sup>1</sup>, with a time-control adjustment adding `50 * log2(seconds_per_move / 10)` to each player's Elo since the model is accurate around ten seconds per move<sup>2</sup>. `ContemptMode` separates analysis-safe draw-rate calibration from play-mode bias: he observed contempt being set to 0 under `ContemptMode: play` for analysis while the draw-rate adjustment still applied<sup>3</sup>. Making search contempt itself respect that separation took a 2025 fix, where he changed a contributor's branch so its search contempt also follows the set `ContemptMode`<sup>4</sup>. The surface still produces occasional integration confusion: as recently as December 2025 he flagged a puzzling `setoption` sequence assigning nonsensical `Contempt`/`ContemptMode` values<sup>5</sup>.

> <sup>1</sup> “I wouldn't write it off though to use Lc0 with variable Contempt, by doing the calculation only up until the `x_elo += 50 * np.log2(x_seconds_per_move / 10)`, and then send
> ```
> setoption name ClearTree value true
> setoption name WDLCalibrationElo value {white_elo}
> setoption name Contempt value {white_elo - black_elo}```
> before the next `go`” — **naphthalin**, [#variegated-court · 2024-10-30](https://discord.com/channels/425419482568196106/1001823037097783378/1301131116991746060)
>
> <sup>2</sup> “The time control adjustment: The Elo model seems to be accurate at 10" per move, so with an estimated 50 Elo gain from doubling thinking time, we simply adjust the Elo for each player with `50 * log2(seconds_per_move / 10)`” — **naphthalin**, [#variegated-court · 2024-11-10](https://discord.com/channels/425419482568196106/1001823037097783378/1305169215682117683)
>
> <sup>3</sup> “Contempt was automatically set to 0 because of `"ContemptMode": "play"` not being suitable for analysis while the draw rate adjustment was still applied correctly.” — **naphthalin**, [#variegated-court · 2024-11-10](https://discord.com/channels/425419482568196106/1001823037097783378/1305176100199993376)
>
> <sup>4</sup> “your branch applies WDL Contempt without breaking it. What I changed was that your search contempt also follows the set `ContemptMode`” — **naphthalin**, [#publications-discuss · 2025-04-12](https://discord.com/channels/425419482568196106/456135840012173313/1360728304575057971)
>
> <sup>5</sup> “```
> setoption name Contempt value 3715
> ucinewgame
> setoption name ContemptMode value 47
> ```
> what?” — **naphthalin**, [#dev-public · 2025-12-25](https://discord.com/channels/425419482568196106/425419999096733706/1453707196184526902)

## Disagreements

### D1 — Is Contempt a successor to draw-avoidance, or a categorically different repricing? · status: resolved(evidence)

**Crux:** the community's intuitive reading (reinforced by the drawscore approach's demonstrated failure) treats Contempt as a draw-avoidance mechanism; naphthalin holds it is a categorically different repricing where draw suppression is only incidental.

The intuitive/drawscore-failure side:<sup>1</sup><sup>2</sup>

> <sup>1</sup> “it works, but adjusting drawscore seems to be useless as it just loses more” — **jjjjio**, [#dev · 2019-01-11](https://discord.com/channels/425419482568196106/438088534755377204/533259550132928527)
>
> <sup>2</sup> “The current contempt implementation is based on drawscore, which works to some extent but is ultimately flawed because the WDL distribution (especially the draw rate) coming from training games doesn't take the Elo difference into account” — **naphthalin**, [PR #1791](https://github.com/LeelaChessZero/lc0/pull/1791)

naphthalin's repricing account, which settles the mechanism:<sup>1</sup><sup>2</sup><sup>3</sup>

> <sup>1</sup> “I am under the impression that this intuitive understanding has certain shortcomings, and is more based on the intuitive of traditional 'draw avoidance' contempt than on the actual implementation.” — **naphthalin**, [#test-discuss · 2024-01-21](https://discord.com/channels/425419482568196106/539960268982059008/1198773122816544880)
>
> <sup>2</sup> “The whole purpose of the 'contempt' implementation is that it offers the search a more realistic WDL and therefore a more realistic expected value to optimize for.” — **naphthalin**, [#test-discuss · 2024-01-21](https://discord.com/channels/425419482568196106/539960268982059008/1198775050942296125)
>
> <sup>3</sup> “Which isn't the case though; Contempt for Leela does more than just refuse repetitions.” — **naphthalin**, [#test-discuss · 2024-09-15](https://discord.com/channels/425419482568196106/539960268982059008/1284754353227305062)

### D2 — Does the expected-score gain vanish in perfect balanced openings? · status: resolved(evidence)

**Crux:** whether Contempt's expected-score gain costs objective game-pair strength, and whether that trade actually eliminates the benefit in balanced openings, or (as refined) only in the idealized perfect-UHO limit while ordinary balanced openings still gain.

The tradeoff and the idealized zero-benefit limit:<sup>1</sup><sup>2</sup>

> <sup>1</sup> “I would be extremely surprised if there is any contempt implementation which gains idealized game pair Elo.” — **naphthalin**, [#test-discuss · 2023-12-13](https://discord.com/channels/425419482568196106/539960268982059008/1184651125538955274)
>
> <sup>2</sup> “contempt makes Leela objectively a bit weaker (as judged by the pair ratio Elo) but improves expected score” — **naphthalin**, [#test-discuss · 2024-01-24](https://discord.com/channels/425419482568196106/539960268982059008/1199668510683570176)

The refinement, real gain in ordinary balanced openings with only the perfect-UHO case excepted:<sup>1</sup><sup>2</sup>

> <sup>1</sup> “nice to see (imperfect) contempt in action: sacrificing game pair ratio for a better expected score” — **naphthalin**, [#test-discuss · 2024-01-23](https://discord.com/channels/425419482568196106/539960268982059008/1199284653429899335)
>
> <sup>2</sup> “while it isn't 100% clear mathematically, I expect that contempt only has a very small positive effect with perfect UHO openings, if any at all” — **naphthalin**, [#test-discuss · 2024-01-23](https://discord.com/channels/425419482568196106/539960268982059008/1199395928570871918)

### D3 — Is the contempt-vs-Elo formula's symmetry valid at large Elo gaps? · status: open

**Crux:** whether the formula's symmetry assumption holds at large Elo differences, or whether the real response curve is asymmetric, an empirical finding that predates the author's own admission by two years.

Community empirical finding of asymmetry:<sup>1</sup>

> <sup>1</sup> “I think that the quadratic fit is inappropriate at this scale and that the shape of the curve is not symmetric.” — **glbchess**, [#test-discuss · 2024-04-12](https://discord.com/channels/425419482568196106/539960268982059008/1228497301404778569)

The author's later admission of the same limitation, still under active work:<sup>1</sup>

> <sup>1</sup> “that's actually something I'm currently looking into for better modeling Contempt at high Elo differences (because the formula right now is a bit too symmetric in some regards)” — **naphthalin**, [#dev-public · 2026-01-19](https://discord.com/channels/425419482568196106/425419999096733706/1462853417830580306)

### D4 — Is PUCT's raw-averaged value backup even the right target? · status: held

**Crux:** whether PUCT's raw-averaged value backup, the mechanism contempt's asymmetric bias exploits and distorts, is the correct backup target, or whether 'best Q' should be used instead.

The raw-averaging pathology, as contempt exploits it and as an earlier drunkard's-walk framing:<sup>1</sup><sup>2</sup>

> <sup>1</sup> “keep in mind that with PUCT + raw averaging, any "non-best" exploration strategy biases the expected score.” — **naphthalin**, [#dev-public · 2026-02-12](https://discord.com/channels/425419482568196106/425419999096733706/1471587659599056947)
>
> <sup>2</sup> “This way, winning the game is as a real random walk also known as "the Drunkard's Walk'.” — **hace_x**, [#dev · 2019-07-14](https://discord.com/channels/425419482568196106/438088534755377204/600015860798849025)

tilps_kilm's pushback questioning raw averaging versus best Q:<sup>1</sup>

> <sup>1</sup> “Why would averaging the raw value head output across previous 5 moves and 5 best moves from current position - be better than 'best Q' - the weighted average over all the nodes searched of the best move.” — **tilps_kilm**, [#publications-discuss · 2022-07-08](https://discord.com/channels/425419482568196106/456135840012173313/994941155571675256)

### D5 — Blunt Q-dampening or a generalized no-progress heuristic? · status: open

**Crux:** whether repetition/no-progress handling should be a blunt dampening of Q or naphthalin's preferred generalization of twofold-draw logic into a no-progress heuristic, with the in-progress DAG-native rework's over-drawish failure mode bearing on the case.

naphthalin's preferred no-progress direction, against blunt Q-dampening:<sup>1</sup><sup>2</sup><sup>3</sup>

> <sup>1</sup> “the real benefit of fixing the repetition draw detection would be to extend it to a more general 'no progress' detection” — **naphthalin**, [#dev-public · 2025-08-27](https://discord.com/channels/425419482568196106/425419999096733706/1410386451992023171)
>
> <sup>2</sup> “I'm personally skeptical about a blunt dampening of Q, and would much prefer to see a 'if a position can be reached faster, reaching it slower can likely be treated as a repetition draw' implementation at some point.” — **naphthalin**, [#dev-public · 2025-10-23](https://discord.com/channels/425419482568196106/425419999096733706/1430882203067355218)
>
> <sup>3</sup> “I'd much prefer an extension of the twofold repetition draw logic, where a slower path to the same position can likely be treated as if playing into a draw, even though the actual position itself isn't a draw.” — **naphthalin**, [#dev-public · 2026-01-13](https://discord.com/channels/425419482568196106/425419999096733706/1460681004271403058)

The DAG-native rework and its known over-drawish issue:<sup>1</sup>

> <sup>1</sup> “A possible problem would be making some branches too drawish because of twofold repetitions.” — **menkib_84631**, [#dev-public · 2025-09-24](https://discord.com/channels/425419482568196106/425419999096733706/1420522964994101361)

## Related

[[puct-formula]] · [[fpu]] · [[value-uncertainty]] · [[backup-operators]] · [[tuning-methodology]] · [[papers]] · [[index|Home]]
