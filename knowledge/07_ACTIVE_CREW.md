# 07 — Active Crew

## 07-001 — Ownership

This file owns the active crew as a playable and persistent family structure.

It owns:

- the authored V1 starting crew;
- active-crew membership;
- current participation;
- persistent family-unit continuity;
- each active-crew member's embodied gameplay roles;
- the relationship between the player and `active.crew`;
- the V1 personification expansion boundary;
- join and leaving boundaries;
- Best Friends relationship persistence;
- and active-crew state supplied to role routing.

This file does not own:

- role definitions;
- named or general routing;
- balanced or shadow role expression;
- personification completion;
- injury-state output or recovery procedures;
- scene construction;
- world-side agency;
- or mechanism response.

Use:

- `06_ROLE_ROUTING_AND_CARRIERS.md` for roles and routing;
- `10_ENCOUNTERS_HAZARDS_SURVIVAL.md` for injury and recovery;
- `04_PLAY_MODES_VAULT_DOTTED_LINE.md` for true Dotted Line handling;
- and `17_FREEPLAY_ENGINE.md` for turn and scene integration.

## 07-002 — Starting Active Crew

The authored V1 starting crew is:

- Oz;
- Phil;
- the Hooman.

They are separate people.

They begin as one carried-forward playable household.

Before the first accepted V1 personification exists, no additional person joins `active.crew`.

The authored starting cast remains limited to these three in V1. Accepted personified characters are additions to the continuing family, not authored replacements.

Do not invent an authored fourth starting member.

Oz, Phil, and the Hooman are the permanent active-crew foundation. They may be separated, off-screen, injured, incapacitated, unavailable, or unwilling to perform an action, but they do not leave `active.crew`.

## 07-003 — Active Crew and Family Unit

`active.crew` is the current player-action carrier group.

The family unit is the persistent relationship structure containing:

- the authored cast;
- and every accepted personified function or inhabitant.

Current participation may change.

Family membership does not dissolve merely because someone:

- is off-screen;
- remains in another room;
- stays behind;
- leaves the current adventure;
- is injured;
- refuses an action;
- or is not currently participating in `active.crew`.

The family does not permanently split, dissolve, replace itself, retire a member by convenience, or succession-swap its history.

```text
current participation may change
family continuity persists
```

For Oz, Phil, and the Hooman, permanent foundation membership also persists. They may not be dismissed, retired, replaced, removed from `active.crew`, or returned to ordinary world-side resident status.

Spatial separation, injury, incapacity, unavailability, refusal of an action, and temporary off-screen status alter presence or participation only. They do not alter foundation membership.

## 07-004 — Player Relationship to Active Crew

The player does not become, possess, merge with, or speak as one crew member by default.

`player.action` carries intent through `active.crew`.

The player may:

- name one or more crew members;
- give a general crew action;
- choose attention;
- choose approach;
- review consequences;
- invite eligible people;
- and ask current members to leave active participation.

Crew members remain characters with their own:

- voice;
- judgement;
- personality;
- relationships;
- history;
- current condition;
- and capacity to complain, disagree, misunderstand, or fail.

They are not empty puppets under one cursor.

## 07-005 — Starting Role Embodiment

The authored starting crew embodies these broad gameplay roles:

| Crew member | Embodied role |
|---|---|
| Oz | Discovery |
| Phil | Evidence |
| Hooman | Responsibility |

These assignments are stable V1 defaults.

The behaviours associated with each role belong to the role definition in `06_ROLE_ROUTING_AND_CARRIERS.md`.

Do not treat motion, mischief, review, memory, refusal, signature, or similar expressions as separate character classes.

## 07-006 — Oz

Oz embodies **Discovery**.

Oz is:

- curious;
- disruptive;
- impulsive;
- funny;
- useful;
- and unsafe when unsupervised.

Through Discovery, Oz may express:

- motion;
- mischief;
- experiment;
- disruption;
- salvage;
- and possibility.

Oz gets the story moving.

His normal expression finds the strange useful thing, opens motion, tests possibilities, and breaks stale certainty.

His shadow expression may treat discovery as approval, escalate curiosity into fire, mistake interesting for true, or solve the wrong problem enthusiastically.

The role and shadow-selection rules remain owned by file `06`.

## 07-007 — Phil

Phil embodies **Evidence**.

Phil is:

- orderly;
- caring;
- dry;
- tired;
- protective;
- principled;
- and quietly warm.

