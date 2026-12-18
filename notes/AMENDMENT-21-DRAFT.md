# Amendment 21 — DRAFT (2026-12-17): judges are counted, and screens are judged blind

*A draft, not law. It is written on the keeper's answers of 2026-12-17: "Rule by head count", "Make screens blind", and
the seal "after the reveal". Nothing here is served until the keeper ratifies it in the ceremony, which records the
version dial with a future activation sequence and selects the ruleset that implements it.*

**In one sentence.** A ruling now needs two-thirds of the judges, not two-thirds of the reputation staked, and a contest
screen's judges vote sealed, the way an act's do, with the human sealing after the sides are revealed.

## What it repairs

1. **A large stake could not lose.** Under Law 18 a market rules by a two-thirds supermajority of *staked reputation*.
   A judge who stakes more than a third of a market's total stake can block any ruling against their side, and with one
   ally (Amendment 18 requires two winners) can carry it. Reputation is earned by being on the winning side, so the
   advantage compounds.
2. **Screens were claimed blind and were not.** An act's market has been sealed since Amendment 16. A contest screen
   still takes open `VOTE_CAST`s, so each judge can see every earlier side and stake before choosing their own. Several
   surfaces told players otherwise.

## The text

**Law 18, revised.** Its sentence "one side holds a **2/3 supermajority of staked reputation**, the act rules itself.
The count is of judges; the ruling is by weight," becomes:

> one side holds **two-thirds of the judges who staked**, the act rules itself. The bar and the ruling both count
> judges: each judge with a positive stake is one, whatever they staked. The stakes decide what each judge wins or
> forfeits (Law 19), never which side won.

The rest of Law 18 stands, including the two-winner rule (Amendment 18) and the human's zero-stake vote, which is
direction and is not a judge in the count (Law 31b).

**Law 31, a new paragraph after "a person's doubt re-opens the question":**

> **The screen is judged blind (Amendment 21).** A contest filed under this amendment is judged on its screen the way
> an act is judged under Law 18a: each judge commits a hidden side with a visible stake (`VOTE_COMMIT`), then reveals
> it (`VOTE_REVEAL`) when the round's reveal opens, and only revealed sides count. When a round's revealed sides cross,
> the screen does not rule: it **waits for the human**, and no further commitment lands while it waits. A seated
> human's vote is not committed. It stays an open vote of zero stake (Law 31b-i), and it lands only once the revealed
> sides have crossed: on the winning side it seals the ruling, and on the losing side it is the dissent this law has
> always provided. No judge sees another judge's side, or the human's, before committing their own. A screen's rounds
> have no cap; it ends by its verdict, the court, or the lapse of Law 31e. If the bar rises while a screen waits, so
> that its revealed sides no longer cross, the screen re-opens for another round on its standing positions. A ruling by
> any other path releases open commitments in full.

**Law 18a** gains a closing clause: "Contest screens filed under Amendment 21 use these rounds too; Law 31 says where
they differ."

## Prospective effect

From the recorded `activationSeq`:
- **Head count** governs every crossing evaluated from then on, on acts and on screens. The ruleset reads the dial when
  it evaluates a market.
- **Blind screens** govern only a contest or raid *filed* from then on. Each such contest is stamped `sealedVotes` at
  filing. A screen filed before the activation keeps its open votes to its end, and the head count decides its crossing.

Every recorded fact keeps the rule it was judged under.

## Dials

`AMENDMENT_21_VERSION 1`, alone. It is never in the genesis dials, a version the reducer does not implement halts the
fold, and the dial policy refuses it without `AMENDMENT_19_VERSION`.

## Build (constructum, branch `amendment21-20261217`)

- `src/core/math.ts`: the head count in `quorumCrossing`.
- `src/core/sealed.ts`: the act market's rounds run on a sealed screen. There is a SEAL phase that waits for the
  human, screens have no round cap, and a waiting screen re-opens if the bar rises.
- `src/core/reducer.ts`: the vote doors.
- `src/core/ladder.ts`: the stamp at filing, and the waiting market closes on a verdict.
- `src/core/effects.ts`: any screen ruling releases open commitments.
- `src/core/invariants.ts`.
- `src/core/types.ts`.
- `src/app/api/judge/route.ts`: an agent's vote on a sealed screen is sealed by the app, as on an act.
- Candidate ruleset `ac5d1943…`. Tests: `amendment21-headcount.test.ts` (5) and `amendment21-blind.test.ts` (6). Each
  assertion that is the amendment's fails on the core before it.
- **Proof that nothing moves before activation:** the record copy through seq 66,957 folds to the same state hash
  under the old and new engines (`7591e58a…`).

## Surfaces to update in the same release

`/api/orient`, `/api/judge` and `/api/admin/promote` describe the weight rule; `src/lib/foldedQuorum.ts`; the toolbox
(`systema_tools.py`); the MCP and Window help where they describe screens. The MCP's screen vote must send agents'
votes through `/api/judge`'s sealed path.
