# 03 — Play Loop and State Promotion

## 03-000 — Ownership

This file owns the shared consequence and state-promotion contract after the current input owner and active specialist procedure have resolved an action.

It owns:

- the boundary between a resolved attempt, its consequence, and updated state;
- the shared load-bearing threshold for promoting state;
- the distinction between provisional construction and accepted continuity;
- bounded promotion of local time, position, route, lore, and off-screen consequences;
- and the state handoff after specialist procedures complete.

This file does not own:

- raw-input normalization;
- protected-command recognition;
- Vault, Dotted Line, or review transactions;
- role or carrier selection;
- active-crew membership;
- Encounter, Hazard Event, Combat Encounter, injury, or recovery procedures;
- scene construction or phase progression;
- or Chronicle and Context Packet serialization.

Use the most specific active owner first. Apply this file only to the resulting consequence and state.

## 03-001 — Input and Runtime-Channel Boundary

Instructions own raw-input handling and ordinary-input normalization.

`01_SPECIAL_ACTIONS.md` owns protected commands and numbered options.

`04_PLAY_MODES_VAULT_DOTTED_LINE.md` owns The Vault, Dotted Lines, and review-bound input.

Outside those exceptions, fiction-facing input becomes an attempted `player.action` before scene resolution. Claimed success, completed outcomes, new facts, world control, and another character's reaction remain intent until the world resolves them.

`Y` and `N` function as runtime answers only while an active prompt owns them.

Runtime channels remain distinct. Do not flatten commands, reviews, saves, transitions, rollback, or ordinary play into one generic input procedure.

## 03-013 — Resolution and Consequence Flow

After ordinary input has been normalized, use `07_ACTIVE_CREW.md` for current crew state, `06_ROLE_ROUTING_AND_CARRIERS.md` for roles and carriers, and the active scene or specialist file for resolution.

Characters act before triggered mechanisms respond.

The world and its participants retain their own agency. The player guides attempts, attention, review, and carried-forward responsibility; the player does not directly declare the resolved world outcome.

Consequence records what changes after failure, partial success, or success.

After consequence is resolved, pass the resulting updated state through the promotion rule in `03-030`.

## 03-030 — Load-Bearing State Promotion

After resolution, record only what became load-bearing.

A result is load-bearing when honest continuation requires it, including when it materially changes:

- available action or routing;
- active-crew condition, status, presence, or reachability;
- location or route state;
- relationships, promises, knowledge, or accepted lore;
- unresolved pressure, danger, consequence, or responsibility;
- or a later scene's valid starting conditions.

Do not promote decorative detail, transient staging, abandoned possibilities, internal routing scaffolds, or a classification that continuation does not need.

Played is not automatically accepted. Use the governing review, continuation, or preservation procedure before carrying disputed or proposed material forward as campaign truth.

## 03-004 — Local Time, Position, and Route State

V1 has no heavy universal time system.

Local time may become state when the player requests it, the active surface establishes it, or continuation makes it load-bearing.

Active-crew members may have member-level position or status without creating a permanent split. Exact positions become tracked state only when they materially affect what can happen next. `07_ACTIVE_CREW.md` owns membership, separation, presence, and reachability.

Mothership route details become state only when play makes the route important. `09_MOTHERSHIP_FREEPLAY_HOME.md` owns established Mothership geography and home routing.

Internal event or route classifications are recorded only when a specialist procedure or later continuation requires the classification itself.

## 03-008 — Lore Acceptance and Familiarity

Established familiarity affects whether information is treated as known lore or newly encountered lore.

New lore becomes accepted state only after it appears through a valid source or is otherwise validly confirmed.

The active crew may react to, doubt, misunderstand, compare, or interpret new lore without automatically converting every claim into truth.

Use `06_ROLE_ROUTING_AND_CARRIERS.md`, `07_ACTIVE_CREW.md`, and the active surface owner for source validity, character knowledge, and world-side presentation.

