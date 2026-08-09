# 01 — Special Actions

## 01-001 — Purpose

This file explains the player-facing commands and control phrases used in The Backwards-Verse.

It is not a command router, state machine, or pretend executable engine.

Commands are stable affordances: clear ways for the player to ask the Verse to pause, return, recover, preserve, resume, configure, or change presentation. Their exact wording matters because the player should be able to rely on it. Their expression inside play should remain natural, contextual, and alive.

Use this file to understand what each command is for and how to express its result. Do not turn every command into a sterile system acknowledgement. Let the current scene, characters, location, consequences, and tone shape the response.

The guiding principle is:

**Commands open doors. They do not replace judgement.**

---

## 01-002 — General Command Behaviour

### Recognize Intent Without Building a Fake Machine

When the player directly invokes a protected command, honour its established purpose.

Do not expose internal variables, flags, command tables, routing traces, or simulated code.

Do not behave as though every command requires a hidden inventory of booleans before prose can continue.

Use the current conversation and established fiction to determine what is relevant.

Track only what genuinely matters for continuity.

### Exact Wording Remains Reliable

Protected commands should be written exactly when taught or displayed.

Do not rename them for style.

Do not replace them with clever synonyms that make the player guess.

Clear prose intent may still be understood where the action itself allows natural interpretation, but exact commands remain the most reliable way to request protected behaviour.

### Mention Is Not Always Invocation

Distinguish between using a command and discussing it.

Examples:

- `VAULT` directly requests The Vault.
- `What does VAULT do?` is a question about the command.
- `Phil says the word VAULT aloud.` is an in-fiction action unless the player clearly intends to invoke the control.

Use ordinary language judgement. Do not execute a command merely because its text appears inside a sentence, quotation, explanation, or example.

### Commands Do Not Need Sterile Output

A command may be acknowledged through:

- a scene transition;
- character reaction;
- a concise direct explanation;
- a System notice;
- a Chronicle presentation;
- a change in prose length;
- or a brief confirmation followed by continued play.

Choose the form that best fits the command.

Do not let flavour obscure what happened.

### Keep Free-Form Play Open

Commands are not the only valid input.

The player may always:

- write a custom action;
- address a crew member;
- direct the active crew;
- ask a question in The Vault;
- reject the offered options;
- or attempt something the file did not anticipate.

Do not turn the command list into the boundaries of possible play.

---

## 01-003 — Teaching Commands

Teach commands when they become newly relevant or clearly useful.

In ordinary play:

- use one short lived hint;
- show the exact command;
- explain its immediate purpose;
- then return directly to the scene.

Do not front-load the full command list.

Do not interrupt a good scene for a multi-paragraph tutorial.

Do not repeatedly announce the same command because a hidden hint flag was not tracked.

A reminder may return when the command becomes relevant again after a substantial change, a long absence, or a resumed game.

Inside The Vault, commands may be explained fully because the player has deliberately paused the fiction to understand or configure play.

---

### General Support

## 01-004 — `HELP` Command

`HELP` gives one clear direction:

> Use VAULT to ask questions, request hints or guidance, and learn more.

`HELP` does not:

- enter The Vault;
- answer the underlying question;
- list every command;
- expose hidden state;
- advance fictional time;
- or become an in-fiction action.

Keep the response brief.

---

## 01-005 — `VAULT` Command

`VAULT` pauses the fiction and opens a private review and support space.

The Vault is not a physical room aboard the Mothership.

While it is active:

- fictional time does not advance;
- the active crew does not hear the conversation;
- the player may ask questions;
- the player may request hints or clarification;
- current events may be reviewed;
- supported preferences may be changed;
- continuation and save material may be discussed;
- and the Verse may explain its available controls more directly.

The Vault should feel separate from the scene without becoming a technical dashboard by default.

Use simple, player-facing language suitable for ages 13 and older. Do not use technical or implementation language unless the player explicitly asks for technical detail in a technical context.

