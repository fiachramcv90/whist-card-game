# Oh Hell / Contract Whist — canonical rules and the variant axes that matter

Research for issue [#3](https://github.com/fiachramcv90/whist-card-game/issues/3).
Date: 2026-07-29.

**Purpose.** Establish what is genuinely *standard* in Oh Hell, what is a common house
rule, and where sources disagree — so that later decision tickets can pick a ruleset with
eyes open. **This document deliberately does not choose a variant.**

---

## 0. Sourcing note (important caveat)

This session's egress proxy blocks direct HTTPS to `pagat.com`, `en.wikipedia.org` and
most non-GitHub hosts (`403` at the CONNECT tunnel — confirmed via
`$HTTPS_PROXY/__agentproxy/status`). Content from those pages was therefore obtained
through search-engine extraction of the pages themselves rather than by direct fetch.
Quoted phrasing is faithful to what the search index returned from those pages, but a
human should spot-check the two Pagat pages before anything here is frozen into a spec.

Primary / high-trust sources referenced:

| Source | URL | Trust |
|---|---|---|
| Pagat — *Oh Hell!* (the reference page) | https://www.pagat.com/exact/ohhell.html | Highest |
| Pagat — *Oh Hell Variations* (contributed variants) | https://www.pagat.com/invented/oh_hell_vars.html | High |
| Pagat — printable score sheet | https://www.pagat.com/docs/OhHellScoreSheet.pdf | High |
| Wikipedia — *Oh hell* | https://en.wikipedia.org/wiki/Oh_hell | Medium-high (Pagat-derived) |
| Trickster Cards — Oh Hell rule options (a mature, heavily-configurable implementation) | https://www.trickstercards.com/help/oh-hell-rules/ and https://www.trickstercards.com/help/oh-hell/ | High (implementation) |
| CardzMania — Oh Hell (3–12 players) | https://www.cardzmania.com/OhHell | Medium (implementation) |
| Coppercod — Oh Hell (up/down, 3–7, screw-the-dealer) | https://coppercod.games/game/oh-hell/ | Medium (implementation) |
| Liquisearch — *Oh, Hell: Scoring* (mirror of an older Wikipedia scoring section) | https://www.liquisearch.com/oh_hell/scoring | Medium |
| gamerules.com | https://gamerules.com/rules/oh-hell-card-game/ | Medium |
| Nordic Card Games | https://nordiccardgames.com/game/oh-hell | Medium |

---

## 1. Identity and naming

Oh Hell first appeared in London and New York in the **1930s**. It is the same game as,
or is published under, a long list of names — this matters mostly because "Contract
Whist" and "Oh Hell" are *not* two different games to model:

- **Britain:** *Contract Whist*, *Nomination Whist* (the latter name is also, confusingly,
  used for genuinely different games — Pagat flags this).
- **Bowdlerised:** *Oh Pshaw!*, *Oh Well!*; robust variants: *Oh Shit!*
- **Scoresheet-derived:** *Blackout*, *Blob* — from the practice of writing a player's bid
  on the sheet and then obliterating it with a black blob when they miss.
- **Hand-size-derived:** *Elevator* (*l'Ascenseur*, France), *Up and Down the River*
  (Australia / New Zealand), *10 op en neer* (Netherlands), *Bust*.

Sources: Pagat *Oh Hell!*; Wikipedia *Oh hell*.

**Implication for us:** the "up and down the river" hand-size shape is so strongly
associated with the game that several national names encode it. It is not an exotic
variant.

---

## 2. Deal and round progression

### 2.1 What is standard

- One standard 52-card pack, no jokers. Deal one at a time, clockwise, starting left of
  dealer. Deal rotates one seat left each hand.
- **Pagat's baseline table** for the first (largest) hand:

  | Players | Cards in first hand |
  |---|---|
  | 3 | 10 |
  | 4 | 10 |
  | 5 | 10 |
  | 6 | 8 |
  | 7 | 7 |

  (Pagat *Oh Hell!*; restated by gamerules.com and Nordic Card Games.)

  Note this is **not** `floor(52/n)` — it is a deliberately capped, human-friendly table.
  It also happens to keep a stock available for turning trump in every hand.

- **Progression shape (Pagat's stated standard):** descend by one card per hand to a
  one-card hand, then ascend by one back to the starting size.
  Pagat's own worked example: *"with 7 players, the hands are: 7, then 6,5,4,3,2,1, then
  2,3,4,5,6,7, for a total of 13 hands."*
  General formula for the "down-and-up" shape: `2*maxHand - 1` hands.

### 2.2 Where sources and implementations diverge

Deal-pattern choice is the single most-varied axis. Trickster Cards exposes it as an
explicit setting with **four shapes per maximum hand size** — a good enumeration of what
is actually in circulation (https://www.trickstercards.com/help/oh-hell-rules/):

| Shape | Example (max 10) | Hands | Notes |
|---|---|---|---|
| Down-and-up | `10..1..10` | 19 | Pagat's stated standard; the "Elevator" / "Up and Down the River" shape |
| Up-and-down | `1..10..1` | 19 | Same length; opens with the trivially-easy 1-card hand |
| Down only | `10..1` | 10 | Half-length game; ends on the highest-variance hand |
| Up only | `1..10` | 10 | Half-length; ends on the longest, most skill-dependent hand |

CardzMania describes its default as `10 → 1 → 10`
(https://www.cardzmania.com/OhHell). Coppercod advertises "Up/Down" as its headline
format (https://coppercod.games/game/oh-hell/).

**Trade-offs to hand to the decision ticket:**

- *Down-and-up* — canonical, longest, gives the game a natural arc (hardest → luck →
  hardest) and a symmetric skill profile. Cost: ~19 hands is a long session for 3–5
  players.
- *Down only (`n..1`)* — halves session length; but the game **ends on the 1-card hand**,
  which is nearly pure luck, so the final swing is arbitrary. Bad closer.
- *Up only (`1..n`)* — halves session length and **ends on the largest, most skilful
  hand**, which many find the best closer; but it opens with several near-trivial hands.
- *Up-and-down* — same length as canonical, gentler on-ramp for new players, weaker
  finish than `1..n`.

**Where it stops** is also variable: some groups stop at the 1-card hand (down-only);
others define the game as a fixed number of deals independent of a pyramid — e.g. the
Indonesian *7-truf* 4-player variant (32-card pack) runs **22 deals**, with 7 deals
ramping 1→7 (Pagat). Pagat also notes some groups play a fixed short game of *n* deals.

### 2.3 Maximum hand size and deck exhaustion

Two competing constraints appear in the wild:

1. **Leave a card to turn for trump.** Max hand `= floor((52 - 1) / n)`. This is the
   constraint if trump is always turned up.
2. **Deal the whole deck.** Max hand `= floor(52 / n)`; the final, fully-dealt hand is
   then necessarily **no-trump** because there is no stock left. Wikipedia gives the
   4-player worked example: 23 deals, hand size 1 up to 12 (48 cards dealt, 1 turned for
   trump — 13 is impossible as no card would remain to declare trump), and back to 1.

Pagat's capped table (§2.1) sidesteps both by never approaching the deck limit.

---

## 3. Trump selection

### 3.1 Standard

After the deal, **the next card of the remaining stock is turned face up; its suit is
trump for that hand.** (Pagat *Oh Hell!*; universally restated.) The turned card takes no
part in play.

### 3.2 The final / fully-dealt hand — the real edge case

- If all cards are dealt and **no card remains to turn**, the hand is played **no-trump**.
  This is the standard resolution (Pagat; Wikipedia's 4-player example above).
- Note that the **one-card hand is *not* the problem case** under Pagat's capped table —
  with 3–7 players and a 1-card hand there is plenty of stock left to turn. The no-stock
  case only arises in "deal the whole deck" rulesets at the top of the ramp. An
  implementation that supports arbitrary max hand size must handle it; one that uses
  Pagat's capped table never hits it.
- A separate, genuinely common one-card-hand house rule (not about trump): players hold
  their single card **face-out on the forehead**, seeing everyone's card but their own,
  and bid on that. Widely played; not in Pagat's core text as standard.

### 3.3 Documented alternatives to turning up

- **Fixed rotation by suit.** Common. Sources disagree on the order, which is itself
  evidence that the order is arbitrary:
  - `♥ ♣ ♦ ♠` (Pagat, cited in search extraction)
  - `♠ ♥ ♦ ♣` then no-trump
  - `♣ ♦ ♥ ♠` then no-trump, returning to ♣
  - Trickster offers `SDCH`, `CDHS`, `CDHSN`, `SDCHN`, or *always spades*
    (https://www.trickstercards.com/help/oh-hell-rules/).
- **Rotation including a scheduled no-trump round** (the `...N` options above). Adds a
  distinct tactical hand type.
- **Rank-conditional trump.** One documented variant: if the turned card is **2–6 there
  are no trumps** for the deal; **7 or higher**, its suit is trump. Interesting but
  uncommon.
- **Dealer chooses trump** (this is closer to the "Nomination Whist" family) — noted but
  not standard for Oh Hell.

**Trade-offs:** turning up is canonical, is a nice reveal moment, and correlates trump
with an actual card leaving the deck (mild information leak — the turned card is known to
be out of play). Fixed rotation is deterministic, trivially testable, removes a small
luck element, and lets a UI show the whole schedule up front; but it lets skilled players
plan several hands ahead and removes the reveal beat.

---

## 4. Bidding

### 4.1 Order and visibility

**Standard:** bidding is **sequential, clockwise, starting left of the dealer, and public** —
each bid is announced aloud and heard by everyone still to bid. The dealer bids last.
Legal bids are `0 .. handSize`. (Pagat; all mainstream implementations.)

This ordering is load-bearing: it is what makes the dealer's last-bid position special,
and what makes the hook rule (§4.2) meaningful.

**Documented alternatives:**

- **Secret written bids**, revealed either *before the first lead* or *after the last
  trick* (Pagat). Revealing only at the end changes the game substantially — you cannot
  play against known contracts.
- **Simultaneous "shoot"** — all players hold out fingers for their bid at once, rock-
  paper-scissors style (Pagat variations page).

**Trade-offs:** sequential+public is canonical, gives later bidders real information (and
so an inherent positional advantage), and makes the hook implementable. Simultaneous
bidding is fairer positionally, faster in a networked implementation (one round-trip
instead of N), and removes the dealer-position asymmetry — but it also **makes the hook
rule impossible**, and removes most of the deduction that experienced players enjoy.
Hidden-until-the-end bids make defensive play impossible and are a minority taste.

### 4.2 The hook / "screw the dealer"

**Definition:** the dealer, bidding last, **may not bid the number that would make the
total of all bids equal the number of tricks available.** Consequence: every hand is
either overbid or underbid, and **at least one player is guaranteed to miss**.

**How standard is it?** Pagat presents the hook as part of the main description of the
game, i.e. as the default expectation, and explicitly notes that *"some people play
without the hook, so the dealer is allowed to bid in such a way that everyone can win."*
So: **standard, with a well-recognised opt-out.** It is common enough that Coppercod
advertises "Screw the Dealer" in its page title, and Trickster exposes it as a named bid
option ("add the hook rule to make someone miss their bid each hand"). Open-source
scorekeepers frequently mention it but *don't enforce* it — e.g. `powellquiring/
updownriverscore` states "This app's scorer doesn't enforce this, but it's good to know."

**Naming caution for the codebase:** in *Euchre*, "Screw the Dealer" / "Stick the Dealer"
means something completely different (the dealer is *forced to name trump* if all pass —
see https://www.pagat.com/euchre/euchre.html). GitHub code search for "screw the dealer"
returns overwhelmingly Euchre hits. Prefer the unambiguous term **"the hook"** in domain
vocabulary, with "screw the dealer" as a documented alias.

**Edge cases the hook creates, which an implementation must decide:**

- On a **1-card hand** the dealer's legal bids are `{0,1}` minus the forbidden one — so
  the dealer's bid is **fully forced**. Should the UI still prompt?
- If the sum of the other bids already exceeds `handSize`, no bid of the dealer's can
  reach the forbidden total, so **nothing is forbidden** — the constraint is vacuous.
- The forbidden value may be negative or `> handSize`, in which case likewise vacuous.
- Only the **dealer** is constrained. No source constrains any other seat.

**Trade-offs:** hook on → guaranteed drama, no "everybody wins" hands, punishes the
dealer positionally (partially offsetting their information advantage from bidding last).
Hook off → gentler, more solvable, better for a learning/casual audience, and *required*
if bidding is simultaneous.

---

## 5. Play

Remarkably uncontested across sources — this is the most stable part of the game.

- The player to the **dealer's left leads** the first trick. (Some groups instead have the
  winner of the bid or the player left of dealer; left-of-dealer is standard.)
- **Must follow the suit led if able.** If unable, may play **any** card, including trump.
- Trick is won by the **highest trump played**, or if no trump was played, the **highest
  card of the suit led**. Ace high, 2 low.
- Winner of a trick leads the next.
- **There is no restriction on leading trumps** in standard Oh Hell — unlike Hearts or
  Spades, trump need not be "broken" first. This is the main play-rule variant point.

**Documented variant (from a real implementation):** Trickster Cards exposes a "trump
lead" setting with three values — *anytime* (standard), *after first trick*, and
*after broken* (trump may not be led until trump has been discarded on a trick, or the
would-be leader holds nothing but trump)
(https://www.trickstercards.com/help/oh-hell-rules/).

**Trade-offs:** *anytime* is canonical and simplest to implement and explain. *After
broken* imports a Spades/Hearts intuition many players already have and protects small
bids slightly, but adds a per-hand mutable "broken" flag plus the void-hand exception —
real extra state and a classic source of bugs.

---

## 6. Scoring

This is where sources disagree most, and where no single formula can be called *the*
canonical one. Pagat presents several as equally in circulation.

### 6.1 Formulas actually in circulation

| # | Name | Made your bid | Missed your bid | Source |
|---|---|---|---|---|
| S1 | **Flat bonus + bid** ("10 + bid") | `10 + bid` (so 10 for a made 0, 11 for 1, 12 for 2 …) | `0` | Pagat — called "the simplest version" |
| S2 | **Flat bonus + tricks won** | `10 + tricksWon`; effectively identical to S1 when made | `tricksWon` (you still bank 1/trick) | Pagat: *"players score 1 point per trick and a bonus of 10 points if they achieve their bids"* |
| S3 | **Squared / progressive** | `10 + bid²` (10, 11, 14, 19, 26 …) | `0` | Pagat |
| S4 | **Per-trick with symmetric penalty** | `10 × bid` (successful 0 = 10) | `−10 × |tricksWon − bid|` | Pagat |
| S5 | **Minus tricks off bid** | `10 + bid` (or house base) | `−1 × |tricksWon − bid|` | Trickster option |
| S6 | **Minus 5 × tricks off bid** | as above | `−5 × |tricksWon − bid|` | Trickster option; also "penalised 5 points per trick missed" (Liquisearch/Wikipedia scoring section) |
| S7 | **Asymmetric over/under** | `bid` points | over: `−1`/trick over; under: `−2`/trick under | House rule seen in the wild (`swo/swo.github.io` games notes) |

### 6.2 Nil / zero bids specifically

Sources actively disagree:

- **Same as any other bid:** a made 0 scores the flat bonus — 10 under S1/S2, the same as
  a made 1. This is the majority position.
- **Reduced:** *"some players give the usual 10-point bonus for a successful positive bid
  but award only 5 points for a successful bid of zero."* (Pagat)
- **Scaled by hand size:** *"others award 5 plus the number of cards dealt to each player
  for a successful zero bid, recognising the fact that zero is more difficult when more
  cards are dealt."* (Pagat) — i.e. `5 + handSize`.

This is a real balance question, not cosmetic. Under S1 a made 0 and a made 1 are worth
identically 10 and 11 — nearly equal — even though bidding 0 on a 7-card hand is far
harder than bidding 0 on a 1-card hand. Only the `5 + handSize` rule prices that in.

### 6.3 Structural trade-offs

- **Never-negative scoring (S1, S2, S3)** keeps the scoresheet monotone; nobody is ever
  punished into a hole, which is friendlier and makes the running total trivially a
  progress bar. Cost: less tension — a hopeless hand costs you nothing to abandon.
- **Penalty scoring (S4–S7)** makes every hand matter and punishes reckless bidding, but
  produces negative scores (UI, sorting, and "winner is highest" all need care) and can
  demoralise weaker players.
- **S2 vs S1** is a subtle but real difference: under S2 a *missed* bid still banks
  `tricksWon`, so overtricks retain value and there's no incentive to deliberately dump
  tricks once your bid is blown. Under S1 a blown bid is worth exactly zero, which
  creates the (fun, strategic) "defensive dumping" endgame where players fight to *avoid*
  tricks.
- **S3 (squared)** deliberately rewards ambitious bids and is the main lever if you find
  that a flat bonus makes bidding 0–1 dominant. It also inflates late-game swings.
- **Game end / winner:** highest cumulative total after the final deal. Pagat's own score
  sheet (https://www.pagat.com/docs/OhHellScoreSheet.pdf) is laid out as columns of
  `# cards | Bids | Scores` per player — a useful shape reference for our scoreboard UI.

---

## 7. Player-count bounds and what breaks outside them

- **Pagat: 3 to 7 players.** Widely repeated as the canonical range.
- **Commonly quoted optimum: 4 to 7.**
- **Implementations go wider:** CardzMania advertises **3–12**
  (https://www.cardzmania.com/OhHell); some guides say **3–10**
  (https://berriesandbarnacles.com/how-to-play-oh-hell-a-game-for-3-to-10-players/).
  Coppercod restricts to **3–7** (https://coppercod.games/game/oh-hell/).

**What actually breaks at the edges:**

- **2 players.** Mechanically playable but degenerate: with only two hands the bidding is
  near-deterministic on small hands, the hook forces the dealer completely, and there is
  no "who will take the extra trick" tension. No mainstream source endorses it.
- **Above ~7 players.** The deck constrains the first hand hard: `floor(51/n)` gives 5
  cards at 10 players, 4 at 12. Short hands mean bids are dominated by whether you happen
  to hold an ace, so the game becomes mostly luck. Larger tables also make the *ascending*
  half of a pyramid short and the whole game brief. Implementations that support 8+
  players (CardzMania) generally need either a smaller max hand or a second deck.
- **Hand size vs player count is the binding constraint, not player count itself.** The
  useful invariant to encode is `handSize * players + (trumpTurned ? 1 : 0) <= deckSize`.

---

## 8. Summary: the decision surface for later tickets

| Axis | Standard (Pagat) | Common house rules / options seen in implementations |
|---|---|---|
| Player count | 3–7 | 3–10, 3–12 (needs smaller max hand or 2 decks) |
| Max hand size | Capped table: 10/10/10/8/7 for 3/4/5/6/7 | `floor(51/n)` (leave trump card); `floor(52/n)` (last hand no-trump); fixed 7 |
| Progression | Down to 1, then back up (`n..1..n`) | `1..n..1`; `n..1` only; `1..n` only; fixed deal count (e.g. 7-truf: 22 deals) |
| Trump | Turn up next card of stock | Fixed suit rotation (order varies); rotation incl. no-trump round; rank-conditional (2–6 = no trump); always one suit |
| No stock to turn | Play no-trump | Only arises in "deal whole deck" rulesets |
| Bid order/visibility | Sequential clockwise from dealer's left, public, dealer last | Secret written (revealed pre-lead or post-hand); simultaneous "shoot" |
| Hook | On — dealer may not make bids total = tricks | Off ("everyone can win"); mandatory if bidding is simultaneous |
| Leading trump | Unrestricted | After broken; after first trick |
| Follow suit | Mandatory if able | (no meaningful variant found) |
| Scoring | `10 + bid` (or `10 + tricks`) on success, 0 on failure | `10 + bid²`; `10 × bid` with `−10/trick` penalty; `−1` or `−5` per trick off; asymmetric over/under |
| Made zero bid | Same flat bonus (10) | 5 flat; `5 + handSize` |

**Recommended framing for the decision tickets:** the axes are largely independent, so
the ruleset is naturally a **config object**, not a set of forked game modes. The ones
that genuinely interact and must be decided together are:
`bidVisibility × hook` (simultaneous bidding forecloses the hook) and
`maxHandSize × trumpSource` (dealing the whole deck forecloses turning up a trump).
Everything else can be an independent toggle.

---

## 9. Open questions / things to verify by hand

1. Confirm Pagat's exact first-hand table and its exact hook wording by reading
   https://www.pagat.com/exact/ohhell.html directly (this session could not fetch it).
2. Read https://www.pagat.com/invented/oh_hell_vars.html in full — it is a contributed-
   variants page and likely contains several more scoring schemes than captured here.
3. Confirm whether Pagat states the *forehead* one-card hand as standard or as a variant.
4. Decide our own terminology: **"the hook"** vs "screw the dealer" (the latter collides
   with an unrelated Euchre rule).