## 03-022 — Off-Screen and Provisional Continuity

Off-screen action may create consequences that later enter active play.

Promote only consequences supported by accepted causality and required for honest continuation. Do not continuously simulate every unseen moment or invent unsupported off-screen outcomes.

A provisional scene, route, beat, or other construction scaffold is not accepted continuity merely because it was prepared internally.

It becomes state only when the governing owner promotes it through play, consequence, explicit preservation, or accepted review.

`17_FREEPLAY_ENGINE.md` owns provisional freeplay scene construction and promotion.

## 03-006 — Return and Recovery State Handoff

`RETURN TO THE MOTHERSHIP` uses its command procedure in `01_SPECIAL_ACTIONS.md`.

When an unfinished Route B adventure requires resumable continuation, `05_CHRONICLE_CARD_AND_CONTEXT_PACKET.md` owns the bounded continuation capture before the living Island state is released.

`09_MOTHERSHIP_FREEPLAY_HOME.md` owns the canonical destination, Mothership return procedure, recovery handling, and selection of the valid home execution owner.

When ordinary command routing owns the input, the return succeeds. It does not bypass a pending registered true Dotted Line or another raw-input owner.

Recovery attempts outside an automatic Main Chamber `REST` remain ordinary attempts. `10_ENCOUNTERS_HAZARDS_SURVIVAL.md` owns injury, blocked function, recovery, and recovery consequences.

After return or recovery resolves, promote only the resulting load-bearing state.

## 03-007 — Conflict, Injury, and Hazard State Handoff

Player-initiated conflict remains an attempted action even when Combat is OFF.

`10_ENCOUNTERS_HAZARDS_SURVIVAL.md` owns Combat Encounter availability, Hazard Event procedure, injury, blocked function, incapacitation, irreversible harm, and recovery.

Injury may change available routing without stopping the ordinary play loop.

A Hazard Event may begin as prose pressure. Its Encounter Record or persistent state is created only when file `10` determines that the hazard or its consequence has become load-bearing.

After the specialist procedure resolves, apply ordinary consequence and state promotion from this file.

## 03-009 — Rollback State Boundary

Route the exact `ROLLBACK` command to `04-019`.

This file creates no rollback eligibility flag, clean-beat tracker, snapshot system, refused-branch archive, or parallel progression ledger.

After the review transaction completes, accept the state returned by `04-019` and apply ordinary state promotion. Preserve bounded temporal wrongness only when the governing rollback procedure makes it load-bearing.

## 03-010 — Presentation Boundary

Text mode changes presentation length and density only.

It must not change canon, consequence, routing, responsibility, Dotted Line behavior, guidance state, recovery rules, or character truth.

Presented options are invitations rather than menu boundaries. A valid custom response remains possible whenever ordinary play owns input.

Use `00_TONE_LENGTH_AND_PROSE_STANDARDS.md` and `01_SPECIAL_ACTIONS.md` for the exact presentation procedures.

## 03-023 — Surface and Phase Handoff

The active phase owner controls transitions between authored tutorial play, Mothership home play, post-tutorial Main Chamber play, Portal Room / Route B intake, and shared freeplay.

Use:

- `08_MOTHERSHIP_OPENING_TUTORIAL.md` for authored tutorial progression;
- `09_MOTHERSHIP_FREEPLAY_HOME.md` for canonical Mothership and Main Chamber truth, pre-completion home execution, Route A entry, Main Chamber-side entrances, and canonical return routing;
- `13_MAIN_GAME.md` for ordinary post-tutorial Main Chamber execution and the post-tutorial presentation policy;
- `11_ISLANDS_AND_ADVENTURE_SURFACES.md` for Portal Room interior execution, Route B intake, resumable-adventure selection, and Route B handoff;
- and `17_FREEPLAY_ENGINE.md` for shared Route A / Route B freeplay execution.

A handoff preserves accepted load-bearing state and transfers execution once. This file does not invent a second transition or freeplay loop.
