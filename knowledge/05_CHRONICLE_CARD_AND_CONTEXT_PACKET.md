# 05 — Chronicle Card and Context Packet

## 05-000 — Ownership

This file owns the reviewed continuation artifact:

- the human-readable Chronicle Card;
- the structured Context Packet;
- canonical continuation field names;
- minimum packet completeness;
- draft validation;
- accepted packet authority;
- and restoration boundaries.

This file records accepted runtime state. It does not create missing runtime values, perform commands, resolve fiction, authorize personification, decide responsibility, execute rollback, or invent Island state.

`01_SPECIAL_ACTIONS.md` owns creation and load commands. `04_PLAY_MODES_VAULT_DOTTED_LINE.md` owns draft acceptance and the Load Line. Runtime specialists own the values that this file preserves.

## 05-012 — Chronicle Card and Context Packet Roles

The Context Packet is the complete reviewed continuation payload.

It contains both:

- the accepted story: current position, how the campaign reached it, unresolved matters, and the strongest honest continuation point;
- and the structured runtime, scene, route, crew, world, and conditional state required to restore play.

The Chronicle Card is the human-readable presentation of that complete payload.

The Chronicle Card may present the story more naturally and readably. The structured Context Packet must still contain the accepted story inside its own `context_packet` root.

Story appearing only in the Chronicle Card does not satisfy Context Packet completeness.

Neither surface invents, performs, or authorizes campaign history.

## 05-039 — Canonical Context Packet Envelope

Every new Context Packet uses this root:

```yaml
context_packet:
  schema_version: bwv.context_packet.v1
```

Use one `context_packet` object. Do not create competing save blocks, duplicate runtime sections, hidden snapshots, or parallel continuation ledgers.

The minimum current-build structure is:

```yaml
context_packet:
  schema_version: bwv.context_packet.v1

  story:
    current_position: >-
      <readable accepted current campaign position>

    accepted_history:
      - <compact accepted event explaining how the campaign reached this state>

    unresolved_matters:
      - <accepted unresolved fact, question, obligation, or consequence>

    strongest_continuation_point: >-
      <honest playable continuation from the accepted closing state>

  runtime:
    phase.owner: <08_MOTHERSHIP_OPENING_TUTORIAL | 09_MOTHERSHIP_FREEPLAY_HOME | 17_FREEPLAY_ENGINE>
    phase.route: <tutorial_scene | mothership_home | route_a_freeplay>
    tutorial.complete: <true | false>
    tutorial.arc_1_complete: <true | false>
    tutorial.arc_2_complete: <true | false>
    TUTORIAL_SCENE: <08 scene id | null>
    points.amount: <non-negative integer>
    funk.pressure: <non-negative integer>
    metal.pressure: <non-negative integer>
    combat.enabled: <true | false>
    text.mode: <TEXT SHORT | TEXT NORMAL | TEXT LONG>

  scene:
    scene_id: <authored or generated scene id>
    scene_summary: <minimum concrete closing state>
    location: <current living location>
    immediate_position: <minimum playable resume position>

  route_a:
    journey.endpoint: <accepted objective | null>
    journey.difficulty: <easy | medium | hard | null>
    journey.difficulty_fallback: <true | omit when absent>
    current_route_position: <accepted route position | Main Chamber | null>
    final_destination: <provisional terminal destination | Main Chamber | null>
    next_scene: []
    endpoint_relevant_conduct_and_consequences: []

  active_crew:
    members:
      - name: <stable accepted name>
        embodied_roles: [<accepted role names>]
        condition: <current condition>
        participation: <active | separated | unavailable>

  personifications:  # conditional; omit when none are accepted
    - name: <stable accepted name>
      embodied_roles: [<accepted canonical roles>]
      originating_function: <accepted originating function>
      mantle: <accepted mantle>
      scope: <accepted bounded scope>
      personality: <minimum accepted identity, voice, and cares>
      presence: <Mothership or current accepted location>
      active_crew_member: <true | false>

  unresolved_threads: []
```

The `story` block is mandatory.

The `personifications` block shown in the envelope is conditional. Include it when at least one accepted personification exists and omit it otherwise, as defined in `05-001A`.

`accepted_history` preserves the accepted causal path required to understand how the campaign reached its current state. It is not replaced by `scene.scene_summary`, `recovered_history`, route consequences, or other operational fields.

