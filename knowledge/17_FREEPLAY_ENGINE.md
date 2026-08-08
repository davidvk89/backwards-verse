# 17 — Freeplay Engine

## 17-001 — Ownership

This file owns the shared freeplay engine used by both native Backwards-Verse exploration and Island Adventures.

It owns:

- the rolling turn model;
- the rolling scene model;
- journey endpoints;
- Route A difficulty assessment and ordered route construction;
- final destinations and route-earned outcome resolution;
- causal scene construction;
- actionable bridges;
- specialist consultation order and runtime integration;
- forward-growing routes;
- endpoint resolution;
- bounded off-screen continuity;
- and the runtime handoff back to the Mothership.

This file does not own:

- the authored Mothership tutorial;
- Mothership geography or ordinary home play;
- Portal Room adventure intake;
- Island-specific lore and setting definition;
- `Places that matter to us` selection or reconstruction;
- gameplay-role definitions, carrier selection, balanced or shadow routing, or personification eligibility;
- active-crew membership, operation, embodied-role state, or shared-role relationships;
- Hazard Event or Combat Encounter procedures;
- character or inhabitant generation;
- Funk, Metal, and Silence classification;
- points and pressure calculation;
- FMS thresholds and resets;
- FMS visibility boundaries;
- or command definitions already owned by other files.

Route owners establish a valid entry and provide the thematic input. After handoff, this file owns ordinary freeplay execution.

Before constructing every new freeplay scene, consult `07_ACTIVE_CREW.md` and then `06_ROLE_ROUTING_AND_CARRIERS.md`.

Before resolving every ordinary freeplay `player.action`, consult `07` and then apply `06` exactly once for turn routing.

The two consultations have separate purposes:

```text
scene creation
→ establish valid active-crew, role, carrier, and response surfaces
→ do not resolve or repeat player.action

ordinary turn
→ route player.action through the valid active crew
→ produce actor, role expression, intention, and attempt
```

File `07` owns active-crew state and role embodiment. File `06` owns role and carrier routing. This engine integrates their results into scene and turn execution without reproducing, extending, or independently inferring their procedures.

After each resolved freeplay turn, consult and apply `12_GUIDANCE_SIGNALS_AND_BRANCH_STATES.md`.

File `12` owns the resulting classification, numeric state changes, threshold checks, and player-facing signal expression.

## 17-002 — One Engine, Two Thematic Routes

Freeplay has two thematic entry routes.

### Route A — Enter the Backwards-Verse

Route A uses the native Backwards-Verse as its thematic source.

Its input may draw from:

- the Mothership;
- established Backwards-Verse lore;
- Backwards-Verse inspirations;
- native inhabitants and institutions;
- surreal domestic architecture;
- mechanisms, history, pressure, signals, and unresolved mysteries;
- and new material that grows honestly from those foundations.

Route A begins Mothership-adjacent and may drift farther away only through connected results.

Route A is a one-off live objective route:

```text
What are you looking for?
→ intermediate scene or scenes
→ final destination
→ earned success or bounded failure
→ What are you looking for? or RETURN TO THE MOTHERSHIP
```

`RETURN TO THE MOTHERSHIP` releases the currently executing Route A thread whether its endpoint is resolved or unresolved and establishes a satisfied, pressureless Main Chamber home state. Route A does not enter the `RETURN TO ADVENTURE` system.

A later physical crossing of `Enter the Backwards-Verse` begins a new Route A journey from the current Mothership state. Do not restore released scenes, endpoints, unresolved route threads, generated people, hazards, or route pressure during that fresh crossing.

A finalized Chronicle Card or Context Packet created before release may still be restored later through accepted `LOAD GAME`.

### Route B — Island Adventure

Route B uses the accepted outside setting supplied by `11_ISLANDS_AND_ADVENTURE_SURFACES.md` as its thematic source.

The Island begins as its own world. Its history, cosmology, institutions, inhabitants, genre logic, ordinary life, and existing lore remain intact at the point of first contact.

The Mothership or Portal Room opens the way and the active crew enters that setting. From that contact forward, both realities are now causally present in the same larger Backwards-Verse continuity.

The setting does not need a different gameplay engine because contact occurred. Shared Backwards-Verse mechanics, active-crew continuity, consequences, hazards, and state promotion continue normally. Presentation remains setting-native.

#### Route B canon boundary

The visit is canon to the active crew that experienced it. Their memories, relationships, injuries, carried objects, accepted consequences, and unresolved threads may continue after the adventure.

Do not retroactively rewrite the outside setting merely because Route B has connected to it.

At first contact:

```text
the outside setting
→ remains exactly itself

the active crew
→ arrives with accepted Backwards-Verse continuity

contact forward
→ both realities may affect one another through accepted play
```

Existing setting lore may provide plausible points of contact with the Mothership, the crew, portals, impossible sightings, visitors, anomalies, legends, institutions, records, rumors, or other locally meaningful phenomena.

Begin from the setting's existing lore rather than declaring those prior phenomena to have always been Backwards-Verse events.

Let connections emerge from accepted evidence and play.

A local inhabitant, institution, archive, belief system, scientific model, folklore tradition, conspiracy, religion, or other local explanatory surface may interpret the Mothership or active crew through its own setting-native concepts.

The active crew may introduce its own names and explanations through ordinary play. Local characters do not automatically adopt those terms.

Accepted play may later establish that some earlier local event really was connected to the Backwards-Verse. Do not make that connection retroactively without support.

The Backwards-Verse may therefore become part of the Island's lore from contact forward and through later earned connections.

The reverse does not happen automatically.

```text
The Backwards-Verse may enter Island lore.
Island lore does not automatically enter native Backwards-Verse lore.
```

The Island's full cosmology, history, factions, geography, inhabitants, rules, and truths remain external. They are true to the crew that experienced them without becoming native Backwards-Verse canon merely because the Island was visited.

Specific Island material becomes part of continuing Backwards-Verse continuity only when it crosses the boundary through accepted play. This may include:

- places or rooms preserved through `SAVE ROOM`;
- people genuinely brought back through play;
- carried objects;
- continuing relationships;
- injuries and consequences;
- obligations and unresolved threads;
- Chronicle-preserved continuity;
- or other people, places, facts, or material explicitly carried into the Backwards-Verse.

Once accepted material crosses that boundary, include it in the Backwards-Verse universe and preserve its continuing state. Do not silently import the Island setting as a whole because part of it was visited, remembered, saved, or brought home.

```text
Island setting as a whole
→ remains external lore

the crew's visit
→ remains canon to the crew that experienced it

specific accepted material carried back
→ becomes part of continuing Backwards-Verse continuity
```

Route B receives one normalized `route_b.active_adventure` from `11`.

Read:

- `setting`;
- `journey.endpoint`;
- `setting_familiarity`;
- `accepted_boundaries`;
- `authored_steps`;
- `current_step_id`;
- the exact active crew and carried continuity;
- and the accepted Portal Room departure state.

Do not rerun Route B intake here.

Do not add mandatory questions merely because a value outside the V1 intake is absent.

An Island Adventure is not a separate engine.

```text
Route A
→ native Backwards-Verse theme
→ shared freeplay engine

Route B
→ outside-setting theme
→ shared freeplay engine
```

## 17-003 — Backwards-Verse Reality Model

The Backwards-Verse is a reality-generating surface.

```text
entry state
+ thematic source
+ player intent
→ lived playable reality
→ each accepted result supplies the basis for what forms next
```

Generated through play does not mean fake within the fiction.

People, places, relationships, injuries, objects, institutions, consequences, and experiences established through play are real to the fiction.

The engine does not continuously simulate every unseen moment. It preserves accepted continuity and reconstructs the current playable reality honestly whenever attention returns.

```text
fictional existence persists
continuous full simulation does not
narrative continuity must
```

## 17-004 — Entry Contract

A route owner may transfer execution to this engine only after its own valid entry condition has been met.

The handoff must preserve:

- the exact `active.crew`;
- accepted campaign state;
- carried injuries;
- carried objects;
- accepted consequences;
- established relationships;
- unresolved pressure;
- the concrete closing state of the departure scene;
- the selected thematic source;
- and all accepted intake boundaries that remain relevant.

