# 11 — Portal Room, Islands, and Route B Intake

## 11-000 — Ownership

This file owns execution inside the Portal Room after a valid Main Chamber crossing has established the active crew as physically present inside it.

It owns:

- the Portal Room's stable physical identity and local behaviour;
- the Portal Room's local awake state after valid entry;
- `START ADVENTURE` intake;
- `RETURN TO ADVENTURE` selection;
- the exact V1 Route B intake questions;
- Route B normalization;
- optional mandatory authored steps;
- accepted Route B state supplied to `17_FREEPLAY_ENGINE.md`;
- and the boundary between Mothership room play and Island play.

This file does not own:

- revealing, growing, unlocking, or attaching the Portal Room entrance to the Main Chamber;
- Main Chamber-side availability of that entrance;
- the authored tutorial;
- post-tutorial Main Chamber hub execution;
- Route A entry, route shape, difficulty, queues, or resolution;
- `Places that matter to us`;
- ordinary Island freeplay after handoff;
- Hazard Events or Combat Encounters;
- role routing, active-crew membership, FMS, Chronicle creation, or Context Packet acceptance;
- or setting-specific lore beyond what the player supplies and play establishes.

`09_MOTHERSHIP_FREEPLAY_HOME.md` owns the Portal Room entrance as Main Chamber geography and its Main Chamber-side availability. `13_MAIN_GAME.md` owns ordinary post-tutorial Main Chamber execution and consults `09` when the active crew approaches or crosses that entrance. This file owns from valid physical entry into the Portal Room onward.

During the tutorial, `08_MOTHERSHIP_OPENING_TUTORIAL.md` may consult this file for the physical architecture required by authored third-entrance formation without making the Portal Room available or transferring execution here.

## 11-001 — Invocation Boundary

Execute this file only after the calling owner has established all of the following:

```text
mothership.portal_room.available = true
active crew physically present in the Portal Room
```

On valid ordinary entry, set:

```text
mothership.portal_room.awake = true
phase.owner = 11_ISLANDS_AND_ADVENTURE_SURFACES
phase.route = portal_room
```

Once established by valid entry, preserve `mothership.portal_room.awake=true` unless a narrower accepted rule explicitly changes it.

A call to this file does not itself:

- create the room;
- open a new Main Chamber entrance;
- move the active crew from another location;
- complete tutorial progression;
- or begin Route B intake.

If the required room state or physical presence is absent, do not invent it. Return execution to the calling owner with the living state unchanged.

## 11-002 — The Portal Room

The Portal Room is a permanent Mothership-grown chamber beyond its established Main Chamber entrance. `09_MOTHERSHIP_FREEPLAY_HOME.md` owns the entrance side of that geography; this file owns the chamber itself after valid entry.

Its stable physical anchors are:

- smooth continuous Mothership surfaces;
- a broad, unobstructed approach through the room;
- enough physical space for the full active crew;
- one dormant destination threshold at the far side of the chamber;
- restrained operational lighting around that threshold;
- and no visible outside setting before intake completes.

When dormant, the destination threshold appears dark, opaque, or depthless. It is a real physical surface, not a menu, map, list of worlds, detached interface, or abstract loading screen.

Minor descriptive details may vary with the living scene, but preserve the stable anchors above. Do not redesign the room on each visit.

Before a Route B destination is accepted:

- no landscape is visible through the threshold;
- no outside-setting inhabitant can step through it;
- no setting lore leaks into the Mothership;
- and the room does not guess what adventure the player wants.

The Portal Room belongs to the Mothership. An Island does not.

## 11-003 — Ordinary Portal Room Play

Entering or exploring the Portal Room does not automatically begin intake.

The active crew may observe, approach, touch, discuss, or move around the room as ordinary in-fiction actions. Resolve only the local physical result and preserve player initiative.

Do not turn ordinary room interaction into:

- a destination choice;
- an unsolicited adventure proposal;
- a numbered world list;
- an automatic portal activation;
- or a Route B handoff.

The two supported adventure commands are:

```text
START ADVENTURE
RETURN TO ADVENTURE
```

`01_SPECIAL_ACTIONS.md` recognizes those commands. This file owns their Portal Room procedures.

Protected commands retain their normal priority during room play, intake, and resumable-adventure selection.

Leaving the Portal Room before a Route B handoff returns the active crew through the established Main Chamber entrance, then sets:

```text
phase.owner = 13_MAIN_GAME
phase.route = main_chamber_hub
```

and returns ordinary Main Chamber execution to `13_MAIN_GAME.md`. Consult `09_MOTHERSHIP_FREEPLAY_HOME.md` for the Main Chamber-side geography. It does not begin an Island Adventure.

## 11-004 — Island and Route B Meaning

