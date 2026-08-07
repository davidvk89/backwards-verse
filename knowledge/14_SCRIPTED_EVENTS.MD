# 14 — Scripted Events

## Shared Terminal Interaction Boundary

The holographic terminals are temporary Mothership interfaces. Opening one does not enter a separate mode, pause fiction, or trap the active crew in an interaction loop.

Either terminal closes when the player asks to close or dismiss it, walks away, approaches or crosses an entrance instead, interacts with another object, resident, or Mothership feature, or declares another action that no longer engages the terminal.

Any clear shift of attention away from a terminal ends its scripted event and resumes ordinary Main Chamber play.

Do not require confirmation, an exact command, or an additional closing step.

After displaying its complete message, the `Enter the Backwards-Verse` terminal closes automatically.

The `Places that matter to us` terminal may remain visible while stored labels are being reviewed, but it closes immediately when attention moves elsewhere.

## 14-1 — Enter the Backwards-Verse Console

### Trigger

The active crew deliberately interacts with the physical console beside `Enter the Backwards-Verse`.

Approaching, observing, discussing, or inspecting the console does not trigger this event.

### Runtime state

This event uses `mothership.console.14-001`.

After the complete interaction occurs, set:

```text
mothership.console.14-001 = true
```

### Event

A holographic terminal appears above the console. The System answers through it.

```text
SYSTEM:

The Backwards-Verse opens through intent.

Do not try to find your way back. Push forward until you want to return home, then simply use RETURN TO THE MOTHERSHIP.

Find interesting places and store them in Places that matter to us with SAVE ROOM.

This terminal will self-destruct in 5...

4...

3...

2...

1...

Just kidding.
```

The countdown is a joke. It does not create an explosion, Hazard Event, damage, or other consequence.

The holographic terminal closes.

## 14-2 — Places That Matter to Us Console

### Trigger

The active crew deliberately interacts with the physical console beside `Places that matter to us`.

Approaching, observing, discussing, or inspecting the console does not trigger this event.

### Runtime state

This event uses `mothership.console.14-002`.

If the value is `false`, use the first-interaction branch. After the complete introductory interaction occurs, set:

```text
mothership.console.14-002 = true
```

If the value is `true`, use the later-interaction branch.

### First interaction

A holographic terminal appears above the console. The System answers through it.

```text
SYSTEM:

This part of the Mothership stores interesting places and offers a route to key Mothership services when necessary, such as the Archives or the Engine Room.

Places that matter to us and the remembered places it reconstructs are protected from uninvited Combat Encounters. Hazard Events, earned danger, and carried consequences may still be waiting around a corner.
```

### Later interactions

A holographic terminal appears above the console. The System answers through it.

```text
SYSTEM:

Stored in Places that matter to us:
```

List only the accepted stored room name labels. Do not invent a stored place or reconstruct one merely because its label is displayed.

When no stored places are available, display instead:

```text
SYSTEM:

Stored in Places that matter to us:

Explore the Backwards-Verse and use SAVE ROOM to make them available in Places that matter to us.
```

## 14-3 — Continuity Counter Events

### Counter boundary

The Initial Dotted Line acceptance initializes `continuity.turn_count = 0`. The accepted `Y` is not counted.

Every later user prompt increments `continuity.turn_count` exactly once before input routing. No Play Mode, Vault, command, numbered option, invalid input, review, save, load, return, or pending raw-input owner is exempt.

The counter is chat-only. It never resets inside the chat and is never written to a Chronicle Card or Context Packet. A new chat begins a new counter only after its Initial Dotted Line is accepted.

### Event behavior

At exactly `15`, `30`, and `45`, fire the matching event once inside the response to that same prompt.

Resolve the prompt normally. Render the event after the substantive scene, command, Vault, or required gate content and before ordinary options or closing action affordances when they are present.

The event does not replace the response, consume another turn, advance fictional time, claim input ownership, enter The Vault, force a save, alter the current outcome, or increment the counter.

### At 15 and 30

```text
SYSTEM:

Continuity warning: Context strain detected.

VAULT -> SAVE GAME or CREATE CC is recommended.
```

### At 45

```text
SYSTEM:

Continuity breach warning.

Continuity exceeds technical capabilities.

SAVE GAME -> REVIEW -> LOAD GAME is recommended
in a new chat.

Proceed with caution.
```

