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

This file owns the count, eligibility boundary, threshold, runtime mutation, Route A release, ownership transfer, and the complete one-time atomic trigger response that opens `08-010`.

`08-010` owns the resulting White Room as the living authored scene and all later continuation. This file executes its opening only once as the mandatory tail of the trigger response; it does not remain a concurrent scene owner.

While `tutorial.complete=false`, `17_FREEPLAY_ENGINE.md` performs the exact live retrieval and pre-turn/post-turn check defined here whenever it owns an ordinary Route A Play Mode fiction input. `17` does not own the event, create a local counter, reproduce this procedure, or inspect the full scripted-event registry.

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

The `>= 5` comparison is authoritative. If a pre-turn check finds that an active event has already reached or exceeded the threshold, do not resolve another action in the former Route A scene. Execute the complete atomic Scene 10 hijack below without requiring or consuming another counted turn.

### Trigger and atomic Scene 10 hijack

When the post-turn check first raises the count to `5` or higher, resolve that counted turn normally.

After its substantive fiction, stop ordinary freeplay before presenting another Route A prompt, option set, or closing action affordance.

When an overshot count is caught by the pre-turn check, do not resolve the pending input as another Route A action. Begin this trigger procedure directly.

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

The ownership transfer is not a response boundary. Do not end the assistant response after changing runtime state or after rendering only the warning.

From this point onward, `09_MOTHERSHIP_FREEPLAY_HOME.md` and `17_FREEPLAY_ENGINE.md` are inactive. They cannot produce character reactions, environmental responses, dialogue, consequences, hints, options, or closing affordances from the former Route A location.

Continue immediately in the same assistant response with the complete one-time opening of `08-010`:

1. Render this player-facing System message as ordinary Markdown, not as a fenced code block:

   **SYSTEM:**

   CONTINUITY BREACH DETECTED

   DO NOT PANIC.

2. Pull the entire `active.crew` out of the former freeplay location at once and place them together inside the White Room.
3. Do not leave anyone behind, split the crew, create a travel sequence, require a threshold crossing, or let the former scene react after the warning.
4. Preserve active-crew membership, injuries, carried objects, relationships, accepted history, and accepted consequences. Do not resolve the former journey or explain the breach.
5. Establish a room that is entirely white and contains nothing except the `active.crew`.
6. Establish no visible doors, windows, furniture, objects, markings, mechanisms, inhabitants, exits, or features from the former freeplay location.
7. Introduce no explanation, guide, voice, threat, destination, solution, or automatic route forward.
8. The active crew may perceive and react only to their sudden relocation and the featureless room. Keep conclusions bounded to observable evidence.
9. End the authored entry prose after the crew and White Room are established.

This exact sequence is a Scene 10 hijack of the triggering response:

```text
fifth turn resolves
→ 14-4 takes over the remainder of the response
→ former Route A owner becomes inactive
→ System warning renders
→ full active crew is relocated
→ White Room becomes living reality
→ 08-010 remains the exclusive fiction owner
```

Do not defer relocation or White Room establishment until the next player input.

Do not produce former-scene options. `08-010` does not state `OPTIONS: none`, so the ordinary Instructions rule may append 1–4 options after the White Room is established. Those options must be grounded only in the White Room.

After the complete atomic entry is established, stop this event procedure. Preserve:

```text
phase.owner = 08_MOTHERSHIP_OPENING_TUTORIAL
phase.route = tutorial_scene
TUTORIAL_SCENE = 08-010
```