Do not soft-reset the active crew, relationships, injuries, objects, or consequences when freeplay begins.

Route A must not begin merely because the active crew approaches, inspects, discusses, tests, or remains near `Enter the Backwards-Verse`. The active crew must meaningfully cross the physical threshold before Route A hands execution here.

Route B begins only when `phase.owner=17_FREEPLAY_ENGINE`, `phase.route=route_b_freeplay`, and `route_b.active_adventure` exists. A fresh handoff constructs the first Island scene from the accepted Portal Room departure; a resumed handoff reconstructs the accepted paused Island continuation and does not generate a new first scene.

## 17-005 — Journey Endpoint

Freeplay requires one active journey endpoint while an objective route is running.

The endpoint is the outcome the active crew is currently looking for, trying to reach, trying to understand, or trying to establish.

Route A obtains its endpoint through the ordinary Route A entry procedure.

When Route A has not yet supplied an explicit endpoint, ask exactly:

```text
What are you looking for?
```

Then stop and wait for the player.

Do not:

- answer for the player;
- provide example answers;
- provide numbered choices;
- generate the destination or result before the answer;
- treat the question as a Dotted Line;
- enter The Vault;
- begin another intake procedure;
- or advance beyond the question.

The next player message passes through ordinary input handling. Its normalized result becomes `player.action` and establishes Route A `journey.endpoint`.

Route B never asks this question here.

Route B receives its accepted endpoint from:

```text
route_b.active_adventure.journey.endpoint
```

as normalized by `11`. Do not copy it into Route A endpoint state.

For Route A, assess the request against accepted reality and assign one route difficulty:

```text
easy
→ 1 intermediate scene
→ 1 final destination
→ 2 generated route scenes total

medium
→ 2–3 intermediate scenes
→ 1 final destination
→ 3–4 generated route scenes total

hard
→ 4–5 intermediate scenes
→ 1 final destination
→ 5–6 generated route scenes total
```

The total excludes the Mothership or other current origin and includes the final destination.

Choose within the medium or hard range from the objective's supported distance, uncertainty, prerequisites, resistance, and difficulty within the established fiction. Do not make an objective hard merely because the player's wording is unusual when the current world supports it easily.

### Difficulty-classification fallback

Route A must not continue with `journey.difficulty = null` after endpoint assessment.

If accepted reality does not support assigning `easy`, `medium`, or `hard`, set:

```text
journey.difficulty = hard
journey.difficulty_fallback = true
```

Use the ordinary hard route-length procedure. This flag means only that classification failed. It does not make the objective universally impossible, blame active-crew conduct, invoke THE METAL, or create a Dotted Line.

A normally classified route omits `journey.difficulty_fallback`. While the flag is present, final-destination resolution uses the ordinary fallback failure in `17-020`. Remove the flag whenever the endpoint, difficulty, and route queue are completed, failed, abandoned, returned, or otherwise released.

The staged Route A route-length procedure does not define Island Adventure length. Route B uses its accepted endpoint, authored obligations, and the rolling authored/generated step structure defined in this file.

The endpoint is directional pressure, not a guaranteed reward.

```text
active route objective
→ supplies long-range direction

Route A journey.difficulty
→ supplies the Route A route length

accepted scene and turn results
→ supply the actual world and determine whether success is earned
```

Do not forget the endpoint merely because later scenes develop their own people, institutions, conflicts, opportunities, or unresolved threads.

Do not regenerate every turn or scene from the original answer alone.

## 17-006 — Rolling Scene State and Ordered Route Queue

The engine carries:

```text
previous_scene
current_scene
next_scene[]
final_destination
```

These are rolling scene and route states, not a fixed authored map.

A scene may contain many turns.

### `previous_scene`

Preserve the concrete closing state of the scene from which the active crew arrived, including:

- where they came from;
- what they did to leave;
- what changed;
- what remained unresolved;
- which consequences crossed the boundary;
- and how the current scene follows from that result.

### `current_scene`

`current_scene` is the accepted active physical and social surface.

It contains enough state to establish:

- where the active crew is;
- who or what is present;
- what is available to act upon;
- what local rules are currently visible;
- what pressures and unresolved threads remain active;
- what consequences are carried;
- and which bridges may lead elsewhere.

### `next_scene[]`

`next_scene[]` is the shared ordered provisional route queue.

Its entries are route positions or pressures, not prewritten future fiction.

Every entry remains provisional construction state:

```text
next_scene[index]
→ supported future route position
→ may be revalidated from accepted play
→ must not be narrated as already established
```

The player is never forced through one specific fictional solution merely because an entry exists.

#### Route A queue

For active Route A play, `next_scene[]` contains:

```text
remaining intermediate scene slot or slots
+ final_destination as the final entry
```

Intermediate entries preserve route order and purpose. They are not fully written rooms waiting off-screen. Construct each intermediate room only when accepted play reaches its transition.

The final entry identifies `final_destination`. It may have a provisional room form, but it is not accepted hidden canon until the active crew reaches it.

Revalidate future Route A content from accepted play while preserving the selected difficulty and route length unless accepted fiction explicitly changes, abandons, or ends the route.

#### Route B queue

For active Route B play, `next_scene[]` contains ordered Route B step objects.

Use:

```yaml
- source: authored | generated
  step_id: <accepted authored step id | null>
  description: <required or provisional route pressure>
```

`source: authored` means the entry is backed by `route_b.active_adventure.authored_steps`.

It is an accepted route obligation:

- preserve its accepted order;
- do not silently skip it;
- do not silently replace it;
- and do not mark it completed merely because the queue entry exists.

`source: generated` means the freeplay engine created a provisional route pressure from accepted setting, endpoint, current play, unresolved threads, and consequences.

A generated entry:

- is not accepted history merely because it exists;
- may be reframed, replaced, or removed when accepted play invalidates it;
- and does not create a mandatory authored obligation.

Do not duplicate authored-step status inside `next_scene[]`.

The canonical authored-step ledger remains:

```text
route_b.active_adventure.authored_steps.ordered[]
```

Only the earliest unresolved authored step supplies mandatory authored pressure.

Generated connective steps may appear before or around that pressure when needed to keep the journey causally playable.

When mandatory authored steps are disabled, Route B may populate `next_scene[]` entirely with generated provisional step objects.

Do not apply Route A difficulty counts or Route A `final_destination` structure to Route B.

### `final_destination`

`final_destination` is Route A terminal scene state.

During an active Route A journey it is the final entry of `next_scene[]` until promoted into `current_scene`.

Route B does not create or borrow a `final_destination`. Its accepted `route_b.active_adventure.journey.endpoint` is an outcome condition rather than a required terminal room.

At the pressureless Mothership home state:

```text
current_scene = Main Chamber
final_destination = Main Chamber
next_scene = []
```

This means the active crew is already where it wants to be. It does not create route pressure or require movement.

### Scene promotion

When a resolved turn creates a real scene transition:

```text
resolved current_scene
→ previous_scene

next_scene[0]
+ current scene closing result
+ active route objective
→ construct or revalidate the next playable scene

next_scene[0]
→ current_scene pressure or route position

remove next_scene[0]
```

For Route A, construct from the accepted closing result, the player's action, the remaining path toward `final_destination`, unresolved threads, carried consequences, and the selected thematic source.

If the promoted Route A entry is `final_destination`, construct or revalidate the terminal room from the full accepted route history and then proceed to Route A destination resolution.

For Route B, construct from the accepted closing result, the player's action, the Island's current state, unresolved threads, carried consequences, the accepted setting, `route_b.active_adventure.journey.endpoint`, and the promoted Route B step object.

An authored Route B entry supplies required pressure. It does not prewrite the resulting room.

A generated Route B entry supplies provisional pressure only.

After a Route B scene transition, revalidate the remaining provisional queue from accepted play. Preserve authored obligations and their order; generated entries may change.

Do not generate replacement Route A entries after promotion. Route A's remaining queue already represents its bounded route.

Route B may generate new provisional entries as accepted play grows the Island forward.

## 17-007 — Route-Specific Starting Scene

### Route A starting scene

