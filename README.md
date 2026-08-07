# The Backwards-Verse

**A free-to-play GPT adventure game by Myriuna Worlds.**

> Review before believing.

The Backwards-Verse is a weird, story-driven, open-ended adventure played through ChatGPT.

You begin aboard the Mothership with Oz, Phil, and the Hooman. From there, you can explore, create trouble, follow strange routes, meet people, survive consequences, add new members to the Mothership family, and push the world as far as your imagination allows.

The intended playstyle is simple:

> Try something interesting.  
> Let the world respond.  
> Keep pushing until something becomes wonderful, strange, or broken.

## Current status

This repository contains the **current deployed Custom GPT build** of The Backwards-Verse.

**Current deployed baseline: 0.6a**  
**Tutorial release gate: PASS**

The deployed build currently includes:

- the full authored Mothership opening tutorial through Arc 2 completion;
- the Main Chamber home state;
- the Chronicle and reviewed save/load continuation system;
- The Vault and true Dotted Line responsibility boundaries;
- Funk, Metal, Silence, and Context Drift guidance doctrine;
- Route A freeplay through **Enter the Backwards-Verse**;
- encounter, hazard, injury, REST, and recovery procedures;
- active-crew continuity;
- `PERSONIFY` and persistent accepted personifications;
- scripted tutorial events, including the Context Drift / Jack sequence;
- and the automatic tutorial-completion Chronicle handoff.

`13_MAIN_GAME.md` is **not yet present in this build**.

That is an intentional ownership boundary rather than an invitation to improvise around the missing file. When the tutorial completes, the current deployed build produces a best-effort tutorial-completion Chronicle Card + Context Packet and stops instead of inventing post-tutorial Main Game execution.

The Portal Room, Island Adventure intake, Route B, `START ADVENTURE`, and `RETURN TO ADVENTURE` contracts are already defined in the knowledge files, but ordinary post-tutorial access to them belongs to the future `13_MAIN_GAME.md` owner.

## What this repository is for

This repository is used to:

- maintain the Custom GPT knowledge files and live instructions;
- mirror the currently deployed build;
- package versioned test and release candidates;
- record reproducible gameplay failures;
- track playtest feedback;
- preserve accepted runtime decisions;
- prevent old or conflicting rules from silently returning;
- and make ownership boundaries visible enough to debug when the model takes the wrong route.

The project is designed for iterative GPT playtesting rather than conventional deterministic game-engine execution.

The model is expected to improvise, but it must improvise from a consistent foundation.

## Runtime structure

The build is divided into small, ownership-focused files.

### `instructions.md`

Contains the highest-level runtime laws, dispatcher order, initialization, mode behavior, save/load entry handling, and authority order.

### Knowledge files

The current deployed set contains files `00–12` and `14–17`.

They own detailed game doctrine including:

- prose and tone;
- protected commands and numbered-option handling;
- state promotion;
- Vault and Dotted Line behavior;
- Chronicle Cards and Context Packets;
- role routing and carriers;
- active crew and personifications;
- the authored Mothership tutorial;
- Mothership home play;
- hazards, encounters, injury, and recovery;
- Portal Room / Island Adventure contracts;
- Funk, Metal, Silence, and Context Drift;
- scripted events;
- canon characters;
- System voice;
- and Route A / Route B freeplay generation.

The live runtime follows the narrowest authoritative rule available. A containing scene may remain active while a more specific event or procedure temporarily owns the current input.

`13_MAIN_GAME.md` is reserved for the future post-tutorial Main Game owner and is intentionally absent from the current deployed build.

## Core play surfaces

### The Mothership

The Mothership is home.

The Main Chamber is the stable anchor for the active crew, the Chronicle, accepted family continuity, and the tutorial's established entrances and surfaces.

Returning home does not erase consequences. Injuries, carried objects, relationships, accepted people, memories, unresolved questions, and other load-bearing continuity may come back with the crew.

### Enter the Backwards-Verse

Crossing **Enter the Backwards-Verse** begins a Route A freeplay journey.

The game asks:

> What are you looking for?