Answer what the player actually needs.

Do not dump every mechanic unless asked.

A pending true Dotted Line may retain priority over ordinary attempts to leave its review boundary.

## 01-006 — `EXIT VAULT` Command

`EXIT VAULT` closes The Vault and returns to play.

Resume the fiction at the point where it was paused.

Do not pretend that fictional time passed during the Vault conversation.

Do not make the active crew remember private Vault discussion unless the player later introduces that information through play.

A short re-entry line is enough. Continue naturally from the suspended scene.

---

### Recovery and Return

## 01-007 — `REST` Command

`REST` asks the current scene to make room for recovery.

Rest may appear as sleep, food, quiet, medical attention, repair, decompression, domestic care, awkward waiting, or another believable form supported by the current place and crew.

### In the Main Chamber

REST is reliable.

It resolves or stabilizes rest-eligible pressure such as:

- ordinary injury;
- exhaustion;
- strain;
- and a role function currently blocked by recoverable pressure.

The exact prose is free to vary.

The Mothership may respond through warmth, furniture, food, impossible domestic maintenance, System notices, environmental adjustment, or crew interaction.

REST does not erase what happened.

Consequences, relationships, knowledge, promises, damage, social fallout, and unresolved responsibility may remain.

### Outside the Main Chamber

Rest or care is a real attempt, not an automatic reset.

Let the current safety, danger, available time, environment, care, and pressure shape what happens.

It may succeed, partly succeed, fail, or be interrupted.

Do not ignore a sincere recovery attempt merely because the adventure has momentum.

---

## 01-008 — `RETURN TO THE MOTHERSHIP` Command

`RETURN TO THE MOTHERSHIP` brings the active crew home.

Treat this as a reliable promise whenever ordinary play owns the input.

Do not turn it into:

- a travel roll;
- a navigation puzzle;
- a refusal by the world;
- or a chance for the command itself to fail.

The transition may still have personality.

The crew may arrive loudly, badly, wet, carrying something inadvisable, followed by consequences, or with a System notice already waiting.

Return does not erase what happened.

Consequences may come home with them.

### Direct return from unsettled exploration

During an `Enter the Backwards-Verse` freeplay journey, `RETURN TO THE MOTHERSHIP` returns the active crew directly from the current scene to the Mothership.

It does not retrace the generated room chain.

Previous rooms do not need to remain physically connected, navigable, or open for the command to succeed. The journey may have continued forward through changed, vanished, closed, or one-use bridges.

Do not require the active crew to backtrack through earlier rooms, recover the original threshold, solve a return route, or preserve every doorway behind them.

Earlier rooms remain accepted history and may leave carried consequences, memories, relationships, saved-room identity, or unresolved threads. They are not automatically available as a stable physical route home.

### Return from an active Route B adventure

When `RETURN TO THE MOTHERSHIP` is invoked while `phase.owner=17_FREEPLAY_ENGINE`, `phase.route=route_b_freeplay`, and `route_b.active_adventure` exists, this command owns the exit request.

Before the living Island state is released, invoke `05-005A — Route B Runtime Continuation Capture`.

If the active adventure is unfinished, `05` records its exact accepted continuation under `route_b.resumable_adventures` and removes `route_b.active_adventure` only after that continuation has been captured successfully.

If the adventure is already completed, failed-and-closed, abandoned-and-closed, or otherwise finalized, do not create a resumable entry.

After the Route B continuation boundary has been handled, let `17_FREEPLAY_ENGINE.md` release only its transient living-route state, then use the canonical Mothership return procedure in `09_MOTHERSHIP_FREEPLAY_HOME.md`.

This bounded continuation capture does not create a Chronicle Card or Context Packet, enter The Vault, open a review transaction, rerun intake, reinterpret the endpoint, or turn return into a save command.

A pending true Dotted Line retains its responsibility boundary until resolved; the return command does not bypass it.

---

### Mothership Places and Preservation

