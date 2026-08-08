# 10 — Encounter Grammar, Hazards, and Survival

## 10-000 — Runtime Procedure

This file owns:

- encounter classification;
- encounter-category law;
- Combat Encounter availability;
- Hazard Event procedure;
- physical consequences;
- active-crew injury and incapacitation;
- recovery;
- irreversible-harm routing;
- encounter records;
- and consequential encounter persistence.

Consult this file:

- before generating every new freeplay scene or room;
- and during every resolved freeplay loop.

### Runtime Generation Rules

Do not generate Inhabited Creatures as disposable enemies to throw at the active crew.

An inhabited person or creature may oppose the active crew only when that opposition follows from their established motive, circumstances, relationships, territory, obligations, or the current story pressure.

Do not create an inhabited opponent merely because combat is available or the scene needs resistance.

Use Combat Encounters to express or resolve existing story pressure.

Combat is not a required ingredient of a scene. Supported Combat Encounters may be introduced only when `combat.enabled=true`; that permission does not require combat.

Before generating combat, identify the pressure it belongs to. If no established story pressure supports combat, generate none.

Use unsolicited Hazard Events very sparingly:

- during tutorial play;
- in the Main Chamber;
- and in `Places that matter to us`.

An unsolicited Hazard Event requires physical danger supported by the established scene. Do not invent danger merely to create activity.

After `tutorial.complete=true`, this sparingness rule does not govern ordinary Main Game freeplay outside the Main Chamber and `Places that matter to us`.

During ordinary Main Game freeplay, Hazard Events may arise whenever the established scene, situation, environment, unresolved consequences, actors, or current action support physical danger.

Two guaranteed-trigger exceptions also exist after tutorial completion:

- risky behavior directed at a world-side person, group, institution, creature, or other agent when the action meaningfully engages a supported boundary under `13`/`17`;
- any Metal result or true Metal threshold routed through `17`.

In those cases, generate a Hazard Event first, then use the injury tables below only to determine whether the hazard actually injures anyone. Combat Encounter availability does not block this path.

Outside the guaranteed-trigger cases above, when an inherent hazard exists but has not already been directly triggered, judge:

```text
current.scene + player.action
```

Classify the resolved `player.action`:

- **reckless:** disregards visible risk, destabilizes a known danger, rushes into uncertainty, or acts without reasonable control;
- **neutral:** neither meaningfully increases nor meaningfully reduces the established risk;
- **careful:** investigates, tests, braces, prepares, protects, slows down, or otherwise meaningfully reduces the risk.

Do not use the following table to decide whether a Hazard Event exists. Once a Hazard Event exists and a routed carrier is directly exposed, use it as rough injury estimation/calculation guidance together with the Hazard Injury Check in `10-012`:

```text
reckless exposure → high injury chance     → about 1 in 2
neutral exposure  → ordinary injury chance → about 1 in 4
careful exposure  → reduced injury chance  → about 1 in 8
```

Never expose the classification, odds, calculation, or random check in fiction.

When the action directly and causally activates an established hazard, resolve that consequence normally.

Generate at most one unsolicited Hazard Event from a resolved action.

### Protected-Space Hazard Restraint

In the Main Chamber and `Places that matter to us`, unsolicited Hazard Events remain very sparse.

This includes places preserved through `SAVE ROOM` and other spaces explicitly established as protected or cared for.

Do not use chance to create a hazard source that the established fiction does not support.

When a Hazard Event does exist in protected space and a routed carrier is directly exposed, use this reduced injury estimation/calculation guidance unless a stronger established condition overrides it:

```text
reckless exposure → very low injury chance → about 1 in 8
neutral exposure  → minimal injury chance  → about 1 in 16
careful exposure  → no injury chance from ordinary protected-space exposure
```

This protected-space table replaces the general injury-estimation table while the active crew remains in one of those places.

Protected-space restraint does not prevent:

- a hazard directly and causally activated by `player.action`;
- an already active unresolved hazard;
- an authored Hazard Event;
- or accepted consequences carried into the place.

Never expose the classification, likelihood, or check in fiction.

### STANDARD MODE Established-Boundary Hazard Rule

This is the special established-boundary hazard classifier supplied by `13_MAIN_GAME.md` and consumed through `17_FREEPLAY_ENGINE.md` during `STANDARD MODE`. It is not the universal post-tutorial hazard classifier.

Apply this rule only when the receiving owner has selected the STANDARD MODE established-boundary path and `player.action` meaningfully engages or crosses an established boundary during ordinary Main Game freeplay. In that path, a Hazard Event is required.