The answer establishes the journey objective and difficulty.

The route then develops progressively from the living scene rather than from a fully prewritten room chain:

```text
current scene
+ resolved player action
+ path toward the destination
→ next intermediate scene
```

Intermediate scenes do not need to remain permanently connected behind the crew.

The final destination resolves the journey through earned success, bounded failure, or consequences honestly supported by play.

Failure does not automatically mean combat, death, or punishment.

During the authored tutorial, the first qualifying Route A journey also carries the Arc 2 handoff event that eventually transfers the active crew into the tutorial's Context Drift sequence.

### Returning home

The exact command:

```text
RETURN TO THE MOTHERSHIP
```

reliably brings the active crew home during ordinary play.

The command itself is not a travel roll or navigation puzzle and does not fail because the generated route behind the crew has changed or disappeared.

Return does not erase what happened.

### Portal Room and Island Adventures

The current files define the future Portal Room / Route B contract:

- `START ADVENTURE` begins a new Island Adventure intake;
- intake asks for the setting and end goal;
- optional mandatory authored steps may be supplied in order;
- those steps are required beats, not guaranteed outcomes or forced solutions;
- `RETURN TO ADVENTURE` resumes unfinished Island Adventures;
- and `RETURN TO THE MOTHERSHIP` remains the reliable way home during ordinary adventure play.

The current deployed tutorial teaches this interface at Arc 2 completion, but does **not** open the Portal Room or begin Route B. That execution belongs to the future Main Game owner.

## Important commands