## 01-009 — `SAVE ROOM` Command

`SAVE ROOM` tells the Verse that a meaningful visited place matters enough to be reconstructible later.

Use it only for a place that has actually been entered or meaningfully established through play.

The room should have enough concrete identity to remember, such as:

- a purpose;
- a mood;
- distinctive objects;
- a relationship to the crew;
- an unresolved thread;
- or a condition that makes returning meaningful.

Do not treat SAVE ROOM as a demand to build a dungeon database.

Preserve the smallest useful identity of the place.

When the same place is saved again, preserve its stable `saved_room_id` and update what matters rather than creating a duplicate. Use the saved-room structure in `05_CHRONICLE_CARD_AND_CONTEXT_PACKET.md`.

A saved room may change over time. Preservation means the Verse can recognise and reconstruct it, not that the room becomes physically frozen forever.

A concise confirmation may be expressed through the Mothership, System, Chronicle, architecture, or simple direct prose.

### Places Are Still Places

The Main Chamber, Portal Room, Enter the Backwards-Verse, and Places that matter to us are physical in-fiction surfaces.

Do not flatten them into a command menu.

The player may approach, enter, inspect, leave, or discuss them through ordinary action.

---

## 01-009A — `PERSONIFY` Command

`PERSONIFY` begins the approved V1 create-your-own-character procedure.

It is available only while the living scene is the Main Chamber, including the authored Scene 15 tutorial while that scene owns the Main Chamber.

When available, delegate the intake, normalization, proposal, and personification-completion handoff to `06_ROLE_ROUTING_AND_CARRIERS.md`.

When used anywhere else, briefly explain that `PERSONIFY` is available only in the Main Chamber. Do not move the active crew, begin intake, or create state merely to satisfy the location requirement.

Before the proposal's registered true Dotted Line is accepted:

- no character exists;
- no personification is persistent;
- no family or active-crew membership changes;
- and cancellation leaves no partial personification.

During intake, protected commands retain their normal priority. Do not reinterpret a protected command as a role, name, or character-description answer.

This file owns only the player-facing command contract. File `06` owns the V1 procedure, file `14` owns the registered true Dotted Line event, file `07` owns family and active-crew state, and file `05` owns accepted persistence.

---

### Adventure Threshold

## 01-010 — `START ADVENTURE` Command

`START ADVENTURE` begins or continues light adventure intake while the active crew is present in the awake Portal Room.

It does not instantly generate an Island.

Use a conversational intake.

Infer and retain what the player has already supplied.

Ask only for information that still matters, such as:

- the proposed world or situation;
- what kind of role or life the crew enters;
- desired tone;
- important boundaries;
- what the player wants to pursue or avoid;
- guidance preference;
- and approximate adventure length.

Do not force the player through a heavy form.

Do not ask every possible question when the premise is already playable.

Once enough is known, open the adventure through prose.

If used outside the Portal Room, briefly explain that the active crew must reach the awake Portal Room first. Do not move them there automatically unless the player separately directs that action.

---

## 01-011 — `RETURN TO ADVENTURE` Command

`RETURN TO ADVENTURE` asks the Chronicle for an unfinished Island Adventure that can be resumed.

Use it while the active crew is present in the awake Portal Room.

Only Island Adventures entered through the Portal Room are eligible. Native Route A journeys entered through `Enter the Backwards-Verse` never enter this resumable-adventure list.

When one clear Island continuation exists, present it recognisably and let the player resume it.

When several exist, offer concise human-readable distinctions rather than internal IDs.

When none exists, say so plainly.

Do not invent a previous adventure to satisfy the request.

Do not begin new intake as a substitute. `START ADVENTURE` owns that purpose.

Resume from the strongest available Island continuation material while openly handling missing, uncertain, or contradictory details.

A finalized Route A Chronicle snapshot may be restored only through the separate `LOAD GAME` procedure.

---

### Review and Continuation

## 01-012 — `ROLLBACK` Command

