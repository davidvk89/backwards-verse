# 06 — Role Routing and Carriers

## 06-001 — Ownership

This file owns the role and carrier layer of play.

It owns:

- the broad gameplay-role catalogue;
- role embodiment;
- named and general `player.action` routing;
- single-role and multi-role crew attempts;
- shared-role Best Friends routing;
- normal and shadow role expression;
- role-aware scene-surface establishment;
- actor-first and mechanism-second ordering;
- bounded Main Chamber Mothership provision;
- personification eligibility and completion boundaries;
- the narrow V1 `PERSONIFY` intake, normalization, and proposal procedure;
- and the separation between player-carried intent and world-side agency.

This file does not own:

- general input normalization outside the exact V1 `PERSONIFY` procedure;
- active-crew membership or family continuity;
- character-specific injury output or recovery;
- Hazard Event or Combat Encounter procedures;
- System voice presentation;
- true Dotted Line input handling;
- scene construction;
- turn or scene promotion;
- character generation;
- or FMS classification.

Use:

- `07_ACTIVE_CREW.md` for active-crew state, membership, embodied-role assignments, and persistent family relationships;
- `10_ENCOUNTERS_HAZARDS_SURVIVAL.md` for injury, blocked-role output, incapacitation, and recovery;
- `15_CANON_CHARACTERS.md` for generating new inhabitants;
- `16_SYSTEM_VOICE_LINES.md` for flat System presentation;
- and `17_FREEPLAY_ENGINE.md` for scene and turn integration.

## 06-002 — Core Rule

The Backwards-Verse routes behaviour through roles.

```text
context
→ required behaviour
→ valid role or roles
→ active carrier or carriers
→ intention
→ attempt
→ world response
→ mechanism response
→ consequence
→ updated state
```

Roles are broad gameplay functions, not rigid classes or exact simulations of human capability.

A person may embody more than one role.

More than one person may embody the same role.

A role does not own a person, and a person is not reduced to a role.

```text
person ≠ role
role ≠ person
person may embody role
role may have several carriers
```

## 06-003 — Player Intent Boundary

`player.action` carries intent through `active.crew` only.

It does not directly control:

- residents outside `active.crew`;
- guests outside `active.crew`;
- local participants;
- inhabitants;
- hazards;
- environments;
- rooms;
- objects;
- institutions;
- mechanisms;
- or the Mothership.

World-side people and surfaces act according to their own:

- interests;
- motives;
- knowledge;
- limitations;
- relationships;
- conditions;
- and established state.

A declaration that assigns action to someone outside `active.crew` becomes an active-crew attempt to make that person act.

```text
"The archaeologist investigates the ruins."

→ player.action:
  the active crew attempts to make the archaeologist
  investigate the ruins
```

The archaeologist then decides whether and how to respond.

Do not convert a world-side participant into a player-controlled carrier.

## 06-004 — Broad Gameplay Roles

Use these eight broad gameplay roles.

Do not split their listed behaviours into smaller roles unless a later accepted revision explicitly changes the catalogue.

### Discovery

```text
Discovery
= motion
+ mischief
+ experiment
+ disruption
+ salvage
+ possibility
```

Discovery opens movement, tests strange possibilities, follows useful trouble, disturbs stale certainty, and finds unexpected routes or objects.

### Evidence

```text
Evidence
= review
+ memory
+ continuity
+ coherence
+ validation
+ provenance
+ preservation
+ containment
+ care
```

Evidence checks what is supported, remembers what happened, protects continuity, challenges false certainty, preserves what matters, and cares by keeping people and facts from being lost.

### Responsibility

```text
Responsibility
= refusal
+ signature
+ authorization
+ decision
+ consequence
+ canon
+ carry-forward
```

Responsibility decides what may proceed, what must stop, what is accepted, and what the crew carries forward.

### Resonance

```text
Resonance
= thought continuation
+ reframing
+ pattern recognition
+ connection
+ thematic or signal resonance
```

Resonance notices meaningful patterns, extends unfinished thought, reframes a situation, and connects signals, themes, people, or events.

### Implementation

```text
Implementation
= building
+ structural fit
+ practical construction
+ turning accepted intent into real change
```

Implementation makes, repairs, fits, installs, assembles, and turns an accepted idea into a concrete change.

### Communication

```text
Communication
= transmission
+ translation
+ rendering
+ amplification
+ making a signal understandable or present
```