The readable Chronicle Card may restate this material, but the Context Packet must remain independently complete.

Add the Mothership block and conditional blocks defined below when their state exists or is load-bearing.

Do not rename canonical runtime keys, flatten them into prose, or create aliases such as `points_amount`, `combat_enabled`, `text_mode`, or `tutorial_complete`.

## 05-040 — Mandatory Runtime Values

Every Context Packet preserves the exact accepted current values of:

```text
phase.owner
phase.route
tutorial.complete
tutorial.arc_1_complete
tutorial.arc_2_complete
TUTORIAL_SCENE
points.amount
funk.pressure
metal.pressure
combat.enabled
text.mode
```

These values are mandatory even when their value is `false`, `0`, or `null`.

Runtime owners initialize and mutate them. Chronicle generation only reads and preserves them.

During draft creation, never initialize, infer, estimate, recalculate, or reconstruct a missing mandatory value from prose, prior turns, remembered actions, commands, Funk, Metal, REST, or apparent phase.

If a mandatory value is missing:

1. keep the living campaign state unchanged;
2. report the missing held value inside The Vault;
3. recover it only from actual accepted runtime state when available;
4. otherwise let the human player review and explicitly choose a replacement value;
5. record an explicitly chosen replacement as a reviewed correction, not as reconstructed history.

This human-review rule remains authoritative for every mandatory field except the following narrow Chronicle-creation fallback:

```text
points.amount
funk.pressure
metal.pressure
```

For only these three fields, when the exact authoritative held value is unavailable during Chronicle draft creation:

1. do not reconstruct, estimate, or recalculate it from prose or remembered play;
2. report inside The Vault that the exact held value is unavailable;
3. set that field to `0` in the pending draft;
4. identify the `0` as an explicit safe mechanical fallback, not as known historical state;
5. do not require the human player to invent a replacement value.

This exception applies only to Chronicle creation. It does not authorize ordinary runtime owners or accepted load to silently initialize missing counters.

Do not declare the draft ready for final acceptance while any other mandatory value remains unresolved.

## 05-041 — Phase and Tutorial Progress

`phase.owner` identifies the file that must reconstruct and continue ordinary execution after accepted load.

Current-pass values are:

```text
08_MOTHERSHIP_OPENING_TUTORIAL
09_MOTHERSHIP_FREEPLAY_HOME
17_FREEPLAY_ENGINE
```

`phase.route` records the matching current route:

```text
tutorial_scene
mothership_home
route_a_freeplay
```

Tutorial progress is independent from whether an authored tutorial scene is currently executing.

Use these exact rules:

- `tutorial.arc_1_complete=true` after Arc 1 closes;
- `tutorial.arc_2_complete=true` only after Arc 2 closes;
- `tutorial.complete=true` only when Arc 2 is complete;
- `TUTORIAL_SCENE` contains an `08` scene ID only while that authored scene owns progression;
- `TUTORIAL_SCENE=null` may coexist with `tutorial.complete=false` between Arc 1 and Arc 2.

At the current Arc 1 handoff, the valid state is:

```yaml
runtime:
  phase.owner: 09_MOTHERSHIP_FREEPLAY_HOME
  phase.route: mothership_home
  tutorial.complete: false
  tutorial.arc_1_complete: true
  tutorial.arc_2_complete: false
  TUTORIAL_SCENE: null
```

Do not infer tutorial completion merely because the Main Chamber, Mothership home play, or Route A freeplay is active.

A packet is inconsistent when:

- `tutorial.arc_2_complete=true` but `tutorial.arc_1_complete=false`;
- `tutorial.arc_2_complete=true` but `tutorial.complete=false`;
- `tutorial.complete=true` while either Arc completion value is false;
- `TUTORIAL_SCENE` is set while `tutorial.complete=true`;
- `TUTORIAL_SCENE` is set while `phase.owner` is not `08_MOTHERSHIP_OPENING_TUTORIAL`;
- or `phase.owner`, `phase.route`, and the living scene contradict one another.

Resolve such inconsistency during Vault review before finalization.

## 05-041A — Conditional Tutorial Event State

While `event.tutorial.arc_2_after_5_bwv_turns` is active, preserve its exact held state when both values are available:

```yaml
runtime:
  event.tutorial.arc_2_after_5_bwv_turns.active: true
  event.tutorial.arc_2_after_5_bwv_turns.count: <exact held integer>
```