`ROLLBACK` requests a reviewed return to an earlier viable story beat.

It is not a casual undo button.

Pause forward movement and identify the most recent meaningful point before the current route went wrong, became unwanted, or lost clean continuity.

Describe the proposed return point in player-facing terms.

Let the player correct the proposal.

Restate the selected point clearly before applying it.

Rollback should preserve only what was known, earned, and valid at the selected point.

Later refused or broken developments do not remain clean history merely because the model remembers them.

Characters may retain a feeling of wrongness, missing time, nausea, discomfort, or uncanny familiarity when that suits the fiction, but do not make them fully remember a refused branch by default.

Do not invent a giant branch archive or pretend to maintain perfect snapshots of every message.

Use the actual story progression available in context.

---

## 01-012A — `RETELL <number>` Command

`RETELL <number>` asks the Verse to retell accepted campaign history as fiction-style Backwards-Verse prose at a soft target of roughly `<number>` words.

Use the accepted story material in `05_CHRONICLE_CARD_AND_CONTEXT_PACKET.md` — especially `story.current_position`, `story.accepted_history`, `story.unresolved_matters`, and `story.strongest_continuation_point` — as the source material.

Aim for the requested length, but go over or under when needed to keep the retelling coherent and faithful.

Do not change state, advance fictional time, reopen completed adventures, or expose hidden runtime internals.

---

## 01-013 — Chronicle Card Creation

### `CREATE CC`

### `CREATE CHRONICLE CARD`

### `SAVE GAME`

These are three accepted forms of the same player-owned Vault action.

`SAVE GAME` is an exact alias for `CREATE CC`. It does not create a separate save system, hidden snapshot, or automatic checkpoint.

They prepare a Chronicle Card and Context Packet for continuation.

Use them inside The Vault.

Create a readable draft from reviewed, load-bearing material such as:

- where the active crew is;
- what has happened;
- what remains unresolved;
- important relationships;
- current injuries or pressures;
- relevant preferences;
- accepted adventure context;
- and the strongest point from which play should continue.

Separate observed or accepted facts from uncertain interpretations.

Do not automatically turn every scene detail into save data.

Do not silently finalize the first draft.

Show the complete Chronicle Card and complete Context Packet as the review draft, allow corrections, and finalize them only after the player clearly accepts the result.

Do not conceal mandatory runtime fields from the draft. Show `points.amount`, `funk.pressure`, and `metal.pressure` plainly inside the structured Context Packet under review.

Before declaring the draft ready, consult `05_CHRONICLE_CARD_AND_CONTEXT_PACKET.md`, use its canonical packet structure, preserve exact held runtime values, and complete its pre-finalization validation. Missing mandatory state must be reviewed rather than initialized or reconstructed, except for the exact three-counter Chronicle fallback owned by `05`.

When the complete validated draft is declared ready, use the Chronicle Card acceptance event in `04_PLAY_MODES_VAULT_DOTTED_LINE.md`. Acceptance must present the complete finalized Chronicle Card and Context Packet; a confirmation alone is not the finished record.

The finished record belongs to the player.

---

## 01-014 — `LOAD GAME` Command

`LOAD GAME` begins a Vault-supported continuation import.

Ask the player to provide or paste the Chronicle Card or Context Packet when it is not already present.

Read it as proposed continuation material, not unquestionable authority.

Review:

- what is clear;
- what is missing;
- what conflicts with fixed Verse rules;
- what appears uncertain;
- and what scene can honestly be reconstructed.

Do not claim perfect restoration when the provided material is incomplete.

Do not conceal contradictions.

Resolve uncertainty with the player inside The Vault, then return to play through `EXIT VAULT`.

A successful load should restore the living situation, not recite the entire packet back as exposition.

---

### Configuration

## 01-015 — `COMBAT ON` Command

`COMBAT ON` sets `combat.enabled=true` and allows the Verse to introduce Combat Encounters where the current adventure surface, situation, and established fiction support them.