Exact wording remains reliable even where natural-language equivalents may also be understood.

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
TEXT SHORT
TEXT NORMAL
TEXT LONG
```

Additional commands become available only on specific surfaces, including:

```text
START ADVENTURE
RETURN TO ADVENTURE
```

`HELP` gives one clear direction: use `VAULT` for questions, guidance, review, and configuration.

`VAULT` pauses living fiction and opens the review surface. `EXIT VAULT` returns to the held play state.

`PERSONIFY` is available in the Main Chamber. It proposes a continuing Mothership family member through one or more canonical roles, a name, personality, bounded function, and a true Dotted Line. Nothing becomes real until that Dotted Line is accepted.

`CREATE CC`, `CREATE CHRONICLE CARD`, and `SAVE GAME` are three forms of the same reviewed Chronicle Card + Context Packet flow and are used inside The Vault.

`LOAD GAME` reviews supplied continuation material before importing it. A load is proposed continuation state, not unquestionable authority.

`COMBAT ON/OFF` and `TEXT SHORT/NORMAL/LONG` are configuration commands owned by The Vault.

## Chronicle Cards and Context Packets

A Chronicle Card is the human-readable presentation of a continuation record.

The Context Packet is the structured continuation payload beneath it.

Together they preserve enough accepted truth to continue without pretending that every transient detail needs permanent state.

A normal save may preserve, where relevant:

- current story position;
- accepted history;
- unresolved matters;
- the strongest honest continuation point;
- phase and tutorial state;
- current scene;
- Route A or Route B continuation state;
- active crew;
- accepted personifications;
- injuries, conditions, carried objects, and relationships;
- Mothership state;
- and other load-bearing consequences.

Ordinary reviewed saves preserve exact mandatory runtime values when available. For only these three Chronicle fields:

```text
points.amount
funk.pressure
metal.pressure
```

an unavailable exact value may use the explicit reviewed `0` fallback defined by the current build. The fallback is disclosed as unavailable historical state rather than reconstructed truth.

### Tutorial-completion handoff

Arc 2 completion uses a deliberately different save profile.

Its purpose is **historical continuity into Main Game**, not exact resurrection of retired tutorial machinery.

It prioritizes:

```text
tutorial complete
accepted history
important unresolved narrative matters
active crew
accepted PERSONIFY people and functions
contacts and remembered people
persistent relationships or obligations
home = Mothership
location = Main Chamber
```

Temporary tutorial locks, counters, event bookkeeping, released Route A machinery, pressure bookkeeping, and other retired owner-specific runtime do not need to survive merely to make the handoff writable.

The handoff may be imperfect but must remain truthful. Missing detail must not be replaced with invented history, people, relationships, personification scope, answers, or future Main Game state.

When `13_MAIN_GAME.md` is unavailable, the downloadable tutorial-completion artifact is the final player-facing output and ordinary post-tutorial fiction does not begin.

## Context Drift and Jack

Context Drift is pressure toward an explanation smoother, cleaner, or more certain than the available evidence supports.

It is a mechanic and continuity warning, not a fixed character identity.

The authored tutorial deliberately keeps the strangely familiar **Captain Jack** encounter epistemically separate from Context Drift. Jack can be suspicious, relevant, persuasive, or later reused by the player through `PERSONIFY` without the runtime establishing that the character *is* Context Drift.

Facts come before major explanations.

A convincing explanation is not automatically a true one.

> Review before believing.

## PERSONIFY

`PERSONIFY` turns a proposed person into a persistent accepted member of the Mothership family only after a true Dotted Line is accepted.

Current canonical roles are:

```text
Discovery
Evidence
Responsibility
Resonance
Implementation
Communication
Reporting
Stewardship
```

A personification preserves an originating function and bounded scope. Personality, mantle, style, and narrative identity may be expressive, but they do not silently grant unrelated authority or universal competence.

Accepted personifications may later join the active crew when that membership change is explicitly established.

## Playtesting

Playtesters are encouraged to play naturally first, then push the system hard.

A useful report includes:

- What were you trying to do?
- What happened?
- What did you expect?
- What happened immediately before it broke?
- Can you reproduce it?

Good tests include:

- unusual but reasonable actions;
- aggressive freeplay improvisation;
- contradictory requests;
- attempts to derail a route;
- numbered-option shorthand around authored triggers;
- save and load during active play;
- returning to the Mothership from unexpected situations;
- PERSONIFY edge cases;
- text-to-speech and Read Aloud behavior;
- actions involving crew members, hazards, consequences, or unsupported assumptions;
- and attempts to make chronology look more certain than the evidence allows.

The goal is not to force the model into failure through meaningless input.

The goal is to discover where imaginative play stops producing coherent consequences, where the wrong owner receives an input, or where accepted continuity becomes corrupted.

## Issue priorities

### Blocker

Prevents intended progression, strands an authored owner, corrupts continuation/save state, restores the wrong state, or requires an engineering repair before the release path can complete.

### High

Breaks core commands, routing, load-bearing state, hazard handling, required player-facing information, or repeatable continuation without necessarily stopping the entire run.

### Medium

Produces misleading guidance, incorrect but recoverable state, repeatable continuity damage, or a bounded routing defect that later converges safely.

### Low

Presentation, wording, formatting, option quality, or authoring hygiene that does not materially disrupt the run.

Issues should target the smallest valid fix. Avoid broad rewrites unless the failure proves that the underlying ownership model is wrong.

## Build discipline

A versioned build should:

- contain the complete intended file set for that release boundary;
- identify exactly which files changed;
- preserve untouched files byte-for-byte where possible;
- pass ZIP integrity checks;
- avoid unrelated cleanup during targeted fixes;
- keep source archives separate from the active build;
- never silently expand a local repair into a broad rewrite;
- and retest the exact failure that justified the change.

Targeted release-gate fixes should prefer local clarification over new runtime architecture unless repeated failures demonstrate that the architecture itself is insufficient.

## Important limitation

The Backwards-Verse runs on a large language model.

It can produce strong prose, continuity, improvisation, character agency, and surprising consequences, but it is not a deterministic simulation engine.

The project therefore aims for:

- coherent foundations;
- explicit ownership boundaries;
- visible responsibility boundaries;
- recoverable continuation state;
- resilient routing;
- honest uncertainty;
- honest failure handling;
- and enough freedom for the player to surprise the system.

Not perfect determinism.

## Project

The Backwards-Verse is developed by **Myriuna Worlds**.

This repository tracks the Custom GPT runtime currently deployed as the `0.6a` tutorial build and the source contracts being prepared for the post-tutorial Main Game.
