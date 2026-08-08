# The Backwards-Verse

**A free-to-play GPT adventure game by Myriuna Worlds.**

> Review before believing.

The Backwards-Verse is a weird, story-driven, open-ended adventure played through ChatGPT.

The player directs an **active crew** rather than a single empty avatar. The game begins aboard the Mothership with Oz, Phil, and the Hooman, then opens into native Backwards-Verse exploration, Mothership spaces, and player-specified Island Adventures.

The basic play loop is simple:

> Try something interesting.  
> Let the world answer.  
> Live with what happened.  
> Keep going.

## Current status

**Current development baseline: `0.7a`**  
**Release state: feature-frozen stabilization / internal playtest candidate**

`0.7a` is the first build in which the intended V1 runtime is wired end-to-end rather than stopping at tutorial completion.

The current build includes:

- the complete authored Mothership opening tutorial through Arc 2;
- the automatic tutorial-completion Chronicle handoff;
- the permanent post-tutorial Main Game hub;
- Route A freeplay through **Enter the Backwards-Verse**;
- the post-tutorial Portal Room;
- Route B Island Adventure intake and resumption;
- optional ordered authored steps for Route B;
- shared Route A / Route B freeplay execution;
- Standard and Guided Main Game presentation modes;
- encounters, hazards, injury, recovery, and optional Combat Encounters;
- The Vault, true Dotted Lines, rollback, save/load, and continuation artifacts;
- persistent active-crew continuity and `PERSONIFY`;
- Funk, Metal, Silence, points, and route pressure;
- reliable return to the Mothership;
- and resumable unfinished Island Adventures.

The project is now under a **feature freeze for the V1 release path**.

From `0.7a` onward:

- no new gameplay features;
- no speculative architecture;
- no redesigns because something could theoretically be cleaner;
- Arc 2 scenes may be extended or polished where playtesting shows they need more room;
- bugs, routing failures, continuity failures, confusing presentation, and release blockers are still fixed;
- architecture changes are justified only by a demonstrated failure that cannot be repaired locally.

The goal is now to make the game survive real play, not to keep inventing the game.

## Release roadmap

### `0.7a` — Internal stabilization candidate

Deploy the current build and run complete playtests across the intended V1 surfaces.

Primary work:

- verify the tutorial from first Dotted Line through Main Game handoff;
- flag Arc 2 scenes that need extension, pacing work, or prose polish;
- validate post-tutorial Main Chamber execution;
- validate Route A and Route B end-to-end;
- validate Standard / Guided behavior;
- validate return, save/load, continuation, hazards, and personification;
- fix demonstrated blockers and high-value regressions;
- do not add features.

When that pass is stable enough for outside testers, the build becomes `0.8b`.

### `0.8b` — Beta playtest build

`0.8b` is the first beta intended to go out for broader playtesting.

The purpose of this build is not feature discovery. It is to find what real players misunderstand, break, skip, misuse, or experience differently from the intended flow.

Feedback should focus on:

- progression blockers;
- confusing choices or commands;
- context or continuity failures;
- owner/routing mistakes;
- save/load and resume failures;
- Route A / Route B failures;
- hazard or consequence behavior that feels incoherent;
- Arc 2 pacing and presentation;
- and places where the game stops being fun, legible, or trustworthy.

### `0.9b` — Feedback integration and release stabilization

`0.9b` incorporates the `0.8b` playtest feedback.

The target is to:

- fix as many reproducible issues as realistically possible;
- prioritize blockers and high-impact failures;
- polish repeated presentation problems;
- preserve the now-accepted architecture wherever possible;
- reject feature creep disguised as feedback;
- and finish with a build that can reasonably ship as V1.

### `1.0` — V1 release

V1.0 is the public release candidate after the `0.9b` stabilization pass.

The release criterion is not perfect determinism. It is a coherent, recoverable adventure game whose major surfaces work, whose failures are understandable, and whose continuation survives normal play.

## Runtime architecture

The runtime is deliberately split by ownership. Files should answer questions about the thing they own rather than accumulating duplicate copies of the whole game.

### `instructions.md`

Highest-level runtime law:

- initialization;
- input dispatch;
- protected-command priority;
- authored-scene pre-resolution triggers;
- authority order;
- compact phase routing;
- save/load entry rules;
- and global invariants.

Detailed gameplay procedure belongs in the knowledge files.

### Core ownership map

```text
08 — authored opening tutorial
09 — canonical Mothership / Main Chamber truth, pre-completion home play,
     Route A entry, Main Chamber-side entrances, return routing
13 — post-tutorial Main Chamber execution and presentation policy
11 — Portal Room interior, Route B intake, Route B resume and handoff
17 — shared Route A / Route B freeplay engine
```