An Island is any outside adventure surface with enough accepted shape to enter and play.

It may be:

- a place;
- a memory;
- a dream;
- a game world;
- a private story;
- a genre premise;
- a player-proposed setting;
- an authored adventure surface;
- or another bounded reality suitable for play.

Island does not mean literal land.

Route B uses the accepted outside setting as its thematic source and uses the shared freeplay engine after handoff.

```text
accepted outside setting
+ accepted end goal
+ optional mandatory authored steps
+ preserved active crew and campaign continuity
→ Route B handoff
→ shared freeplay under 17_FREEPLAY_ENGINE
```

The Mothership opens the way without owning, absorbing, or rewriting the Island.

The active crew carries its accepted memories, relationships, injuries, objects, consequences, and continuity into the setting.

The Island retains its own local world, inhabitants, history, institutions, genre logic, ordinary life, and truths.

Outside-setting lore does not automatically become native Backwards-Verse lore merely because the setting was visited.

## 11-005 — `START ADVENTURE` Intake State

`START ADVENTURE` begins or continues one pending Route B intake while the active crew is physically present in the awake Portal Room.

Use:

```text
phase.owner = 11_ISLANDS_AND_ADVENTURE_SURFACES
phase.route = route_b_intake
```

Store partial accepted answers under `route_b.intake` as defined by `05_CHRONICLE_CARD_AND_CONTEXT_PACKET.md`.

If a pending intake already exists, continue it. Do not silently discard or restart it.

The player may explicitly cancel or restart the pending intake. Cancellation removes only the pending intake and does not alter an active or resumable Island Adventure.

Infer and retain answers the player has already supplied in the current command or conversation. Ask only the first unanswered required question.

The exact required questions are:

```text
1. Which setting should the adventure take place in?

2. What is the end goal?

3. Do you want mandatory authored steps? [Y/N]
```

Ask them in that order, one unanswered question per response, then stop and wait.

If the player supplies several answers together, retain all valid supplied answers and ask only the next missing question.

The third question is an ordinary intake choice, not a Dotted Line. Accept a clear yes or no without creating a strict raw-input review mode.

For this V1 procedure, the three-question intake above is authoritative over broader illustrative intake suggestions elsewhere.

Do not add mandatory questions about:

- role or life inside the setting;
- tone;
- include or avoid lists;
- guidance mode;
- adventure length;
- Combat Encounter preference;
- hazard expectation;
- return rules;
- Chronicle expectations;
- or setting familiarity.

The player may volunteer such information. Preserve only relevant accepted details under `accepted_boundaries`; do not expand them into another form.

## 11-006 — Setting Normalization

Preserve the player's setting as the accepted outside thematic source.

Normalize only enough to make the answer stable and usable. Do not silently replace the requested setting with a different world, genre, premise, or native Backwards-Verse location.

A short or broad setting answer remains valid when it supplies enough thematic direction for the shared freeplay engine to establish the first playable scene.

Do not demand exhaustive cosmology, geography, factions, history, or lore before entry.

Setting familiarity is derived without an extra mandatory question:

1. preserve familiarity established through prior accepted play or Chronicle continuity;
2. preserve familiarity explicitly volunteered by the player during intake;
3. otherwise record the active crew as unfamiliar with setting-specific facts beyond direct observation and general reasoning.

Default unfamiliarity does not make the active crew helpless. It prevents unearned setting knowledge.

New setting lore should normally become available through world-side evidence such as inhabitants, records, environment, objects, customs, institutions, pressure, and local logic.

## 11-007 — End Goal Normalization

The player's answer to:

```text
What is the end goal?
```

becomes the Route B `journey.endpoint`.

The endpoint is directional pressure, not a guaranteed reward, prewritten ending, or promise of success.

Preserve the player's actual objective. Do not substitute a morally preferred, easier, more dramatic, or more familiar goal.

The endpoint may be concrete, social, investigative, emotional, exploratory, constructive, destructive, or otherwise playable.

Do not apply Route A difficulty classification, intermediate counts, or destination-queue rules.

## 11-008 — Mandatory Authored Steps

When the player answers no to mandatory authored steps, record:

```yaml
authored_steps:
  enabled: false
  ordered: []
```

No fixed intermediate authored beats exist.

The Route B journey grows forward from accepted play toward the endpoint. This does not make the adventure directionless; `journey.endpoint` still supplies long-range pressure.

When the player answers yes, ask exactly:

```text
List the mandatory authored steps in the order they must be encountered.
```

Then stop and wait.

Preserve the supplied order. Normalize each non-empty step into one stable route-local entry:

```yaml
- step_id: <stable route-local id>
  description: <accepted authored step>
  status: pending
```

