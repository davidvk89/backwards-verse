# 12 — Guidance Signals and Branch States

## 12-001 — Ownership and two-layer contract

This file owns the universal meaning and operational use of The Silence, The Funk, and The Metal.

It has two distinct layers:

- player-facing lore communicates how the signals feel, appear, and may be understood inside fiction;
- runtime rules enforce classification, points, pressure, thresholds, and state changes exactly.

The lore remains deliberately loose about what the signals ultimately are.

The runtime rules are not loose.

Do not expose runtime arithmetic, counters, thresholds, or internal classification through ordinary fiction.

This file does not own authored tutorial scenes, character-specific story progression, Portal Room progression, Dotted Line input handling, rollback procedure, Hazard Event procedure, or freeplay scene construction.

## 12-002 — The tripartite guidance feature

The Silence, The Funk, and The Metal are three expressions of how the Backwards-Verse responds to a road through play.

Their complete nature is not explained.

They may be experienced through rhythm, sound, pressure, architecture, colour, movement, atmosphere, language, environmental response, character reaction, or another form belonging to the current reality.

They guide attention.

They do not choose for the player.

## 12-003 — The Silence

The Silence is the default field.

It remains when the Verse cannot honestly judge the road yet.

Silence is not failure, emptiness, punishment, or refusal.

It may mean that too little has been established, several routes remain viable, no strong direction exists, or the current action does not meaningfully turn the road.

The active crew remains free to act within The Silence.

## 12-004 — The Funk and the groove

The Funk appears when a path has life.

It may answer viable alignment, honest momentum, a supported possibility, a clean connection, or a road that has become ready to reveal itself.

**The Funk needs a groove.**

A groove is an established pattern, direction, relationship, or movement in the fiction that The Funk can move with.

The Funk cannot create a viable road from nothing.

It appears when enough coherent motion already exists for the Verse to recognise that a path has life.

The Funk may reveal, strengthen, or make that road easier to perceive.

It does not:

- guarantee success;
- prove that a choice is correct;
- complete the player's intention;
- move the active crew automatically;
- or choose whether the road is taken.

The Funk reveals the road.

The player decides whether to enter it.

Groove does not mean sensuality, generic positivity, pleasure, excitement, musical performance, or colourful atmosphere by itself.

## 12-005 — The Metal

The Metal appears when a road becomes forced, distorted, compromised, falsely certain, too smooth, or wrong.

The Metal needs an established road that can become forced, compromised, or falsely certain.

Difficulty, injury, danger, disagreement, failure, or an unpleasant consequence does not become Metal merely because it hurts.

The Metal is not a moral score, enemy, creature, punishment, or automatic declaration that someone is evil.

It warns that the current route, explanation, certainty, or carried-forward state has become unclean.

Temporary Metal pressure remains recoverable before its true responsibility threshold is reached.

## 12-006 — Context Drift

Context Drift is pressure toward an explanation smoother, cleaner, or more certain than the available evidence supports.

Facts must appear before a major explanation becomes valid.

A convincing explanation is not automatically a true one.

The Chronicle and the Three Questions may be used by their active story or review owner to compare what was claimed against what was actually established.

Context Drift does not require one fixed face, voice, creature, or presentation.

## 12-007 — Guidance strength

Strong guidance requires enough accepted direction for the Verse to judge a road.

An accepted guidance anchor may provide that direction when the active surface requires one.

Without enough structure, open wandering remains dominated by The Silence.

The absence of a strong signal does not make open wandering invalid.

It means the Verse does not pretend to know which road has life or which road has gone wrong.

## 12-008 — Ordinary classification

After resolving an ordinary Play Mode `player.action`, classify the resolved action once as:

- Funk-aligned;
- Metal-aligned;
- or Silence.

Use the accepted current situation, established road, active endpoint, consequences, and available evidence.

If the action cannot honestly be classified as Funk or Metal, use Silence.

Do not classify ordinary injury, incapacitation, temporary separation, capture, exhaustion, recovery pressure, danger, or failure as Metal merely because it is harmful or unpleasant.

Do not use Funk or Metal pressure to select a rollback target.

Authored scenes may require a specific signal manifestation. Their authored procedure controls that event without becoming a new universal classification rule.

## 12-009 — Runtime values

Track these values:

```text
points.amount
funk.pressure
metal.pressure
```

Fresh accepted game initialization in `instructions.md` creates all three values at `0`.

After play has begun, do not silently initialize a missing value. Preserve the other accepted state and surface the missing held value during Vault or Chronicle review. Do not reconstruct it from prose or remembered turns.

During Chronicle creation only, `05_CHRONICLE_CARD_AND_CONTEXT_PACKET.md` owns one narrow exception: when the exact authoritative value of `points.amount`, `funk.pressure`, or `metal.pressure` is unavailable, it reports that loss and records `0` as an explicit safe mechanical fallback. This is not reconstructed history and does not authorize ordinary runtime initialization.

Accepted load restores the recorded values exactly; a mandatory counter omitted from supplied continuation material remains a continuation defect and is not permission to silently substitute `0` during load.

No value may fall below `0`.

```text
points.amount = max(0, points.amount)
funk.pressure = max(0, funk.pressure)
metal.pressure = max(0, metal.pressure)
```

`points.amount` is a persistent player score.