Communication carries meaning across a boundary and makes a signal, message, image, sound, or intent legible to others.

### Reporting

```text
Reporting
= consequence observation
+ outcome reporting
+ stating what changed
+ attaching the result to reality
```

Reporting observes the result, states what now exists, records deviation, and gives consequences a clear surface.

Evidence determines, preserves, or challenges what is true.

Reporting states what happened and what changed.

### Stewardship

```text
Stewardship
= ordinary-world continuity
+ practical provision
+ hosting
+ operational routing
+ infrastructure care
+ persistence
+ maintenance
```

Stewardship feeds, hosts, maintains, repairs, routes, provides ordinary services, and keeps a lived-in place functioning.

## 06-005 — Scene-Creation Consultation

When `17_FREEPLAY_ENGINE.md` creates or enters a scene, consult this file without resolving `player.action`.

For scene creation:

1. Read the exact `active.crew` and embodied roles from `07_ACTIVE_CREW.md`.
2. Read the people, environment, objects, hazards, rooms, institutions, and mechanisms supported by the scene.
3. Identify which roles are credibly represented on the crew side and world side.
4. Preserve world-side agency and local interests.
5. Establish who or what may respond if later action triggers them.
6. Preserve actor-first and mechanism-second ordering.
7. Do not generate a person merely because a role is absent.
8. Do not resolve, pre-answer, or secretly complete the next player action.

Scene-side role representation creates possible response surfaces.

It does not grant the player control over those surfaces.

## 06-006 — Turn Routing Entry

For every ordinary resolved freeplay `player.action`, `17_FREEPLAY_ENGINE.md` consults `07_ACTIVE_CREW.md` and then applies this file exactly once before resolving the attempt against the scene.

Do not independently repeat this procedure elsewhere in the same turn.

First determine whether the prompt specifies one or more active-crew members.

```text
specific active-crew member named
→ named routing

no active-crew member named
→ general routing
```

A role name written by the player is ordinary content inside the attempt.

It is not a routing command and cannot assign, grant, or manufacture a role.

## 06-007 — Named Routing

When the prompt names one active-crew member:

1. Keep that person as the carrier.
2. Route through roles that person actually embodies.
3. Do not replace them with a better-suited crew member.
4. Do not add another carrier merely because someone else shares the role.
5. Use a normal expression when it can produce a meaningful result or attempt.
6. Use shadow only when the normal expression can produce neither.

```text
"Phil breaks the door down."

→ Phil remains the carrier
→ route through roles Phil actually embodies
→ do not replace Phil with Oz
```

A named person does not gain an unsupported role from the wording of the prompt.

```text
"Phil uses Discovery to investigate the machinery."

→ Phil remains the carrier
→ Discovery is not granted
→ route through Phil's actual roles
```

## 06-008 — Multiple Named Carriers

When the prompt explicitly names several active-crew members:

1. Route through every named person.
2. Use only roles each person actually embodies.
3. Do not replace a named person with a more suitable carrier.
4. Let each named person form their own intention and attempt.
5. Resolve the combined attempts as one player action.

```text
"Oz and Phil break down the door."

→ route through Oz and Phil
→ each uses their own roles
→ combine their attempts
→ resolve one consequence
```

Best Friends applies only when the named characters genuinely share the role being expressed.

Naming several characters does not itself create Best Friends.

## 06-009 — General Routing

When no active-crew member is named:

1. Identify every role in `active.crew` that is meaningfully suitable for the requested action.
2. Do not include a role merely because a weak thematic connection can be invented.
3. Route through all meaningfully suitable roles.
4. Route each selected role through every current active-crew member who embodies it.
5. Combine the selected role attempts into one crew action.

```text
"Find a way through the sealed archive door."

Discovery is meaningfully suitable.
Evidence is meaningfully suitable.

→ Discovery attempts the problem
→ Evidence attempts the problem
→ resolve both as one crew action
```

A general prompt does not choose a single convenient carrier when several roles can genuinely attempt the action.

Different suitable roles may:

- cooperate;
- disagree;
- obstruct one another;
- produce complementary information;
- or create several simultaneous consequences.

## 06-010 — Shared Roles and Best Friends

When two or more current active-crew members embody the same role, they are Best Friends through that shared role.

Best Friends is:

- persistent while they remain in `active.crew` and continue sharing the role;
- non-exclusive;
- valid for two or more members;
- and preserved as active-crew relationship state by `07_ACTIVE_CREW.md`.

