# Rating and Standings Approaches for 3–7 Player Games

Research note for GitHub issue #5 — *Research: rating and standings approaches for 3-7 player games*.

**Question:** What are the credible ways to rank players in a small, recurring group of friends playing a
3–7 player game (Contract Whist / "Oh Hell"), where Elo does not directly apply?

**Constraints that shape the answer:**

- **N-way results, not pairwise.** A game produces a full ordering (and a full score vector) over 3–7
  players simultaneously. Elo is defined for two-player zero-sum games
  ([Glicko/Elo background](https://en.wikipedia.org/wiki/Glicko_rating_system)).
- **Closed group, no matchmaking.** The leaderboard is per-group. There is no ladder to defend, no
  smurfing, no need for a globally comparable number, and no matchmaking consumer of the rating.
- **Tens of games, not thousands.** Convergence behaviour at n ≈ 10–100 games is the binding constraint.
- **High card luck.** Oh Hell is explicitly a game of both skill and chance: the deal is random, and the
  scoring rewards hitting an exact bid ([Oh Hell rules, pagat.com](https://www.pagat.com/exact/ohhell.html);
  [Wikipedia: Oh hell](https://en.wikipedia.org/wiki/Oh_hell)).

**Status:** this is a survey. It deliberately does **not** pick a winner — that is a later decision ticket.

---

## 1. Multiplayer rating systems

### 1.1 TrueSkill (Microsoft Research)

**How it handles N-way results.** TrueSkill models each player's skill as a Gaussian with mean μ and
uncertainty σ, and performs Bayesian inference (expectation propagation over a factor graph) on the
*final standings* of a match. Microsoft states plainly: "the TrueSkill ranking system only uses the final
standings of all teams in a match." A free-for-all is modelled as N teams of one, so a 3–7 player table is
a first-class case, not a hack
([Microsoft Research: TrueSkill Ranking System](https://www.microsoft.com/en-us/research/project/trueskill-ranking-system/)).

**Data needed to converge.** Microsoft publishes a convergence table on that same page:

| Game mode | Games per player to converge |
|---|---|
| 16-player free-for-all | 3 |
| 8-player free-for-all | 3 |
| 4-player free-for-all | 5 |
| 2-player free-for-all | 12 |

with the caveat that "the actual number of games needed per gamer can be up to three times higher
depending on several factors such as the variation of the performance per game, the availability of
well-matched opponents, [and] the chance of a draw"
([source](https://www.microsoft.com/en-us/research/project/trueskill-ranking-system/)).

This is the single most encouraging number for a friend group: a free-for-all result is far more
informative per match than a head-to-head result, because one 6-player game encodes 15 pairwise
comparisons at once. But note the caveat is doing heavy lifting here — "variation of the performance per
game" is exactly what card luck is, and Oh Hell sits at the high end of that. Treat 3–5 games as a
best-case floor and expect the real figure to be several times larger.

**Licensing / patent — this matters.** TrueSkill is patented and trademarked by Microsoft. The
canonical statement, from the maintainer of the widely used Python implementation, is:

> "The TrueSkill package is opened under the BSD license but the TrueSkill™ brand is not. Microsoft
> permits only Xbox Live games or non-commercial projects to use TrueSkill™. If your project is
> commercial, you should find another rating system."

([trueskill.org](https://trueskill.org/); [sublee/trueskill](https://github.com/sublee/trueskill)).

The underlying patent family is "Determining relative skills of players"
([WO2007094909A1](https://patents.google.com/patent/WO2007094909A1/en)); secondary sources put expiry
around April 2029. Practical reading for this project: a private friend-group leaderboard is
non-commercial and almost certainly fine, but the licence is a live constraint if the app is ever
monetised or published commercially, and the *name* is trademarked regardless. If avoiding that question
entirely is worth anything, OpenSkill (§1.4) is the drop-in answer.

**Trade-offs.** Best-understood system for exactly this shape of problem; discards margin of victory
(a 6th-place finish by 2 points and by 200 points are identical inputs); no notion of luck; σ gives a
free "provisional / established" badge for the UI.

### 1.2 TrueSkill 2

TrueSkill 2 extends the original by consuming signals *beyond* the final win–loss ordering: "player
experience, membership in a squad, the number of kills a player scored, tendency to quit, and skill in
other game modes." On Halo 5 data it predicted historical match outcomes at 68% accuracy vs 52% for the
original TrueSkill
([Microsoft Research: TrueSkill 2](https://www.microsoft.com/en-us/research/publication/trueskill-2-improved-bayesian-skill-rating-system/)).

**Relevance here.** Conceptually very interesting — the whole idea is "use richer per-match signals than
the final ranking," which is precisely what bid accuracy and per-round score would be for Oh Hell. But:
there is no open, general-purpose TrueSkill 2 implementation, the published model is tuned to shooter
telemetry, it inherits the same Microsoft patent/trademark position, and it needs *more* data than
TrueSkill, not less. Best treated as inspiration for a custom model rather than something to adopt.

### 1.3 Glicko and Glicko-2

Glicko (Glickman, 1995) adds a **rating deviation (RD)** to Elo — one standard deviation of uncertainty
in the rating. Rating changes are damped when your own RD is low (your rating is already trusted) and when
your opponent's RD is high (little information gained). RD shrinks with play and grows during inactivity.
Glicko-2 adds a **volatility** parameter σ capturing how erratic a player's results are
([Glicko rating system](https://en.wikipedia.org/wiki/Glicko_rating_system);
[Glickman's Glicko-2 paper](https://www.glicko.net/glicko/glicko2.pdf)).

**The fatal detail for this project:** Glicko and Glicko-2 are defined for "zero-sum **two-player**
games." Games are processed in *rating periods*, with all games in a period treated as simultaneous.
There is no native N-way result.

To use it you must decompose each 6-player table into 15 pairwise results — which is exactly the
approach Board Game Arena takes, and which is widely criticised: it treats "A beat B by one place" and
"A beat F by five places" as the same event, double-counts correlated outcomes from one deal, and makes
ratings absurdly volatile in multiplayer settings
([snellman.net: A rating system for asymmetric multiplayer games](https://www.snellman.net/blog/archive/2015-11-18-rating-system-for-asymmetric-multiplayer-games/);
[Teaching Elo to Play with Friends](https://blog.recommend.games/posts/teaching-elo-to-play-with-friends/)).

Glicko-2 also wants ~10–15 games per rating period to estimate volatility sensibly, which a friend group
playing tens of games total will never supply. The **volatility** concept is still worth stealing even if
the system isn't: a per-player "how swingy are they" number is genuinely meaningful in a luck-heavy game.

### 1.4 OpenSkill (Weng–Lin)

OpenSkill implements the Weng & Lin (2011) Bayesian approximation method for online ranking
([JMLR 12:267–300](https://jmlr.csail.mit.edu/papers/volume12/weng11a/weng11a.pdf)). It is the pragmatic
answer to TrueSkill's licence.

- **Self-description:** "A faster and open license asymmetric multi-team, multiplayer rating system
  comparable to TrueSkill", **MIT licensed**, claiming "150% faster than TrueSkill" and "Accuracy matches
  TrueSkill" ([OpenDebates/openskill.py](https://github.com/OpenDebates/openskill.py)).
- **Five models**, confirmed from the source tree
  ([openskill/models/weng_lin](https://github.com/OpenDebates/openskill.py/tree/main/openskill/models/weng_lin)):
  `bradley_terry_full`, `bradley_terry_part`, `plackett_luce`, `thurstone_mosteller_full`,
  `thurstone_mosteller_part`.
- **Plackett-Luce is the default** and is the right one for free-for-all: it is the generalisation of
  Bradley-Terry to k ≥ 3 competitors and "scales best"
  ([openskill.me docs](https://openskill.me/en/latest/references.html)).
- **Ports exist** for JS/TS ([philihp/openskill.js](https://github.com/philihp/openskill.js/),
  [npm](https://www.npmjs.com/package/openskill)), Python ([PyPI](https://pypi.org/project/openskill/)),
  Elixir ([Hex](https://hex.pm/packages/openskill)), and Rust
  ([skillratings](https://docs.rs/skillratings/latest/skillratings/weng_lin/)).

**Trade-offs.** Same information diet as TrueSkill (ordering only, no margin), same μ/σ output shape, no
licence question, and the same weakness in a high-luck game. For a JS/TS web app this is the lowest-friction
"real rating system" option available.

### 1.5 Bradley-Terry and Plackett-Luce directly

Rather than an *online* updater, you can fit a **static model to the whole match history** every time
standings are recomputed. With tens of games this is cheap and is arguably the statistically cleaner move:
online updaters exist because Xbox Live couldn't refit a model over millions of matches on every result;
a friend group can refit over 40 games in milliseconds.

- **Bradley-Terry** models pairwise win probability from latent "worth" parameters. **Plackett-Luce**
  generalises it to a full ranking of N items, modelled as a sequence of choices: the winner is drawn from
  all N, then the runner-up from the remaining N−1, and so on. This is the natural likelihood for a
  6-player table.
- The reference implementation is the R package **PlackettLuce**
  ([CRAN](https://cran.r-project.org/package=PlackettLuce);
  [Turner et al., *Computational Statistics*, 2020](https://link.springer.com/article/10.1007/s00180-020-00959-3);
  [preprint](https://arxiv.org/abs/1810.12068)). Its feature list maps almost eerily well onto this project's
  problems:
  - **ties of any order** are supported (Oh Hell produces equal totals often enough to matter);
  - **partial rankings** — only a subset of items ranked in each event — which is exactly "not everyone
    plays every game";
  - **pseudo-comparisons against a hypothetical item** are added by default so that the win/loss network
    is always strongly connected, guaranteeing every player's worth has a finite MLE with finite standard
    error, **and acting as regularisation that shrinks estimates toward equal worth**
    ([package overview vignette](https://hturner.github.io/PlackettLuce/articles/Overview.html)).

That last point is the single most important idea in this document for a small friend group: **built-in
shrinkage toward "everyone is equal" is the correct default when you have very little data.** It is what
stops the person who played three lucky games from topping the table.

**Trade-offs.** Requires a model fit rather than an incremental update (fine at this scale); needs a
statistics library or a hand-rolled MM/Newton fit in JS; produces worths + standard errors rather than a
friendly single number, so it needs UI work. Also, like everything above, it consumes *ranks only* unless
extended.

### 1.6 Custom / score-aware models

Two recent papers are directly on point for "rating in a luck-heavy card game":

- **Edelkamp, *ELO System for Skat and Other Games of Chance*** ([arXiv:2104.05422](https://arxiv.org/abs/2104.05422)).
  Argues that player-strength evaluation in trick-taking games (Skat, Bridge) is not obvious precisely
  because they are incomplete-information, multi-player, and "games of both skill and chance, so the
  outcome depends on both playing strength and the card deal." Proposes an Elo variant built on the
  *tournament scoring system* rather than raw win/loss — i.e. use the game's own points, and let opponent
  strength modulate the expected score.
- **Adapting Skill Ratings to Luck-Based Hidden-Information Games**
  ([arXiv:2512.18858](https://arxiv.org/abs/2512.18858)). Explicitly targets disentangling luck from skill
  and stabilising ratings under noise, noting that "rapid volatility in ratings discourages consistent
  player engagement, while slow convergence obscures meaningful skill differentiation." Its method
  incorporates **score-based performance metrics and explicitly models the influence of initial hand
  quality**, and reports better convergence and discrimination than traditional Elo across 270,000
  simulated Rummy games.

The transferable idea: **condition on the hand you were dealt.** If you can compute a cheap ex-ante hand
strength for a round (high cards, trumps, void suits, position relative to the dealer), then "tricks taken
relative to what that hand was worth" is a much lower-variance skill signal than tricks taken. This is the
same move TrueSkill 2 makes, and it is available to this project in a way it isn't to a generic rating
library, because the app owns the round-by-round data.

A statistically respectable and simple version: fit a **mixed-effects / hierarchical regression** of
per-round score on a player random effect plus fixed effects for table size, seat/dealer position, and
round size. The player random effect *is* the rating, and hierarchical models shrink small-sample players
toward the mean automatically.

---

## 2. Aggregate-statistic standings

These are what most friend groups actually build. They are legitimate options, not strawmen — but each
has a specific known failure.

| Statistic | What it gets wrong |
|---|---|
| **Total points** | Pure participation ranking. Whoever plays most wins. Useless with uneven attendance. |
| **Average score per game** | Not comparable across table sizes — a 7-player game has more rounds and more points in circulation than a 3-player game. Also unstable: one lucky night moves the average a lot at n = 5. |
| **Points per round** | Better; removes the game-length confound. Still table-size-dependent (more opponents competing for the same tricks) and still high-variance. |
| **Win rate (share of games won)** | Discards everything except 1st place, so it throws away most of the information in each result. Systematically biased by table size: winning 1 in 3 at a 3-player table is *par*, winning 1 in 3 at a 7-player table is exceptional. Also very coarse at n ≈ 20 games — the resolution is 5 percentage points per game. |
| **Average finishing position** | Same table-size bias in the other direction: mean finishing position is 2 at a 3-player table and 4 at a 7-player table, so a player who only ever attends small tables looks better. |
| **Normalised finishing position** | Fixes the above: `(N − rank) / (N − 1)` maps 1st → 1.0 and last → 0.0 regardless of N, so table sizes become comparable. This is the standard normalisation for variable-player-count games ([snellman.net](https://www.snellman.net/blog/archive/2015-11-18-rating-system-for-asymmetric-multiplayer-games/)). Still discards margin. |
| **Bid accuracy (exact-bid rate)** | See §5 — the most promising of the simple stats, with caveats. |

**The generic pathology of all raw averages** is the small-sample leaderboard problem, best known from
baseball: *the top of a naive average-based table is populated by people with the fewest observations.*
A rookie who goes 2-for-2 outranks a career .306 hitter
([shrinkage & empirical Bayes explainer](https://kiwidamien.github.io/shrinkage-and-empirical-bayes-to-improve-inference.html)).
The standard fix is **empirical-Bayes shrinkage**: shrink each player's estimate toward the group mean by
an amount proportional to the variance of that estimate, which "substantially improves out-of-sample
prediction". Empirical Bayes is used exactly this way for
[PGA Tour skill](https://arxiv.org/pdf/2506.21822) and
[professional darts](https://arxiv.org/pdf/2302.10750).

A cheap and very defensible implementation of this for a rate statistic (win rate, exact-bid rate) is
**additive/Laplace smoothing**: report `(hits + k·p₀) / (attempts + k)` where `p₀` is the group average
and `k` is a pseudo-count (e.g. 20 rounds). It is one line of code, it has the right asymptotics, and it
makes "played 3 games" people sit near the middle of the table instead of at the top or bottom.

Caveat, from the pairwise-comparison shrinkage literature: with *very* small datasets shrinkage
"isn't very effective" and the benefit is largest at intermediate sample sizes
([Improving pairwise comparison models using Empirical Bayes shrinkage](https://arxiv.org/pdf/1807.09236)).
At 5 games, no method rescues you; the honest answer is to show uncertainty rather than a rank.

---

## 3. Handling luck: how these behave over tens of games

This is where the received wisdom about rating systems breaks down, and there is direct evidence.

**Free-for-all is harder than head-to-head for rating systems, not easier.** Dehpanah et al. evaluated
Elo, Glicko, TrueSkill and a trivial "PreviousRank" baseline on real online free-for-all match data across
six metrics and four population slices
([*The Evaluation of Rating Systems in Online Free-for-All Games*, arXiv:2008.06787](https://arxiv.org/pdf/2008.06787)).
Their headline conclusion: while prior work showed Elo/Glicko/TrueSkill achieve high accuracy predicting
head-to-head outcomes, **"it does not hold true for free-for-all games."** They also report that
Elo, Glicko and TrueSkill show *decreasing* rank correlation as they observe more games, while the naive
PreviousRank baseline trends upward — and that TrueSkill starts at 2.5% correlation and climbs only to 22%.
A companion study covers team-based battle royale ([arXiv:2105.14069](https://arxiv.org/pdf/2105.14069)).

Read carefully, that is a warning that in a many-player, high-noise setting a sophisticated rating system
may not beat something much dumber. It does not say TrueSkill is useless; it says the *gap* between
sophisticated and naive shrinks a lot in exactly the regime this project is in.

**How much repetition does a luck-heavy game actually need?** Duersch, Lambrecht & Oechssler define the
**critical repetition frequency (CRF)** — the number of repetitions after which a game becomes
predominantly skill rather than chance, on the rationale that chance cancels out in the long run while
skill does not. Their method ranks players with a best-fit Elo and reads skill off the *spread* of the
resulting rating distribution: wider spread ⇒ more skill-determined. They benchmark games against
"50%-chess"
([*Measuring skill and chance in games*, European Economic Review 2020](https://www.sciencedirect.com/science/article/abs/pii/S0014292120301045);
[working paper](https://www.econstor.eu/handle/10419/179272);
[slides](https://www.uni-trier.de/fileadmin/fb4/prof/BWL/FIN/Veranstaltungen/duersch--Skill_and_chance_2018-03-07.pdf)).
The framework is directly applicable: with enough logged games, the app could *measure* Oh Hell's own CRF
and tell the group honestly how many games their leaderboard needs before it means anything.

**Practical implications for tens of games:**

1. Expect a rating to still be substantially uncertain. Microsoft's "3–5 free-for-all games" figure is a
   low-variance best case and explicitly scales up with per-game performance variance.
2. **Display uncertainty, don't hide it.** Every Bayesian option here (TrueSkill, OpenSkill, Plackett-Luce
   SEs, hierarchical models) hands you an interval for free. Showing "3rd (±1.5 places)" or a conservative
   `μ − 3σ` ordering is more honest than a bare rank, and it is the main thing a friend-group leaderboard
   can do that a global ladder can't be bothered to.
3. **Prefer more data per game.** Score per *round* and bid outcomes per *round* give ~7–13× more
   observations than one final ranking per game. A rating that consumes round-level data will converge far
   faster than one consuming game rankings — this is the strongest structural argument for a custom
   score-aware model over an off-the-shelf ranking library.
4. **Damp the update rate.** In a luck-heavy game, high responsiveness is a bug. This is the exact concern
   raised in arXiv:2512.18858: volatility discourages engagement, slow convergence obscures skill.
5. **Consider a minimum-games threshold** before a player appears on the ranked table (with an
   "unranked / provisional" section otherwise). Crude, but it is what the shrinkage maths would do anyway
   and it is far easier to explain.

---

## 4. Uneven participation and mixed table sizes

Two distinct problems that are easy to conflate.

**(a) Different numbers of games played.** Handled by:

- Rating systems with an explicit uncertainty term (TrueSkill/OpenSkill σ, Glicko RD): fewer games ⇒
  larger σ ⇒ rank conservatively by `μ − k·σ` (TrueSkill's own leaderboard convention uses
  `μ − 3σ`, which starts every new player at 0 and rises as they prove themselves).
- Shrinkage/regularisation: Plackett-Luce pseudo-comparisons, empirical Bayes, or plain additive
  smoothing all pull thin-sample players toward the group mean.
- Partial-ranking likelihoods: Plackett-Luce explicitly supports "only a subset of items ranked in each
  ranking", so absentees are simply absent from that event rather than being penalised or imputed
  ([PlackettLuce overview](https://hturner.github.io/PlackettLuce/articles/Overview.html)).
- A **connectivity** requirement worth knowing about: for any comparison-based model, the win/loss network
  must be strongly connected or some players' parameters have no finite estimate. In a friend group that
  always plays together this is a non-issue, but it bites if the group splits into two sub-groups that
  never overlap. PlackettLuce's default pseudo-comparisons are precisely the fix.

**(b) Different table sizes.** A win at a 7-player table is worth more than a win at a 3-player table, and
every naive statistic gets this wrong (§2). Options:

1. **Normalise rank:** `(N − rank) / (N − 1)` ∈ [0, 1]. Simple, standard, table-size neutral, discards
   margin ([snellman.net](https://www.snellman.net/blog/archive/2015-11-18-rating-system-for-asymmetric-multiplayer-games/)).
2. **Let the rating system do it.** TrueSkill/OpenSkill/Plackett-Luce handle variable N natively and
   *correctly*: beating six strong opponents is inherently more evidence than beating two, and the
   likelihood accounts for it. This is the single strongest argument for using a real rating system here.
3. **Score relative to table average:** `(your points − mean points at that table) / rounds`. Keeps margin
   information, removes both table size and game length. Comparable to Edelkamp's tournament-scoring Elo
   for Skat ([arXiv:2104.05422](https://arxiv.org/abs/2104.05422)).
4. **Explicitly model table size** as a covariate in a regression/mixed model (§1.6).

**Avoid:** decomposing an N-player table into pairwise duels and feeding those to Elo/Glicko. Board Game
Arena does it; it double-counts correlated results from a single deal, ignores margin, and produces
volatile ratings
([snellman.net](https://www.snellman.net/blog/archive/2015-11-18-rating-system-for-asymmetric-multiplayer-games/)).

---

## 5. Bid accuracy as a skill signal

**The prior is good.** In Oh Hell the scoring is built around exact bids — each trick scores and a correct
bid earns a bonus (commonly +10) ([pagat.com](https://www.pagat.com/exact/ohhell.html);
[Wikipedia](https://en.wikipedia.org/wiki/Oh_hell)). Popular strategy writing consistently identifies
*accurate self-assessment* — hand evaluation, bidding, then card counting and trick execution to land
exactly on the bid — as the core skill, and specifically notes that the hard part is not winning tricks
but **stopping** once you have hit your bid
([Rare Pike strategy guide](https://rarepike.com/how-to-play-oh-hell/)). That is a skill that a good
player exercises on *every* hand, good or bad, which is exactly the property you want in a low-variance
metric.

**Why it should be less luck-dependent than raw score.** Raw score is dominated by how many tricks your
cards can win — pure deal luck. Exact-bid rate is closer to a *calibration* measure: whether your stated
expectation matched the outcome you then engineered. A strong player dealt a weak hand can still bid 0 and
make 0. Under any reasonable model, a metric that is roughly deal-invariant has lower variance per
observation, and lower variance per observation is precisely what a 30-game sample needs.

**Structural advantage: sample size.** Exact-bid rate is measured **per round**, not per game. A single
7-player game yields on the order of 7–13 rounds per player. A season of 20 games gives ~200 Bernoulli
trials per regular player instead of 20 game rankings. That alone probably buys more statistical power
than any choice of rating algorithm.

**But it is not clean — known confounds:**

- **The dealer constraint.** In most variants the dealer may not bid a number that makes the total bids
  equal the number of tricks available, guaranteeing at least one player misses
  ([Wikipedia](https://en.wikipedia.org/wiki/Oh_hell); [pagat.com](https://www.pagat.com/exact/ohhell.html)).
  So exact-bid rate is *structurally* depressed for whoever is in the constrained seat, and the frequency
  with which a player occupies it depends on table size and rotation. **This must be corrected for**
  (control for seat/dealer position, or exclude constrained bids) or the metric is biased.
- **Table size and round size.** Hitting a bid in a 1-card round is far easier than in a 10-card round, and
  the distribution of round sizes differs by table size (a 7-player table can only deal 7 cards max). Raw
  exact-bid percentage is therefore not comparable across players who attended different mixes of games.
  Normalise per round size, or model round size as a covariate.
- **It is not the whole game.** Bid accuracy ignores *how many* tricks you contracted for. A player who
  bids 0 every round and makes it is highly accurate and not necessarily winning. Any bid-accuracy metric
  should be paired with something capturing ambition — e.g. accuracy weighted by bid size, or accuracy
  measured against a baseline expectation given the hand.
- **Interaction/blocking.** Whether you hit your bid depends partly on whether opponents are actively
  trying to break you — a strategic, adversarial component. So it is not purely an individual calibration
  statistic.

**What the literature offers.** There is no published skill-vs-luck decomposition specific to Oh Hell that
this survey could find. The adjacent evidence:

- Estimation-family trick-taking games (Oh Hell, Wizard, Spades, Skat) are an active AI research area, and
  in every case **bidding is modelled as a separate learned function from playing** — supervised learning
  for the bid, search/RL for the play. See
  [*Improving Bidding and Playing Strategies in Wizard using Deep Q-Networks*](https://arxiv.org/pdf/2205.13834),
  [*Bidding in Spades*](https://arxiv.org/pdf/1912.11323),
  [Oh Hell RL writeup (WDSS)](https://research.wdss.io/oh-hell/), and a
  [Temple CIS student project on an Oh Hell bot](https://cis.temple.edu/~wangp/5603-AI/Project/2021S/Amend_Zach/Amend_Zach_FinalPresentation.pdf).
  That the bid is consistently treated as its own learnable skill is indirect support for measuring it
  separately.
- The Skat and Rummy rating papers (§1.6) both conclude that **score-based and hand-conditioned metrics
  beat pure win/loss ordering** in luck-heavy card games
  ([arXiv:2104.05422](https://arxiv.org/abs/2104.05422),
  [arXiv:2512.18858](https://arxiv.org/abs/2512.18858)).
- The CRF framework ([Duersch et al.](https://www.sciencedirect.com/science/article/abs/pii/S0014292120301045))
  gives a way to *test* the hypothesis empirically once the app has data: compute the spread of best-fit
  ratings derived from exact-bid rate vs from raw score. Whichever produces the wider, more stable
  separation between players is the better skill signal. **This is a decidable question, and this project
  will own the data to decide it.**

---

## 6. Option summary

| Option | N-way native | Uses margin | Data needed | Licence | Fit for a friend group |
|---|---|---|---|---|---|
| TrueSkill | Yes | No | Low–medium | Patented; non-commercial/Xbox only | Strong, if non-commercial forever |
| TrueSkill 2 | Yes | Yes (rich signals) | High | Same as above | No usable implementation |
| Glicko / Glicko-2 | **No** (pairwise) | No | 10–15 games/period | Free | Poor fit; steal the volatility idea |
| OpenSkill (Plackett-Luce) | Yes | No | Low–medium | MIT | Strong; TrueSkill without the licence question |
| Plackett-Luce model fit | Yes | No | Low (with shrinkage) | Free | Strong; best small-sample behaviour |
| Hierarchical / mixed model on round scores | Yes | Yes | Low–medium | Free | Strongest in principle; most build effort |
| Normalised rank average | Yes | No | Any | Free | Good simple baseline |
| Points per round vs table average | Yes | Yes | Any | Free | Good simple baseline |
| Win rate / average score | — | Partly | Any | Free | Misleading; avoid unranked |
| Exact-bid rate (+ smoothing, seat/round-size corrected) | Yes | n/a | Low (per-round) | Free | Very promising as a *complementary* metric |

**Cross-cutting recommendations that hold whichever option is chosen later:**

1. Rank on round-level data, not game-level, wherever possible — it is a ~10× sample-size multiplier.
2. Apply shrinkage toward the group mean, or gate the ranked table behind a minimum number of games.
3. Normalise for table size explicitly, or use a system that handles variable N natively.
4. Correct exact-bid rate for the dealer constraint and round size before showing it.
5. Show uncertainty. A friend-group leaderboard that says "these four are indistinguishable so far" is
   more truthful and more fun than a false precision ordering.
6. Consider showing **two** boards — an outcome board (who won) and a skill board (bid accuracy) — rather
   than forcing one number to do both jobs.

---

## Source access note

This environment's outbound HTTP is restricted to an allowlist. Content from
`microsoft.com`, `github.com`, `pypi.org` and `hturner.github.io` was fetched and read directly. For the
remaining sources (arXiv, JMLR, glicko.net, CRAN, Springer, ScienceDirect, pagat.com, Wikipedia, snellman.net)
direct fetches returned HTTP 403 and the claims above rest on indexed search-engine extracts of those
pages; the canonical URL is cited in each case and should be re-verified before any claim is load-bearing
for an implementation decision. The specific figures worth double-checking are: Microsoft's free-for-all
convergence table (verified directly), the TrueSkill patent expiry date (**not** verified — secondary
sources only), Dehpanah et al.'s correlation figures, and Duersch et al.'s CRF values.