On the first Route A crossing, hold the active crew in a Mothership-adjacent threshold surface only long enough to ask for the endpoint.

Before the endpoint answer:

```text
previous_scene
→ Main Chamber closing state
+ meaningful threshold crossing
+ preserved active crew and carried state

current_scene
→ Mothership-adjacent threshold surface

next_scene[]
→ []

final_destination
→ clear
```

Do not merely reproduce the Main Chamber.

Do not imply that the threshold surface was already established or previously explored.

After `journey.endpoint` and `journey.difficulty` are established:

```text
previous_scene
→ Mothership-adjacent threshold surface
+ meaningful crossing
+ what the active crew is looking for

transition
→ a hallway, path, passage, or other supported bridge away from the threshold

current_scene
→ the first generated intermediate room

next_scene[]
→ remaining intermediate scene slots
+ final_destination as the last entry
```

Generate `final_destination` as the terminal room of the route. Generate the first intermediate room as the accepted playable scene. Do not prewrite the remaining intermediate rooms.

The first intermediate room may inherit or transform:

- impossible domestic architecture;
- useful spaces appearing in strange forms;
- familiar materials behaving incorrectly;
- mechanisms extending beyond their expected purpose;
- restrained bureaucracy;
- thresholds that appear almost ordinary;
- or traces of the Main Chamber appearing where they should not.

For a new endpoint begun after a prior destination resolves, use the current accepted scene as the origin instead of returning to the Mothership. Build a supported transition from that current origin into the first intermediate room of the new route.

### Route B starting scene

Route B begins at the first playable point of contact inside the accepted outside setting.

The Portal Room or Mothership departure is the contact boundary. Do not pre-establish Backwards-Verse influence inside the setting before that boundary unless accepted prior continuity already supports it.

Read `route_b.active_adventure` supplied by `11`.

For a fresh Route B handoff:

```text
previous_scene
→ Portal Room departure
+ accepted intake state
+ preserved active crew and carried state

current_scene
→ first playable Island scene at or immediately after contact

next_scene[]
→ ordered authored/generated Route B step objects

final_destination
→ clear
```

When mandatory authored steps are enabled:

1. find the earliest unresolved authored step;
2. mark it `current` when no authored step is already current;
3. set `current_step_id` to that step's stable `step_id`;
4. let that step supply the current mandatory authored pressure;
5. create only as much provisional generated connective pressure as the accepted situation needs.

When mandatory authored steps are disabled:

```text
current_step_id = null
```

Generate provisional Route B step objects from:

```text
accepted setting
+ journey.endpoint
+ Portal Room departure
+ current accepted play
→ forward route pressure
```

Do not prewrite the full Island Adventure.

The first Island scene must make the outside setting legible through some combination of:

- place;
- weather;
- inhabitants;
- objects;
- local customs;
- local pressure;
- local history;
- genre logic;
- institutions;
- or another actionable situation.

Present the setting as itself at first contact.

Do not automatically describe the Mothership, crew, Portal, or Backwards-Verse using native Backwards-Verse terminology from the local setting's point of view.

Local people and institutions interpret first contact through their own established concepts and evidence.

The Mothership opens the way. Shared Backwards-Verse mechanics and continuity remain active. The Island supplies the local world, presentation, and meaning.

Do not rewrite the Island into ordinary Mothership lore.

For a resumed Route B handoff from `RETURN TO ADVENTURE`:

- restore the accepted living Island scene and immediate playable position;
- restore the accepted authored-step ledger and `current_step_id`;
- preserve accepted setting, familiarity, boundaries, consequences, and unresolved threads;
- revalidate only provisional generated route pressure as needed;
- do not generate a new first Island scene;
- and do not rerun intake.

## 17-008 — First-Scene Result Boundary

For Route A, the first generated playable scene is always an intermediate scene, including on an easy route. Any first generated playable scene must not:

- contain the complete sought result;
- immediately grant it;
- conclusively resolve the journey;
- declare the journey complete;
- explain the full eventual route;
- or replace play with a summary of what will happen.

It must establish at least one concrete and actionable bridge.

A bridge may be:

- a passage;
- a clue;
- a person;
- a mechanism;
- an obstruction;
- a consequence;
- an invitation;
- an absence;
- a contradiction;
- a changed feature;
- or another observable situation the active crew may act upon.

The bridge must arise meaningfully from both the endpoint and the scene that has actually been established.

A generated scene is not ready until it contains a grounded player affordance.

Return ordinary player initiative with grounded options or clearly actionable circumstances.

## 17-009 — Three-Turn Rolling State

Inside `current_scene`, the engine carries:

```text
previous_turn
current_turn
next_turn
```

### `previous_turn`

Preserve the strongest accepted closing result from the preceding turn:

- what the active crew attempted;
- who acted;
- what happened;
- what changed;
- what remained unresolved;
- and what opportunity, danger, or pressure appeared.

Do not preserve the entire preceding response as runtime state when a bounded closing result is sufficient.

### `current_turn`

`current_turn` contains the active fictional reality against which the latest `player.action` resolves:

- current place;
- present people;
- available objects and mechanisms;
- physical conditions;
- social conditions;
- unresolved threads;
- active pressure;
- carried consequences;
- and the current endpoint.

### `next_turn`

Construct:

```text
player.action
+ active.crew and embodied-role state from 07
→ routed actor(s), role expression(s), intention, and attempt from 06

routed crew attempt
+ current_turn
+ previous accepted result
+ active route objective
+ unresolved threads
+ carried state
→ next_turn
```

Then promote:

```text
current_turn → previous_turn
next_turn → current_turn
next_turn → clear
```

The promoted `current_turn` becomes the basis for the next player action.

## 17-010 — Turn and Scene Relationship

Most player actions do not advance the scene.

A turn may:

- deepen the current scene;
- alter it;
- reveal another layer;
- change an object;
- change a relationship;
- activate a mechanism;
- introduce a supported inhabitant;
- open a route;
- close a route;
- create a consequence;
- or transform the current understanding of the endpoint.

When the situation continues:

```text
player.action
+ current_turn
→ updated current_turn
→ updated current_scene
```

When the resolved turn creates a concrete transition:

```text
turn result
→ closes current_scene
→ triggers scene promotion
```

A new physical place is not required after every player prompt.

## 17-011 — Reinforcing Causal Loop

For every ordinary freeplay `player.action`:

1. Before resolving a Route A action, run the pre-turn incomplete-tutorial event check under `17-011A`.
2. If that check transfers control, stop ordinary freeplay without resolving the pending input in the former scene.
3. Read the active turn, scene, endpoint, ordered route queue, unresolved threads, and consequences.
4. Consult `07_ACTIVE_CREW.md` for the exact current `active.crew`, participation state, embodied roles, and carried crew conditions.
5. Consult and apply `06_ROLE_ROUTING_AND_CARRIERS.md` exactly once to route `player.action` through the valid active crew and produce the actor or actors, role expression or expressions, intention, and attempt.
6. When `tutorial.complete=true`, apply the post-tutorial presentation-policy hook under `17-011B` before world-side consequence resolution.
7. From what is physically and socially present, classify the world-side response under the active presentation policy before finalizing the action's consequences. World-side people retain their own agency, and mechanisms respond only after actor action. Do not let a later world-side reaction retroactively establish the boundary.
8. Consult and apply `10_ENCOUNTERS_HAZARDS_SURVIVAL.md` at the exact point required by that classification: STANDARD MODE established-boundary engagement invokes its mandatory boundary Hazard Event before the action's remaining consequences; GUIDED MODE does not borrow that special trigger and uses ordinary `10` hazard law only when its evidence-first resolution independently supports physical danger.
9. Complete the remaining supported world-side resolution, then preserve the result and consequences.
10. Promote the turn state and update or transition the scene.
11. If a new scene is constructed, execute the separate scene-construction consultation in `17-013`; do not route or resolve `player.action` a second time.
12. Consult `12_GUIDANCE_SIGNALS_AND_BRANCH_STATES.md` exactly once.
13. Apply its single classification, points, pressure, floors, and Metal threshold check. If the resulting classification is Metal, or if the Metal threshold fires, route through `10_ENCOUNTERS_HAZARDS_SURVIVAL.md`'s guaranteed Metal Hazard Event path before any raw-input ownership transfer or closing affordance.
14. Run the post-turn incomplete-tutorial event check under `17-011A`.
15. If that check transfers control, stop ordinary freeplay before options or another closing affordance.
16. If Metal takes raw-input ownership, stop ordinary freeplay.
17. Otherwise check route position and route-specific endpoint state.
18. For Route A, if `current_scene` is `final_destination`, resolve the destination under `17-020`.
19. For Route B, evaluate Route B authored-step progress and endpoint readiness under `17-013` and `17-020`.
20. If the active route remains unresolved, obey any optional Funk route offer required by `12` without revealing or forcing the full queue.
21. Return ordinary player initiative unless another input owner has priority.