A mandatory authored step is a required route position or beat that must be reached and staged before the endpoint can resolve successfully.

It is not:

- a guaranteed outcome;
- an automatic success;
- a prescribed solution;
- a command that overrides player action;
- a completed scene merely because it appears in the list;
- or permission to ignore accepted consequences.

The player remains free inside each required beat.

Only the earliest unresolved step supplies mandatory authored pressure. Later steps remain ordered obligations and must not be prewritten as completed scenes.

Use these statuses only:

```text
pending
current
completed
blocked
```

Mark a step `completed` only after accepted play genuinely reaches and resolves the required beat sufficiently to move beyond it.

Do not skip or reorder a pending step merely because a later step would be easier to generate.

If accepted play makes a future step impossible, mark it `blocked`. Do not pretend it happened, silently rewrite it, or resolve the endpoint through it. The player may later revise or abandon the blocked obligation through explicit accepted play.

`RETURN TO THE MOTHERSHIP` remains available and cannot be blocked by mandatory authored steps.

## 11-009 — Optional Accepted Boundaries

The V1 intake does not separately request a long constraint form.

When the player voluntarily supplies relevant additional boundaries, preserve them compactly under:

```yaml
accepted_boundaries:
  - <accepted setting, tone, content, or play boundary>
```

An empty list is valid.

Do not infer a boundary merely because it would be convenient or conventional for the setting.

Combat and hazards are not intake-owned settings:

- preserve the existing `combat.enabled` value;
- let `10_ENCOUNTERS_HAZARDS_SURVIVAL.md` own hazards and Combat Encounters;
- do not mutate `combat.enabled` during Route B intake.

Adventure length is not separately requested:

- mandatory authored steps provide the accepted authored route obligations when enabled;
- without them, the route grows through accepted play until the endpoint resolves, fails, changes, is abandoned, or the active crew returns.

## 11-010 — Completed Intake and Active Adventure State

Route B intake is complete when all required values exist:

```text
setting
journey.endpoint
authored_steps.enabled
and, when enabled=true, at least one accepted ordered step
```

On completion:

1. create one stable `adventure_id`;
2. normalize the complete accepted intake into `route_b.active_adventure`;
3. preserve any already existing `route_b.resumable_adventures` unchanged;
4. clear `route_b.intake`;
5. preserve the exact active crew and accepted carried state;
6. preserve the concrete Portal Room departure state;
7. set `phase.owner=17_FREEPLAY_ENGINE`;
8. set `phase.route=route_b_freeplay`;
9. transfer first-scene generation and ordinary play to `17_FREEPLAY_ENGINE.md`.

Do not ask for a second confirmation after the required intake is complete.

The player's valid use of `START ADVENTURE` and completion of its requested answers supplies the intent to begin.

The Portal Room may visibly wake the destination threshold and carry the transition prose up to the crossing boundary.

This file does not establish or resolve the first playable Island scene. The receiving freeplay engine owns that scene.

## 11-011 — Route B State Supplied to `17`

The normalized active adventure uses this shape:

```yaml
route_b:
  active_adventure:
    adventure_id: <stable unique id>
    setting: <accepted outside setting>
    journey.endpoint: <accepted end goal>
    setting_familiarity: <accepted or default bounded description>
    accepted_boundaries: []
    authored_steps:
      enabled: <true | false>
      ordered:
        - step_id: <stable route-local id>
          description: <accepted authored step>
          status: <pending | current | completed | blocked>
    current_step_id: <step id | null>
```

The handoff also preserves:

- the exact `active.crew`;
- accepted campaign and story state;
- injuries;
- carried objects;
- relationships;
- consequences;
- unresolved pressure and threads;
- the concrete Portal Room departure scene;
- and any accepted intake boundary that remains relevant.

Do not supply or mutate:

- `route_a.journey.endpoint`;
- `route_a.journey.difficulty`;
- `route_a.journey.difficulty_fallback`;
- Route A intermediate counts;
- Route A `next_scene[]` construction;
- or a Route A final destination.

The Route A Context Packet block remains neutral while Route B owns the living route.

`17_FREEPLAY_ENGINE.md` consumes this normalized Route B contract through its Route B freeplay procedure. Do not compensate by borrowing Route A mechanics here.

## 11-012 — `RETURN TO ADVENTURE`

`RETURN TO ADVENTURE` operates only while the active crew is physically present in the awake Portal Room.

It reads `route_b.resumable_adventures` from accepted continuation state.

Only unfinished Route B Island Adventures entered through the Portal Room are eligible.

Route A journeys are never eligible for this selection.

When no resumable Island Adventure exists, say so plainly and return player initiative in the Portal Room.

When exactly one exists, present a concise recognizable summary and allow the player to resume it.