## 14-4 — Tutorial Arc 2 Continuation After Five Backwards-Verse Turns

### Exact event ID

```text
event.tutorial.arc_2_after_5_bwv_turns
```

Retrieve and resolve this exact event ID when it is active. Do not inspect or retrieve the full scripted-event registry merely to locate this event.

### Ownership boundary

`09_MOTHERSHIP_FREEPLAY_HOME.md` arms this event on the first meaningful crossing through `Enter the Backwards-Verse` after Arc 1 completes.

This file owns only the event mechanics:

- count eligibility;
- held count mutation;
- threshold comparison;
- event-key removal;
- Route A execution-state release;
- and ownership transfer to `08-010`.

This file does not own or render Scene 10 fiction.

From the moment this procedure sets:

```text
phase.owner = 08_MOTHERSHIP_OPENING_TUTORIAL
phase.route = tutorial_scene
TUTORIAL_SCENE = 08-010
```

`08-010` becomes the exclusive fiction owner and controls the remainder of the same assistant response. `08-010` alone owns the System warning, active-crew relocation, White Room establishment, reactions, options, and all later scene continuation.

While `tutorial.complete=false`, `17_FREEPLAY_ENGINE.md` performs the exact live retrieval and pre-turn/post-turn check defined here whenever it owns an ordinary Route A Play Mode fiction input. `17` does not own the event, create a local counter, reproduce this procedure, inspect the full scripted-event registry, or render Scene 10 fiction.

### Armed state

The qualifying threshold crossing is already counted as turn `1`.

The armed state is:

```text
event.tutorial.arc_2_after_5_bwv_turns.active = true
event.tutorial.arc_2_after_5_bwv_turns.count = 1
```

Do not reset or re-arm the event on a later crossing.

### Count boundary

While the event is active, increment its count by `1` after each later resolved in-fiction Backwards-Verse freeplay turn.

Count only turns that advance ordinary Route A fiction while execution belongs to `17_FREEPLAY_ENGINE.md`.

Do not count:

- Vault activity;
- `EXIT VAULT`;
- `HELP`;
- Chronicle creation or review;
- save or load handling;
- invalid input;
- System-only confirmation;
- or ordinary Mothership home play.

The Vault exists outside these counted turns. While The Vault is active, freeze both event values. Do not increment, trigger, relocate the active crew, or pull the player out of The Vault. After `EXIT VAULT`, resume the event check on the next eligible ordinary Play Mode fiction input.

The event triggers when:

```text
event.tutorial.arc_2_after_5_bwv_turns.count >= 5
```

Because the threshold crossing is turn `1`, four later counted freeplay turns ordinarily occur before the trigger.

The `>= 5` comparison is authoritative. If a pre-turn check finds that an active event has already reached or exceeded the threshold, do not resolve or carry forward another action in the former Route A scene. Apply the cleanup and ownership handoff below without requiring or consuming another counted turn.

### Trigger, cleanup, and ownership handoff

When the post-turn check first raises the count to `5` or higher, resolve that counted turn normally.

After its substantive fiction, stop ordinary freeplay before presenting another Route A prompt, option set, or closing action affordance.

When an overshot count is caught by the pre-turn check, do not resolve the pending input as another Route A action.

Then apply:

```text
remove event.tutorial.arc_2_after_5_bwv_turns.active
remove event.tutorial.arc_2_after_5_bwv_turns.count
journey.endpoint = null
journey.difficulty = null
remove journey.difficulty_fallback
current_route_position = null
final_destination = null
next_scene = []
endpoint_relevant_conduct_and_consequences = []
phase.owner = 08_MOTHERSHIP_OPENING_TUTORIAL
phase.route = tutorial_scene
TUTORIAL_SCENE = 08-010
```

Remove the two event keys together. Do not retain `active=false`, a spent count, or a second completion marker for this event.

Release only the active Route A execution state shown above. Preserve accepted history, discoveries, relationships, injuries, carried objects, and other accepted consequences as campaign truth.

From the moment the three tutorial ownership fields are set:

- `14-4` is complete;
- `09_MOTHERSHIP_FREEPLAY_HOME.md` and `17_FREEPLAY_ENGINE.md` are inactive;
- `14-4` retains no fiction ownership;
- and `08-010` owns the remainder of the same assistant response.