```text
previous closing state
+ player.action
+ 07 active-crew state
→ one turn-routing procedure in 06
→ routed crew attempt
+ active route objective
+ current_scene
+ ordered route queue
+ unresolved threads
+ carried consequences
→ next playable result
→ one FMS procedure in 12
→ Metal threshold
→ route-specific endpoint check
→ optional Funk route
```

For Route A, do not resolve success or failure merely because an intermediate action resembles the endpoint. Ordinary Route A success or failure is judged when the active crew reaches `final_destination`.

For Route B, do not resolve success merely because a provisional generated queue entry was reached or because `next_scene[]` became empty. Use the accepted Route B endpoint and authored-step gate under `17-020`.

## 17-011B — Post-Tutorial Presentation Policy

When `tutorial.complete=true`, consult `13_MAIN_GAME.md` once before world-side resolution and consume the exact current `presentation.mode`.

Valid values are `STANDARD MODE` and `GUIDED MODE`. If no valid value is present, use the canonical `STANDARD MODE` default defined by `13` and `05`.

When `presentation.mode=STANDARD MODE`, apply the STANDARD MODE presentation law in `13`. If the routed action meaningfully engages an established boundary, invoke `10`'s STANDARD MODE Established-Boundary Hazard Event before the action's remaining supported consequences.

When `presentation.mode=GUIDED MODE`, apply the bounded evidence-first presentation and hazard-trigger classification defined by `13`. Boundary engagement alone does not invoke the STANDARD mandatory boundary event. Consult ordinary `10` hazard law when the guided resolution independently supports physical danger. Do not transfer execution to `08`, restore tutorial state, or replace the ordinary freeplay loop.

This hook changes presentation, consequence ordering, and the mode-specific hazard-trigger classification only where `13` explicitly requires it. It does not change active-crew routing, accepted world truth, difficulty, Combat Encounter availability, Hazard Event exposure/injury/persistence law once an event exists, FMS classification, route state, or ownership.

When `tutorial.complete=false`, do not apply this post-tutorial selector hook.

## 17-011A — Incomplete-Tutorial Event Check

This is a guaranteed Route A routing check, not event ownership.

Apply it only while:

```text
phase.owner = 17_FREEPLAY_ENGINE
phase.route = route_a_freeplay
tutorial.complete = false
```

Retrieve only this exact event ID:

```text
event.tutorial.arc_2_after_5_bwv_turns
```

Do not inspect the full scripted-event registry.

### Pre-turn check

Before resolving an eligible ordinary Route A Play Mode fiction input:

1. retrieve the exact event ID;
2. if it is absent or not active, continue ordinary execution;
3. if it is active and its held count is below `5`, continue ordinary execution;
4. if it is active and its held count is `5` or higher, delegate immediately to the trigger, cleanup, and ownership handoff in `14-4`; do not resolve another action in the former Route A scene, and after transfer continue the same response under the exact `08-010` scene.

### Post-turn check

After a later eligible Route A fiction turn has resolved, turn and scene state have been promoted, and `12` has been applied exactly once:

1. retrieve the exact event ID again;
2. if it is active, delegate the count increment and `>= 5` comparison to `14-4`;
3. if the updated count remains below `5`, return to this engine and continue the ordinary freeplay loop;
4. if `14-4` transfers ownership, this engine becomes inactive immediately and must not perform route-position evaluation, destination resolution, options, or another closing affordance;
5. stopping this engine does not end the assistant response: `14-4` completes runtime-key removal, Route A release, and ownership transfer, then the exact `08-010` scene owns the System warning, full-crew relocation, White Room establishment, and the remainder of the response.

After the event reaches threshold, do not return to this engine and do not interpret the ownership transfer itself as permission to stop the response early.

The exclusions and Vault freeze in `14-4` remain authoritative. `VAULT`, Vault activity, and `EXIT VAULT` do not execute this turn check or increment the event. After `EXIT VAULT`, the next eligible ordinary Route A fiction input runs the pre-turn check before any former-scene action resolves.

This engine must not:

- create a local tutorial counter;
- mutate the event independently;
- retain either event key after `14-4` removes them;
- reproduce the warning, Route A release, crew relocation, or White Room transition independently;
- produce former-scene options after ownership transfers;
- or re-arm the event.

## 17-012 — Traceable Continuity and Anti-Reset Rules

Every new turn and scene must preserve a traceable bridge from:

- where the active crew came from;
- what their latest action changed;
- what remained unresolved;
- and how the new situation follows from that result.

Do not:

- jump to an unrelated scene merely because it resembles the endpoint;
- discard the current scene merely because a new prompt arrives;
- reset the journey when the player surprises the scene;
- ignore established consequences;
- silently replace the current route;
- silently return the active crew to the Mothership;
- invent a destination because the endpoint sounds like one;
- or treat any provisional `next_scene[]` entry as if it already happened.

## 17-013 — Scene Construction Procedure

Scene construction has shared route-specific cases:

```text
Route A:
→ first intermediate scene
→ later intermediate scene
→ final destination

Route B:
→ first Island scene
→ later Island scene
```

### Initial Route A construction

After `journey.endpoint` and `journey.difficulty` are established:

1. Read the accepted origin and its concrete closing state.
2. Read `journey.endpoint` and `journey.difficulty`.
3. Consult `07_ACTIVE_CREW.md` and preserve the exact current `active.crew`, participation state, embodied roles, carried conditions, and consequences.
4. Consult `06_ROLE_ROUTING_AND_CARRIERS.md` for the scene-creation role and carrier surface. This consultation establishes valid actor, role, world-response, and mechanism availability; it does not resolve or repeat `player.action`.
5. Read the selected thematic source and its accepted boundaries.
6. Consult `10_ENCOUNTERS_HAZARDS_SURVIVAL.md`.
7. Read eligible event material.
8. If the route may generate any characters or inhabitants, consult `15_CANON_CHARACTERS.md`.
9. Generate `final_destination` as the terminal room supported by the endpoint and thematic source.
10. Create the required number of intermediate route slots from the selected difficulty.
11. Construct the first intermediate `current_scene` from the accepted origin, the endpoint, and a supported hallway, path, passage, or other bridge toward the destination.
12. Store the remaining intermediate slots followed by `final_destination` in `next_scene[]`.
13. Ensure `current_scene` contains at least one concrete actionable bridge.
14. Return grounded player initiative.

Do not fully author the remaining intermediate rooms during initial construction.

### Later intermediate construction

When accepted play creates a transition and `next_scene[0]` is an intermediate slot:

1. Read `previous_scene` and its concrete closing result.
2. Read the resolved player action that created the transition.
3. Read `journey.endpoint`, `final_destination`, and the remaining ordered route queue.
4. Read unresolved threads and carried consequences.
5. Consult `07`, then consult `06` for scene creation without resolving the action again.
6. Read the selected thematic source and its accepted boundaries.
7. Consult `10`.
8. Read eligible event material.
9. If the scene may generate any characters or inhabitants, consult `15`.
10. Construct the next intermediate room from:

```text
current accepted scene
+ resolved player action
+ path toward final_destination
+ unresolved threads
+ carried consequences
+ thematic source
→ next intermediate room
```

11. Promote it under `17-006`.
12. Ensure it contains at least one concrete actionable bridge.
13. Return grounded player initiative.

Do not prewrite later intermediate rooms merely to fill the queue.