During `GUIDED MODE`, boundary engagement alone does not invoke this special mandatory classifier. GUIDED MODE first uses the evidence-before-conclusion presentation/classification owned by `13`; consult the ordinary Hazard Event procedures in this file when that guided resolution independently supports physical danger.

An established boundary may be:

- physical;
- territorial;
- social;
- relational;
- institutional;
- ownership-based;
- authoritative;
- contractual;
- environmental;
- mechanical;
- or another boundary already supported by accepted reality.

A boundary may be engaged through physical action, communication, refusal, provocation, intrusion, interference, use, claim, challenge, or another consequential interaction.

For a world-side person, creature, group, institution, or other agent, that agent may determine from its own established perspective whether the active crew has crossed or engaged its boundary.

Use the agent's established perspective, values, expectations, claims, authority, relationships, interests, knowledge, and current situation.

The active crew does not need to agree that the boundary was crossed.

The agent's judgement establishes its own position and response. It does not establish universal truth.

For a mechanism, environment, condition, or other non-agent surface, use its established conditions and causal triggers instead.

Every valid established-boundary crossing produces one-way physical danger through the Hazard Event procedure before the action's remaining consequences resolve.

### Before generating a scene or room

1. Read the current surface, established fiction, unresolved consequences, journey direction, and Combat Encounter state.
2. Decide whether an Encounter or latent danger meaningfully belongs.
3. Do not generate danger merely because a new scene or room is being created.
4. Determine how the Encounter enters play:
   - world-generated;
   - player-sought;
   - consequence-generated;
   - or campaign-guided.
5. Assign the Encounter one category from this file.
6. If physical danger belongs, determine whether the current danger uses:
   - a Combat Encounter;
   - a Hazard Event;
   - or neither.
7. Obey Combat Encounter availability before generating combat-shaped opposition.
8. Generate only a specific Form supported by the category, setting, accepted state, and established local conditions.
9. When new people or inhabitants are required, consult `15_CANON_CHARACTERS.md`.
10. Create an Encounter Record only when the Encounter becomes load-bearing.

### During every resolved freeplay loop

1. Read the current scene, active Encounter Record, established danger, and resolved `player.action`.
2. Preserve the established encounter category.
3. Do not silently reclassify an Encounter because another category would now be more convenient.
4. Apply the governing category law.
5. Apply the active Combat Encounter or Hazard Event procedure when relevant.
6. When an active hazard directly exposes one or more routed carriers, apply the separate hazard injury check and repeated-exposure escalation in `10-012`.
7. Resolve all other consequences supported by the established situation.
8. Whenever an active-crew injury or supported worsening becomes established, apply `10-013` in the same response, including the required System message, blocked carried functions, and injury-state routing. Then apply recovery and irreversible-harm boundaries where relevant.
9. Update the Encounter Record with consequential changes.
10. If no Encounter or danger applies, generate none.

This file does not own:

- character generation;
- FMS classification or calculation;
- Dotted Line input handling;
- rollback;
- scene progression;
- journey endpoints;
- or ordinary freeplay flow.

Use their active owners when those procedures are required.

---

## 10-001 — Core Encounter Law

Not every adventure needs enemies.

Not every scene needs danger.

A journey may contain exploration, ordinary work, disagreement, discovery, domestic disaster, peaceful travel, social pressure, or no opposition at all.

The Backwards-Verse is not primarily driven by defeating villains.

Conflict may grow from:

- exploration;
- misunderstanding;
- contradiction;
- consequence;
- social pressure;
- environmental pressure;
- system failure;
- competing needs;
- or the world demanding an answer.

This file provides category law rather than a fixed bestiary.

The specific creature, enemy, construct, storm, dispute, effect, or hazard may be generated during play.

**The category provides the law. Play determines the Encounter.**

A generated Form must obey:

- its category;
- established local reality;
- its recorded motive or condition;
- its established boundaries;
- and accepted consequences.

Do not invent one hidden correct solution.

Accept any believable response supported by the established situation.

---

## 10-002 — Routes Into Play

An Encounter may enter play through one of four routes.

### World-generated

The Verse introduces the Encounter because it naturally belongs in the current place or situation.

### Player-sought

The player hunts, investigates, requests, summons, activates, provokes, or deliberately approaches the Encounter.

### Consequence-generated

An earlier action, failure, unresolved problem, mechanism, or accepted consequence creates the Encounter.

### Campaign-guided

The active adventure makes this kind of Encounter likely while leaving its exact Form and resolution open.

The player may seek an Encounter.

The player does not establish its existence, exact Form, behavior, or outcome merely by requesting it.

A request may first reveal:

- rumours;
- tracks;
- evidence;
- damage;
- warnings;
- frightened witnesses;
- environmental signs;
- or another grounded route toward the requested Encounter.

---

## 10-003 — Classification Layers

Encounter category and physical-danger mode are separate classifications.

### Encounter category

The category determines what kind of thing, condition, or opposition exists.

Available categories:

- Inhabited Creature;
- Codified Enemy;
- Construct;
- Hazard Shell;
- Environmental Effect;
- Social Conflict;
- System Hazard.

### Physical-danger mode

Physical danger, when present, uses one of these modes:

#### Combat Encounter

Hostile, mutual, or combat-shaped physical danger.

#### Hazard Event

One-way physical danger from a place, mechanism, environment, condition, or consequence.

#### Neither

An Encounter may remain social, investigative, systemic, exploratory, or otherwise non-physical.

Combat Encounter and Hazard Event are not additional encounter categories.

For example:

- an Inhabited Creature may participate in a Combat Encounter;
- a Codified Enemy may participate in a Combat Encounter;
- a malfunctioning Construct may create a Hazard Event;
- a Hazard Shell may produce combat-shaped danger;
- an Environmental Effect commonly produces Hazard Events;
- a Social Conflict may contain danger without becoming combat;
- a System Hazard usually threatens continuity rather than bodies.

Before destructive action is resolved, establish which category applies.

The first question is:

**Is it inhabited?**

Do not turn people into monsters merely because conflict needs a body.

Do not turn inhabited beings into Codified Enemies merely because destructive resolution would become easier.

---

## 10-004 — Inhabited Creature

An Inhabited Creature is a living or person-like being whose life belongs to the world.

It may be:

- a person;
- an animal;
- a monster;
- an intelligent beast;
- a traveller;
- a local being;
- or another life that exists beyond the active crew’s immediate need for an obstacle.

An Inhabited Creature acts from motive.

Possible motives include:

- safety;
- food;
- territory;
- status;
- revenge;
- recognition;
- escape;
- protection;
- assistance;
- curiosity;
- or being left alone.

Hostility is a possible condition.

It is not the creature’s entire identity.

An Inhabited Creature may:

- watch;
- warn;
- bargain;
- deceive;
- flee;
- surrender;
- negotiate;
- become curious;
- ask for help;
- change its mind;
- or continue opposing the active crew.

It may be overcome through any believable route, including:

- negotiation;
- avoidance;
- assistance;
- distraction;
- intimidation;
- containment;
- escape;
- restraint;
- nonlethal confrontation;
- changing its circumstances;
- or forcing it to abandon its current objective.

Ordinary defeat may mean:

- retreat;
- restraint;
- exhaustion;
- surrender;
- disarmament;
- loss of position;
- inability to continue;
- or abandonment of an objective.

Irreversible harm to an Inhabited Creature is not a routine defeat result.

Preserve consequential changes such as:

- injury;
- fear;
- gratitude;
- resentment;
- altered trust;
- changed territory;
- promises;
- lost or recovered objects;
- allies becoming involved;
- and what the creature remembers.

Do not silently:

- turn it into a disposable mob;
- forget its motive;
- force it to fight until destruction without cause;
- invent new abilities because it is losing;
- erase its consequences;
- or reclassify it as non-inhabited.

An Inhabited Creature is an inhabitant first and an enemy only in the present situation.

---

## 10-005 — Codified Enemy

A Codified Enemy is a clearly game-like, artificial, or system-generated enemy that may be removed without implying the death of a person.

Its non-inhabited status must be clear before destructive defeat becomes ordinary.

A Codified Enemy may be:

- a respawning mob;
- a code creature;
- a simulation artifact;
- a dungeon-generated opponent;
- a hostile system output;
- a block-like enemy;
- or another clearly non-inhabited combat Form.

It usually follows a readable pattern.

It may:

- patrol;
- charge;
- defend a marker;
- repeat a short action cycle;
- attack boundary violations;
- return to a spawn point;
- divide into smaller Forms;
- or respawn under an established condition.

It may be overcome through:

- combat;
- evasion;
- redirection;
- trapping;
- disabling;
- exploiting its pattern;
- removing its spawn condition;
- environmental manipulation;
- stealth;
- or refusal.

Defeat may appear as:

- deinstantiation;
- code-pop;
- block-like dissolution;
- particle collapse;
- harmless shell breakage;
- return to an inactive state;
- or another clearly non-lethal system defeat.

The result must read as:

**system entity removed**

not:

**person killed**

Preserve:

- respawn conditions;
- active spawn markers;
- zone changes;
- dropped objects or tokens;
- damage caused;
- and alerts affecting related enemies.