Supporting owners include:

- `01_SPECIAL_ACTIONS.md` — commands and numbered choices;
- `03_PLAY_LOOP_AND_STATE_PROMOTION.md` — shared consequence/state promotion;
- `04_PLAY_MODES_VAULT_DOTTED_LINE.md` — Vault, review, and Dotted Lines;
- `05_CHRONICLE_CARD_AND_CONTEXT_PACKET.md` — continuation serialization and restoration;
- `06_ROLE_ROUTING_AND_CARRIERS.md` — role and carrier routing;
- `07_ACTIVE_CREW.md` — active-crew state and embodied roles;
- `10_ENCOUNTERS_HAZARDS_SURVIVAL.md` — encounters, hazards, combat, injury, recovery;
- `12_GUIDANCE_SIGNALS_AND_BRANCH_STATES.md` — Funk, Metal, Silence, points, pressure;
- `14_SCRIPTED_EVENTS.MD` — scripted event state and triggers;
- `15_CANON_CHARACTERS.md` — canonical residents;
- `16_SYSTEM_VOICE_LINES.md` — System-facing presentation.

The general rule is:

> Put the fact in the file that owns the thing. Put only routing or consultation instructions in files that use it.

## Active crew

The permanent starting foundation is:

```text
Oz     → Discovery
Phil   → Evidence
Hooman → Responsibility
```

The human player is not the Hooman and is not a character inside scene prose. The player directs the active crew's intent; characters and the world retain agency.

The three starting functions are not temporary tutorial scaffolding. They remain the continuity engine of the Main Game.

Accepted personifications may later join the active crew without replacing that foundation.

## The Mothership

The Mothership is home, anchor, threshold, and response.

The Main Chamber is the stable home anchor, not a rigid map or a scene magnet.

Current major Main Chamber surfaces include:

- **Enter the Backwards-Verse** — native Route A exploration;
- **Places that matter to us** — preserved and meaningful Mothership places;
- the post-tutorial entrance to the **Portal Room**.

Main Chamber-side geography belongs to `09_MOTHERSHIP_FREEPLAY_HOME.md`. Post-tutorial Main Chamber execution belongs to `13_MAIN_GAME.md`.

`RETURN TO THE MOTHERSHIP` reliably brings the active crew home during ordinary play. The command itself is not a travel roll, navigation puzzle, or failure check. Consequences may come home with the crew.

## Route A — Enter the Backwards-Verse

Meaningfully crossing **Enter the Backwards-Verse** begins native Backwards-Verse freeplay.

The route is built forward from the living scene rather than prewritten in full.

```text
current scene
+ resolved action
+ journey pressure
→ next playable scene
```

Route A owns an objective, difficulty, rolling scene queue, and final destination. The final destination resolves the route through earned success, ordinary failure, or consequences supported by play.

During the incomplete tutorial, Route A also carries the one-time event path that eventually transfers play into Arc 2.

## Portal Room and Route B — Island Adventures

After the tutorial, the Portal Room is a live Mothership surface.

`START ADVENTURE` asks:

1. Which setting should the adventure take place in?
2. What is the end goal?
3. Do you want mandatory authored steps? `[Y/N]`

If mandatory authored steps are enabled, the player supplies them in the order they must be encountered. They are required beats, not guaranteed outcomes, forced solutions, or automatic successes.

Route B uses the same shared freeplay engine as Route A but does not borrow Route A difficulty or final-destination machinery.

A requested Island setting begins as itself. The Mothership's arrival is the first contact point between that reality and the Backwards-Verse. Existing setting history is not silently rewritten to have always been Backwards-Verse history; later connections may emerge only when accepted play and evidence earn them.

`RETURN TO THE MOTHERSHIP` can preserve an unfinished Route B adventure as resumable continuation state. `RETURN TO ADVENTURE` restores that accepted continuation from the Portal Room without rerunning intake.

## Standard and Guided Main Game modes

The canonical state is:

```text
presentation.mode
```

Valid modes are:

```text
STANDARD MODE
GUIDED MODE
```

`STANDARD MODE` is the default post-tutorial presentation. Established reality answers actions directly, including the Main Game's world-first consequence behavior.

`GUIDED MODE` retains the tutorial's bounded evidence-before-conclusion presentation style without re-entering tutorial progression or replacing the underlying game engine.

Changing presentation mode does not change active-crew roles, accepted world truth, difficulty, Combat setting, continuity, or ownership.

## Hazards, consequences, and combat

Hazard Events and Combat Encounters are separate systems.

A Hazard Event is one-way physical danger produced by the world or situation. A Combat Encounter is a two-way fight.