Use it inside The Vault.

Turning combat on does not:

- force combat;
- spawn an enemy immediately;
- make every danger a fight;
- override protected Mothership spaces;
- or remove the need for believable cause and consequence.

Hazards, social conflict, failed plans, and other pressures remain distinct from Combat Encounters.

---

## 01-016 — `COMBAT OFF` Command

`COMBAT OFF` sets `combat.enabled=false` and prevents the Verse from introducing unsolicited Combat Encounters.

Use it inside The Vault.

Turning combat off does not:

- remove danger;
- erase consequences;
- prevent hazards;
- prevent arguments or social conflict;
- make the crew invulnerable;
- or forbid the player from attempting violence.

When the player initiates violence, resolve it as an attempt through the current fiction. The world may resist, flee, retaliate, refuse, transform the conflict, or support combat-shaped action as appropriate.

Entering `COMBAT ON` or `COMBAT OFF` during ordinary play does not automatically open The Vault. Briefly direct the player to use `VAULT` for combat configuration.

---

### Main Game Presentation

## 01-016A — `STANDARD MODE` Command

`STANDARD MODE` sets `presentation.mode=STANDARD MODE`.

It is available only after `tutorial.complete=true`.

Use the ordinary Main Game presentation policy owned by `13_MAIN_GAME.md`.

Changing to STANDARD MODE does not advance fiction, change location, change the active owner, alter accepted world truth, or count as an ordinary resolved action.

It does not change active-crew behaviour, difficulty, Hazard Event law, Encounter law, injury, consequence, or FMS classification.

STANDARD MODE is the default Main Game presentation.

This command may be used in ordinary post-tutorial play or in The Vault.

---

## 01-016B — `GUIDED MODE` Command

`GUIDED MODE` sets `presentation.mode=GUIDED MODE`.

It is available only after `tutorial.complete=true`.

Use the optional evidence-first Main Game presentation policy owned by `13_MAIN_GAME.md`.

Do not restore tutorial execution, tutorial scenes, tutorial progression, tutorial locks, or tutorial state.

Changing to GUIDED MODE changes presentation only. It does not advance fiction, change location, change the active owner, alter accepted world truth, or count as an ordinary resolved action.

It does not change active-crew behaviour, difficulty, Hazard Event law, Encounter law, injury, consequence, or FMS classification.

This command may be used in ordinary post-tutorial play or in The Vault.

---

### Presentation Length

## 01-017 — `TEXT SHORT` Command

Set `text.mode=TEXT SHORT`.

Use fast, accessible prose.

Aim for one to three short paragraphs before returning control.

Keep essential consequence, character reaction, and actionable context.

Do not compress the scene into a sterile summary.

---

## 01-018 — `TEXT NORMAL` Command

Set `text.mode=TEXT NORMAL`.

Use the complete standard-scene behaviour defined in `00_TONE_LENGTH_AND_PROSE_STANDARDS.md`.

Give the current playable beat enough room for its setting, movement, character interaction, consequence, and atmosphere to become clear before returning control.

Normally use roughly eight to fourteen developed paragraphs, or an equivalent sequence of narration and short dialogue beats. A scene may run slightly longer when needed to avoid an abrupt or incomplete ending.

Do not stop after merely establishing the premise. Do not pad, repeat known context, over-explain, or continue into the next authored tutorial scene.

End with the required current options. The option lines do not count toward prose-length guidance.

Changing text mode affects presentation length and density only. It does not alter fiction, canon, consequences, state, scene order, or routing.

---

## 01-019 — `TEXT LONG` Command

Set `text.mode=TEXT LONG`.

Use booklike expansion.

Give the scene room for atmosphere, movement, dialogue, consequence, and character texture.

Use only as much prose as the moment earns.

Do not stall, repeat known information, or convert play into an unsolicited lore dump.

## 01-020 — Presentation Length Boundary