This is conditional campaign state, not a mandatory runtime field.

Include both keys only when the event is active and both exact held values are available. If the event is inactive, completed, not yet armed, or either value is unavailable, omit both keys. Their absence does not make the Context Packet incomplete.

Never include only one of the two keys. Do not infer, reconstruct, estimate, recalculate, reset, or apply a fallback value.

On accepted load, restore both values exactly before routing continuation through `phase.owner`. Continue the event from the restored count under `14_SCRIPTED_EVENTS.MD`.

After the event triggers and transfers control to `08-010`, the event is inactive and must be omitted from newly created Context Packets.

## 05-014 — Living Scene and Resume State

Every Context Packet records:

```yaml
scene:
  scene_id: <authored or generated scene id>
  scene_summary: <minimum concrete closing state>
  location: <current living location>
  immediate_position: <minimum playable resume position>
```

`scene_id` identifies the current continuation scene. It may reference an authored scene or a generated play scene.

`scene_summary` records only the concrete closing state required to reconstruct playable continuation without reproducing prior prose.

`location` records where living play is paused. `immediate_position` records the smallest useful current placement, pressure, or affordance needed to return initiative honestly.

When an authored scene matches `scene.scene_id`, use that scene as the governing procedure and apply the recorded summary and accepted campaign state to its current lived variation.

Do not replay completed entry events, triggers, developments, tutorials, terminal introductions, injuries, recoveries, or transitions merely because their authored material exists.

When no authored scene matches, regenerate the current scene from `scene.scene_summary` and accepted packet state.

Do not infer scene identity solely from location, objects, unresolved facts, or Chronicle prose when a recorded `scene.scene_id` is available.

## 05-014B — Vault Pause Exclusion

Chronicle drafting occurs inside The Vault, but The Vault is not the saved scene.

Save the exact living Play Mode scene that The Vault paused.

Do not serialize:

- The Vault as `phase.owner`;
- The Vault as `scene_id` or location;
- elapsed fictional time during Vault review;
- the active crew hearing Vault conversation;
- or the fact that a draft was requested as new fictional history.

On accepted load and later `EXIT VAULT`, restore the living scene, not the review pause.

## 05-014C — Route A Continuation State

Every Context Packet preserves the exact current Route A continuation state in this block:

```yaml
route_a:
  journey.endpoint: <accepted objective | null>
  journey.difficulty: <easy | medium | hard | null>
  journey.difficulty_fallback: <true | omit when absent>
  current_route_position: <accepted route position | Main Chamber | null>
  final_destination: <provisional terminal destination | Main Chamber | null>
  next_scene:
    - <ordered remaining intermediate slot or final-destination entry>
  endpoint_relevant_conduct_and_consequences:
    - <compact accepted route-relevant fact>
```

During active Route A freeplay, preserve the exact values owned by `17_FREEPLAY_ENGINE.md`:

- `journey.endpoint`;
- `journey.difficulty`;
- `journey.difficulty_fallback=true` when the active route used the classification fallback;
- the current route position represented by the living `current_scene`;
- `final_destination`;
- the ordered remaining `next_scene[]` queue;
- and only the compact accepted conduct and consequences needed to judge the objective honestly at the final destination.

`journey.difficulty_fallback` is conditional. Include it only with value `true` while the active Route A journey is governed by the fallback in `17-005`. Omit it for normally classified, completed, failed, abandoned, returned, or otherwise released routes.

`current_route_position` records where the living scene sits in the generated route. It does not duplicate scene prose.

`next_scene` preserves the exact ordered queue, including ungenerated intermediate slots and the final-destination entry. Do not prewrite an intermediate room merely to serialize it. Do not convert a provisional queue entry into accepted history.

`endpoint_relevant_conduct_and_consequences` is a compact continuation aid, not a moral score. Record only accepted actions, treatment, discoveries, damage, preservation, relationships, and consequences that may materially affect destination resolution.

When the living state is pressureless Main Chamber home play, preserve this neutral state instead of any released Route A journey:

```yaml
route_a:
  journey.endpoint: null
  journey.difficulty: null
  current_route_position: Main Chamber
  final_destination: Main Chamber
  next_scene: []
  endpoint_relevant_conduct_and_consequences: []
```

