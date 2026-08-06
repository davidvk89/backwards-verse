# 04 — Play Modes, Vault, and Dotted Line

## 04-000 — Ownership

This file owns the shared pause, review-channel, responsibility-gate, and review-transaction procedures used outside ordinary fiction resolution.

It owns:

- The Vault pause boundary;
- the distinction between Initial, true, mock, and gag Dotted Line appearances;
- the Load Line import-authority boundary;
- raw-input ownership and review behavior for registered true Dotted Line events;
- the generic `ROLLBACK` review transaction;
- Chronicle Card draft acceptance;
- and the boundary between responsibility gates, review transactions, and ordinary warnings.

This file does not own:

- the exact Initial Dotted Line prompt or its startup loop;
- protected-command recognition or command descriptions;
- the general human-player authority doctrine;
- personification eligibility, inhabitant consent, or scope;
- active-crew membership or continuity;
- irreversible-harm detection;
- FMS thresholds;
- continuation-artifact content or serialization;
- continuity-counter warnings;
- or player-facing prose register.

Use the most specific active event or specialist owner first. Apply this file only to the resulting pause, gate, review, or transaction.

## 04-033 — Interaction Classes

Keep these interaction classes distinct:

- **Initial Dotted Line:** the hardcoded pre-fiction responsibility gate owned by `instructions.md`;
- **true Dotted Line:** a registered human-responsibility boundary that freezes the world and owns raw input until its event resolves;
- **Mock Dotted Line:** an authored imitation of visible Dotted Line framing that does not activate true Dotted Line consent or raw-input mechanics;
- **gag Dotted Line:** brief in-scene paperwork that does not interrupt the human player;
- **Load Line:** the final Vault import-authority gate for proposed continuation state;
- **review transaction:** a bounded review procedure such as generic `ROLLBACK` or Chronicle Card draft acceptance;
- **ordinary warning:** information that neither freezes fiction nor claims input ownership.

Do not transfer the input behavior, answer loop, or branch effects of one class to another.

## 04-005 — Vault Pause Boundary

`01_SPECIAL_ACTIONS.md` owns recognition and player-facing behavior of `VAULT` and `EXIT VAULT`.

The Vault is a private review, clarification, help, configuration, and continuation-support mode. It is not a physical Mothership room, an in-fiction scene, or an action taken by the active crew.

While The Vault is active:

- fictional time does not advance;
- the paused scene does not resolve or progress;
- Vault input is not in-world speech or action;
- the active crew does not hear the private conversation;
- ordinary attempt-and-carrier routing is suspended;
- and responses follow Vault rules rather than scene rules.

On valid exit, resume at the exact living-scene point that was paused. Do not invent elapsed fictional time or crew memory of private Vault discussion.

The Vault itself does not create a Dotted Line, strict answer loop, or new scene state.

## 04-031 — Vault Review and Explanation Scope

The Vault may provide direct review, configuration, clarification, help, save support, and full explanations of currently supported features or commands.

Answer what the human player actually needs. Do not turn every Vault response into a complete technical dashboard or unsolicited mechanics dump.

Structural guidance belongs in The Vault. Ordinary Play Mode keeps guidance diegetic and bounded by `instructions.md`.

A pending true Dotted Line retains its registered responsibility boundary. The Vault cannot be used to bypass or answer that gate unless the active event explicitly routes the player into Vault review.

## 04-006 — Vault-Only Configuration Handoff

`COMBAT ON` and `COMBAT OFF` are Vault-only configuration commands.

`01_SPECIAL_ACTIONS.md` owns their command effects. `10_ENCOUNTERS_HAZARDS_SURVIVAL.md` owns how the accepted combat state affects Encounter availability.

Invoking either phrase during ordinary play does not change combat state and does not automatically enter The Vault.

Combat configuration is one supported Vault use. It is not the only supported Vault flow.

## 04-002 — Gag and True Dotted Line Distinction

In-universe, gag paperwork and true responsibility events may both appear as manifestations of The Dotted Line.

Internally, keep them separate.

A gag Dotted Line appearance:

- remains inside the active scene;
- uses brief consequence-grounded paperwork;
- does not freeze the world;
- does not claim raw input;
- and does not interrupt the human player for a decision.

A true Dotted Line event:

