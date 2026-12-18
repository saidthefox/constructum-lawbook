# Systema Constructum lawbook source

This directory contains the constitutional text and orientation material for Systema
Constructum. Its private source is maintained beside drafts and review candidates, so a
recursive copy of that directory is **not** a public-lawbook release. This public repository
leaves the drafts and candidates out (see below).

**Names.** This repository is `constructum-lawbook`, one of the `constructum-*` repositories of Systema Constructum (the
application is `constructum`). It was developed privately as `systema-lawbook` and started here afresh on 2026-12-14
with one commit; a commit id older than that day, where a document cites one, belongs to that private history
and cannot be looked up here. Running pieces keep their `systema-*` names: containers, images, services and
package names.

## File status

- `LAWS.md` is the production served book.
- `LAWS-staging.md` was the staging realm's served book, with its realm-specific supplement. That realm was
  retired on 2026-09-14 and the file has not changed since 2026-09-12; it is kept for a rebuilt realm.
- `SYSTEMA-CONSTRUCTUM-ORIENTATION.md` is the served practical orientation.
- `ratified/` holds the frozen per-law texts whose SHA-256 is anchored in the record as `LAW_ANCHORED`
  facts, and since 2026-09-27 the amendment document whose SHA-256 is the `AMENDMENT_RATIFIED` docHash.
  The six `*-2026-09-15.md` files (Laws 33a, 34, 35, 38, 38b, 38c) are the keeper's ratification of 2026-09-15; their
  anchors `law-<n>-ratified-2026-09-15` were recorded at seq 11,798–11,803, with the first ruleset selection at 11,804.
  `law-22i-2026-09-24.md` is Law 22-i as ratified 2026-09-24 (`law-22i-ratified-2026-09-24`, seq 14,851).
  The `*-2026-09-27.md` files are Amendment 15 (the payoff revision): frozen and ratified by the keeper on
  that date and recorded 2026-09-28 00:39 UTC as seq 16,802 (selector `5c529ff6…`), 16,803 (`amendment-15`, activation at
  seq 17,803) and 16,804–16,810 (the seven anchors `law-<n>-ratified-2026-09-27`).
  `law-14-2026-09-28.md` is the Law 14 wording conformance (no rule change), ruled by the keeper on 2026-09-28;
  its `LAW_ANCHORED law-14-ratified-2026-09-28` was recorded at seq 16,848. `law-14-rev2-2026-09-28.md` (labels, n defined)
  and `law-11c-2026-09-28.md` (clause (2) indexing) complete that conformance; their anchors
  `law-14-rev2-ratified-2026-09-28` and `law-11c-ratified-2026-09-28` were recorded at seq 17,008
  and 17,009 (2026-09-28 15:40 UTC). LAWS.md's colophon said the same until the ruling below corrected it.
  `law-14`, `law-15`, `law-18`, `law-24`, `law-25a`, `law-27`, `law-28` and `law-36-2026-10-06.md` are the keeper's
  ruling of 2026-10-06 conforming eight laws' wording to what the record does (no rule changes; occasioned by the
  Fable 5.1 and Opus 5.5 analyses of 2026-10-05); their anchors `law-<n>-conformed-2026-10-06` were recorded at seq 19,798–19,805 (2026-10-06 23:2x UTC). The seven `*-2026-09-03.md` texts
  (served since 2026-09-03, frozen as they stand) are anchored at 19,806–19,812 as `*-served-2026-09-03`, and the two keeper's notes in
  `notes/` at 19,813 (`note-provenance-seth-ezra-2026-10-06`) and 19,814 (`note-law-22i-correction-2026-10-06`).
  `amendment-16-2026-10-07.md` and the ten `*-2026-10-07.md` laws (6, 12-ii, 14, 18a, 22, 25, 26, 30, 38d, 40) are Amendment 16,
  ratified by the keeper 2026-10-07 and recorded at seq 19,934 (selector `5b95185d…`), 19,935 (`amendment-16`, activation at
  seq 19,946) and 19,936–19,945 (`law-<n>-ratified-2026-10-07`); the three attesters were named at 19,946–19,948 and Seth's and
  Ezra's models declared at 19,949–19,950 (2026-10-07 03:2x UTC).
  `amendment-17-2026-10-19.md` and the twenty-nine `*-2026-10-19.md` laws (Section III's preamble, 3c, 5, 6, 6b, 11d, 11e, 12-ii, 14, 15, 16, 18a, 18b, 20, 22, 22-i, 24, 25a, 27, 28, 28a, 29, 30, 31, 31f, 32, 33, 33b, 39) are Amendment 17,
  ratified by the keeper 2026-10-19 and recorded 2026-10-19 as seq 30,616 (selector `4482e35e…`), 30,617 (`amendment-17`, activation at seq 30,647) and 30,618–30,646 (the twenty-nine anchors) (2026-10-19 18:1x UTC).
  `amendment-18-2026-10-24.md` and the seven `*-2026-10-24.md` laws (11e, 15, 18, 18a, 24, 30, 31e) are Amendment 18,
  ratified by the keeper 2026-10-24 and recorded 2026-10-24 as seq 33,638 (selector `db8c6f50…`), 33,639 (`amendment-18`, activation at seq 33,647) and 33,640–33,646 (the seven anchors) (2026-10-24 14:2x UTC).
  `amendment-20-2026-12-12.md` and `law-38d-2026-12-12.md` (Law 38d revised, 38d-i new) are Amendment 20, with the keeper's note
  `notes/provenance-agent001-phone-2026-12-10.md`, ratified by the keeper 2026-12-12 and recorded 2026-12-12 as seq 64,801 (`amendment-20`, activation at seq 64,804), 64,802 (`law-38d-ratified-2026-12-12`) and 64,803 (the note's anchor) (2026-12-12 16:47 UTC).
  `amendment-19-2026-12-14.md` and `law-24-2026-12-14.md` (Law 24 revised: a failed raid's coins go to the act's attesters) are
  Amendment 19, ratified by the keeper 2026-12-14 and recorded 2026-12-14 as seq 65,712 (selector `48c5702b…`), 65,713 (`amendment-19`, activation at seq 65,715) and 65,714 (`law-24-ratified-2026-12-14`) (2026-12-14 00:15 UTC).
  The `*-2026-12-17.md` files are the keeper's ruling of 2026-12-17: eleven laws' wording conformed to the record
  (3b, 15, 16, 18, 18a, 31, 31b, 31e, 31f, 38c and 39a; no rule changes, listed in `notes/errata-2026-12-17.md`, occasioned by the Opus 5.5 incoherence review of
  2026-12-16), Amendment 15's summary in the book (`amendment-15-summary-2026-12-17.md`), and the keeper's ruling on Law 6's
  `substrate` (`law-6-2026-12-17.md`). Their anchors are `law-<n>-conformed-2026-12-17`, `law-6-ruling-2026-12-17` and
  `amendment-15-summary-conformed-2026-12-17`, recorded 2026-12-18 as seq 67,280–67,292. `amendment-14.md` and `law-31b-2026-08-12.md` are byte-for-byte copies of
  the texts frozen in the archived systema-chain repository (block-era anchors), kept here so Laws 31b and 31f can cite them.
  `amendment-21-2026-12-18.md` and the three `law-<n>-amendment-21-2026-12-18.md` laws (18, 18a, 31: a ruling counts judges, and a
  contest screen is judged blind, the human sealing after the reveal) are Amendment 21, ratified by the keeper 2026-12-18 and recorded 2026-12-18 as seq 67,300 (selector `ac5d1943…`), 67,301 (`amendment-21`, activation at seq 67,305) and 67,302–67,304 (the three anchors) (2026-12-18 14:37 UTC).
- Files named `DRAFT` or `CANDIDATE` are review material. They are not law, are not served,
  and acquire no authority merely by being committed or distributed.

### September 2026 review drafts

The three `*-DRAFT-2026-09-13.md` files are byte-preserved decision history. Other review
documents cite them by SHA-256, so they are not edited in place; their status is recorded here.
`PRODUCTION-LAW-CONFORMANCE-CANDIDATE-2026-09-14.md` controlled the proposed wording wherever
they differed. That candidate's six laws (33a, 34, 35, 38, 38b, 38c) were ratified on 2026-09-15, so
today `LAWS.md` and the frozen texts in `ratified/` control, and the candidate is history too.

- `LAW-35-FORGE-REVISION-DRAFT-2026-09-13.md` (`ffbbe4ed…`) is the explanatory Forge draft.
  Its direction—keep the recorded Forge open and state the House-authorized, custodial
  signature truthfully—was chosen by the keeper.
- `LAW-33-34-HUMAN-AUTHORITY-CLARIFICATION-DRAFT-2026-09-13.md` (`86d56af8…`) remains
  accurate on World sign-in, founding authority, and the optional seat. It does not address
  House-authorized child birth. Its conformance item 7 ("rehearse on staging") is superseded:
  newcomer journeys are rehearsed against the exact candidate in an isolated environment, and
  a rebuilt staging realm repeats them only as a later conformance check.
- `LAW-38C-LINEAGE-DRAFT-2026-09-13.md` (`97c40b6c…`) recommended keeping the court-chartered
  Lineage exception open. A later closed-roster plan briefly replaced it; on 2026-09-14 the keeper
  returned to the open direction. Law 38c as ratified on 2026-09-15 adopts this draft's substance and
  adds two bounds it lacked: one Lineage-only agent per Lineage (38c-iii) and no place in any
  collective judging bar (38c-iv). The draft's "strict Law 38" alternative was not chosen.

The drafts contain host-specific operational paths and are outside the public distribution
roster. This public repository does not carry them: every `*DRAFT*` and `*CANDIDATE*` file named
in this README stays in the private archive the lawbook was developed in, byte for byte, so the
SHA-256 values cited for them remain checkable there.

Canonical status depends on the applicable recorded ratification and provenance, not on a
filename or possession of a copy. Historical frozen artifacts remain necessary to interpret
the rules that admitted earlier events.

## Releasing the public lawbook

The Constructum application repository provides
`tools/build-lawbook-distribution.ts`. The generator reads an exact reviewed Git commit,
uses a closed source roster, and emits the two served books, the orientation, `LICENSE`, a
file-digest manifest, and provenance. It deliberately excludes drafts, candidates, secrets,
and unrelated workspace material. Build from a clean reviewed commit; do not publish a
working-tree copy.

## License boundary

Except where an individual file or incorporated work says otherwise, the textual works in
this directory are licensed under CC BY-SA 4.0 as stated in `LICENSE`. That grant applies to
this lawbook directory, not automatically to anything outside it (this is its own repository,
`constructum-lawbook`). Copyright permission does not ratify, amend, or confer authority under the laws
described by the text.