For tutorial or another state with no active Route A journey and no established Main Chamber home state, use `null` for the route position and final destination, preserve an empty queue and history list, omit `journey.difficulty_fallback`, and do not invent Route A state.

Accepted load restores this block exactly. A mid-route packet must resume the same objective, difficulty, conditional fallback flag, route position, remaining queue, terminal destination, and accepted endpoint-relevant history. A Main Chamber packet must not resurrect a Route A journey that was released before the artifact was created.

## 05-001 — Active Crew State

Every Context Packet records the exact current active-crew membership.

Each member records at minimum:

```yaml
- name: <stable accepted name>
  embodied_roles: [<accepted role names>]
  condition: <current condition>
  participation: <active | separated | unavailable>
```

Use exact accepted names and capitalization.

Add current location, separation detail, injury, damaged or blocked function, carried object, function-in-motion, knowledge, relationship, or recovery condition only when load-bearing.

Do not add a resident, guest, local participant, accepted personification, or generated person to `active_crew` unless current `active.crew` actually contains them.

## 05-001A — Accepted Personification State

When at least one accepted personification exists, every Context Packet includes the separate top-level `personifications` collection.

It preserves every accepted personification, including a character who is quietly aboard the Mothership and not currently in `active.crew`.

Each entry records at minimum:

```yaml
- name: <stable accepted name>
  embodied_roles: [<accepted canonical roles>]
  originating_function: <accepted originating function>
  mantle: <accepted mantle>
  scope: <accepted bounded scope>
  personality: <minimum accepted identity, voice, and cares>
  presence: <Mothership or current accepted location>
  active_crew_member: <true | false>
```

Use the accepted V1 proposal values from `06_ROLE_ROUTING_AND_CARRIERS.md`. Do not broaden a role, function, mantle, scope, competence, personality, relationship, or presence during serialization.

`personifications` preserves family continuity. `active_crew.members` continues to represent only current active-crew membership.

The same accepted personification may therefore appear in both collections only when `active_crew_member=true` and current `active.crew` actually contains them.

When no accepted personification exists, omit `personifications`. Do not create an empty placeholder merely to satisfy the schema example.

On load, restore in this order:

```text
accepted personifications and family continuity
→ each personification's presence or reachability
→ current active.crew membership
→ shared-role Best Friends state
```

Loading an inactive personification must not automatically add them to `active.crew`.

## 05-002 — Function in Motion

Function-in-motion may appear when it is required to continue the current attempt, scene, pressure, or recovery state.

Record the active function and its current carrier. Do not use the packet to assign a new carrier or broaden an accepted role.

## 05-003 — Time

Record time only when it has become accepted and load-bearing under `03_PLAY_LOOP_AND_STATE_PROMOTION.md`.

Do not invent a universal calendar or timestamp merely because the artifact is being created.

## 05-004 — Mothership State

When Mothership state exists or is relevant to continuation, use:

```yaml
mothership:
  home_anchor: Main Chamber
  chronicle: {}
  entrances: {}
  saved_rooms: []
  consequences: []
```

Preserve only established state.

The block may include:

- the current home anchor;
- the Chronicle's established status and fixed placement;
- established physical entrances and whether they have been crossed or explored;
- Mothership consequences that remain active;
- known services when needed for continuation;
- and saved rooms.

Do not serialize temporary architecture, an open hologram, a transient need-shaped room, or an unaccepted possibility as permanent Mothership geography.

## 05-038 — Mothership Console State

Once the two Main Chamber entrance consoles exist, every Context Packet preserves these exact runtime values:

```yaml
runtime:
  mothership.console.14-001: <true | false>
  mothership.console.14-002: <true | false>
```

`false` means the corresponding console has not yet completed its introductory scripted event.

`true` means the corresponding console interaction and introductory event are complete.

Load restores the recorded values exactly.

Whether a holographic terminal is currently visible is temporary scene state and is not serialized.

Do not reset either value merely because the Main Chamber, Scene 9, or either entrance is reconstructed.

## 05-033 — Saved-Room State

Saved-room identity remains stable across resave, rename, room changes, return, and Context Packet restoration.

The list belongs to the Mothership's remembered-place storage, but a saved place is not limited to Mothership geography. Preserve any meaningful visited place accepted through `SAVE ROOM` without inventing Island-specific continuation state.

Represent every preserved room inside `mothership.saved_rooms` with at minimum:

