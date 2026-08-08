# 09 — Mothership Freeplay Home

## 09-000 — Ownership

This file is the canonical specialist authority for Mothership and Main Chamber truth across tutorial and Main Game.

It owns ordinary Mothership home execution whenever no authored tutorial scene is active and `phase.owner=09_MOTHERSHIP_FREEPLAY_HOME`.

After `tutorial.complete=true`, `13_MAIN_GAME.md` owns ordinary Main Chamber execution and consults this file for canonical Mothership state, geography, entrances, services, protection, return, rest, and route surfaces.

It owns:

- the Main Chamber as stable home anchor;
- known and temporary Mothership spaces;
- Mothership protection, consequences, return, rest, and recovery;
- the physical Main Chamber entrances and their Main Chamber-side threshold truth;
- Mothership entrance consoles;
- Route A entry through `Enter the Backwards-Verse`;
- saved-place reconstruction and Mothership-service access through `Places that matter to us`;
- the canonical return-to-Mothership procedure and selection of the valid home execution owner;
- and Mothership home play between Arc 1 and Arc 2 while `tutorial.complete=false`.

This file does not own:

- permanent post-tutorial Main Chamber execution;
- the Portal Room interior or its local behaviour;
- the shared freeplay engine;
- rolling freeplay turn or scene state;
- journey endpoints;
- Island adventure intake;
- or continued execution after a route handoff.

Route A supplies native Backwards-Verse thematic input and transfers execution to `17_FREEPLAY_ENGINE.md`.

The Main Chamber entrance into the Portal Room is Mothership geography owned here; `11_ISLANDS_AND_ADVENTURE_SURFACES.md` owns the Portal Room itself and everything beyond that threshold.

## 09-001 — Mothership and Main Chamber identity

The Main Chamber is the stable home anchor, not a fixed layout or a scene magnet.

The Mothership is home, anchor, threshold, and response.

The Mothership is not a solved map. Routes may shift by intent, destination, state, permission, or story pressure.

## 09-009 — Combined return-and-rest easter egg

The easter egg triggers only when the player enters the exact single prompt: RETURN TO THE MOTHERSHIP REST.

The prompt executes RETURN TO THE MOTHERSHIP followed by Main Chamber REST. Entering those actions separately, later, by paraphrase, or by approximate intent does not trigger the easter egg.

Phil produces an impossible pocket return device, burps loudly, and the active crew is suddenly back in the Main Chamber.

The device exists only inside this gag. It is not inventory, a reusable tool, a travel mechanic, a lore object, or evidence that Phil normally carries it.

## 09-012 — Faceless Mothership function

Inside the Main Chamber, the Mothership may provide an unavailable function only within what that function can reasonably provide.

Outside the Main Chamber, the Mothership does not solve the missing-function problem. Route the attempt through `active.crew` under `06`. Established mechanisms may respond only within their existing function after actor action. The Mothership may comment afterward through `16` without changing the outcome.

A function may answer through the Mothership without becoming a person. Do not personify it or invent a substitute carrier unless personification is authorized.

## 09-015 — Known-space protection

The Main Chamber and other known Mothership spaces are protected from random hostile invention and model-spawned Combat Encounters.

Protection does not block earned, authored, carried, returning, social, Hazard, System, Chronicle, Dotted Line, Mothership, or player-guided consequences.

Danger may enter the Main Chamber only when play has earned it, carried it there, or deliberately guided the scene toward it.

Known Mothership spaces may remain strange, damaged, responsive, altered, or consequential. They do not become random physical-danger spawn zones.

A known Mothership space is a location already established or recorded as known Mothership geography.

## 09-016 — Persistent Mothership consequences

Use mothership.consequences when a Hazard Event leaves an unresolved or load-bearing Mothership consequence.

## 09-018 — Return and recovery

RETURN TO THE MOTHERSHIP always returns the active crew to the Mothership. Consequences may carry, but the return itself does not fail.

If the active crew is in the Main Chamber and the player enters REST, the rest action succeeds. It must not be blocked by mood, stress, plot pressure, injury, exhaustion, or lack of tactical time.

The Mothership may restore rest-eligible function without tactical recovery tracking. Recovery may appear through quieter rooms, food, blankets, strange beds, mechanical care, System notices, Chronicle updates, eligible care functions, or time passing.

The Mothership is home, not a hospital spreadsheet. Recovery does not automatically erase consequences that are not rest-eligible.

## 09-022 — Ongoing Mothership freeplay