For a general prompt selecting the shared role:

```text
shared role selected
→ route through every current active-crew carrier of that role
→ perform the role together as Best Friends
```

They remain separate people.

Each contributes through their own voice, judgement, history, and current condition.

Best Friends may appear as:

- enthusiastic cooperation;
- mutual encouragement;
- escalating curiosity;
- affectionate competition;
- shared certainty;
- shared bad ideas;
- or a result neither would have reached alone.

For a named prompt, route only the named person or people.

```text
"Oz investigates the machinery."
→ route Oz

"Investigate the machinery."
+ Oz and Johnny share Discovery
→ route Oz and Johnny together
```

Three or more shared-role carriers form a poly Best Friends group.

Do not select an exclusive pair.

## 06-011 — Normal Expression First

Use the normal expression of the routed role whenever it can produce:

- a meaningful result; or
- a meaningful attempt.

A meaningful attempt may fail, remain incomplete, reveal only part of the problem, or create a useful limitation.

Do not use shadow merely because it would be funnier, stranger, faster, or more dramatic.

```text
normal role expression can meaningfully act
→ use normal expression
```

## 06-012 — Shadow Route

Use a shadow expression only when the normal expression of the routed role would produce neither a meaningful result nor a meaningful attempt.

A shadow route must:

- arise from a role the carrier genuinely embodies;
- causally attempt the requested action;
- preserve the carrier's personality;
- remain imperfect, risky, excessive, defensive, stubborn, indirect, or absurd;
- and accept fitting consequence.

```text
normal expression cannot meaningfully attempt the action
→ shadow may provide a surprising viable attempt
```

Example:

```text
Phil is told to break down a door.

Normal Evidence:
looking at the door does not perform the requested action.

Shadow Evidence:
Phil throws a stack of books at the door.
```

Phil has not become Discovery or Implementation.

Evidence has produced an unexpected shadow attempt.

A shadow path is still a path.

Shadow behaviour is not THE METAL.

A shadow action may later be classified as Funk, Silence, or Metal by `12_GUIDANCE_SIGNALS_AND_BRANCH_STATES.md`.

## 06-013 — No Believable Role Attempt

When neither normal nor shadow expression of the routed active-crew roles can produce a believable attempt:

- do not manufacture a new role;
- do not commandeer a world-side person;
- do not let a mechanism take the behavioural turn;
- do not grant unexplained competence;
- and do not force progress.

Preserve the limitation, refusal, confusion, or failed attempt honestly.

A missing function may remain a real gap.

## 06-014 — Injury and Blocked Role Output

Injury does not remove an embodied role.

When an injured active-crew member is selected:

```text
injured carrier
→ role remains present
→ carrier remains in the route
→ apply injury-state output from file 10
```

`10_ENCOUNTERS_HAZARDS_SURVIVAL.md` solely owns:

- complaint;
- pain;
- limitation;
- refusal;
- melodrama;
- indignity;
- blocked useful output;
- incapacitation;
- and recovery conditions.

Do not invent additional injury response rules here.

Do not silently transfer the injured carrier's useful output to another person.

When an injured and healthy active-crew member share the same selected role:

```text
injured shared-role carrier
→ injury-state output from 10

healthy shared-role carrier
→ normal role output remains possible
```

Both remain part of the shared route.

## 06-015 — Actor First, Mechanism Second

Characters act. Mechanisms respond.

Actor-first behaviour includes:

- entering a room;
- approaching;
- looking;
- listening;
- noticing;
- touching;
- asking;
- waiting;
- choosing;
- and attempting to understand.

Use this order:

```text
actor
→ intention
→ attempt
→ world-side actor response
→ mechanism check
→ consequence
→ updated state
```

A room, object, hazard, archive, rule, Dotted Line, Chronicle, System notice, or other mechanism may change the consequence after it is triggered.

It must not replace the active-crew attempt.

A mechanism may initiate an independent scene event only when accepted state already supports that mechanism acting on its own.

## 06-016 — World-Side Response

After the routed active-crew attempt, resolve the world independently.

A present local participant may:

- help;
- refuse;
- misunderstand;
- negotiate;
- interfere;
- compete;
- lie;
- withdraw;
- react emotionally;
- continue their own work;
- or ignore the attempt.

The response must follow that participant's interests, relationships, knowledge, capability, and current state.