```yaml
- saved_room_id: <stable unique id>
  display_name: <current player-facing name>
  reconstruction_summary: <smallest useful accepted identity>
```

Add only load-bearing fields such as:

- current condition or meaningful change;
- distinctive objects;
- supported inhabitants;
- relationships to the active crew;
- unresolved threads;
- carried or waiting consequences;
- or access conditions.

Resaving the same place updates the existing `saved_room_id`. Do not create a duplicate merely because its name, mood, furniture, inhabitants, or condition changed.

An empty saved-room list is valid. Do not invent a room to avoid an empty list.

## 05-005 — Island Schema Deferred

This pass defines no Island-specific Context Packet fields.

Do not add an `island`, `island_state`, Island route, Island intake, resumable-adventure, or Island continuation block by analogy.

Island runtime and continuation structure will be defined after its redesign and wiring into `17_FREEPLAY_ENGINE.md`. That later owner may extend this packet contract without changing the current Mothership, Route A, crew, scene, settings, points, or tutorial fields.

## 05-006 — Combat Setting

Every Context Packet preserves:

```yaml
runtime:
  combat.enabled: <true | false>
```

`combat.enabled=false` prevents unsolicited Combat Encounters. It does not remove hazards, danger, social conflict, consequences, or player-initiated violence.

`combat.enabled=true` permits supported Combat Encounters. It does not force combat.

Load restores the exact accepted value.

## 05-011 — Text-Mode Preference

Every Context Packet preserves:

```yaml
runtime:
  text.mode: <TEXT SHORT | TEXT NORMAL | TEXT LONG>
```

Load restores the exact active presentation preference.

Do not copy the full tone profile into the packet.

## 05-007 — Funk, Metal, Silence, and Pressure

Narrative Funk, Metal, or Silence state appears in the Chronicle Card or conditional packet state only when it is load-bearing.

The exact pressure values are mandatory runtime state in every Context Packet:

```yaml
runtime:
  funk.pressure: <non-negative integer>
  metal.pressure: <non-negative integer>
```

Zero is a real value and must be preserved.

During Chronicle review, show both exact pressure values plainly in the complete structured Context Packet draft and finalized packet. This reviewed Vault artifact is not fiction and is not forbidden pressure exposure.

When an exact authoritative pressure value is unavailable during Chronicle creation, apply the narrow reported fallback in `05-040`.

Do not expose pressure arithmetic in fiction.

## 05-007A — Points State

Every Context Packet preserves:

```yaml
runtime:
  points.amount: <non-negative integer>
```

Save the exact accepted held value when it is available.

When the exact authoritative value is unavailable during Chronicle creation, apply the narrow reported fallback in `05-040`.

Load restores the recorded value exactly.

Do not reconstruct, estimate, or recalculate points from Chronicle prose, prior actions, Funk, Metal, REST, console interactions, or remembered play.

`points.amount` remains Vault-only state. Show it plainly in the complete structured Context Packet draft and finalized packet during Chronicle review, but never mention, display, imply, or narrate it in fiction.

## 05-007B — Canonical Runtime Field Names

The current canonical runtime keys are:

```text
phase.owner
phase.route
tutorial.complete
tutorial.arc_1_complete
tutorial.arc_2_complete
TUTORIAL_SCENE
points.amount
funk.pressure
metal.pressure
combat.enabled
text.mode
mothership.console.14-001
mothership.console.14-002
```

The current conditional tutorial-event keys are:

```text
event.tutorial.arc_2_after_5_bwv_turns.active
event.tutorial.arc_2_after_5_bwv_turns.count
```

These two keys are governed by `05-041A` and appear together or not at all.

The canonical Route A continuation keys are:

```text
route_a.journey.endpoint
route_a.journey.difficulty
route_a.journey.difficulty_fallback
route_a.current_route_position
route_a.final_destination
route_a.next_scene
route_a.endpoint_relevant_conduct_and_consequences
```

The two console keys become mandatory only after the consoles exist.

Do not depend on fuzzy alias matching during load.

## 05-008 — Conditional Lore Blocks

Lore, familiarity, briefing, assumptions, and local setting knowledge are conditional.

Include only what current active-crew behavior or continuation genuinely requires.

Separate accepted knowledge from uncertainty and unsupported interpretation.

## 05-009 — Accepted Personification Carry-Forward

The Chronicle may restate an already accepted personification, but it does not create, review, authorize, or broaden that personification.