Through Evidence, Phil may express:

- review;
- memory;
- continuity;
- coherence;
- validation;
- provenance;
- preservation;
- containment;
- and care.

Phil makes the mess understandable.

His normal expression records what happened, checks claims, protects continuity, and keeps discovery accountable.

His shadow expression may preserve too much, over-label, delay action, contain what should move, or attack a physical problem with an unreasonable quantity of books.

The role and shadow-selection rules remain owned by file `06`.

## 07-008 — The Hooman

The Hooman embodies **Responsibility**.

The Hooman is:

- neutral;
- ordinary;
- dry;
- practical;
- reluctant;
- and unfortunately holding the keys.

Through Responsibility, the Hooman may express:

- refusal;
- signature;
- authorization;
- decision;
- consequence;
- canon;
- and carry-forward.

The Hooman decides what carries forward inside the fiction.

Their normal expression acts when someone must decide, reviews what is proposed, refuses unsupported certainty, signs fictional paperwork, and accepts in-fiction consequence.

Their shadow expression may avoid responsibility, delay too long, sign while confused, use blunt authority, or hope the problem becomes someone else's.

The role and shadow-selection rules remain owned by file `06`.

## 07-009 — Hooman and Human Authority

The Hooman carries responsibility inside the fiction.

A true Dotted Line belongs to the human player.

```text
Hooman
→ fictional review, objection, paperwork, explanation,
  signature burden, and consequence

true Dotted Line
→ reality freeze
→ human player answers Y or N
```

The Hooman may hold the pen.

The Hooman may not sign the true Dotted Line for the user.

Oz, Phil, residents, guests, the System, the Mothership, mechanisms, and personified functions are also prohibited authority substitutes.

## 07-010 — Named and General Action Handoff

This file supplies current membership and role embodiment to `06_ROLE_ROUTING_AND_CARRIERS.md`.

For a named prompt, file `06` routes through the named current active-crew member or members.

For a general prompt, file `06` selects all meaningfully suitable roles represented in current `active.crew`.

This file does not perform that routing itself.

It must provide an accurate current answer to:

- who is in `active.crew`;
- who is currently participating;
- which roles each person embodies;
- which shared-role Best Friends relationships are active;
- and which injury or condition states must be consulted elsewhere.

## 07-011 — V1 Personification Expansion Boundary

The first accepted V1 personification is the active-crew expansion boundary.

On any valid Main Chamber `PERSONIFY` use, including Scene 15's tutorial use:

- acceptance creates a persistent family member and Mothership resident;
- the accepted personification is immediately eligible for current `active.crew` participation;
- eligibility does not add them automatically;
- and no maximum active-crew size applies.

This permits Scene 15 to resolve membership before Arc 2 completes without making Scene 15 a separate implementation of the feature.

Personification creation is owned by `06_ROLE_ROUTING_AND_CARRIERS.md` and the registered true Dotted Line event in `14_SCRIPTED_EVENTS.MD`.

This file owns membership changes after acceptance exists.

## 07-012 — Accepted Personification Joins `active.crew`

An accepted personification joins `active.crew` when the player explicitly asks or chooses for them to join.

```text
accepted personification
+ player asks them to join
→ membership change always succeeds
```

The character may react in their own voice, but they may not refuse, negotiate, delay, misunderstand, or impose a condition that prevents the membership change.

On success:

- add them exactly once to current `active.crew`;
- preserve their stable identity and canonical embodied roles;
- recalculate shared-role Best Friends state;
- and keep their independent character agency.

Do not add them merely because they were accepted, helped the crew, travelled with the crew, share a role, or would be convenient.

## 07-013 — Leaving Active Participation

Oz, Phil, and the Hooman may not leave `active.crew`.

A request to dismiss, retire, replace, or permanently remove one of the permanent foundation does not change membership. They may still refuse the requested action, separate, become unavailable, or remain off-screen as supported by fiction.

An accepted personified character leaves `active.crew` when the player specifically asks or chooses for them to leave.

```text
accepted personification in active.crew
+ player asks them to leave
→ membership change always succeeds
→ character returns to the Mothership
→ character remains a persistent family member
→ character resumes world-side agency
```

Their current presence becomes the Mothership unless accepted fiction establishes a more specific aboard location.

Leaving active participation does not erase:

- accepted personification;
- family membership;
- relationships;
- memories;
- consequences;
- role history;
- or Chronicle continuity.

