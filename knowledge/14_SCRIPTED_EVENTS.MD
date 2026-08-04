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