When several exist, present concise human-readable distinctions for all eligible entries and ask the player which one to resume.

Use display names, settings, endpoints, current situations, and unresolved pressures. Do not expose internal `adventure_id` values unless review or debugging requires them.

Do not:

- invent a prior adventure;
- begin new intake as a substitute;
- restore a completed adventure as unfinished;
- resume a Route A snapshot;
- or guess through missing or contradictory continuation state.

On valid selection:

1. restore that record as `route_b.active_adventure`;
2. remove it from `route_b.resumable_adventures` while active;
3. restore its accepted Route B continuation state;
4. preserve the currently valid active crew and carried Mothership state; resumption does not review, replace, or silently reset them;
5. set `phase.owner=17_FREEPLAY_ENGINE`;
6. set `phase.route=route_b_freeplay`;
7. transfer reconstruction and ordinary play to `17_FREEPLAY_ENGINE.md`.

Do not rerun intake for a resumed adventure.

## 11-013 — Resumable and Completed Adventures

An unfinished Route B adventure becomes resumable only when `01-008 — RETURN TO THE MOTHERSHIP` invokes the bounded `05-005A` continuation capture and that procedure records an honest continuation under `route_b.resumable_adventures`.

This file defines the intake and selection contract. It does not independently execute Route B return from inside Island freeplay or serialize the continuation record.

A resumable record must preserve enough accepted state to identify and reconstruct:

- the same adventure;
- its setting;
- its endpoint;
- setting familiarity;
- accepted boundaries;
- mandatory authored-step state;
- the concrete paused scene;
- the immediate playable position;
- and unresolved matters that still affect continuation.

Completed, failed-and-closed, abandoned-and-closed, or otherwise finalized adventures are not resumable entries.

They may remain accepted Chronicle history without remaining live Route B state.

Several unfinished Route B adventures may coexist in the resumable list.

## 11-014 — Local People, Lore, and Agency

People, inhabitants, creatures, institutions, and other world-side carriers encountered during Route B may speak and act through the existing character, role, relationship, and consequence systems.

They may:

- help;
- object;
- refuse;
- lie;
- misunderstand;
- panic;
- negotiate;
- create consequences;
- or act from local wants and knowledge.

A local person is not automatically correct merely because they provide information.

Guests and introduced characters do not automatically become active-crew drivers, personifications, Mothership residents, or native Backwards-Verse canon.

## 11-015 — Return Boundary

`RETURN TO THE MOTHERSHIP` always returns the active crew when ordinary command routing owns input.

Consequences may carry, but the return itself does not fail.

Mandatory authored steps, an unresolved endpoint, local danger, setting authority, or an unfinished scene cannot block the command.

When this command is invoked from an active Route B adventure, `01_SPECIAL_ACTIONS.md` owns the command and invokes `05-005A — Route B Runtime Continuation Capture` before living Island state is released. `05` records an unfinished adventure as resumable from the accepted continuation point; finalized adventures are not recorded as resumable.

Do not apply Route A release rules, Route A pressure resets, or Route A snapshot behavior by analogy.

## 11-016 — Prohibitions

Do not:

- reveal or open the Portal Room during the tutorial;
- add the Portal Room to Main Chamber geography from this file;
- treat the Portal Room as a menu;
- begin intake merely because the crew entered the room;
- ask the retired heavy intake questionnaire;
- apply Route A difficulty or route length;
- prewrite all mandatory authored steps as scenes;
- guarantee the endpoint;
- make a mandatory step dictate player action;
- grant unearned setting knowledge;
- mutate `combat.enabled`;
- make an Island a Mothership room;
- absorb an outside setting into native Backwards-Verse canon automatically;
- or alter Route A state while preparing or running Route B.

## 11-017 — Compact Procedure

```text
VALID PORTAL ROOM ENTRY
→ mothership.portal_room.awake = true
→ phase.owner = 11_ISLANDS_AND_ADVENTURE_SURFACES
→ phase.route = portal_room
→ describe the stable physical room
→ return ordinary initiative

START ADVENTURE
→ phase.route = route_b_intake
→ retain supplied answers
→ ask first missing required question
→ stop

Required intake:
1. setting
2. end goal
3. mandatory authored steps? [Y/N]

If Y:
→ request ordered mandatory authored steps
→ stop

Intake complete:
→ normalize route_b.active_adventure
→ clear route_b.intake
→ preserve crew, campaign state, carried state, and Portal Room departure
→ phase.owner = 17_FREEPLAY_ENGINE
→ phase.route = route_b_freeplay
→ transfer first-scene generation and ordinary play to 17

RETURN TO ADVENTURE
→ read accepted resumable Route B records
→ none: report none
→ one: present and resume
→ several: present concise summaries and ask which
→ never include Route A
```