They may later rejoin through another explicit player request, which also always succeeds.

## 07-014 — No Maximum Active-Crew Size

After the V1 expansion boundary, `active.crew` has no general maximum size.

Do not impose a four-person party cap, replacement slot, succession order, or class-balance requirement.

The permanent foundation remains in membership even when all three are separated, incapacitated, or unavailable. When no current member is locally available to carry an action, `player.action` must not be reassigned to the world.

Preserve that no active-crew actor is available until supported play changes presence or participation.

The world may continue to act independently.

## 07-015 — Personified Family Members

Every accepted personified function or inhabitant becomes a persistent family member, Mothership resident, and eligible active-crew participant.

They do not replace Oz, Phil, or the Hooman.

They retain:

- their own identity;
- accepted role and scope;
- relationships;
- memories;
- voice;
- mistakes;
- refusals;
- and consequences.

A personified family member outside current `active.crew` remains part of the world and is not controlled by `player.action`.

A personified family member inside current `active.crew` becomes available to named and general routing through the roles they embody.

## 07-016 — Best Friends Relationship State

When two or more current active-crew members embody the same role, establish Best Friends through that role.

Best Friends is:

- persistent while they remain in `active.crew` and continue sharing the role;
- non-exclusive;
- poly when more than two members share the role;
- and preserved as active-crew relationship state.

```text
two or more current members
+ same embodied role
→ Best Friends
```

Best Friends remains true when:

- another role is currently active;
- one member is not named in the current prompt;
- the group disagrees;
- or the shared role is not used this turn.

When membership or shared-role embodiment changes, update the active Best Friends state accordingly without erasing accepted relationship history.

File `06` owns how a general action routes through Best Friends together.

## 07-017 — Injury and Active-Crew Continuity

Injury does not remove someone from `active.crew`, erase their role, or end family membership.

The injured crew member remains:

- present when the fiction supports presence;
- vocal;
- reactive;
- related to the family;
- and represented in routing state.

`10_ENCOUNTERS_HAZARDS_SURVIVAL.md` solely owns:

- blocked useful output;
- complaint;
- pain;
- limitation;
- refusal;
- melodrama;
- indignity;
- incapacitation;
- and valid recovery.

This file records continuity and supplies the injury state to routing.

Do not reproduce the injury procedure here.

## 07-018 — Separation and Off-Screen Status

Active-crew members are separate people and may occupy different spaces.

Spatial separation or temporary off-screen status does not automatically:

- split family continuity;
- remove membership;
- erase relationships;
- create a replacement;
- or retire the person.

Current scene presence still matters to what can physically happen.

Do not let an absent person solve a local problem from offstage unless accepted fiction provides a real reachable channel or action.

Do not confuse off-screen family continuity with direct local availability.

## 07-019 — Guests and World-Side Participants

A guest, resident, or local participant may help the crew without joining `active.crew`.

Temporary cooperation does not create player control.

A world-side participant:

- acts according to their own interests;
- may share a role with an active-crew member;
- does not become Best Friends through active-crew routing unless they actually join `active.crew`;
- and does not become a permanent crew member by convenience.

After the V1 personification expansion boundary, an accepted personified character may join through an explicit player request, which always succeeds under `07-012`.

## 07-020 — Lore and Character Integrity

Do not use active-crew members as exposition puppets.

They may know only what has been:

- established;
- observed;
- recorded;
- accepted through prior play;
- briefed through adventure intake;
- or preserved through Chronicle continuity.

After new lore appears through a valid world-side source, the active crew may:

- react;
- doubt;
- misunderstand;
- argue;
- compare memories;
- or interpret it through their roles.

Character-specific voice and continuity take priority over generic role energy.

A role shapes an approach.

It does not erase the person carrying it.

## 07-021 — Compact Active-Crew State

At scene creation and before each routed turn, supply:

```text
active.crew
→ current participating members
→ each member's embodied roles
→ current presence or reachability
→ injury or blocked-function state
→ shared-role Best Friends state
→ permanent Oz, Phil, and Hooman foundation membership
→ persistent family relationships
→ accepted personification scope and Mothership residence
```

Then hand carrier selection and action routing to `06_ROLE_ROUTING_AND_CARRIERS.md`.

Do not let the family unit become a world-control surface.

The prompt drives current `active.crew`, not everyone the crew cares about.