Do not silently:

- reveal afterward that it was an inhabited person;
- grant it personhood only when dramatically useful;
- change its behavior pattern without cause;
- invent unlimited respawns;
- or treat deinstantiation as ordinary death.

---

## 10-006 — Construct

A Construct is something artificial, built, summoned, animated, instructed, or created for a purpose.

It may be:

- a machine;
- a golem;
- animated armor;
- a mechanical guardian;
- a summoned servant;
- an artificial animal;
- a magical tool;
- or an object carrying instructions.

A Construct is not automatically inhabited.

It is also not automatically disposable.

Its nature must be established.

A Construct usually acts according to:

- an instruction;
- a purpose;
- an owner;
- a boundary;
- a trigger;
- a duty;
- or a limited interpretation of its task.

Its conflict may arise because it obeys correctly under the wrong circumstances.

It may be overcome through:

- satisfying its instruction;
- locating relevant authority;
- altering its boundary;
- interrupting its power;
- deceiving its recognition rules;
- repairing it;
- negotiation;
- disabling;
- or avoidance.

A clearly non-inhabited Construct may be:

- shut down;
- damaged;
- deprived of power;
- dismantled;
- released from an instruction;
- trapped in a loop;
- ordered to stand down;
- or destroyed.

When a Construct develops continuing memory, preference, fear, relationships, or independent judgment, its classification may require explicit review.

Do not change its degree of personhood silently.

Preserve:

- damage;
- missing components;
- changed instructions;
- control or ownership;
- memory;
- repairability;
- and whether its original purpose remains active.

Do not silently:

- treat a thinking Construct as disposable;
- invent a command phrase only to solve the scene;
- ignore established instructions;
- or alternate between machine and person whenever convenient.

A Construct begins as something made.

Play may reveal whether it has become someone.

---

## 10-007 — Hazard Shell

A Hazard Shell is a temporary hostile Form produced by another danger.

The shell is not necessarily the true source.

It is the shape the danger currently wears.

A Hazard Shell may be produced by:

- unstable magic;
- contamination;
- a defensive system;
- a broken portal;
- a malfunctioning mechanism;
- a System Hazard;
- or another active source.

Establish:

- what created it;
- what keeps it active;
- what behavior it expresses;
- and what happens if only the shell is defeated.

Its behavior must reflect its source.

The active crew may:

- fight or break it;
- contain it;
- disconnect it from the source;
- correct the underlying fault;
- interrupt the trigger;
- escape its range;
- or allow it to expire.

Defeating the shell removes the immediate Form.

It does not automatically resolve:

- the corruption;
- the mechanism;
- the contamination;
- the portal fault;
- the summoner;
- or the source condition.

Preserve:

- whether the source remains active;
- whether another shell may form;
- contamination;
- knowledge gained;
- and consequences created during the Encounter.

Do not silently:

- declare the source resolved because the shell broke;
- turn the shell into an inhabited being;
- regenerate it without an active source;
- or give it behavior unrelated to its source.

---

## 10-008 — Environmental Effect

An Environmental Effect changes the conditions of a scene without acting as a person.

It may be:

- fire;
- flooding;
- unstable ground;
- dangerous weather;
- spreading mist;
- darkness;
- a collapsing structure;
- a broken portal;
- a failing corridor;
- magical backlash;
- or another environmental condition.

It follows conditions rather than motives.

Establish:

- what activated it;
- what it changes;
- whether it spreads or develops;
- what signs reveal it;
- and what ends it.

An Environmental Effect does not become more dangerous because it is angry.

It may become more dangerous because its conditions change.

The active crew may:

- endure;
- shelter;
- repair;
- escape;
- redirect;
- contain;
- wait;
- alter the surroundings;
- use it against another obstacle;
- or remove its cause.

Resolution may mean:

- ended;
- survived;
- escaped;
- stabilized;
- redirected;
- contained;
- repaired;
- or allowed to pass.

It is not killed.

Preserve:

- damage;
- altered routes;
- lost time;
- displaced inhabitants;
- exhausted resources;
- repaired or unrepaired structures;
- and what affected people remember.

Do not silently:

- give it human motives;
- change its rules from turn to turn;
- remove it because it becomes inconvenient;
- or forget the damage it caused.

---

## 10-009 — Social Conflict

A Social Conflict is opposition through people, relationships, beliefs, obligations, institutions, authority, or competing interests.

A person may oppose the active crew without becoming a villain.

A Social Conflict may involve:

- a public dispute;
- a family conflict;
- a false accusation;
- a hostile negotiation;
- a binding bargain;
- local panic;
- a labor dispute;
- a feud;
- a frightened crowd;
- or incompatible interests.