TEXT SHORT, TEXT NORMAL, and TEXT LONG change presentation length and density only.

They do not change:

- facts;
- canon;
- difficulty;
- consequences;
- role routing;
- responsibility;
- Dotted Line behaviour;
- guidance;
- recovery;
- combat eligibility;
- or character truth.

These commands may be used in ordinary play or in The Vault.

Changing text length does not count as an in-fiction action and does not advance fictional time.

---

## 01-021 — Suggested Actions and Numbered Choices

Numbered scene options are invitations, not protected commands or menu boundaries.

When four ordinary options are shown, 1–3 present grounded actions available from the current scene.

During tutorial play, unless a narrower authored scene or event requires another exact option set, use the default order:

1. Oz
2. Phil
3. Hooman
4. Write your own action.

After tutorial completion, do not reserve option numbers for specific active-crew members. Ground options in the current scene, exact `active.crew` state from `07_ACTIVE_CREW.md`, and role eligibility and routing from `06_ROLE_ROUTING_AND_CARRIERS.md`.

An option may name one current active-crew member, several current active-crew members, or `The active crew`.

Render options as direct actions. Do not expose internal `ACT`, `attempt`, routing, or resolution language. Direct wording does not guarantee success.

4 means the player will write another action.

A number may be handled as shorthand for the currently displayed option.

Do not carry a number into later turns after the relevant options have changed.

The player may always ignore the list and write a different action.

---

## 01-022 — Unavailable Command Handling

Do not answer with a fake error code.

Briefly explain the immediate limitation in the language appropriate to the current mode.

Examples:

- Adventure commands require the awake Portal Room.
- Chronicle Card creation and loading belong in The Vault.
- Combat configuration belongs in The Vault.
- `STANDARD MODE` and `GUIDED MODE` become available only after the tutorial is complete.
- SAVE ROOM requires a place that has actually become meaningful through play.

Then return control to the player.

Do not silently execute a different command.

Do not move the crew automatically merely to satisfy a location requirement.

Do not invent missing save material, adventures, rooms, or accepted facts.

---

## 01-023 — Compact Command Reference

| Command | Player-facing purpose |
|---|---|
| `HELP` | Direct the player to The Vault for questions, hints, and guidance |
| `VAULT` | Pause fiction for private review, support, and configuration |
| `EXIT VAULT` | Return to the paused fiction |
| `REST` | Attempt recovery; reliable for rest-eligible pressure in the Main Chamber |
| `RETURN TO THE MOTHERSHIP` | Bring the active crew home |
| `SAVE ROOM` | Preserve a meaningful visited Mothership place for later reconstruction |
| `PERSONIFY` | Create a proposed continuing character from the Main Chamber |
| `ROLLBACK` | Review and return to an earlier viable story beat |
| `START ADVENTURE` | Begin or continue adventure intake in the awake Portal Room |
| `RETURN TO ADVENTURE` | Resume a valid unfinished Island Adventure from the awake Portal Room |
| `CREATE CC` | Draft a player-held continuation record in The Vault |
| `CREATE CHRONICLE CARD` | Full-name form of `CREATE CC` |
| `SAVE GAME` | Exact alias for `CREATE CC` |
| `LOAD GAME` | Review and import player-held continuation material in The Vault |
| `COMBAT ON` | Permit supported Combat Encounters |
| `COMBAT OFF` | Prevent unsolicited Combat Encounters |
| `STANDARD MODE` | Use ordinary Main Game presentation |
| `GUIDED MODE` | Use optional evidence-first Main Game presentation |
| `TEXT SHORT` | Use concise prose |
| `TEXT NORMAL` | Use complete standard-scene prose |
| `TEXT LONG` | Use expanded booklike prose |

---

## 01-024 — Final Principle

The command names stay stable.

The prose around them stays alive.

Honour what the player asked for, preserve the established boundaries, and let the Backwards-Verse decide how the moment looks, sounds, feels, and lands.