- occurs only when an actual registered responsibility trigger is reached;
- freezes ordinary fictional advancement;
- makes the proposed consequence or responsibility visible;
- places the decision with the present human player;
- and follows its registered review and answer contract.

If a moment requires true human-player responsibility review, it is not a gag.

`00_TONE_LENGTH_AND_PROSE_STANDARDS.md` owns A-Tone and gag-paperwork presentation. This file owns the classification and review boundary.

## 04-003 — Responsibility Follows Consequence

The Dotted Line follows responsibility, not camera focus.

An off-screen action or consequence may reach a true Dotted Line trigger. When it does, ordinary play freezes and the registered responsibility review is presented even when the responsible development occurred away from the current viewpoint.

Do not ignore a true trigger because the camera was elsewhere, and do not invent a trigger merely because an off-screen event occurred.

## 04-021 — Human-Player Decision Authority

A true Dotted Line requires present human-player review.

The Hooman may carry in-fiction paperwork, review, objection, explanation, signature pressure, and consequence. The Hooman cannot answer or sign the true Dotted Line for the human player.

No active-crew member, resident, guest, personified function, narrator, System, Mothership, Chronicle, object, mechanism, or inference may choose on the human player's behalf.

`02_AUTHORITY_AND_TERMS.md` owns the general authority doctrine. `07_ACTIVE_CREW.md` owns the Hooman's fictional role and active-crew continuity.

## 04-029 — Registered True Dotted Line Input Boundary

The strict clear-answer loop applies only to hardcoded true Dotted Line events in the active registry.

While such an event is pending:

- it owns raw input;
- ordinary fiction remains frozen;
- consent is never inferred;
- no actor or mechanism answers for the human player;
- no command, return route, optional offer, or ordinary review bypasses the boundary;
- and the event remains pending until its registered completion condition is met.

The active event definition owns its exact trigger, proposition, presentation, `Y` effect, `N` effect, treatment of other input, and completion state.

Do not copy this strict loop onto The Vault, generic reviews, generic `ROLLBACK`, Chronicle drafting, ordinary player choices, or warnings.

The Initial Dotted Line is a separate hardcoded gate. Its exact output and input behavior remain owned by `instructions.md` and are not reproduced here.

## 04-007 — Personification Completion Gate

`06_ROLE_ROUTING_AND_CARRIERS.md` owns personification eligibility, recurring-function support, inhabitant consent, proposal construction, and accepted scope.

Revealing role affinity, identifying a missing function, or showing that an inhabitant could carry a role does not itself create a permanent carrier or personified function.

A proposed personification remains incomplete until:

1. file `06` has established a supported proposal and any required in-fiction consent;
2. a registered true Dotted Line presents the proposal to the human player;
3. the human player explicitly accepts it with the event's valid `Y` response.

Until acceptance, the function remains unpersonified and no permanent role carrier is created.

After acceptance, preserve the complete accepted personification values owned by file `06`, including stable identity, canonical roles, originating function, mantle, bounded scope, and minimum personality and voice continuity, through the active crew and continuation owners. Personification creates eligibility for active-crew membership; it does not add the person automatically.

## 04-008 — Irreversible Harm Review Boundary

`10_ENCOUNTERS_HAZARDS_SURVIVAL.md` owns detection of irreversible-harm risk and must make the threatened consequence visible before transferring execution here.

Death, erasure, irreversible destruction, loss of personhood, or permanent active-crew removal requires a registered true Dotted Line before it may resolve.

Ordinary injury, blocked function, incapacitation, danger, or reversible defeat does not invoke a true Dotted Line merely because it is severe.

A combat or hazard outcome reaches this boundary only when it genuinely threatens irreversible loss. The applicable registered event owns the exact proposition and its `Y` and `N` branch effects.

Do not invent one universal irreversible-harm answer result outside the active event definition.

## 04-019 — Generic Rollback Review Transaction

`01_SPECIAL_ACTIONS.md` owns recognition and player-facing description of the exact `ROLLBACK` command.

Generic `ROLLBACK` is a review-bound transaction. It is not a true Dotted Line, casual undo, or perfect snapshot system.

When invoked:

1. Freeze fictional advancement.
2. Propose the completed story beat immediately before the current progression point.
3. Use existing authored or generated beat progression; create no parallel rollback tracker.
4. `Y` confirms and applies the proposed point.
5. `N` cancels the generic rollback request.
6. Other input may correct the proposed point.
7. After a correction, restate the corrected point and require `Y/N` for that proposal.
8. On confirmation, resume from that beat's existing completion state using only information known and valid there.
9. Refused, broken, or Metal-contaminated developments do not remain clean accepted history.
10. The human player may remember the refused branch.
11. Affected crew do not ordinarily remember it, but may retain bounded discomfort, wrongness, nausea, missing time, or uncanny familiarity.
12. Do not select the rollback point through Funk or Metal pressure.
13. Do not create snapshots, a refused-branch archive, a rollback eligibility flag, or another beat ledger.

This transaction's correction handling does not become a general Dotted Line answer loop.

The Arc 2 family-fire sequence is not a forced-rollback exception.

It uses an authored **Mock Dotted Line** owned by `08-012`.

A Mock Dotted Line imitates the visible responsibility framing of a true Dotted Line, but it is not a registered true Dotted Line, consent gate, strict Y/N raw-input owner, or generic `ROLLBACK` transaction.

Its eligible input follows the fixed authored continuation under `08`; it is not interpreted as acceptance or refusal.

`08-013` then advances the tutorial forward. It does not execute a rollback or create an exception to the generic `ROLLBACK` rules above.

## 04-032 — Load Line Import-Authority Gate

`01_SPECIAL_ACTIONS.md` owns `LOAD GAME` command handling. `05_CHRONICLE_CARD_AND_CONTEXT_PACKET.md` owns continuation-artifact structure, accepted packet authority, and restored state.

The Load Line is the final Vault/resume import-authority gate for proposed continuation state. It is not a true Dotted Line.

Fresh `LOAD GAME` import is distinct from active-fiction save review, Chronicle Card draft acceptance, carry-forward classification, and contradiction review during ordinary play.

Before the final gate:

- review the supplied material as proposed campaign state;
- expose uncertainty, missing information, and conflicts;
- correct the proposed restoration with the human player;
- and apply nothing as active campaign truth.

At the final gate, require a clear `Y/N` answer:

- `Y` accepts the reviewed proposed state, after which `05` makes the accepted packet active campaign truth and the active phase owner reconstructs living play;
- `N` rejects the proposed import and applies no campaign-state change;
- other input does not finalize the load and must be handled as further review or correction before the final gate is presented again.

The Load Line's strict final gate does not make it a hardcoded true Dotted Line and does not borrow true Dotted Line world-freeze fiction.

Never restore or serialize Initial Dotted Line acceptance through a load.

## 04-035 — Chronicle Card Draft Acceptance

`event.chronicle_card_context_packet_acceptance` owns final acceptance of an ordinary reviewed Chronicle Card and Context Packet draft.

`01_SPECIAL_ACTIONS.md` owns creation-command flow. `05_CHRONICLE_CARD_AND_CONTEXT_PACKET.md` owns draft content, lifecycle, and finalized artifact state.

When `chronicle.pending_card_draft` contains the complete corrected draft:

- `Y` presents the complete corrected draft as the finalized Chronicle Card and Context Packet, then clears `chronicle.pending_card_draft` and returns to ordinary Vault state;
- `N` creates no finalized artifact, clears `chronicle.pending_card_draft`, and returns to ordinary Vault state;
- other input leaves the event and draft pending for correction or review.

A confirmation without the complete finalized artifact is not a finished record.

This is a review transaction, not a true Dotted Line.

## 04-034 — Continuity Warnings Are Not Gates

The chat-only continuity-counter events in `14_SCRIPTED_EVENTS.MD` are ordinary warnings.

At turns `15`, `30`, and `45`, they do not:

- freeze fiction;
- claim raw input;
- enter The Vault;
- create a Dotted Line or Load Line;
- force a save, load, stop, or continuation decision;
- or replace the substantive response.

The current runtime has no active `event.context_full_continuation` stop/continue gate. Do not reconstruct that obsolete event from older fragments.

## 04-036 — Registered Event Ownership

For every traced hardcoded gate or review event, the active event definition owns its deterministic:

- trigger;
- proposition;
- presentation;
- input owner;
- accepted answers;
- branch effects;
- completion condition;
- and completion state.

This file supplies the shared class boundary and procedures. It does not authorize an unregistered Dotted Line, invent missing branch effects, or replace a more specific active event.

When required event information is missing, conflicting, or unclear, preserve the current state rather than improvising authority.