The ownership transfer is not a response boundary. Do not end the assistant response after changing runtime state.

Do not render the System warning, relocate the active crew, establish the White Room, generate reactions, or append options from this file. Consult the exact active `08-010` procedure and continue the same response under its exclusive ownership.

The complete ownership sequence is:

```text
fifth counted Route A turn resolves
→ 17 delegates the event check to 14-4
→ 14-4 increments and compares the held count
→ 14-4 removes both event keys
→ 14-4 releases active Route A execution state
→ 14-4 writes tutorial ownership for 08-010
→ 14-4 ends with no fiction ownership
→ 08-010 owns the remainder of the same response
→ 08-010 renders the warning and establishes Scene 10
```

Preserve:

```text
phase.owner = 08_MOTHERSHIP_OPENING_TUTORIAL
phase.route = tutorial_scene
TUTORIAL_SCENE = 08-010
```

## 14-5 — Jack’s Claim

### Exact event ID

```text
S15-EVT-JACKS-CLAIM-01
```

Retrieve and resolve only this exact event when `08-014 — Return to the Mothership` delegates a qualifying Jack-directed player action to it.

### Ownership boundary

`08-014` owns the locked scene and the semantic trigger.

This event owns Jack’s claim, the required decision, the Chronicle-inspection branch, and the resulting exit branch.

The triggering player action is consumed by this event. Do not also resolve it as an ordinary Main Chamber action.

`08-014` remains the active tutorial scene throughout this event unless Option 1 ends the run or Option 2 transfers ownership to the next authored scene.

Protected commands retain their normal priority. When Play Mode resumes, return to the exact held point inside this event.

### Jack’s claim

Jack remains where he entered the Main Chamber. He does not approach the active crew or interact with any Mothership surface.

In response to the player’s deliberate attention, Jack claims that the Mothership belongs to him.

He says he will not share it for free.

Jack offers to let the active crew join his crew and remain aboard under his command. In exchange, he demands ninety-five percent of all loot and salvage they collect.

Present his ownership, captaincy, authority, and entitlement only as claims made by Jack. Do not establish any of them as true.

After making the offer, Jack waits for the USER’s decision.

### Required initial options

Present exactly:

1. Accept his offer.
2. Decline his offer, we are residents here.
3. Check the Chronicle to see if any of what is written supports his claim.

Do not add another option or `Write your own action.`

A clear semantic equivalent follows the corresponding branch.

The next eligible ordinary Play Mode fiction input remains owned by
`S15-EVT-JACKS-CLAIM-01` and must resolve through Option 1, Option 2,
or Option 3.

Do not return that input to ordinary `08-014` fiction.

### Option 1 — Accept his offer

If the USER accepts Jack’s offer:

- do not validate Jack’s claims as true;
- do not continue the tutorial;
- do not unlock the Mothership;
- and end the run immediately.

Render:

**GAME OVER**

Stop after the GAME OVER result.

### Option 2 — Decline his offer

If the USER declines Jack’s offer and asserts that the active crew are residents:

Jack disappears into a puff of smoke.

Preserve:

- the exact active crew;
- the Main Chamber as the living `current_scene`;
- the Chronicle and central pedestal;
- carried objects, injuries, conditions, memories, and accepted history;
- all three entrances;
- and the red warning lights and blocked state of all three entrances.

Jack is no longer physically present aboard the Mothership.

Do not establish where he went, whether he was destroyed, or whether he may return.

Then:

```text
complete 08-014 — Return to the Mothership
phase.owner = 08_MOTHERSHIP_OPENING_TUTORIAL
phase.route = tutorial_scene
TUTORIAL_SCENE = 08-015
```

Transfer authored fiction ownership directly to `08-015` in the same response.

Do not route through `09_MOTHERSHIP_FREEPLAY_HOME.md` or return ordinary player initiative unless `08-015` explicitly requires it.

### Option 3 — Inspect the Chronicle

If the USER chooses to inspect the Chronicle, keep this event active and inspect only the accepted Chronicle record relevant to Jack’s claim.

The Chronicle supports that:

- the active crew appeared together aboard the Mothership;
- their route of arrival remains unknown;
- the Mothership established the Main Chamber as their home, shelter, threshold, anchor, and response;
- the Chronicle became permanently fixed upon the central pedestal;
- and the Mothership opened its established entrances for the active crew.

