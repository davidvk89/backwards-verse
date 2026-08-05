# The Backwards-Verse

**A free-to-play GPT adventure game by Myriuna Worlds.**

> Review before believing.

The Backwards-Verse is a weird, story-driven, open-ended adventure played through ChatGPT.

You begin aboard the Mothership with Oz, Phil, and the Hooman. From there, you can explore, create trouble, follow strange routes, meet people, survive consequences, and push the world as far as your imagination allows.

The intended playstyle is simple:

> Try something interesting.  
> Let the world respond.  
> Keep pushing until something becomes wonderful, strange, or broken.

## Current status

This repository contains the active development and playtest build of The Backwards-Verse.

**Current development baseline: 0.5a**  
**Previous stable test baseline: 0.4.96**

The opening Mothership sequence, home freeplay, Chronicle Card continuation system, Vault, Funk–Metal–Silence interpretation, Route A freeplay engine, and the first Arc 2 continuation handoff are under active testing.

Island play and later authored adventure structures are not yet part of the current test scope.

## What this repository is for

This repository is used to:

- maintain the Custom GPT knowledge files and live instructions;
- package versioned test builds;
- record reproducible gameplay failures;
- track playtest feedback;
- preserve accepted runtime decisions;
- prevent old or conflicting rules from silently returning.

The project is designed for iterative GPT playtesting rather than conventional deterministic game-engine execution.

The model is expected to improvise, but it must improvise from a consistent foundation.

## Runtime structure

The build is divided into small, ownership-focused files.

### `instructions.md`

Contains the highest-level runtime laws, routing rules, mode behavior, initialization, save/load handling, and authority order.

### `00–17` knowledge files

Contain the detailed game doctrine, including:

- prose and tone;
- player commands;
- state promotion;
- Vault and Dotted Line behavior;
- Chronicle Cards and Context Packets;
- crew and character routing;
- Mothership play;
- hazards and recovery;
- Funk, Metal, and Silence;
- scripted events;
- canon characters;
- System voice;
- freeplay route generation.

The live runtime follows the narrowest authoritative rule available. Later and more specific rules override older or broader wording when they conflict.

## Core play surfaces

### The Mothership

The Mothership is the stable home space.

The Main Chamber is a pressureless home state. The active crew may remain there, explore, interact with established surfaces, meet supported characters, or begin a new route.

Funk, Metal, and Silence may still appear aboard the Mothership as atmosphere, prose texture, and fictional response, but they do not dominate home play as route-pressure mechanics.

### Enter the Backwards-Verse

Crossing the threshold begins a Route A freeplay journey.

The game asks:

> What are you looking for?

The answer establishes the objective and its difficulty.

The route then generates progressively:

```text
current scene
+ resolved player action
+ path toward the destination
→ next intermediate scene
```

Intermediate rooms are not fully prewritten in advance.

The final destination resolves the journey through either:

- earned success; or
- bounded failure.

Failure does not automatically mean combat, death, or punishment.

After resolution, the game may ask again:

> What are you looking for?

During the current tutorial build, the first meaningful post-Arc-1 crossing also arms a bounded five-turn event. The crossing counts as turn 1. After the fifth counted Backwards-Verse freeplay turn, the event hands control to Scene 10 and begins the Arc 2 encounter design.

### Returning home

The exact command:

```text
RETURN TO THE MOTHERSHIP
```

always returns the active crew to the Main Chamber.

Returning home abandons the active route and establishes:

```text
current_scene = Main Chamber
final_destination = Main Chamber
next_scene = []
journey.endpoint = null
journey.difficulty = null
```

There is no pressure to travel anywhere. The active crew is already where it wants to be.

## Important commands

```text
HELP
VAULT
EXIT VAULT
CREATE CC
CREATE CHRONICLE CARD
SAVE GAME
RETURN TO THE MOTHERSHIP
MAIN CHAMBER
REST
```

Additional commands may become available on specific surfaces.

`HELP` only directs the player to use `VAULT`.

`VAULT` pauses fictional play and opens the review and guidance surface.

`CREATE CC`, `CREATE CHRONICLE CARD`, and `SAVE GAME` all enter the same reviewed Chronicle Card and Context Packet continuation flow.

## Chronicle Cards

A Chronicle Card is both:

- a human-readable record of what happened; and
- a Context Packet containing the minimum state required to continue.

A mid-route packet may preserve:

- current scene;
- objective;
- difficulty;
- route position;
- remaining route entries;
- final destination;
- active crew state;
- meaningful consequences;
- endpoint-relevant conduct.

A Main Chamber packet must preserve the neutral home state rather than resurrecting an abandoned route.

Chronicle review exposes the mandatory continuation state, including `points.amount`, `funk.pressure`, and `metal.pressure`. Exact held values are preserved when available. Only those three fields use `0` as their explicit unavailable-state fallback; the general human-reviewed missing-value rule remains unchanged for other mandatory state.

After accepted finalization, the complete Chronicle Card and Context Packet are exported together as one UTF-8 `.txt` save artifact when file creation is available. Ordinary Markdown is the fallback. Finalized saves are never presented inside fenced code blocks.

## Playtesting

Playtesters are encouraged to play naturally first, then push the freeplay system hard.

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
- save and load during active play;
- returning to the Mothership from unexpected situations;
- text-to-speech and Read Aloud behavior;
- actions involving crew members, hazards, consequences, or unsupported assumptions.

The goal is not to force the model into failure through meaningless input.

The goal is to discover where imaginative play stops producing coherent consequences.

## Issue priorities

### High

Breaks access, continuation, core commands, save/load, route ownership, or essential player-facing information.

### Medium

Produces incorrect state, misleading guidance, broken scene routing, or repeatable continuity damage without fully blocking play.

### Low

Presentation, wording, formatting, or authoring hygiene problems that do not materially disrupt the run.

Issues should target the smallest valid fix. Avoid broad rewrites unless the failure proves that the underlying model is wrong.

## Build discipline

A versioned build should:

- contain the complete required file set;
- identify exactly which files changed;
- preserve untouched files byte-for-byte where possible;
- pass ZIP integrity checks;
- avoid unrelated cleanup during targeted fixes;
- keep source archives separate from the active build;
- never silently expand a one-file change into a multi-file rewrite.

Build numbers describe test baselines, not final releases.

## Important limitation

The Backwards-Verse runs on a large language model.

It can produce strong prose, continuity, improvisation, and surprising consequences, but it is not a deterministic simulation engine.

The project therefore aims for:

- coherent foundations;
- visible responsibility boundaries;
- recoverable continuation state;
- resilient routing;
- honest failure handling;
- enough freedom for the player to surprise the system.

Not perfect determinism.

## Project

The Backwards-Verse is developed by Myriuna Worlds.

Public release, licensing, contribution policy, and external deployment instructions will be added when those decisions are finalized.