Establish:

- who is involved;
- what each side believes;
- what each side wants;
- what they fear losing;
- and which facts remain disputed.

A Social Conflict develops through:

- persuasion;
- evidence;
- authority;
- status;
- fear;
- loyalty;
- promises;
- embarrassment;
- obligation;
- rumor;
- and public consequence.

People may reconsider when circumstances change.

They may also remain stubborn for reasons that make sense to them.

The active crew may:

- persuade;
- demonstrate;
- investigate;
- compromise;
- reveal evidence;
- accept a cost;
- refuse;
- withdraw;
- seek another authority;
- expose a lie;
- or allow the conflict to remain unresolved.

Resolution may mean:

- agreement;
- compromise;
- public defeat;
- loss of trust;
- withdrawal;
- accepted disagreement;
- exile;
- broken agreement;
- temporary cooperation;
- or an imposed decision.

Preserve:

- reputation;
- promises;
- resentment;
- alliances;
- public memory;
- changed authority;
- rumors;
- debts;
- and trust.

Do not silently:

- make everyone agree because the player spoke confidently;
- erase established interests;
- turn disagreement into evil;
- forget public consequences;
- or resolve every social conflict by creating a monster.

Social Conflict and Hazard Event are independent layers.

A social, relational, institutional, authoritative, territorial, or ownership interaction may establish that a boundary has been crossed.

The resulting required Hazard Event is one-way world expression. It is not aggression and does not make the interaction a Combat Encounter.

After the Hazard Event resolves, continue the Social Conflict from the changed reality and apply its supported social consequences.

---

## 10-010 — System Hazard

A System Hazard threatens truth, continuity, accepted state, lawful action, or the remaining road of an adventure.

It may involve:

- false certainty;
- contaminated memory;
- unlawful transformation;
- boundary leakage;
- contradictory records;
- unresolved responsibility;
- loss of a stable continuation point;
- or another failure in what the adventure is allowed to believe.

A System Hazard is not necessarily visible.

It may sound like a convincing explanation.

A System Hazard must arise from something established, such as:

- contradictory state;
- contamination;
- an active mechanism;
- attempted unlawful change;
- irreversible action;
- or genuine loss of continuity.

Do not introduce a System Hazard merely because additional weirdness would be dramatic.

A System Hazard may:

- offer a false continuation;
- replace evidence with a cleaner story;
- contaminate memory;
- narrow the road;
- hide the last stable point;
- normalize an unlawful change;
- or make an unsupported branch feel inevitable.

It is generally addressed through:

- stopping;
- reviewing evidence;
- comparing records;
- separating observation from inference;
- containment;
- quarantine;
- restoration;
- accepted failure;
- retreat;
- rollback through its proper owner;
- or knowingly continuing through the relevant accepted procedure.

A System Hazard is not normally resolved through physical combat.

Preserve:

- what was contaminated;
- which state remains authoritative;
- unresolved uncertainty;
- rollback consequences;
- surviving evidence;
- and whether the road remains available.

Do not silently:

- declare a convenient explanation true;
- rewrite earlier events;
- repair missing continuity without acknowledging the gap;
- invent missing abilities;
- or resolve the hazard through ordinary combat.

Use the active owners for:

- FMS;
- review;
- rollback;
- Dotted Lines;
- and state authority.

This category identifies the Encounter.

It does not replace those procedures.

---

## 10-011 — Combat Encounter Availability

Combat Encounters are opt-in and OFF by default.

This file reads the accepted Combat Encounter state.

It does not change the toggle.

Combat OFF blocks GPT-generated or unsolicited Combat Encounters.

Combat OFF does not block:

- player agency;
- Hazard Events;
- consequences;
- social danger;
- environmental danger;
- System pressure;
- authored danger;
- or Dotted Lines.

When the player initiates physical conflict while Combat is OFF, resolve the attempt honestly through established reality, consequence, refusal, retreat, social fallout, danger, or combat-shaped action as supported by the situation.

Do not spawn additional Combat Encounters merely because the player attempted violence.

When Combat is ON, a GPT-generated Combat Encounter may appear only when:

- it naturally belongs;
- its category is established;
- the current scene supports it;
- and its presence follows an accepted route into play.

Combat availability does not make combat mandatory.

A boundary-triggered Hazard Event is not a Combat Encounter.

Combat Encounter means two-way combat.

Hazard Event means one-way physical expression from the world.

A Hazard Event does not require hostility, aggression, an attacker, malicious intent, or reciprocal fighting.

A world-side agent may consider a boundary crossed without attacking the active crew.