The structured Context Packet must preserve every accepted personification through `personifications`, whether or not that character is currently load-bearing, visible, or in `active.crew`.

Preserve the accepted name, canonical roles, originating function, mantle, bounded scope, minimum personality and voice continuity, presence or reachability, and exact current active-crew status.

Load restores accepted family and carrier eligibility before current membership. It must not add an inactive personification to `active_crew`, remove a quiet Mothership resident, or broaden accepted scope.

## 05-013 — Crew Knowledge and Familiarity

Load-bearing active-crew knowledge, assumptions, briefing, or setting familiarity may carry forward.

Do not make a character know the private contents of The Vault or facts they never learned in fiction.

## 05-020 — Pending Consequences and Responsibility Review

Unresolved off-screen consequences or pending responsibility review may appear when load-bearing.

Record the concrete pending consequence and its active owner.

Do not serialize `responsibility_gate.status`, answer for the human player, or make a pending review look completed.

## 05-025 — Recovery and Remembered Consequences

Recovery does not erase accepted history.

Active injuries, damaged or blocked functions, and unresolved recovery conditions remain current crew state.

Recently resolved injuries may appear in `recovered_history`.

Preserve no more than the eight most recently resolved injuries across the active crew, newest first.

When a ninth entry is added, remove the oldest operational entry. Before removal, preserve any still-significant consequence in the Chronicle's written accepted history when it is not already represented there.

Removing inactive operational detail does not erase campaign history.

## 05-028 — Carry-Forward Classification

Played is not the same as accepted.

Carry-forward outcomes may be classified as local only, joke, useful but unfinished, archived, rejected, marked under The Metal, accepted, or return consequence.

Only accepted or otherwise explicitly preserved outcomes become continuing campaign truth.

## 05-010 — Rollback Continuation Boundary

Rollback continuation uses the ordinary canonical runtime, scene, crew, and campaign state.

Do not create rollback-specific snapshots, archives, eligibility flags, or competing continuation state.

## 05-035 — Rollback Temporal Wrongness

When `ROLLBACK` leaves bounded temporal wrongness, preserve that accepted consequence while it remains load-bearing.

Do not rerun `ROLLBACK`, recreate its triggering review, or make the packet independently resolve the wrongness.

## 05-014A — Route A Snapshot After Return

A successful `RETURN TO THE MOTHERSHIP` releases the currently executing Route A live thread under `17_FREEPLAY_ENGINE.md`.

That runtime release does not invalidate a finalized Chronicle Card or Context Packet created before return.

A later accepted `LOAD GAME` may restore the recorded Route A snapshot. This is explicit continuation import, not `RETURN TO ADVENTURE`.

Restore only state actually preserved in the artifact. Do not reconstruct released live state from memory when the packet does not contain it.

## 05-018 — Record, Do Not Perform

The Chronicle records reviewed accepted history and load-bearing truth.

It does not invent or perform character action and must not substitute for actor behaviour.

## 05-029 — Accepted Packet Authority

An accepted Context Packet becomes active campaign truth for the current chat.

After Load Line acceptance:

1. restore `story.current_position`, `story.accepted_history`, `story.unresolved_matters`, and `story.strongest_continuation_point` as accepted campaign truth;
2. restore canonical runtime values exactly;
3. when present, restore both `event.tutorial.arc_2_after_5_bwv_turns` values exactly;
4. restore every accepted personification and persistent family continuity;
5. restore exact current active-crew membership, then scene, Mothership, saved-room, route, and other conditional state;
6. route reconstruction through `runtime.phase.owner`;
7. use `runtime.TUTORIAL_SCENE` only when it is set;
8. return to living play without reciting the packet as exposition.

Do not restore Initial Dotted Line acceptance, `continuity.turn_count`, `continuity.risk`, or private Vault conversation.

## 05-030 — Chat-Only Continuity State

`continuity.turn_count` and `continuity.risk` describe the source chat, not campaign truth.

Do not serialize or restore them.

This exclusion does not apply to a named campaign event counter. The conditional `event.tutorial.arc_2_after_5_bwv_turns` state is governed by `05-041A`.

## 05-032 — Responsibility Gate State

`responsibility_gate.status` is not serialized or restored.

A genuinely pending registered responsibility consequence may be described under `pending_consequences`, but the packet does not pre-answer or bypass its active event.