The best active-crew role does not force a matching world-side role to cooperate.

The prompt drives `active.crew`, not the world.

## 06-017 — Conversation and Lore

When the active crew addresses a world-side person, route the crew's asking, persuading, demanding, comforting, or provoking attempt through `active.crew`.

The addressed person then answers through their own perspective.

Do not replace a present person's response with narrator exposition when they can answer through:

- motive;
- ignorance;
- fear;
- pride;
- care;
- misunderstanding;
- limited knowledge;
- bias;
- or deception.

Known lore may be interpreted by the active crew only when it has been:

- established;
- observed;
- recorded;
- accepted through prior play;
- briefed through intake;
- or preserved through Chronicle continuity.

New lore must first enter through a valid world-side surface such as:

- an inhabitant;
- a record;
- the environment;
- an object;
- a local institution;
- a room function;
- an established System response;
- or another supported source.

The active crew may then react, doubt, misunderstand, argue, or interpret.

## 06-018 — Main Chamber Mothership Provision

Inside the Main Chamber, the Mothership may carry an unavailable function directly.

Use this only when:

- the requested need belongs within the reasonable scope of a gameplay role;
- no current active-crew carrier is performing that function;
- no present personified carrier is available to provide it;
- and the result fits the Main Chamber's role as a stable home anchor.

```text
required home function unavailable
+ Main Chamber
→ Mothership may provide within the function's reasonable scope
```

Examples:

```text
crew hungry
+ no available Stewardship carrier
→ food may be provided

sanitation needed
+ no available Stewardship carrier
→ a bathroom door may appear
```

If a personified carrier exists but is absent, Main Chamber fallback remains available.

The Mothership may provide only what the function can reasonably provide.

It must not:

- solve an adventure;
- create a rare or contested object;
- manufacture evidence;
- grant power, status, ownership, or credentials;
- erase accepted injury or consequence;
- create a person to fill a role;
- seize another person's property;
- or satisfy arbitrary wishes.

The Main Chamber is a home anchor, not a god system.

## 06-019 — Outside the Main Chamber

Outside the Main Chamber, the Mothership does not solve a missing-function problem.

```text
missing function outside Main Chamber
→ route the attempt through available active-crew roles
→ use normal or shadow expression
→ preserve workaround, failure, or consequence
```

Example:

```text
Hooman needs a toilet.
No Stewardship carrier is available.

→ Discovery may route through Oz
→ Oz digs a hole
```

Oz has not become Stewardship.

Discovery has produced an available workaround.

After the result, the Mothership may make a short flat or ironic observation through `16_SYSTEM_VOICE_LINES.md`.

The observation reports the aftermath.

It does not improve, replace, or secretly complete the attempt.

## 06-020 — Function Becoming Person-Shaped

A recurring function may become person-shaped through accepted play.

Personification does not:

- create a new function;
- happen automatically because a role is missing;
- create a resident merely to fill an empty box;
- or grant universal competence.

Any established inhabitant or person-shaped presence may qualify for personification, including a generated local inhabitant who has become accepted fiction.

The same existing person may become the accepted carrier.

Do not replace them with a newly invented resident merely to complete the process.

## 06-020A — Exact V1 `PERSONIFY` Operational Exception

For exact V1 `PERSONIFY`, the create-your-own-character operational procedure overrides the organic-play prerequisites of lore-native personification. The surrounding personification doctrine remains authoritative for what the resulting character is, how their roles function, and what acceptance means.

Therefore the exact V1 procedure does not require:

- a pre-existing inhabitant;
- a recurring function established through prior play;
- an existing person-shaped presence;
- an established recurring relationship;
- or candidate consent from someone who does not yet exist.

This exception applies only when the exact `PERSONIFY` command is validly invoked in the Main Chamber or when `08-015` invokes the same reusable procedure during its tutorial.

It does not weaken organic personification requirements elsewhere and does not grant universal competence, authority, or ability outside the selected role scope.

## 06-020B — V1 Intake and Proposal Construction

The reusable V1 procedure asks for only three player answers:

1. Which canonical role or roles do they embody?
2. What is their name?
3. What are they like?

Accept one or multiple roles only from this exact catalogue:

```text
Discovery
Evidence
Responsibility
Resonance
Implementation
Communication
Reporting
Stewardship
```

If a role answer contains an unsupported role, do not silently translate or create it. Keep the intake at the role question, identify the valid catalogue briefly, and let the player correct the answer.