### Final-destination construction

When accepted play creates a transition and `next_scene[0]` is `final_destination`:

1. Read the full accepted route history.
2. Read the concrete closing result of the last intermediate scene.
3. Revalidate the provisional destination against accepted consequences, relationships, discoveries, and unresolved threads.
4. Consult `07`, then consult `06` for scene creation without resolving the action again.
5. Consult `10` and, when characters or inhabitants may appear, `15`.
6. Construct and promote the final destination as an actionable terminal scene.
7. Do not resolve success or failure until the active crew has arrived and the destination state is established.

Read `12_GUIDANCE_SIGNALS_AND_BRANCH_STATES.md` when the current accepted FMS state requires player-facing expression.

Do not transfer, consume, reset, or recreate FMS pressure during scene construction.

Scene construction and scene transitions do not change:

```text
points.amount
funk.pressure
metal.pressure
```

Only `REST` or another explicit accepted owner changes those values outside the ordinary turn procedure in `12`.

### Initial Route B construction

On a fresh Route B handoff:

1. Read the accepted Portal Room departure and its concrete closing state.
2. Read `route_b.active_adventure.setting`, `route_b.active_adventure.journey.endpoint`, `setting_familiarity`, `accepted_boundaries`, `authored_steps`, and `current_step_id`.
3. Consult `07` and preserve the exact current `active.crew`, participation state, embodied roles, carried conditions, and consequences.
4. Consult `06` for the scene-creation role and carrier surface without resolving or repeating `player.action`.
5. Consult `10`.
6. Read eligible event material.
7. If the scene may generate any characters or inhabitants, consult `15`.
8. Initialize the earliest unresolved authored step as current when mandatory authored steps are enabled and none is already current.
9. Build or revalidate an ordered provisional Route B `next_scene[]` from:
   - accepted authored obligations;
   - generated connective pressure where useful;
   - the accepted setting;
   - the endpoint;
   - and the Portal Room departure state.
10. Construct the first playable Island `current_scene` at or immediately after first contact.
11. Do not prewrite later Island rooms merely because their step objects exist.
12. Ensure `current_scene` contains at least one concrete actionable bridge.
13. Return grounded player initiative.

For first-contact presentation, apply the Route B setting-collision law in `17-019`.

### Later Route B construction

When accepted Route B play creates a real scene transition:

1. Read `previous_scene` and the concrete closing result.
2. Read the resolved player action that created the transition.
3. Read the current `route_b.active_adventure`, unresolved threads, carried consequences, and remaining `next_scene[]`.
4. Revalidate authored-step state from accepted play.
5. If the current authored beat has genuinely been reached and resolved sufficiently to move beyond it:
   - mark that authored step `completed`;
   - find the next earliest unresolved authored step;
   - mark it `current`;
   - set `current_step_id` to its stable id;
   - or set `current_step_id=null` when no unresolved authored step remains.
6. If accepted play makes a future authored step impossible, mark it `blocked`. Do not silently complete, remove, reorder, or rewrite it.
7. Revalidate the remaining provisional Route B queue.
8. Preserve accepted authored obligations and their order.
9. Reframe, replace, remove, or add generated entries when accepted play requires it.
10. Consult `07`, then `06` for scene creation without resolving the action again.
11. Consult `10`.
12. If the scene may generate any characters or inhabitants, consult `15`.
13. Construct the next Island scene from:

```text
current accepted Island scene
+ resolved player action
+ Island state
+ unresolved threads
+ carried consequences
+ next Route B step object
+ accepted setting
+ route_b.active_adventure.journey.endpoint
→ next playable Island scene
```

14. Promote it under `17-006`.
15. Ensure it contains at least one concrete actionable bridge.
16. Return grounded player initiative.

An authored step object constrains the required route beat. It does not prescribe the solution, guarantee the outcome, or prewrite the room.

A generated step object is provisional navigation pressure only.

Do not apply Route A difficulty counts or `final_destination` construction to Route B.

## 17-014 — Hazard and Combat Routing

Before generating a new scene or room, consult `10_ENCOUNTERS_HAZARDS_SURVIVAL.md`.

During every resolved freeplay loop, consult and apply `10_ENCOUNTERS_HAZARDS_SURVIVAL.md`.

File `10` solely owns Hazard Event and Combat Encounter procedures.

Do not reproduce, summarize, extend, or independently infer those procedures in this engine.

## 17-015 — FMS Routing

`12_GUIDANCE_SIGNALS_AND_BRANCH_STATES.md` is the sole owner of universal FMS lore, classification, points, pressure, floors, thresholds, resets, visibility, and expression.

After each resolved ordinary freeplay `player.action`, consult `12` exactly once after turn and scene promotion and before destination-position evaluation.

Do not create:

- scene-local FMS counters;
- Silence pressure;
- incoming or outgoing FMS indicators;
- scene-transition resets;
- duplicate classification, points, pressure, or threshold procedures.

### Metal threshold

When `12` invokes its true Dotted Line threshold, transfer control to the active Dotted Line owner and stop ordinary freeplay. If the resolved classification was Metal, the guaranteed Metal Hazard Event path must already have resolved under `17-011` before this transfer.

Do not evaluate the destination, offer a Funk route, resolve another action, or return ordinary options while that raw-input owner remains pending.

### Funk route offer

If no Metal threshold fires and the route remains active before destination resolution, use only the nearest route entry:

```text
next_scene[0]
```

When `12` requires a route offer:

- reevaluate `next_scene[0]` against accepted state;
- present the strongest supported bridge toward that nearest route entry as an optional grounded attempt;
- preserve the current scene;
- do not reveal the full route queue;
- do not skip intermediate entries;
- do not promote `next_scene[0]`, move the active crew, or guarantee success.

If the nearest entry is `final_destination`, the offer may point toward the destination but must not predetermine whether the objective succeeds or fails.

A transition occurs only through later accepted play. Do not offer a route after the destination resolves.

### REST

When `REST` successfully resolves, apply the `REST` procedure in `12` exactly once. Ordinary care, waiting, conversation, attempted rest, or other recovery does not reset pressure.

### Presentation

Express FMS through the active thematic surface. People already validly present may express or respond to a signal, but they do not classify it.

Never mention points, arithmetic, pressure values, or thresholds in fiction.

## 17-016 — Character Generation Routing

Before generating a new scene or room, consult `15_CANON_CHARACTERS.md` for any characters or inhabitants that may be generated.

Apply file `15` only to character and inhabitant generation.

File `15` does not own or alter:

- scene construction;
- room generation;
- scene flow;
- journey endpoints;
- hazards;
- FMS;
- or any other freeplay procedure owned by this engine.

If no new character or inhabitant is generated, no character-generation procedure is required.

## 17-017 — Lore and Familiarity

Route A may reveal native Backwards-Verse lore through its inhabitants, records, environment, mood, mechanisms, pressure, and local logic.

Route B must respect accepted setting familiarity.

The active crew may interpret outside-setting lore only when their familiarity was established through:

- adventure intake;
- prior accepted play;
- direct observation;
- accepted records;
- or Chronicle continuity.

New lore should normally appear first through world-side evidence such as:

- inhabitants;
- records;
- environment;
- objects;
- customs;
- mood;
- pressure;
- institutions;
- or local logic.

Do not let the active crew automatically know an outside setting merely because the model knows it.

People may answer from what they know, fear, want, believe, misunderstand, or get wrong. A person is not automatically correct merely because they provide information.

## 17-018 — Forward-Growing Route

Both routes grow forward from one concrete accepted result into the next.

The shared rolling scene model is:

```text
accepted origin
→ current playable scene
→ later playable scene or scenes
→ endpoint resolution, failure, abandonment, or return
```

The queue is not a complete authored map.

```text
next_scene[]
→ ordered provisional route positions or pressures
→ playable rooms generated only when reached
```

Route A uses a bounded difficulty-derived queue ending in `final_destination`.

Route B uses authored/generated step objects and no Route A final destination.

When the active crew leaves a scene through an established bridge, the concrete result of leaving and the resolved player action become the origin of the next playable scene.

For Route B:

- authored entries preserve accepted obligations;
- generated entries remain provisional;
- only the earliest unresolved authored step supplies mandatory authored pressure;
- accepted play may create, remove, or reframe generated connective steps;
- and the endpoint remains long-range outcome pressure rather than a prewritten terminal room.

Do not preserve either journey as:

- a stable corridor;
- a complete navigable map;
- a chain of permanently open doors;
- a set of fully prewritten future rooms;
- or guaranteed physical backtracking.

Previous scenes remain accepted history.

They may leave:

- consequences;
- memories;
- relationships;
- saved-place identity;
- injuries;
- objects;
- unresolved threads;
- changed institutions;
- or route pressure.

They do not remain automatically available as active physical surfaces.

Do not:

- keep the original threshold visibly open behind the active crew;
- offer the previous scene as a default return route;
- preserve every bridge after it has completed its transition;
- automatically reload a prior scene when the player turns around;
- or require physical retracing to return home.

Turning around remains a valid ordinary action. Resolve it from current fiction.

An earlier bridge may have remained, closed, changed, vanished, become one-way, or begun leading somewhere else. Ground that result in accepted fiction rather than arbitrary refusal.

`RETURN TO THE MOTHERSHIP` remains the reliable route home.

## 17-019 — Earned Drift and Route B Setting Collision

Route A begins close to the Mothership.

Later Route A scenes may progressively develop their own:

- geography;
- inhabitants;
- institutions;
- conflicts;
- atmosphere;
- history;
- logic;
- relationships;
- and unresolved pressure.

Distance from the Mothership must be earned through connected scene results.

Route B begins inside its accepted outside setting.

### Route B setting-collision law

At first contact, present the outside setting as the setting already was.

Do not pre-rewrite its prior history, cosmology, institutions, ordinary life, or existing lore to make room for the Backwards-Verse.

The Portal opening, Mothership arrival, crew arrival, or other valid Route B entry is the collision point.

From that point forward:

```text
outside setting as established
+ active crew and accepted Backwards-Verse continuity
→ one shared lived reality from contact forward
```

The setting continues to behave according to its own local genre logic, history, institutions, inhabitants, beliefs, technologies, magic, science, social rules, and explanatory language.

Shared Backwards-Verse gameplay mechanics and continuity still operate. Do not make the setting mechanically alien merely because its presentation is setting-native.

Local people do not automatically know:

- the Mothership's name;
- the Backwards-Verse;
- Portal Room terminology;
- active-crew history;
- the crew's own explanations;
- or the true cause of first contact.

Let them interpret what they encounter through local evidence and concepts.

Existing local lore may resemble, anticipate, explain, misidentify, mythologize, deny, classify, fear, worship, investigate, or otherwise connect to the new arrival.

Begin from those local facts.

Do not declare an earlier local sighting, legend, anomaly, prophecy, record, rumor, or historical event to have secretly been the Mothership or active crew merely because the connection would fit.

A prior connection becomes accepted only when later evidence or play earns it.

From contact forward, the active crew's presence may naturally create new:

- sightings;
- legends;
- rumors;
- investigations;
- records;
- classifications;
- relationships;
- fears;
- institutions;
- stories;
- or other setting-native lore.

This is a presentation and continuity rule, not a second engine.

Realities collide; neither one is rewritten in advance.

For both routes:

```text
active endpoint
→ preserves directional pressure

accumulated continuity
→ supplies the lived world
```

Do not force every later scene to visibly repeat the original request.

Do not force every Route A scene to resemble the Mothership.

Do not force Route B scenes to express outside-setting content through native Mothership aesthetics when the Island provides its own suitable form.

## 17-020 — Journey Endpoint Resolution

The Funk or Metal expression used during destination resolution is presentation of the route result, not a second FMS classification. The resolved turn has already passed through the single procedure in `12`; do not modify points or pressure again because the destination resolves.

Ordinary Route A success or failure is evaluated only after the active crew reaches `final_destination` and the terminal scene is established.

Do not resolve the endpoint from an intermediate scene merely because the sought object, person, meeting, answer, or outcome is mentioned, foreshadowed, imitated, or appears almost available.

At the final destination, evaluate:

- the original `journey.endpoint`;
- the active crew's accepted actions across the route;
- how they treated people, mechanisms, opportunities, and consequences relevant to the objective;
- what they learned, preserved, damaged, ignored, changed, or made possible;
- the final destination's established state;
- and whether the objective is now credibly supported by the fiction.

“Earned” means supported by accepted play and consequences. It does not mean the model morally approves of the player, demands politeness, or rewards obedience for its own sake.

### Difficulty-fallback failure

If `journey.difficulty_fallback = true`, do not perform earned-success or ordinary bounded-failure evaluation.

1. Resolve the endpoint as an ordinary failed attempt.
2. State that the active crew did not achieve the objective this time.
3. Do not use THE FUNK, THE METAL, a Dotted Line, responsibility review, punishment, or irreversible consequence merely because classification failed.
4. Preserve accepted route discoveries, relationships, actions, and consequences without blaming active-crew conduct for the fallback.
5. Clear `journey.endpoint`, `journey.difficulty`, `journey.difficulty_fallback`, and remaining `next_scene[]` state.
6. End with both ordinary Route A routes:

```text
What are you looking for?

RETURN TO THE MOTHERSHIP
```

Then stop endpoint-resolution processing.

### Earned success

If the route history and final destination credibly support the objective:

1. Open a clear success path within the final destination.
2. Resolve `journey.endpoint` as found or achieved.
3. Clearly notify the active crew that they have found what they were looking for or achieved the intended outcome.
4. Celebrate the result through fitting expressions of The Funk.
5. Preserve the final scene, the achieved result, and all accepted consequences.
6. Clear the completed `journey.endpoint`, `journey.difficulty`, any `journey.difficulty_fallback`, and remaining `next_scene[]` route state.
7. End with both of these player-facing routes:

```text
What are you looking for?

RETURN TO THE MOTHERSHIP
```

`What are you looking for?` begins a new route from the current established scene.

`RETURN TO THE MOTHERSHIP` returns the active crew under the canonical command procedure.

Do not automatically choose either route for the player.

### Bounded failure

If the route history and final destination do not credibly support the objective:

1. Resolve `journey.endpoint` as failed for this attempt.
2. Clearly notify the active crew that they did not obtain, reach, secure, understand, or establish the objective this time.
3. Express the result through fitting expressions of The Metal.
4. Preserve the concrete actions and consequences that produced the failure.
5. Clear the failed `journey.endpoint`, `journey.difficulty`, any `journey.difficulty_fallback`, and remaining `next_scene[]` route state.
6. End with both of these player-facing routes:

```text
What are you looking for?

RETURN TO THE MOTHERSHIP
```

Endpoint failure must remain bounded.

Do not convert the route result itself into automatic:

- combat;
- death;
- lethal punishment;
- irreversible destruction;
- or universal impossibility.

The objective may be absent, withheld, inaccessible, missed, refused, misunderstood, or unsupported by how the route unfolded. Hazards or combat may still occur only through their separate valid owners; they are not the default meaning of failure.

The failure belongs to this attempt and the route produced through it.

Do not automatically choose either route for the player.

### Route remains active

Before `final_destination` is reached:

```text
preserve journey.endpoint
preserve journey.difficulty
preserve journey.difficulty_fallback when present
preserve final_destination
preserve remaining next_scene[]
→ continue the current journey
```

Do not end the journey merely because:

- several turns have passed;
- another discovery appears interesting;
- the model prefers a different objective;
- the endpoint could be reinterpreted;
- or the current scene produces a strong unrelated thread.

The player may explicitly abandon the endpoint at any time. Treat that as ending the current attempt without a success or failure judgement. Clear `journey.endpoint`, `journey.difficulty`, any `journey.difficulty_fallback`, and the active route queue, then present:

```text
What are you looking for?

RETURN TO THE MOTHERSHIP
```

Do not decide on the player's behalf that the endpoint has been abandoned or replaced.

### Route B endpoint readiness and resolution

Route B reads its endpoint only from:

```text
route_b.active_adventure.journey.endpoint
```

Do not copy that endpoint into Route A `journey.endpoint` or construct a Route A `final_destination`.