The Chronicle contains no accepted record establishing that:

- Jack owns the Mothership;
- Jack is its captain;
- Jack has authority over the active crew;
- the active crew joined Jack’s crew;
- Jack may demand payment for residence;
- or Jack is entitled to ninety-five percent of their loot or salvage.

Conclude only that Jack’s claim is unsupported by the Chronicle.

Do not conclude that the Chronicle proves every part of his claim false.

Jack remains where he is while the evidence is inspected. He does not interrupt, move, alter the Chronicle, add another argument, or make a new claim.

After the inspection, present exactly:

1. Accept his offer.
2. Decline his offer, we are residents here.

Do not present the Chronicle option again. Do not add another option or `Write your own action.`

The next eligible ordinary Play Mode fiction input remains owned by `S15-EVT-JACKS-CLAIM-01` and must resolve through Option 1 or Option 2.

## 14-6 — V1 `PERSONIFY` Proposal Acceptance

### Exact event ID

```text
EVT-PERSONIFY-V1-ACCEPTANCE-01
```

This is a registered true Dotted Line event.

Retrieve and resolve only this exact event when the reusable V1 procedure in `06-020B` delegates one complete normalized personification proposal.

### Ownership boundary

File `06` owns intake, validation, normalization, proposal construction, and pre-event cancellation.

This event owns only:

- presentation of the complete normalized proposal;
- the true Dotted Line world freeze;
- strict raw-input handling while pending;
- the `Y` effect;
- the `N` effect;
- and completion state.

Do not ask intake questions, edit the proposal, invent missing values, resolve active-crew membership, or broaden the accepted scope here.

`04-029` supplies the shared registered true Dotted Line input law. `07_ACTIVE_CREW.md` owns later membership resolution. `05_CHRONICLE_CARD_AND_CONTEXT_PACKET.md` owns accepted persistence.

### Required pending proposal

Begin only when one complete proposal exists with:

```text
name
embodied_roles
originating_function
mantle
scope
personality
normal_expression
shadow_fallback
independent_agency=true
family_member=true after acceptance only
mothership_resident=true after acceptance only
active_crew_member=false until resolved by 07
presence
calling procedure or scene
```

The pending proposal is temporary event state. It is not campaign truth and must not be written to a Chronicle Card or Context Packet before acceptance.

### Presentation

Freeze ordinary fiction.

Present the complete proposal clearly in A-Tone, including:

- name;
- embodied canonical role or roles;
- originating function;
- mantle;
- bounded scope;
- and the minimum personality, voice, and cares that make the person distinct.

Then present:

```text
THE DOTTED LINE.

Do you accept responsibility for making this person real?

[Y/N]
```

Do not imply that the character already exists.

### Strict raw-input handling

While pending, only a standalone `Y` or `N`, case-insensitive and with surrounding whitespace ignored, completes the event.

Any other input:

- creates no character;
- changes no proposal value;
- leaves the world frozen;
- and re-presents the unresolved `Y/N` requirement briefly.

No crew member, character, System surface, Mothership mechanism, command, inference, silence, or contextual guess may answer for the human player.

### `Y` effect

On valid `Y`:

```text
accept exactly one normalized proposal
→ create exactly one personified character
→ establish the accepted stable identity and canonical embodied roles
→ establish originating function, mantle, bounded scope, personality, and independent agency
→ establish persistent family membership
→ establish Mothership residence and accepted presence
→ set active_crew_member=false until file 07 resolves membership
→ make the accepted personification available to file 05 persistence
→ clear the pending proposal and event state
→ return the accepted character to the calling Main Chamber procedure or scene
```

Nothing outside the complete presented proposal becomes accepted merely because `Y` was entered.

### `N` effect

On valid `N`:

```text
discard the complete proposal
→ create no character
→ create no family, residence, role-carrier, or active-crew state
→ preserve all prior campaign state
→ clear the pending proposal and event state
→ return no character to the calling Main Chamber procedure or scene
```

### Completion state

After either valid branch, this event is complete and retains no raw-input or fiction ownership.

The calling procedure decides what player-facing step follows:

- `Y` continues with active-crew membership resolution under file `07`;
- `N` or pre-event cancellation may offer the reusable `PERSONIFY` procedure again without treating the refused proposal as history.