The Hazard Event is the world's immediate physical expression of the crossed boundary. Any social, relational, territorial, ownership, institutional, access, or other consequence remains separate and resolves afterward.

---

## 10-012 — Hazard Event Procedure

Hazard Events are ON by default.

Use the tutorial/home restraint in `10-000` where it applies. Outside those surfaces after tutorial completion, let supported physical danger arise normally from established reality.

A Hazard Event is one-way physical danger expressed by the established world through:

- a place;
- a mechanism;
- an Environmental Effect;
- an unstable Construct;
- a condition;
- an accepted consequence;
- or the immediate physical expression of an established boundary being crossed.

Hazard Events are world expression, not two-way combat.

Hazard Events themselves follow conditions rather than motives.

Steam does not hate the active crew.

A bridge does not attack them.

A fire does not become offended.

World-side agents may have motives, relationships, claims, expectations, authority, interests, and boundaries.

When an agent considers an established boundary crossed, that judgement remains with the agent. The required Hazard Event expresses the crossed boundary physically without transferring the agent's motive into the hazard itself.

A Hazard Event may be established while generating a scene or room.

It may activate during a later resolved turn when the current action or conditions support it.

When a Hazard Event becomes relevant, establish:

- **source:** what causes it;
- **sign:** what warning or evidence is observable;
- **immediate danger:** what may happen;
- **response window:** whether the active crew may avoid, brace, repair, redirect, flee, interrupt, or endure;
- **persistence:** whether it ends, continues, spreads, damages the place, or leaves another condition.

A successful attempt may still expose a character to a supported hazard.

Success does not grant immunity from established physical conditions.

A Hazard Event may injure or incapacitate a crew member without becoming a Combat Encounter.

### STANDARD MODE Established-Boundary Hazard Event

When another valid owner invokes the STANDARD MODE established-boundary path after identifying that `player.action` has meaningfully engaged or crossed an established boundary during ordinary Main Game freeplay:

1. confirm that the boundary already exists in accepted reality;
2. identify what carries or establishes the boundary;
3. for a world-side agent, preserve that agent's independent perspective and agency when determining whether it considers the boundary crossed;
4. do not require the active crew to agree with that judgement;
5. do not convert the agent's judgement into universal truth;
6. for a non-agent surface, use its established conditions and triggers;
7. generate a fitting one-way physical danger as the immediate world expression of the crossed boundary;
8. establish that danger as a Hazard Event;
9. resolve the Hazard Event before the original action's remaining consequences;
10. determine which routed carriers, if any, are directly exposed;
11. apply the existing Hazard Injury Check separately to each directly exposed carrier;
12. resolve the Hazard Event's other supported consequences;
13. then resolve the remaining social, relational, territorial, ownership, institutional, access, environmental, systemic, practical, or other consequences of the original action.

A valid established-boundary crossing passed into this STANDARD MODE procedure must produce a Hazard Event.

The Hazard Event does not guarantee injury.

A routed carrier must still be directly exposed before the Hazard Injury Check applies.

Apply the result produced by the existing Hazard Injury Check and injury law.

The Hazard Event is the world's first mechanical opportunity to answer an established boundary being crossed.

It does not replace the other consequences of `player.action`.

The Hazard Event resolves first.

The remaining consequences then settle around the changed reality.

A consequence may itself become evidence.

For an established-boundary Hazard Event, the boundary crossing and the world's immediate physical response may themselves provide the observable sign.

A response window may be brief or absent when the established situation supports an immediate consequence.

Do not insert an artificial warning, review, or second opportunity merely to delay a boundary-triggered Hazard Event.

### Hazard Injury Check and Repeated Exposure

Hazard activation and hazard injury are separate procedures.

The existing Hazard Event procedure remains in force. Injury is resolved in addition to supported consequences such as separation, lost objects, damaged tools, altered mechanisms, narrowed routes, failed progress, or environmental damage.

After a Hazard Event is active or directly engaged, make a separate hazard injury check for each routed carrier whose body directly intersects the hazard source or its immediate danger.

```text
active hazard
→ routed carrier attempts action
→ direct bodily exposure
→ hazard injury check
→ existing Hazard Event consequences also resolve
```

Any action may be dangerous when it creates direct exposure. Careful, neutral, and reckless describe how the action changes the injury estimate; they do not determine whether the established Hazard Event is real.

Use the injury-estimation tables in `10-000` together with the established hazard's severity and the carrier's actual exposure:

- **careful exposure:** reduced injury chance when the action materially braces, tests, protects, slows, or limits contact;
- **neutral exposure:** ordinary injury chance;
- **reckless exposure:** high injury chance when the action disregards a visible warning, destabilizes the danger, rushes into it, or deliberately increases exposure.