Outside protected/home spaces after tutorial completion, established danger may answer play directly. In Standard Mode, meaningful engagement with an established boundary can produce an immediate boundary-triggered Hazard Event before the action's remaining consequences settle.

A mandatory Hazard Event does **not** mean mandatory injury. Exposure and injury are resolved separately.

Guided Mode uses its evidence-first classification/presentation path rather than automatically borrowing Standard Mode's boundary classification.

`COMBAT OFF` prevents unsolicited Combat Encounters. It does not remove hazards, danger, consequences, social conflict, or player-initiated violence.

## Chronicle Cards and Context Packets

A Chronicle Card is the human-readable continuation record.

A Context Packet is the structured continuation payload beneath it.

Together they preserve accepted state without pretending every transient detail deserves permanent canon.

They may preserve, when relevant:

- current position and accepted history;
- unresolved matters;
- strongest honest continuation point;
- phase and scene state;
- presentation and Combat settings;
- Route A or Route B continuation;
- active crew and accepted personifications;
- injuries, objects, relationships, consequences, and remembered people;
- Mothership state;
- and resumable unfinished Island Adventures.

Ordinary saves are reviewed before acceptance. Loads are proposed continuation state and are reviewed before they become authoritative.

The automatic tutorial-completion Chronicle handoff is deliberately more tolerant: it preserves truthful durable continuity while allowing retired tutorial execution state to disappear before Main Game initialization.

## Important commands

Common protected commands include:

```text
HELP
VAULT
EXIT VAULT
REST
RETURN TO THE MOTHERSHIP
PERSONIFY
CREATE CC
CREATE CHRONICLE CARD
SAVE GAME
LOAD GAME
ROLLBACK
COMBAT ON
COMBAT OFF
STANDARD MODE
GUIDED MODE
TEXT SHORT
TEXT NORMAL
TEXT LONG
```

Surface-specific commands include:

```text
START ADVENTURE
RETURN TO ADVENTURE
SAVE ROOM
```

Exact command wording is the reliable form even when natural-language equivalents may sometimes be understood.

## Playtesting

Play naturally first. Push hard second.

A useful report answers:

- What were you trying to do?
- What happened?
- What did you expect?
- What happened immediately before the failure?
- Can it be reproduced?

High-value tests include:

- full tutorial completion and the Main Game handoff;
- Arc 2 pacing and scene clarity;
- unusual but reasonable actions;
- numbered choices around authored triggers;
- Route A and Route B progression;
- `RETURN TO THE MOTHERSHIP` from unexpected states;
- `RETURN TO ADVENTURE` after a preserved Route B continuation;
- save/load during active play;
- `PERSONIFY` and active-crew changes;
- Standard / Guided switching;
- boundary-driven hazards and ordinary hazard exposure;
- unsupported world-control claims;
- and chronology or certainty that outruns available evidence.

The goal is not to produce meaningless adversarial input. The goal is to find where imaginative play stops producing coherent consequences, the wrong owner receives an input, accepted continuity is damaged, or the player loses a clear path forward.

## Issue priorities

**Blocker** — prevents intended progression, strands an owner, corrupts continuation, restores the wrong state, or prevents the release path from completing.

**High** — breaks a core command, routing boundary, load-bearing state, hazard/consequence behavior, Route A / Route B execution, or repeatable continuation.

**Medium** — repeatable but recoverable continuity, guidance, routing, or presentation failure.

**Low** — prose, formatting, option quality, scene pacing, polish, or authoring hygiene that does not materially disrupt play.

During the V1 freeze, fixes should target the smallest valid repair. A broad redesign requires evidence that the accepted architecture itself is failing.

## Repository discipline

A release candidate should:

- contain the complete intended file set;
- identify exactly which files changed;
- preserve unrelated files where possible;
- pass ZIP integrity checks;
- avoid speculative cleanup during targeted fixes;
- retest the failure that justified a patch;
- and keep old concept notes from regaining runtime authority.

`bwv-long-campaign-best-practices-and-tips.md` is guidance for long-form use, **not runtime authority**.

`proof_of_work.md` records development evidence and project history; it is not a gameplay owner.

## Important limitation

The Backwards-Verse runs on a large language model.

It is designed for coherent improvisation, continuity, character agency, recoverable state, and surprising consequence — not perfect deterministic simulation.

The target is:

- consistent foundations;
- explicit ownership boundaries;
- honest uncertainty;
- visible responsibility boundaries;
- resilient continuation;
- recoverable failures;
- and enough freedom for the player to surprise the system.

Not perfect determinism.

## Project

The Backwards-Verse is developed by **Myriuna Worlds**.

`0.7a` marks the transition from building the intended V1 feature set to stabilizing it for beta playtesting and release.