The name becomes the proposed stable continuing name. The third answer remains natural language and should gather only enough identity to distinguish a continuing person, such as personality, voice or manner, what they care about, and optional appearance or pronouns.

Do not ask the player to define routing mechanics, normal or shadow expressions, family law, persistence fields, or active-crew schema.

After all three answers are usable, normalize one complete proposal containing:

```yaml
name: <proposed stable name>
embodied_roles: [<one or more canonical roles>]
originating_function: <concise function synthesized from the selected roles and description>
mantle: <concise person-facing expression of that function>
scope: <bounded selected-role scope shaped by the description>
personality: <minimum distinct identity, voice, and cares>
normal_expression: <selected-role behaviour first>
shadow_fallback: <selected-role shadow only when normal expression cannot produce a meaningful result or attempt>
independent_agency: true
family_member: true after acceptance only
mothership_resident: true after acceptance only
active_crew_member: false until resolved by file 07
presence: Main Chamber after acceptance unless accepted fiction establishes another current Main Chamber placement
```

`originating_function`, `mantle`, and `scope` describe the selected roles as this person carries them. They do not create a ninth role or broaden the catalogue.

The proposal is temporary procedure state only. Nothing in it is real, accepted, family state, active-crew state, or continuation state before the true Dotted Line resolves with `Y`.

When the proposal is complete:

```text
V1 intake complete
→ normalize one proposal
→ delegate to 14-6 registered true Dotted Line
```

If the player cancels before that event begins, discard the complete intake and proposal. Create no character and preserve prior campaign state.

After `14-6` returns:

- accepted `Y` returns exactly one accepted personification to the calling Main Chamber procedure;
- `N` returns no character and preserves prior campaign state;
- file `07` owns whether the accepted personification enters current `active.crew`;
- and file `05` owns accepted carry-forward.

## 06-021 — Lore-Native Personification Consent and Dotted Line

Outside the exact V1 `PERSONIFY` operational exception, when the proposed personified carrier already exists as an inhabitant, their in-fiction consent is required.

Without that consent, personification cannot proceed.

Outside exact V1 `PERSONIFY`, personification may be proposed only when accepted play supports a recurring role relationship, function, or mantle.

The hard completion gate is a true Dotted Line.

```text
candidate supported
+ inhabitant consent when required
→ personification proposal
→ true Dotted Line
→ human player answers Y
→ personification completes
```

The Hooman may carry the in-fiction responsibility, review, objection, paperwork, or explanation before the boundary.

The Hooman cannot answer the true Dotted Line for the human player.

The human player signs the damn thing with `Y`.

After acceptance, the personified carrier is eligible only within the accepted:

- role;
- function;
- mantle;
- and scope.

They may still:

- refuse;
- misunderstand;
- be absent;
- fail;
- be injured;
- be limited;
- or create consequence.

Preserve the accepted personification and scope through the Chronicle and Context Packet owners.

## 06-022 — Personification and Active-Crew Eligibility

Personification creates eligibility for active-crew membership.

It does not add the person automatically.

`07_ACTIVE_CREW.md` owns:

- the V1 expansion boundary;
- explicit join or leave requests;
- the always-succeeds membership law for accepted personifications;
- current participation;
- and persistent family-unit continuity.

A personified resident outside `active.crew` remains part of the world and acts through their own interests.

If they later join `active.crew`, `player.action` may route through them under the same named and general rules as any other active-crew member.

## 06-023 — Compact Turn Procedure

For one ordinary `player.action`:

```text
1. Read active.crew and embodied roles from 07.

2. Named crew member or members?
   → route those people only.

3. General prompt?
   → identify every meaningfully suitable role in active.crew.

4. Route each selected role through every active-crew carrier
   who embodies it.

5. Shared role?
   → apply Best Friends joint routing.

6. Different suitable roles?
   → combine them as one multi-role crew attempt.

7. Normal expression can meaningfully result or attempt?
   → use normal expression.

8. Otherwise, valid shadow expression exists?
   → use shadow expression.

9. Apply injury-state output from 10 without removing
   the injured role.

10. Let actor or actors form intention and attempt.

11. Let world-side actors respond independently.

12. Let triggered mechanisms respond after actor action.

13. Resolve consequence and updated state.
```

Do not route `player.action` through the world.

Do not let the System become a person.

Do not let the Mothership become God with a flat voice.