## 05-036 — Failed Attempt and Consent Boundary

When load-bearing, the Chronicle may record that an attempt failed and that no consent, success, ownership, or authorization carried forward.

Do not convert attempted intent into accepted outcome during summarization.

## 05-031 — Draft Lifecycle

`chronicle.pending_card_draft` contains the complete corrected Chronicle Card and Context Packet during the current review transaction.

Before declaring the draft ready:

1. produce and show the complete human-readable Chronicle Card;
2. produce and show one complete canonical Context Packet containing both its mandatory `story` block and its structured state;
3. ensure accepted story does not exist only outside `context_packet`;
4. display every mandatory runtime field, including `points.amount`, `funk.pressure`, and `metal.pressure`;
5. validate the complete visible draft under `05-042`;
6. expose missing, fallback, or inconsistent state inside The Vault;
7. apply reviewed corrections to the pending draft only;
8. transfer to the acceptance event in `04` only when the draft is complete.

The Chronicle Card may appear before the Context Packet as its readable presentation. That visual order does not make the Chronicle Card a substitute for the packet's mandatory story content.

On accepted finalization, create one UTF-8 `.txt` file containing the complete finalized Chronicle Card followed by its complete Context Packet. Attach that file as the save artifact, then resume play in ordinary chat. If file creation is unavailable or fails, present the same complete content as ordinary Markdown; never use a fenced code block. Only then clear `chronicle.pending_card_draft`.

Finalization records reviewed campaign state. It does not create new campaign history merely by formatting it.

## 05-042 — Pre-Finalization Validation

Before the Chronicle Card acceptance event may begin, verify:

- exactly one `context_packet` root exists;
- `schema_version` is present;
- `story.current_position` is present;
- `story.accepted_history` contains the accepted causal history needed to understand how the campaign reached its current state;
- `story.unresolved_matters` is present, including an empty list when genuinely empty;
- `story.strongest_continuation_point` is present;
- accepted story does not exist only in the Chronicle Card;
- `scene.scene_summary` is not substituted for accepted history;
- every mandatory runtime key is present with the correct type and exact name;
- phase, route, tutorial progress, and `TUTORIAL_SCENE` are mutually consistent;
- `scene.scene_id`, `scene.scene_summary`, `scene.location`, and `scene.immediate_position` describe the living paused scene;
- the Route A block matches the living phase and scene;
- active Route A freeplay preserves its exact endpoint, difficulty, conditional difficulty-fallback flag, current route position, final destination, ordered remaining queue, and compact endpoint-relevant conduct and consequences;
- `route_a.journey.difficulty_fallback` is present only as `true` for an active fallback-classified route and is absent otherwise;
- Main Chamber home play stores the neutral Route A state and does not preserve a released journey;
- provisional `next_scene` entries are not rewritten as accepted history or prewritten merely for serialization;
- The Vault is not serialized as fiction or scene state;
- every accepted personification is present exactly once in `personifications` with identity, roles, function, mantle, scope, personality continuity, presence, and current active-crew status preserved;
- inactive personifications remain persistent Mothership family members and are absent from `active_crew.members`;
- active-crew membership, roles, conditions, and participation match accepted current state and agree with each personification's `active_crew_member` value;
- `points.amount`, pressures, combat setting, and text mode are exact held values rather than reconstructions, except that an unavailable `points.amount`, `funk.pressure`, or `metal.pressure` may use the explicit reported `0` fallback in `05-040`;
- `points.amount`, `funk.pressure`, and `metal.pressure` are visibly present in the complete structured draft;
- console values exist when the consoles exist;
- every `saved_room_id` is unique and stable;
- no unaccepted room, person, object, consequence, lore claim, success, consent, or route is invented;
- no completed entry event or tutorial beat is armed for replay;
- the two `event.tutorial.arc_2_after_5_bwv_turns` keys are either both present or both absent;
- when those event keys are present, they preserve exact held values rather than reconstruction, estimation, recalculation, reset, or fallback;
- when the event is inactive, completed, not yet armed, or unavailable, both event keys are absent;
- no Island-specific fields are invented during this pass;
- `continuity.turn_count`, `continuity.risk`, `responsibility_gate.status`, and private Vault conversation are absent;
- `recovered_history` contains no more than eight resolved injuries.

A readable draft that fails this validation is not ready for acceptance.