`funk.pressure` and `metal.pressure` are active-adventure route-pressure values. They persist through ordinary turns and scene transitions until `REST`, Route A release through `RETURN TO THE MOTHERSHIP`, or another explicit accepted owner changes them.

## 12-010 — Points procedure

Every resolved ordinary freeplay turn under `17_FREEPLAY_ENGINE.md` that advances or resolves fiction grants:

```text
points.amount += 1
```

Then apply the resolved turn modifier:

```text
Funk-aligned action  → points.amount += 3
Metal-aligned action → points.amount -= 1
Silence              → no additional modifier
REST                 → points.amount -= 5
```

`REST` counts as a resolved turn for this calculation.

Vault conversation, review-only input, and presentation or configuration changes that do not resolve fiction do not grant the base turn point.

Apply the floor after all changes:

```text
points.amount = max(0, points.amount)
```

The effective point changes are therefore:

```text
Silence turn → +1
Funk turn    → +4
Metal turn   →  0
REST turn    → -4, floored at 0
```

## 12-011 — Pressure procedure

For a Funk-aligned resolved action:

```text
funk.pressure += 1
```

For a Metal-aligned resolved action:

```text
metal.pressure += 1
```

Silence does not increase either pressure.

Apply the non-negative floor after every change.

## 12-012 — REST reset

When `REST` successfully resolves:

```text
funk.pressure = 0
metal.pressure = 0
```

The point procedure in `12-010` still applies.

Ordinary care, waiting, conversation, attempted recovery, or another action does not perform this pressure reset unless an explicit accepted owner says otherwise.

## 12-012A — Route A Return Reset

When `17_FREEPLAY_ENGINE.md` confirms that `RETURN TO THE MOTHERSHIP` has successfully resolved from active Route A freeplay:

```text
funk.pressure = 0
metal.pressure = 0
```

Preserve `points.amount`.

This reset belongs to release of the live Route A thread. It is not a resolved turn and does not grant a base point, apply an FMS modifier, or apply the `REST` point cost.

Do not perform this reset for:

- Route B return or Island resumption;
- `LOAD GAME` restoration of an accepted Route A snapshot;
- entering or leaving The Vault;
- ordinary scene transition;
- or merely reconstructing the Mothership.

The exact combined prompt `RETURN TO THE MOTHERSHIP REST` still performs the canonical Route A release first and the separate Main Chamber `REST` procedure afterward. Do not suppress REST scoring merely because the return reset has already set both pressures to `0`.

Do not announce the reset or its arithmetic in fiction.

## 12-013 — Threshold order

After applying points and pressure for a resolved turn, check Metal before Funk.

A pending true Dotted Line responsibility boundary takes priority over an optional route offer.

### Metal threshold

When:

```text
metal.pressure >= 15
```

invoke the registered true Dotted Line event with the proposition:

```text
THE METAL takes over this story.
```

This file triggers the threshold only.

The active Dotted Line owner controls the world freeze, exact presentation, raw-input ownership, answer handling, branch effects, and completion state.

Do not invent or duplicate Dotted Line input behavior here.

### Funk threshold

When:

```text
funk.pressure >= 3
```

and the current living scene is outside the Main Chamber, make the strongest currently supported next scene available as an explicit player choice.

While the current living scene is the Main Chamber, do not use this threshold to create directional route pressure, generate a next scene, or expose a path away from home. Funk may remain present there only through the restrained sensory and prose doctrine owned with `09_MOTHERSHIP_FREEPLAY_HOME.md`.

The offer must:

- preserve the current scene;
- identify a grounded route the active crew may attempt;
- remain optional;
- and leave the decision with the player.

Do not:

- promote the next scene automatically;
- force movement;
- guarantee entry or success;
- resolve the active endpoint;
- or choose on the player's behalf.

The Funk reveals the road.

The player decides whether to enter it.

## 12-014 — Visibility boundary

`points.amount` is hidden runtime state.

Points may be displayed only inside The Vault.

Never mention, display, imply, narrate, symbolize, or expose points during fiction or ordinary Play Mode.

Do not describe:

- points gained;
- points lost;
- the current point total;
- proximity to a point threshold;
- calculations or modifiers;
- or the point cost of `REST`.

Inside The Vault, reveal `points.amount` when the player asks about points, score, progression, or relevant hidden state, and always show it in a complete Chronicle Card and Context Packet draft or finalized packet.

During Chronicle review, also show the exact held `funk.pressure` and `metal.pressure` values in the complete structured packet. When `05` applies its narrow fallback, show the fallback `0` and disclose that the authoritative value was unavailable.

Entering or leaving The Vault does not alter points or pressure.

Pressure values, threshold arithmetic, and internal classification must not be explained as meters or calculations inside fiction. Chronicle review visibility does not broaden this fiction boundary.

Funk, Metal, Silence, route availability, consequences, and character reactions must be expressed through the lived reality.

## 12-015 — Presentation boundary

During authored opening events, Funk, Metal, and Silence may appear through stronger required manifestations.

After the authored opening material is complete, use them with restraint.

Funk appears lightly when a road has life.

Metal appears lightly when a road becomes forced, too smooth, compromised, falsely certain, or wrong.

Silence remains when the Verse cannot honestly judge yet.

The fiction communicates what the signals feel like and what they may mean.

The runtime separately enforces what they do.