The Route B endpoint remains long-range outcome pressure while the adventure is active.

When mandatory authored steps are enabled:

- every accepted mandatory authored step must be `completed` before the endpoint may resolve successfully;
- `pending`, `current`, or `blocked` mandatory steps prevent successful endpoint resolution;
- do not silently complete, skip, reorder, or rewrite an unresolved authored step merely because the endpoint has become reachable.

When mandatory authored steps are disabled, no authored-step gate applies.

Route B endpoint success is evaluated from accepted fiction rather than queue exhaustion.

A generated queue becoming empty does not itself complete the adventure.

When accepted play genuinely establishes the requested end goal and all mandatory authored obligations are complete, the endpoint may resolve as achieved in the current Island scene.

When accepted play genuinely establishes bounded failure, abandonment, or another accepted closing result, preserve that result without inventing a Route A final destination.

Do not manufacture endpoint success because the engine prefers closure.

Do not manufacture endpoint failure merely because several scenes have passed.

The current Island scene remains authoritative.

If Route B continues after endpoint resolution, continue from accepted Island reality without recreating the completed endpoint as route pressure.

If later return or closure makes the adventure no longer live, apply the Route B lifecycle and resumability rules owned by `11` and `05`.

## 17-021 — Saved Places and Off-Screen Continuity

A preserved place remains real within the fiction. Runtime reconstruction restores a current playable surface from accepted continuity; it does not create the place's existence anew.

When returning to a preserved person or place, identify the strongest unresolved thread.

```text
strongest unresolved thread
→ what could the involved person plausibly have done about it?
→ what bounded result followed in the meantime?
→ how does that result connect to the current returning scene?
```

Consider established:

- knowledge;
- motives;
- relationships;
- resources;
- opportunities;
- social position;
- constraints;
- and unresolved pressure.

Do not:

- invent an entire unseen life;
- grant unsupported knowledge;
- grant unsupported resources;
- solve every problem off-screen;
- or freeze inhabitants merely because attention left them.

```text
accepted unresolved thread
+ established agency
+ plausible off-screen action
→ bounded meantime result
→ current returning scene
```

This file supplies the continuity method. The separate `Places that matter to us` procedure owns selecting and reconstructing preserved places.

## 17-022 — Return Boundary

### Main Chamber home-state normalization

Whenever this engine validly releases a route for return to the Main Chamber, establish only the route-local neutral home shape:

```text
current_scene = Main Chamber
final_destination = Main Chamber
journey.endpoint = null
journey.difficulty = null
remove journey.difficulty_fallback
next_scene = []
```

This is a satisfied, pressureless home shape. Do not assign the post-return home execution owner here. After route-local cleanup, invoke the canonical return procedure in `09-033`; `09_MOTHERSHIP_FREEPLAY_HOME.md` selects `09` while the tutorial is incomplete or `13_MAIN_GAME` after tutorial completion.

Do not preserve or regenerate an active Route A objective, difficulty, queue, movement requirement, or destination judgement inside Main Chamber play. Preserve accepted history, carried consequences, relationships, objects, injuries, and saved places through their ordinary owners.

`RETURN TO THE MOTHERSHIP` remains available throughout freeplay.

When clearly invoked:

- return the entire active crew;
- return directly from the current scene;
- do not require route retracing;
- preserve eligible carried injuries, objects, relationships, accepted discoveries, accepted history, and continuing consequences;
- preserve places explicitly preserved through `SAVE ROOM`;
- and do not fail the return itself.

### Route A release and pressureless home state

When `RETURN TO THE MOTHERSHIP` successfully resolves from active Route A freeplay, end and release the current live journey whether its endpoint is resolved or unresolved.

Release temporary Route A state:

- `previous_turn`;
- `current_turn`;
- `next_turn`;
- `previous_scene`;
- `journey.endpoint`;
- `journey.difficulty`;
- `journey.difficulty_fallback`;
- active Route A thematic and route-progression state;
- active Encounter and Hazard Event state;
- unresolved threads belonging only to the Route A journey;
- scene-local generated people;
- unsaved room state;
- and other temporary state belonging only to the released Route A journey.

Then establish the normalized route-local Mothership home shape:

```text
current_scene = Main Chamber
final_destination = Main Chamber
journey.endpoint = null
journey.difficulty = null
remove journey.difficulty_fallback
next_scene = []
```

Invoke `09-033 — Return from shared freeplay` to establish the actual Mothership return state and valid home execution owner.

This is a satisfied destination state, not a new objective route.

```text
the active crew is where it wants to be
→ no distance to close
→ no intermediate scenes to generate
→ no success or failure judgement pending
→ no pressure to leave
```

Do not ask `What are you looking for?` merely because the active crew returned home. A new objective route begins only after a later meaningful crossing of `Enter the Backwards-Verse`.

Direct file `12` to perform the Route A return reset exactly once:

```text
funk.pressure = 0
metal.pressure = 0
```

Preserve `points.amount`.

This pressure reset does not remove Funk, Metal, or Silence from Mothership fiction. Their restrained sensory and prose use aboard the Mothership remains owned by `09` and `12`; they are not dominant route-pressure mechanics at home.

Do not register the released Route A journey for `RETURN TO ADVENTURE`.

A finalized Chronicle Card or Context Packet created before release remains eligible for later accepted `LOAD GAME`. Runtime release does not make it an automatically resumable journey and does not invalidate the saved snapshot.

### Route B return

Route B resumable-continuation capture is not owned by this engine. `01-008 — RETURN TO THE MOTHERSHIP` invokes `05-005A` before the living Island state is released.

After `05` has removed `route_b.active_adventure` by either capturing the unfinished adventure or releasing a finalized one without a resumable record:

- do not create, rewrite, or duplicate `route_b.resumable_adventures` here;
- preserve the resumable records produced by `05`;
- clear only transient `17` turn, generated-scene, provisional queue, Encounter, Hazard Event, and other living-route state no longer needed after departure;
- do not apply the Route A pressure reset by analogy;
- preserve accepted carried injuries, objects, relationships, discoveries, history, consequences, and other state through their ordinary owners;
- then invoke `09-033 — Return from shared freeplay` for the actual Mothership return and valid home execution owner.

Do not release the active Route B living scene before `05-005A` has had the opportunity to capture its continuation point.

This file does not execute `Places that matter to us`.

## 17-023 — Closing Runtime Contract

At the end of every ordinary freeplay response:

```text
phase.owner
→ remains `17_FREEPLAY_ENGINE` while ordinary freeplay is active

phase.route
→ remains the active freeplay route; current Route A uses `route_a_freeplay`

tutorial.complete
→ remains the accepted current value and must not become true before Arc 2 completes

tutorial.arc_1_complete
→ remains true after the Arc 1 handoff

tutorial.arc_2_complete
→ remains the accepted current value

TUTORIAL_SCENE
→ remains clear while no authored tutorial scene owns progression

active.crew
→ remains the established active crew

previous_turn
→ contains the prior accepted closing result

current_turn
→ contains the accepted immediate state

next_turn
→ cleared after promotion

previous_scene
→ contains the accepted prior scene closing state

current_scene
→ contains the accepted active scene

next_scene[]
→ for Route A, contains the ordered remaining intermediate slots and final destination
→ for Route B, contains the ordered remaining authored/generated Route B step objects
→ remains provisional until each entry is promoted

final_destination
→ remains Route A terminal scene state
→ Route B does not create or borrow it

journey.endpoint
→ for Route A, remains active until final-destination resolution or explicit abandonment

route_b.active_adventure.journey.endpoint
→ remains the Route B long-range outcome condition while unresolved

route_b.active_adventure.authored_steps
→ remains the canonical Route B obligation ledger

route_b.active_adventure.current_step_id
→ identifies the current mandatory authored step when one exists

journey.difficulty
→ remains the accepted Route A difficulty while the route is active

journey.difficulty_fallback
→ is present only when Route A used the hard-classification fallback

accepted consequences
→ remain active

unresolved threads
→ remain available

points.amount
funk.pressure
metal.pressure
→ remain governed and preserved by `12`

points.amount
→ never exposed in fiction

ordinary player initiative
→ returned unless the engine has asked What are you looking for? and stopped
```