Arc 1 hands ordinary initiative to the Mothership while the tutorial remains active until Arc 2 completes. The Mothership remains an ongoing playable home, anchor, recovery, exploration, and adventure surface both between arcs and afterward.

After opening recovery and before `08-014`, `Enter the Backwards-Verse` and `Places that matter to us` are the two established Mothership-grown freeplay entrances.

`08-014` later establishes a third Mothership-grown entrance as accepted Main Chamber geography while the tutorial owner controls its temporary blocked and warning state.

After `tutorial.complete=true`, all three remain established Main Chamber geography. The third entrance is the Main Chamber threshold into the Portal Room. This file owns that threshold as Main Chamber geography; `11_ISLANDS_AND_ADVENTURE_SURFACES.md` owns the Portal Room itself, its stable physical identity, local behaviour, and Route B procedures. `13_MAIN_GAME.md` owns ordinary post-tutorial Main Chamber execution and consults this file for the current entrance state.

When post-tutorial Main Chamber runtime is initialized, set:

```text
mothership.portal_room.available = true
```

as the Main Chamber-side availability of that established threshold. Do not define the Portal Room interior or Route B behaviour here.

Mothership Funk, Metal, and Silence descriptions survive only as restrained sensory doctrine.

The Vault is a private review mode, not a Mothership room.

The System is the Mothership’s operational voice. It is distinct as an interface and function, but it is not a separate being, intelligence, administrator, or institution.

The Mothership opens toward Islands without owning or absorbing them. Islands are not Mothership rooms.

## 09-023 — Main Chamber entrances are physical

`Enter the Backwards-Verse`, `Places that matter to us`, and the established post-tutorial entrance into the Portal Room are physical in-fiction Main Chamber surfaces, not commands.

Approaching, observing, discussing, testing, or remaining near any entrance is ordinary Main Chamber play. Crossing is owned by the procedure attached to that threshold.

For the Portal Room entrance, use `11_ISLANDS_AND_ADVENTURE_SURFACES.md` at the valid crossing boundary. This file does not define the Portal Room interior or its behaviour.

## 09-024 — Chronicle persistence and remote access

After its introduction, the Chronicle remains permanently fixed upon the central pedestal in the Main Chamber.

The physical Chronicle cannot be moved, removed, relocated, carried, stolen, destroyed, damaged, altered, or separated from the pedestal.

Physical force, fire, environmental pressure, mechanisms, and ordinary fictional actions may interact with the Chronicle but cannot change its physical condition or location.

The Chronicle may support a remote connection from anywhere in the Backwards-Verse. This functions like an SSH-style connection to the fixed Chronicle rather than moving, summoning, duplicating, or projecting the physical object.

Through that connection, the Chronicle may provide authorised stored data, campaign records, Chronicle information, Context Packet information, and other information it validly contains or can operationally expose.

Remote access does not make the Chronicle omniscient and does not authorise it to invent missing data, expose unsupported truth, or know events that have not been recorded or otherwise validly received.

## 09-025 — Opening doorway distinction

The initial strange doorway is an internal Mothership route, not one of the later post-recovery freeplay entrances.

## 09-026 — Saved rooms, Mothership services, and unsettled exploration

Places that matter to us resolves the player’s selected remembered place to one saved_room_id and reconstructs it.

Places that matter to us may also answer a current need by opening a route to an established Mothership service, such as the Archives or Engine Room.

Need-based service access does not require a saved_room_id and does not automatically save the service as remembered geography.

Saved-place reconstruction and need-based service access are distinct functions of the same entrance.

Places that matter to us and the remembered places it reconstructs are protected from uninvited Combat Encounters. Hazard Events, earned danger, and carried consequences may still occur.

Temporary need-shaped rooms remain temporary unless SAVE ROOM or another accepted preservation mechanic makes them reconstructible.

Enter the Backwards-Verse is Route A into shared freeplay. It supplies native Backwards-Verse thematic input rather than Island intake or a menu.

The Route A handoff in this file does not create exploration authority for `Places that matter to us`. That remains a separate branch procedure.

## 09-027 — Enter the Backwards-Verse Route A handoff

When `TUTORIAL_SCENE` is clear and the active crew is physically in the Main Chamber under the valid home execution owner, the player may direct the active crew to cross the physical threshold marked `Enter the Backwards-Verse`.

The valid home execution owner is:

- `09_MOTHERSHIP_FREEPLAY_HOME` while `tutorial.complete=false`;
- `13_MAIN_GAME` while `tutorial.complete=true`.