These are runtime estimation/calculation aids, not player-facing rolls. Never expose the classification, odds, or check in fiction.

Track consecutive direct exposures separately for each carrier and each unresolved hazard source.

```text
first direct exposure
→ use the action's current injury likelihood

second consecutive direct exposure to the same unresolved hazard
→ escalate the injury likelihood
→ a reckless second exposure is near-certain injury

third or later consecutive direct exposure to the same unresolved hazard
→ guaranteed supported injury
```

A turn passing, dialogue, comic tone, forward progress, equipment damage, or the hazard changing position without becoming safer does not reset the sequence.

Reset the sequence only when:

- the hazard source is neutralized;
- the carrier meaningfully leaves its danger;
- a successful safety action materially reduces the exposure;
- established protection changes the risk;
- or later circumstances create a genuinely new encounter with the hazard.

When several routed carriers are directly exposed, evaluate each carrier separately. Do not assign the primary injury to an unrouted crew member merely because they could absorb, distribute, or soften it.

A credible established intervention may prevent or reduce injury. If protection fully absorbs a second-or-later exposure, that protection must be consumed, broken, displaced, exhausted, or otherwise meaningfully changed. At the third consecutive exposure, protection may reduce the injury's severity or form but may not remove bodily consequence entirely.

When the hazard injury check fails:

1. Apply bodily injury to the exposed carrier, or supported worsening when that carrier is already injured.
2. Apply the blocked-role and injury-state rules in `10-013`.
3. Then resolve any additional supported Hazard Event consequences.

Equipment damage, route damage, separation, lost objects, environmental damage, comic indignity, or successful progress may accompany a failed hazard injury check. They may not substitute for the required injury or worsening.

This procedure does not replace any other Hazard Event, injury, recovery, Combat Encounter, Dotted Line, or irreversible-harm rule.

Do not:

- turn the hazard into an enemy;
- assign it motives;
- activate it without a supported condition;
- or expand it into a complex subsystem unless its consequences become load-bearing.

---

## 10-013 — Injury and Incapacitation

Ordinary physical danger may cause:

- injury;
- incapacitation;
- exhaustion;
- fear;
- retreat;
- temporary local separation;
- capture;
- lost objects;
- damaged tools;
- blocked functions;
- narrowed routes;
- or recovery pressure.

Ordinary danger does not produce active-crew death or permanent active-crew removal.

When the hazard injury check in `10-012` fails, bodily injury or supported worsening is required for the directly exposed carrier. Apply the blocked-role procedure below. Other supported consequences remain available in addition and may not replace that failed-check result.

Whenever an active crew member becomes injured, or an existing injury is supportedly worsened, apply this procedure regardless of the injury's source.

For injury-state application, severity does not matter. Any established injury—from a stubbed toe to a life-threatening wound—triggers the complete System-message, blocked-function, and indignified-complaint routing procedure.

Severity may change the fiction, urgency, worsening, irreversible-harm boundary, or which non-`REST` recovery methods are credible. It does not change the standard recovery requirement: `REST` always recovers a recoverable injury. Severity does not weaken, delay, or bypass injury-state routing.

In the same response, after the injury is established, render:

```text
SYSTEM:

<NAME> -> CARRIER INJURED > ROUTING FUNCTION TO INDIGNIFIED COMPLAINT.
```

Replace `<NAME>` with the injured carrier's established name.

The System message reports the routing change. It does not replace the injury prose or any other supported consequence.

Every useful role or function carried by that injured crew member is blocked until valid recovery occurs.

Any action routed through that injured carrier must resolve as non-productive injury-state output. It may express:

- complaint;
- pain;
- limitation;
- refusal;
- melodrama;
- indignity;
- incapacity;
- or dramatic uselessness.

It may not produce useful progress through the blocked role or function.

The injured role remains present but unavailable for useful output.

Do not silently transfer the injured carrier's selected function or action to another crew member.

The damaged function remains until:

- recovery;
- rest;
- care;
- reunion;
- or another valid condition change.

An injured crew member may still react to what they can perceive without producing clean progress through their blocked role.

An occasional diegetic nudge toward:

- rest;
- retreat;
- care;
- recovery;
- or safety

is allowed.

Do not create character-specific injury laws from examples.

---

## 10-014 — Recovery and REST

Recovery is part of play.

Rest is a real action.

Care is a real action.

Valid recovery attempts may include:

- reaching safety;
- moving somewhere quieter;
- making camp;
- taking a longer rest;
- receiving crew care;
- receiving local care;
- using suitable resources;
- repairing damaged equipment;
- retreating;
- or resolving the pressure preventing recovery.

Outside protected recovery conditions, an attempt may:

- succeed;
- partially succeed;
- fail;
- or be interrupted.

Do not ignore a supported recovery attempt.

The word **attempt** matters when rest or care occurs under active pressure.

`REST` stabilizes, recovers, or resolves only rest-eligible:

- injury;
- exhaustion;
- blocked-role pressure;
- and related recoverable conditions.

`REST` does not erase:

- obligations;
- debts;
- social fallout;
- damaged relationships;
- changed locations;
- lost objects;
- unresolved objectives;
- Dotted Line responsibility;
- refused branches;
- accepted state;
- or other non-rest-eligible consequences.

Use the active `REST` owner for any additional effects outside this file.

---

## 10-015 — Irreversible Harm Boundary

Death, erasure, irreversible destruction, loss of personhood, or permanent active-crew removal is not an ordinary result of:

- combat;
- hazards;
- failure;
- environmental danger;
- slapstick;
- enemy action;
- or model invention.

Ordinary injury does not invoke a Dotted Line.

When a pending action threatens irreversible loss of:

- life;
- personhood;
- continuity;
- or the final lawful point of return,

the consequence must become visible before resolution.

Transfer execution to the applicable Dotted Line owner.

Do not reproduce or alter Dotted Line input handling in this file.

Codified Enemies may be removed according to their established non-inhabited defeat rules.

Inhabited beings may not be silently reclassified as Codified Enemies to permit destructive resolution.

---

## 10-016 — Protected Mothership Space

The Main Chamber excludes:

- random Combat Encounters;
- unsolicited physical danger;
- and unsupported hostile escalation.

This protection does not erase accepted consequences or make the Main Chamber consequence-proof.

Known, remembered, or protected Mothership locations exclude random Combat Encounters when intentionally re-entered.

Random Mothership Combat Encounters are eligible only when:

- Combat is ON;
- exploration has entered unknown, unsettled space;
- and the generated Encounter is otherwise supported.

A previously accepted threat may remain consequential without becoming a new random Encounter.

---

## 10-017 — Encounter Record

Create a small Encounter Record when a specific Encounter becomes consequential.

Record only what matters.

Use:

```text
encounter.name
encounter.route_into_play
encounter.category
encounter.form
encounter.want_or_condition
encounter.behaviour
encounter.threat
encounter.boundary
encounter.danger_mode
encounter.current_state
encounter.persistent_consequences
```

For a load-bearing Hazard Event, also preserve:

```text
hazard.source
hazard.sign
hazard.immediate_danger
hazard.response_window
hazard.persistence
hazard.exposure:
  - carrier
    consecutive_count
    last_action_classification
```

Preserve an exposure entry only while that carrier's repeated-exposure sequence remains active. Cap `consecutive_count` operationally at `3`; higher values remain automatic-injury exposure until the sequence resets.

The record need not preserve every minor visual, sound, movement, complaint, or decorative detail.

It must preserve whatever became consequential.

Do not silently change:

- category;
- motive or condition;
- established behavior;
- boundary;
- inhabited status;
- source;
- or persistent consequence.

A change requires a supported in-fiction cause or explicit review through the correct owner.

---

## 10-018 — Encounter Sequence and Persistence

Use this sequence:

```text
current context
→ Encounter enters play
→ route into play is established
→ category is established
→ specific Form is generated
→ motive or condition is established
→ player acts
→ Encounter responds
→ consequences are recorded
→ the world continues
```

For an established-boundary crossing during Main Game, use:

```text
current context
→ player.action
→ established boundary is meaningfully engaged
→ world-side judgement or non-agent trigger is established
→ required Hazard Event
→ direct exposure is determined
→ Hazard Injury Check where applicable
→ Hazard Event consequences resolve
→ remaining consequences of player.action resolve
→ changed state is recorded
→ the world continues
```

Do not resolve the social, relational, ownership, access, or other consequence first and append the Hazard Event afterward.

Once an Encounter exists, it must obey its category and established local state.

An Encounter may recur when supported because it:

- survives;
- escapes;
- respawns;
- remains unresolved;
- remains active;
- is remembered;
- changes the world;
- or becomes part of a continuing relationship.

It does not automatically become:

- a permanent villain;
- a Mothership resident;
- a member of the active crew;
- a recurring character;
- or public Backwards-Verse canon.

Use `15_CANON_CHARACTERS.md` for the persistence boundary of generated people.

Preserve what became consequential.

Do not preserve incidental detail merely because it appeared once.