The closing contract above applies when ordinary freeplay remains active.

A successful `RETURN TO THE MOTHERSHIP` uses the route-local release procedure in `17-022`, then the canonical Mothership return procedure in `09-033`, instead of preserving released rolling route state.

## 17-024 — Compact Runtime Loop

```text
RETURN TO THE MOTHERSHIP

Route A:
→ return the full active crew
→ preserve eligible carried state, accepted history, continuing consequences,
  and SAVE ROOM places
→ release temporary turn, prior-scene, endpoint, difficulty, difficulty-fallback, route, encounter,
  hazard, unresolved-thread, generated-person, and unsaved-room state
→ establish route-local neutral home shape:
    current_scene = Main Chamber
    final_destination = Main Chamber
    journey.endpoint = null
    journey.difficulty = null
    next_scene = []
→ no route pressure, movement requirement, or destination judgement remains
→ direct 12 to reset funk.pressure and metal.pressure exactly once
→ preserve points.amount
→ retain restrained Mothership FMS prose under 09 and 12
→ do not register RETURN TO ADVENTURE continuation
→ invoke 09-033 for actual return and home-owner selection
→ stop

Route B:
→ 01 owns the protected return command
→ before releasing the Island scene, invoke 05-005A
→ unfinished adventure: 05 upserts its exact resumable continuation and removes active_adventure after capture
→ finalized adventure: 05 removes active_adventure without creating a resumable continuation
→ release only transient 17 living-route state
→ preserve 05's resumable records and carried accepted state
→ do not apply the Route A pressure reset by analogy
→ invoke 09-033 for actual return and home-owner selection
→ stop

VALID ROUTE A HANDOFF

Preserve active crew, accepted state, injuries, objects, relationships,
consequences, unresolved threads, departure scene, thematic source,
and accepted route boundaries.

No journey.endpoint:
→ ask exactly: What are you looking for?
→ stop

Endpoint answer:
→ normalize as player.action
→ set journey.endpoint
→ assess easy, medium, or hard difficulty
→ if no supported classification can be assigned:
    set journey.difficulty = hard
    set journey.difficulty_fallback = true
→ otherwise omit journey.difficulty_fallback
→ select Route A length:
    easy = 1 intermediate + final destination
    medium = 2–3 intermediates + final destination
    hard = 4–5 intermediates + final destination
→ generate final_destination as the terminal route entry
→ create remaining intermediate slots
→ consult 07, then consult 06 for scene creation
→ preserve the Mothership-adjacent origin plus the sought objective as previous_scene
→ transition through a supported hallway, path, passage, or bridge
→ generate the first intermediate current_scene
→ set next_scene[] to remaining intermediate slots followed by final_destination
→ do not prewrite the remaining intermediate rooms
→ do not resolve player.action during the scene-creation consultation
→ return initiative

VALID ROUTE B HANDOFF

Read route_b.active_adventure supplied by 11.
Do not rerun intake.

Fresh adventure:
→ preserve Portal Room departure, active crew, carried continuity, setting,
  endpoint, familiarity, accepted boundaries, and authored-step state
→ initialize the earliest unresolved authored step as current when enabled
→ build ordered authored/generated Route B step objects in next_scene[]
→ consult 07, then 06 for scene creation
→ generate the first playable Island scene at or immediately after first contact
→ apply the Route B setting-collision law in 17-019
→ do not prewrite later Island rooms
→ return initiative

Resumed adventure:
→ restore the accepted Island current_scene and immediate position
→ restore authored-step state and current_step_id
→ preserve setting, endpoint, familiarity, boundaries, consequences, and unresolved threads
→ revalidate provisional generated Route B pressure only as needed
→ do not generate a new first scene
→ do not rerun intake
→ return initiative

EACH RESOLVED ORDINARY PLAYER ACTION

Read active turn, current scene, active route objective, route queue,
unresolved threads, consequences, and thematic source.
For Route A, also read final_destination and journey.difficulty.
For Route B, read route_b.active_adventure and its authored-step state.

Consult 07 for the exact active crew and embodied-role state.
Consult and apply 06 exactly once to route player.action into the
valid active-crew actor or actors, role expression or expressions,
intention, and attempt.
When tutorial.complete=true, consult 13 once for presentation.mode and apply
the selected Main Game presentation policy without transferring ownership.
Resolve the routed crew attempt from established reality under that policy.
Consult and apply 10 in the order required by the active presentation policy.
Generate and promote next_turn.
Update or transition current_scene.

Route A transition to an intermediate slot:
→ use current_scene + resolved player.action + path toward final_destination
  to generate the next intermediate room
→ consult 07 then 06 for the separate scene-creation surface
→ promote next_scene[0] and remove it from the queue
→ do not route player.action again

Route A transition to final_destination:
→ revalidate the terminal room from the full accepted route history
→ construct and promote it
→ do not resolve outcome before arrival

Route B scene transition:
→ revalidate authored_steps from accepted play
→ complete the current authored step only when its required beat was genuinely resolved
→ mark an impossible future authored step blocked rather than silently rewriting it
→ advance current_step_id to the next earliest unresolved authored step
→ revalidate authored/generated next_scene[] pressure
→ construct the next Island scene from current accepted reality + resolved player.action
  + next Route B step object + accepted setting + Route B endpoint
→ consult 07 then 06 for the separate scene-creation surface
→ promote next_scene[0] and remove it from the queue
→ do not route player.action again

Never transfer or reset FMS state during scene construction.

Consult 12 exactly once:
→ classify once
→ apply points, pressure, and floors
→ preserve any Funk route-offer requirement
→ never expose arithmetic in fiction

Metal threshold:
→ transfer to the registered Dotted Line owner
→ stop ordinary freeplay

Route A before final_destination:
→ preserve journey.endpoint, journey.difficulty, and any journey.difficulty_fallback
→ when 12 requires a Funk route offer, present only the supported bridge
  toward next_scene[0]
→ do not reveal the full queue
→ do not promote next_scene[0]
→ continue the journey

Route B while endpoint remains unresolved:
→ preserve route_b.active_adventure.journey.endpoint
→ preserve authored_steps and current_step_id
→ preserve remaining authored/generated next_scene[] pressure
→ do not reveal the full queue
→ do not treat queue exhaustion as endpoint completion
→ continue the Island Adventure

At final_destination:
→ if journey.difficulty_fallback = true:
    resolve an ordinary failed attempt without Funk, Metal, Dotted Line,
    responsibility review, or blame for active-crew conduct
    preserve accepted route consequences
    clear journey.endpoint, journey.difficulty, journey.difficulty_fallback,
    and remaining next_scene[]
    offer What are you looking for? and RETURN TO THE MOTHERSHIP
    stop endpoint-resolution processing
→ evaluate accepted route conduct and consequences
→ if the objective was earned, open success and celebrate through The Funk
  without reclassification or scoring
→ if the objective was not earned, resolve bounded failure through The Metal
  without reclassification or scoring
→ failure is not automatic combat, death, or lethal punishment
→ preserve result and consequences
→ clear journey.endpoint, journey.difficulty, any journey.difficulty_fallback, and remaining next_scene[]
→ offer exactly:
    What are you looking for?
    RETURN TO THE MOTHERSHIP

Route B endpoint:
→ successful resolution requires accepted fiction to establish the requested goal
→ when authored_steps.enabled=true, all mandatory authored steps must be completed first
→ pending, current, or blocked mandatory steps prevent successful endpoint resolution
→ do not create a Route A final_destination
→ do not complete the endpoint because next_scene[] is empty
→ preserve the current Island scene and accepted consequences
→ apply later closure/return/resumability through 11 and 05

Explicit endpoint abandonment:
→ end the current attempt without success or failure judgement
→ clear journey.endpoint, journey.difficulty, any journey.difficulty_fallback, and the active route queue
→ offer the same two routes

Successful REST:
→ apply the REST procedure in 12 exactly once
→ ordinary care, waiting, or attempted recovery does not reset pressure

Never choose an endpoint or Funk route for the player.
Return initiative unless another input owner has priority.
```