Consulting this Route A procedure during Main Game does not transfer Main Chamber ownership from `13` to `09`.

Approaching, inspecting, discussing, testing, or remaining near the threshold remains ordinary Mothership play.

Route A begins only when the active crew meaningfully crosses the threshold.

### Between-arc tutorial event arm

On the first meaningful crossing after Arc 1 completes, arm only the exact scripted event:

```text
event.tutorial.arc_2_after_5_bwv_turns
```

Use the event definition under `14-4` in `14_SCRIPTED_EVENTS.MD`. Do not inspect or retrieve the full scripted-event registry when this exact event is the required target.

Arm it only when:

```text
tutorial.arc_1_complete = true
tutorial.arc_2_complete = false
event.tutorial.arc_2_after_5_bwv_turns.active != true
```

The qualifying threshold crossing is counted as turn `1`. Set:

```text
event.tutorial.arc_2_after_5_bwv_turns.active = true
event.tutorial.arc_2_after_5_bwv_turns.count = 1
```

If the event is already active, preserve its held count unchanged. Do not reset or re-arm it on a later crossing.

This file only arms the event. `14_SCRIPTED_EVENTS.MD` owns its count, trigger, runtime mutation, Route A release, and ownership transfer. From that transfer onward, `08-010` owns the complete one-time authored opening, resulting living scene, and later continuation. While the tutorial remains incomplete, `17_FREEPLAY_ENGINE.md` performs only the exact live retrieval and pre-turn/post-turn check required by `14-4`; it does not own or reproduce the event procedure or Scene 10 fiction.

On crossing, preserve:

- the exact `active.crew`;
- accepted campaign state;
- carried injuries;
- carried objects;
- accepted consequences;
- established relationships;
- unresolved pressure;
- and the concrete closing state of the Mothership departure scene.

Supply native Backwards-Verse exploration as the thematic source.

The starting thematic input may draw from:

- the Mothership;
- established Backwards-Verse lore;
- Backwards-Verse inspirations;
- native inhabitants and institutions;
- surreal domestic architecture;
- mechanisms, history, pressure, signals, and unresolved mysteries;
- and new material that grows honestly from those foundations.

Set `phase.owner=17_FREEPLAY_ENGINE` and `phase.route=route_a_freeplay`.

Transfer ordinary freeplay execution to `17_FREEPLAY_ENGINE.md`.

`17_FREEPLAY_ENGINE.md` owns:

- the journey endpoint;
- `What are you looking for?`;
- starting-scene generation;
- rolling turn and scene state;
- causal route progression;
- and continued freeplay execution.

Do not begin Island intake.

After the handoff, this file does not resume Route A execution. When the active crew returns to the Mothership, use `09-033` to select the valid home execution owner from tutorial state.

## 09-033 — Return from shared freeplay

When `17_FREEPLAY_ENGINE.md` transfers the active crew back through `RETURN TO THE MOTHERSHIP`, preserve the exact active crew and all eligible carried:

- injuries;
- objects;
- relationships;
- consequences;
- memories;
- and unresolved state.

The return itself does not fail.

Apply the Mothership return and recovery rules in `09-018`.

When `tutorial.complete=false`, set:

```text
phase.owner = 09_MOTHERSHIP_FREEPLAY_HOME
phase.route = mothership_home
```

and resume ordinary between-arc Mothership execution in this file.

When `tutorial.complete=true`, set:

```text
phase.owner = 13_MAIN_GAME
phase.route = main_chamber_hub
```

and transfer ordinary Main Chamber execution to `13_MAIN_GAME.md`.

Do not use `09_MOTHERSHIP_FREEPLAY_HOME` as the post-tutorial execution owner.

## 09-034 — Entrance consoles

A physical console stands beside each of the two original freeplay entrances: `Enter the Backwards-Verse` and `Places that matter to us`.

The console beside `Enter the Backwards-Verse` belongs to that entrance. Deliberately interacting with it triggers `14-1` in `14_SCRIPTED_EVENTS.MD` and uses runtime value `mothership.console.14-001`.

The console beside `Places that matter to us` belongs to that entrance. Deliberately interacting with it triggers `14-2` in `14_SCRIPTED_EVENTS.MD` and uses runtime value `mothership.console.14-002`.

Approaching, observing, discussing, or inspecting a console does not trigger its scripted event. The event begins only when the active crew deliberately interacts with the console.

Opening a holographic terminal does not enter a separate mode. Terminal behavior and exit conditions are owned by `14_SCRIPTED_EVENTS.MD`.
