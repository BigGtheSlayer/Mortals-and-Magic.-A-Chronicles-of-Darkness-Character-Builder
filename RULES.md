# RULES.md — Approved core mechanics and libraries

Worlds of Darkness adaptation | Setting-independent | 6 December 2026

This is the player-facing core reference prepared from the final approved Phase 2 decisions, the supplementary handover of retained original rules, and the original *Worlds of Darkness* PDF. The Skill and Merit appendices below reproduce the latest prepared approved data definitions. `reference/approved-core-data.json` is the matching machine-readable input for the website; it is not a full database. The newest explicit user-approved changes take precedence. See TODO.md for live implementation status and unresolved technical/mechanical questions.

## Contents

- Character Creation
- Skills and Specialties
- Experience and Advancement
- Dice Mechanics and Risk
- Action Economy
- Detailed Action Resolution
- Combat
- Health and Recovery
- Magic
- Conditions and Tilts
- Equipment, Resources and Availability
- Integrity and Breaking Points
- Chases and Social Maneuvering
- Appendix A: Skill and Specialty library (32 Skills, 96 Specialties)
- Appendix B: Merit library (83 Merits, 24 usage trackers)

---

## Character Creation

Starting allocations, derived traits and character creation requirements.

### Character Concept

Choose a brief description of the character’s identity and place in the world. Use their background, ambitions and relationships to guide the choice of Attributes, Skills, Specialties and Merits.

### Attributes

Your Attributes describe your natural abilities. They are divided into four categories: Mental, Physical, Social and Magical. Every Attribute starts at one dot and can normally reach five.

Rank the four categories in order of importance to your character, then spend the additional dots shown below within each category. Your Magical Attributes are Potency, Control and Fortitude.

| Priority | Additional dots |
| --- | --- |
| Primary | 5 |
| Secondary | 4 |
| Tertiary | 3 |
| Quaternary | 2 |

**Example:** A character prioritising Physical Attributes distributes five additional dots between Strength, Dexterity and Stamina.

### Skills

Skills represent what your character has learned. They start at zero dots and can normally reach five. Rank Mental, Physical, Social and Magical Skills separately from your Attributes, then distribute the dots shown below.

| Priority | Skill dots |
| --- | --- |
| Primary | 11 |
| Secondary | 7 |
| Tertiary | 4 |
| Quaternary | 3 |

**Example:** You might prioritise Magical Attributes but put Physical Skills first. The two choices are independent.

### Starting Allowances

Choose four Skill Specialties and spend ten dots on Merits. You can spend your Merit dots on mundane or magical abilities in any combination. Benefits granted by a Merit are extra, not part of these starting allowances.

Check each Merit’s prerequisites. The Storyteller can approve exceptions.

| Allowance | Starting amount |
| --- | --- |
| Specialties | 4 |
| Merit dots | 10 |

### Derived Traits

Calculate the following traits from the character’s Attributes and Skills. Size varies with the character’s physical stature; an adult human normally has Size 5. Speed measures movement in metres per turn.

| Trait | Calculation |
| --- | --- |
| Health | Stamina + Size |
| Willpower maximum | Resolve + Composure |
| Defence | Lower of Wits and Dexterity, plus Athletics |
| Initiative modifier | Dexterity + Composure |
| Speed | Strength + Dexterity + Size |
| Size | Normally 5 for an adult human |

**Example:** Strength 2, Dexterity 3 and Size 4 give Speed 9.

### Integrity

Integrity reflects how your character is affected by experiences that challenge their beliefs. You normally start with seven dots; the Storyteller may approve a lower rating that fits your background. Ordinary magic does not automatically threaten Integrity. See Integrity and Breaking Points for resolution.

### Starting Risk

Risk measures the ongoing pressure on your character. It is recorded on a single track from zero to five. The Storyteller decides your starting rating and when it increases or decreases. See Dice Mechanics and Risk for how it affects rolls.

### Virtue and Vice

Choose one Virtue and one Vice. Your Virtue is a principle you strive to uphold; your Vice is a weakness or temptation that can get you into trouble.

**Virtue:** Recover all spent Willpower once per chapter when upholding it comes at meaningful personal risk or cost.

**Vice:** Recover one Willpower once per scene when indulging it creates a genuine complication.

Either event may also qualify for a Beat.

### Aspirations

Choose exactly three goals for your character. They can be short-term goals, long-term ambitions or any combination of the two. You do not need to follow a fixed short-term/long-term split.

### Touchstones

Choose one to three things that help ground your character: a person, place, organisation, object, ideal or responsibility.

Meaningfully reconnecting with a Touchstone restores one Willpower, at most once per day across all your Touchstones. Losing one may trigger a Breaking Point, but does not automatically reduce Integrity or impose Broken.

### Willpower

You begin with your full Willpower pool. Spend one point after rolling for up to three individual rerolls, or use it defensively before an incoming action as described under Defence or Resisted Actions.

You may normally spend only one Willpower per turn. Spending it to activate a Merit does not also grant ordinary rerolls. Running out does not impose an additional general penalty.

**Recovering Willpower**
Only meaningful actions qualify. A single event cannot restore Willpower through multiple methods, and you cannot exceed your maximum. Exceptional Success recovery has no additional per-scene limit.

| Recovery method | Amount and limit |
| --- | --- |
| Full night's rest | 1 |
| Meaningful Touchstone reconnection | 1, once per day total |
| Exceptional Success | 1, if no Willpower was spent on that action |
| Virtue | All spent Willpower, once per chapter |
| Vice | 1, once per scene |

### Starting Equipment

Choose five significant items of equipment with the Storyteller’s approval, taking Availability and relevant Merits into account. Ordinary everyday possessions do not count towards the five.

---

## Skills and Specialties

Skill ratings, expertise and applicable dice bonuses.

### Specialty Bonuses

When a Specialty applies to an action, add one die to your pool. If you have Area of Expertise for that Specialty, add two dice instead of one.

If several Specialties could apply, the Storyteller chooses which one is relevant. You cannot combine their bonuses, and the highest bonus is not automatically chosen.

**Example:** A character with an applicable Specialty normally receives +1 die. If that Specialty is linked to Area of Expertise, the character receives +2 dice instead.

### Skill Ratings and Untrained Penalties

Skills are rated from zero to five. When rolling with a Skill rated zero, subtract two dice from the pool. This applies equally to Mental, Physical, Social and Magical Skills.

### Selecting Specialties

A Specialty represents expertise in a particular application of a Skill. A character must have at least one dot in the parent Skill to select a Specialty. Each Skill has three available Specialties; a character may select more than one of them, but may not create custom Specialties. Characters begin with four Specialties. Each additional Specialty costs one Experience. Merit-granted Specialties do not count towards the starting allowance.

### Magical Skills and Specialties

Magical Specialties apply to magical abilities a character already possesses. They do not grant new powers, extend range, increase the number of targets or otherwise change an ability’s limits. An untrained Magical Skill roll does not by itself grant access to magical abilities.

---

## Experience and Advancement

Experience costs, character improvement and the complete Beat reward reference.

### Experience Costs

Every five Beats become one Experience. Use Experience to improve your character; the price per dot is the same regardless of your current rating, and magical and mundane traits cost the same.

**Buying Merits:** Pay one Experience per additional dot. A fixed-rating Merit costs its full rating. For a Merit with gaps in its permitted ratings, pay the difference and choose a valid rating. Benefits granted by a Merit cost no extra Experience.

| Improvement | Experience cost |
| --- | --- |
| Attribute dot | 4 |
| Skill dot | 2 |
| Merit dot | 1 |
| Specialty | 1 |
| Integrity dot | 2 |

**Example:** Increasing a Skill from two to three dots costs two Experiences. Increasing it from three to four costs another two. Purchasing a fixed two-dot merit costs two Experiences; upgrading a two-dot merit to a valid four-dot rating costs two more.

### Spending Experience

You can save Experience for as long as you like. Improvements are normally bought between scenes or chapters and should make sense for your character’s development, training or experiences. There is no mandatory training period. Improving Integrity requires appropriate narrative justification.

Meet Merit prerequisites unless the Storyteller approves an exception. Recalculate derived traits when an improvement affects them. On the sheet, adjust Experience and the purchased trait separately; editing a trait, allocating starting dots or receiving a Merit benefit is not itself an Experience purchase.

### Professional Training and Advancement

At four dots, Professional Training gives you one free dot in an Asset Skill. After that, whenever you buy an Asset Skill dot with Experience, gain one Beat. The free dot itself does not earn a Beat.

### Beat Distribution

Personal achievements and setbacks award Beats to the character involved. Each participating character receives the full listed reward for a major group objective or completed story arc. The Storyteller determines whether an event qualifies. Every five Beats convert into one Experience.

### Character Development

The following rewards apply to the individual character.

| Event | Beats |
| --- | --- |
| Complete an Aspiration | 2 |
| Significant progress towards a long-term Aspiration | 1 |
| Uphold a Virtue at meaningful personal cost | 2 |
| Indulge a Vice that creates a genuine complication | 2 |
| Meaningfully develop a Touchstone relationship | 1 |
| Overcome a significant personal fear or weakness | 1 |
| Significant change in beliefs or motivations | 1 |
| Meaningfully help another character achieve an Aspiration | 1 |

### Challenges and Consequences

The following rewards apply to the character who experiences the consequence.

| Event | Beats |
| --- | --- |
| Resolve a qualifying Condition | 1 |
| Voluntarily accept a dramatic failure instead of a failure | 1 |
| Experience a Breaking Point | 1 |
| Suffer a significant narrative setback | 1 |
| Make a meaningful personal sacrifice | 1 |
| Accept a lasting consequence | 1 |
| Accept a significant Storyteller-proposed complication | 1 |
| Meaningful Complicated Failure | 1, at Storyteller discretion |

### Achievements and Gameplay

Group rewards are awarded to each participating character, not divided among the group.

| Event | Beats |
| --- | --- |
| Meaningful Exceptional Success | 1 |
| Discover significant information | 1 |
| Develop a particularly creative solution | 1 |
| Demonstrate exceptional teamwork | 1 |
| Achieve a meaningful personal milestone | 1 |
| Complete a major group objective | 2 per participating character |
| Complete a major story arc | 3 per participating character |
| Merit-specific rewards | As specified by the merit |

### Beat Safeguards

Award Beats for meaningful events, not trivial, repetitive or deliberately manufactured situations. The Storyteller decides whether a reward applies.

• One event earns only one ordinary Beat reward unless a rule explicitly allows more.
• Recovering Willpower does not prevent an otherwise valid Beat reward.
• You can earn at most one Beat per scene for voluntarily accepting a Dramatic Failure.
• There is no overall session limit.

Every meaningful Exceptional Success earns one Beat. A meaningful Complicated Failure may earn one at the Storyteller’s discretion. Resolve all explosions and optional rerolls before awarding anything.

### Events That Do Not Independently Award Beats

The following do not earn Beats by themselves:

• Attending a session.
• Surviving a life-threatening encounter.
• Completing a secondary group objective.

---

## Dice Mechanics and Risk

Dice pools, difficulty, rerolls, Risk Dice and outcomes.

### Dice Pools and Modifiers

Roll ten-sided dice (d10s) when an action has an uncertain and meaningful outcome. Routine tasks require no roll.

**Dice pool:** Add the appropriate Attribute and Skill, then apply modifiers. An untrained Skill imposes −2 dice in every category. Situational modifiers are limited to −5 to +5. Explicit mechanical bonuses are separate; there is no overall cap on combined modifiers. If the final pool is zero or less, roll a chance die.

**Successes:** Ordinary rolls succeed on 6–10; combat rolls succeed on 8–10. Non-combat actions during combat still use 6+. Only tens explode.

| Roll | Successful faces |
| --- | --- |
| Ordinary actions | 6–10 |
| Melee, unarmed and ranged attacks | 8–10 |
| Direct damaging magical attacks | 8–10 |
| Dodge rolls | 8–10 |
| Combat bonus pools that generate additional damage | 8–10 |
| Chance dice | 10 only |

**Example:** Attribute 3 + Skill 2, with a situational penalty of 1 and an applicable Specialty bonus of 1, gives five dice.

### Exploding Tens and Banked Successes

Whenever a die shows 10, record one success and roll that die again. Keep doing this for every further 10 until you roll a different number. That final result also counts if it meets the roll’s success threshold.

The successes already earned from tens are banked. An individual reroll can change the final die result, but never remove those banked successes.

**Example:** An ordinary die rolls 10, 10, then 6: two banked successes and one final success, for three successes. Rerolling the final 6 cannot remove either banked success.

### Required Successes and Difficulty

The Storyteller decides how many successes the task requires. Use difficulty to represent the task itself and dice modifiers to represent the circumstances or specific mechanical effects. Do not penalise the same factor twice.

This table is for ordinary actions. Attacks, Contested Actions, Dodge rolls, Teamwork assistance rolls and individual Extended Action rolls use their own resolution rules.

| Required successes | Difficulty |
| --- | --- |
| 1 | Simple |
| 2 | Easy |
| 3 | Standard |
| 4 | Challenging |
| 5 | Difficult |
| 6+ | Extraordinary |

### Outcome Classifications

Finish all explosions and optional rerolls before deciding the outcome. If you fall one success short, the Storyteller may offer a partial result or success at a cost; this is not automatic.

**Exceptional Success:** You achieve a particularly favourable result. Recover one Willpower if you spent none on that action, and earn one Beat for a meaningful Exceptional Success, subject to the usual reward safeguards. An Exceptional Success does not automatically grant a beneficial Condition.

Some action types have their own rules for exceptional and partial outcomes.

A character may voluntarily accept a Dramatic Failure instead of a failure. This can award one Beat, at most once per scene from this source.

| Outcome | Requirement |
| --- | --- |
| Failure | Fewer than required successes |
| Partial Success | One success short; Storyteller may offer success at a cost or partial success |
| Success | Meet or exceed required successes |
| Exceptional Success | Exceed required successes by at least three |

**Example:** A Standard task requires three successes. Two successes may qualify for a partial outcome; three to five succeed; six or more are exceptional.

### Willpower Rerolls

After rolling, you may spend one Willpower to reroll up to three individual dice. Choose a final die result, whether successful or unsuccessful, and accept its replacement. You can reroll the same die again, choose another die or stop before using all three rerolls. You can even pursue an Exceptional Success after you have already succeeded.

Any 10 banks a success and explodes normally; these extra rolls do not use up your rerolls. Banked successes cannot be rerolled.

You can spend only one Willpower per turn. Activating a Merit with Willpower does not also grant ordinary rerolls. You cannot combine Rote and ordinary Willpower rerolls on the same action. See Chance Dice for their special rules, and Defence and Resisted Actions for defensive expenditure.

### Chance Dice

If your final dice pool is zero or less, roll one chance die. Only a 10 succeeds, and it banks a success and explodes as normal. A 1 after a successful explosion simply ends the chain; it is not a Dramatic Failure. Multiple tens can earn multiple successes.

**Using Willpower:** After an initial 2–9, you can spend one Willpower to reroll up to three times. Stop immediately if you roll 1 or 10. A 1 on the initial roll or an elective reroll is a Dramatic Failure and cannot be rescued. A 10 explodes normally. Rote does not apply.

Compare the final successes with the requirements of the action you are attempting.

| Initial or elective result | Effect |
| --- | --- |
| 1 | Dramatic Failure |
| 2–9 | Failure |
| 10 | Bank one success and roll again |

**Example:** A chance die rolls 10 then 1: one banked success, no Dramatic Failure. The action succeeds only if one success meets its required threshold.

### Rote Actions

When an ability makes a roll Rote, you receive three free individual rerolls unless the ability explicitly requires a cost. Use them just as you would ordinary Willpower rerolls: choose final dice, accept replacements, reroll a die more than once if you wish and keep banked successes.

You cannot stack multiple Rote benefits, combine them with ordinary Willpower rerolls on the same action, or use Rote on a chance die.

### Full-Roll Rerolls

Some Merits let you try an entire failed roll again. Roll the original pool with the same Risk allocation, discard the previous result (including its banked successes) and accept the new result.

Unlike individual rerolls, this replaces everything. You cannot combine a full-roll reroll with Rote or ordinary Willpower rerolls on the same action.

### Risk — Persistent Trait

Risk represents physical, emotional or supernatural strain. A character’s persistent Risk rating ranges from 0 to 5. The Storyteller determines starting Risk and any subsequent increases or reductions.

Exhaustion, emotional distress, trauma, corruption, prolonged danger and extreme exertion may increase Risk. Rest, relaxation, Touchstone interactions, treatment and recuperation may reduce it. These are examples only; they do not impose automatic changes or fixed recovery amounts.

### Situational and Voluntary Risk

**Situational Risk:** The Storyteller may add Risk to a particular action because of its circumstances. This does not automatically increase the Risk recorded on your sheet.

**Voluntary Risk:** You may accept more Risk in exchange for a benefit agreed with the Storyteller, such as extra dice, reduced difficulty, stronger effects or attempting something otherwise impossible. There is no fixed exchange rate or automatic benefit.

| Situational Risk Dice | Guidance |
| --- | --- |
| 0 | Controlled |
| 1 | Minor |
| 2 | Moderate |
| 3 | Significant |
| 4 | Severe |
| 5+ | Extreme |

### Risk Dice Allocation and Rolling

Add your persistent, situational and voluntary Risk together for the action. Replace that many ordinary dice with Risk Dice of a different colour. You never add dice simply because you have Risk, and you cannot replace more dice than are in the pool. Excess Risk has no further effect.

Risk Dice use the same success threshold as the rest of the roll: 6+ for ordinary actions and 8+ for combat, or 10 only for chance dice. They explode on tens, bank successes normally and remain Risk Dice through explosions and rerolls.

**Example:** Eight total dice and five combined Risk means three ordinary dice and five Risk Dice, not thirteen dice.

### Complicated Failure

A failed roll becomes a Complicated Failure if at least one final Risk Die shows a 1, after all explosions and optional rerolls. A successful action does not suffer a complication just because a Risk Die shows a 1.

Multiple Risk Dice showing 1 cause one complication, whose nature and severity are decided by the Storyteller. A Partial Success offered after a failure may still carry that complication; combine consequences where appropriate. Dramatic Failure takes precedence.

The Storyteller may award one Beat for a meaningful Complicated Failure, subject to the usual reward safeguards. Specific action types explain how failure is determined when there is no ordinary difficulty threshold.

**Example:** A task requires three successes. A final result of two successes and a Risk Die showing 1 is a Complicated Failure; if a permitted reroll brings the total to three, it is no longer a Complicated Failure.

### Risk Chance Dice

If any Risk applies when you roll a chance die, make it a Risk Die. All chance-die rules still apply, including its 10-only success threshold and the restrictions on rerolls.

Dramatic Failure takes precedence. Rolling 10 followed by 1 is not a Dramatic Failure, but may be a Complicated Failure if the action still fails.

**Example:** A Risk chance die rolls 10 then 1. Against a two-success difficulty this is a Complicated Failure; against a one-success difficulty it succeeds.

---

## Action Economy

Turns, movement and common actions.

### Time in Play

The game uses the following units of time. A chapter usually corresponds to a game session.

| Unit | Meaning |
| --- | --- |
| Turn | A few seconds; approximately three seconds in combat |
| Scene | A single encounter or event |
| Chapter | A group of scenes |
| Story | A narrative arc spanning several chapters |
| Chronicle | The campaign as a whole |

### Turn and Movement

A combat round lasts about three seconds. On your turn, you have one Instant Action, movement up to your Speed and as many reasonable Reflexive Actions as the Storyteller and specific rules allow. You can split movement before and after your Instant Action.

Sprinting uses your Instant Action and doubles your total available movement. You can only make multiple attacks if a Merit or rule explicitly allows it. There are no separate Minor Actions, Bonus Actions, Reactions or action points.

### Action Classifications

Actions can be Instant, Reflexive, Rote, Contested, Resisted, Teamwork or Extended. These descriptions can overlap: for example, a Contested Action is usually Instant for the initiator and Reflexive for the defender.

See Detailed Action Resolution for opposed actions, teamwork and tasks that take time, and Dice Mechanics for Rote rerolls.

### Common Activity Reference

Most everyday interactions are Reflexive, but the Storyteller may treat an unusually complex interaction as an Instant Action. Casting magic is Instant unless an ability says otherwise. Taking cover is Reflexive within your available movement. Applying Defence does not use an action; you can choose whether to apply it when eligible, as explained under Defence.

| Instant | Reflexive |
| --- | --- |
| Attack | Draw or holster a weapon |
| Cast magic (unless specified otherwise) | Open an unlocked door |
| Reload | Drop an object |
| Aim | Speak briefly |
| Dodge | Resist a hostile effect |
| Use a significant item | Take cover within available movement |
| Sprint | — |

---

## Detailed Action Resolution

How to handle opposition, cooperation and tasks that take more than one roll.

### Contested Actions

Use a Contested Action when two characters directly oppose each other. Each rolls an appropriate dice pool, using its applicable success threshold. Resolve your own rerolls privately before seeing the other participant’s final result.

The higher success total wins; there is no fixed required-success threshold. A tie leaves the existing situation unchanged. Winning by three or more successes is an Exceptional Success with the usual rewards, unless a specific rule says otherwise.

The initiator normally uses an Instant Action and the defender responds Reflexively. Risk applies to each participant separately. A losing participant with a final Risk 1 suffers Complicated Failure; a tie does not automatically cause one. The Storyteller may offer partial outcomes that do not undo the winner’s result.

**Example:** You try to sneak past a guard. You finish with four successes and the guard with two: you win. If both finish with two, the situation remains unchanged.

### Resisted Actions

When an effect is resisted passively, subtract the relevant Resistance Attribute from the acting character’s pool. The nature of the effect determines which Attribute applies: Stamina, Resolve, Composure or Fortitude. Only the acting character rolls, including any Risk Dice.

Resistance is separate from the required successes and does not count towards the situational modifier cap. Resolve the roll using the usual failure, partial success, success and Exceptional Success rules.

**Defensive Willpower:** Before the incoming action is rolled, spend one Willpower to increase your applicable Resistance Attribute by two against that action. The usual expenditure restriction applies.

**Example:** A hostile effect uses a seven-die pool against your Resolve 3. It rolls four dice before other modifiers. Spending defensive Willpower increases your resistance to five against that action, leaving two dice.

### Teamwork Actions

Choose one character to lead the attempt. Everyone else who helps rolls an appropriate pool first, without a separate difficulty threshold. Each success adds one die to the leader’s pool. There is no universal cap on contributions.

Each helper who suffers Dramatic Failure imposes a −4 dice penalty on the leader; multiple penalties accumulate. Helpers resolve Risk and rerolls individually. Zero successes with a final Risk 1 is a Complicated Failure for a helper, but it does not impose a further automatic numerical penalty. Helpers do not receive formal Exceptional Success rewards.

Finish all helpers’ rolls and rerolls before the leader rolls. During turn-based play, participation normally uses an Instant Action. Instructor’s benefits still apply.

**Example:** Two helpers earn two and three successes. The leader adds five dice to their own pool, then rolls against the task’s requirements.

### Extended Actions

Use an Extended Action for a task that takes time and accumulates progress. The Storyteller sets the total required successes and the time between rolls. Each success adds to the total; there is no separate difficulty for each roll.

**Maximum rolls:** Your maximum rolls equal your Attribute + Skill + applicable starting modifiers, with a minimum of one. Fix this number at the start. Temporary bonuses gained later do not grant extra attempts.

**Zero successes:** Choose to accept a Condition and keep your progress, lose all accumulated successes and continue, or abandon the attempt. Losing progress does not reset your used attempts.

**Dramatic Failure:** The attempt ends, all progress is lost and your first roll on the next attempt suffers −2 dice.

Resolve Risk and rerolls separately for each roll. Accepting a Condition does not automatically prevent a Risk complication. Individual rolls have no formal Exceptional or Partial Successes. Teamwork adds dice to the roll, not direct progress. Apply the benefits of any relevant Extended Action Merits.

**Example:** A task requires eight accumulated successes and allows six rolls. You earn three, then two successes. On the third roll you get zero. Accepting a Condition lets you keep five successes, with three attempts left.

---

## Combat

Turn order, attacks, Defence and Dodging.

### Initiative

At the start of combat, roll 1d10 and add Dexterity, Composure and applicable modifiers, including relevant wound penalties and Merit bonuses. Tens explode and their face values add to the total. Roll once; characters act in descending Initiative order.

Resolve ties by comparing Dexterity, then Composure, then a further roll. Late arrivals roll Initiative and join at their next available position. Initiative has no ordinary Willpower rerolls, Risk Dice or success classifications.

**Example:** Dexterity 3 + Composure 2 + a roll of 10 followed by 4 gives Initiative 19 before other modifiers.

### Surprise

The surprising character rolls Dexterity + Stealth, contested by each defender’s Wits + Composure. Losing defenders cannot act or apply Defence in the first round. A tied defender is not surprised.

There are no formal Exceptional Success rewards for surprise, and it does not grant extra attacks or an extra round.

### Held Actions

On your turn, you may reserve your Instant Action by declaring what you will do and what will trigger it. Move and take Reflexive Actions normally on your own turn. If the trigger occurs, you take the reserved action without additional movement.

The action expires at the beginning of your next turn, and you cannot accumulate held actions. Your Initiative position does not change. The Storyteller resolves the timing and order of triggers.

### Making an Attack

Choose the appropriate pool below, then apply Defence where appropriate and other relevant modifiers. Roll combat successes on 8–10. You need at least one success to hit; attacks do not use ordinary difficulty thresholds.

Normal Risk, Willpower, Rote and chance-die rules apply. Attack rolls have no formal Exceptional Success or Partial Success.

| Attack | Dice pool |
| --- | --- |
| Unarmed | Strength + Brawl |
| Melee | Strength + Weaponry |
| Firearms | Dexterity + Firearms |
| Bows and similar ranged weapons | Dexterity + Weaponry |
| Thrown objects | Dexterity + Athletics |

### Dealing Damage

On a successful hit, add the weapon’s damage rating to the attack successes. A missed attack deals no weapon damage. Unarmed attacks normally deal Bashing damage; weapons normally deal Lethal damage unless their description or an applicable Merit or ability specifies otherwise. Damage is not halved.

**Example:** A successful attack earns two successes with a weapon rated 2 damage. It inflicts four damage before other applicable effects.

### Holding Back

Before rolling a melee or thrown attack, you may declare that you are holding back. The attack suffers −1 die and inflicts Bashing damage instead of Lethal. Firearms and explosives cannot hold back.

### Defence

Your base Defence is the lower of Wits and Dexterity, plus Athletics. Against an eligible attack, decide whether to apply it before the attacker rolls. If you do, subtract the applicable Defence from the attack pool.

Each use reduces your remaining Defence by one, even if the attack misses. You can decline to apply Defence to save it for a later attack. It resets at the start of your next turn. Non-damaging mental and supernatural influences use the relevant action resolution instead. Apply any relevant Defence Merit benefits.

| Incoming attack | Passive Defence |
| --- | --- |
| Unarmed or melee | Full Defence |
| Thrown attacks | Defence −1 |
| Firearms | No ordinary Defence |
| Bows and crossbows | No ordinary Defence |
| Direct damaging magic | Full Defence |

### Defensive Willpower

Before an incoming attack is rolled, spend one Willpower to add two Defence against that attack. This does not make Defence applicable where it normally would not apply, and the temporary bonus does not permanently increase your remaining Defence. The normal Willpower expenditure restriction applies.

Staff Fighting’s Vaulting Defence replaces this bonus rather than combining with it. Do not apply this passive bonus to Dodge rolls.

### Dodging

On your own Initiative turn, spend your Instant Action to Dodge until the beginning of your next turn. Dodge replaces passive Defence. Against an incoming attack, roll twice your current Defence using combat successes (8+). Each Dodge success cancels one attack success. If none remain, the attack inflicts no damage, including weapon damage.

Defence decreases normally across successive attacks before you double the remaining value for each Dodge pool. You can actively Dodge firearms, bows and direct damaging magic, and combine Dodging with cover.

Use ordinary Willpower rerolls if you wish, but not the passive +2 Defence Willpower bonus. If the pool reaches zero, use a chance die. A Dodge roll has a Complicated Failure only if it earns zero successes and a final Risk Die shows 1. There are no formal Exceptional or Partial Successes. Applicable Dodge Merits still work.

**Example:** An attacker rolls three successes and you Dodge two. One attack success remains, so the hit deals one success plus weapon damage. If you cancel all three, it deals no damage.

### All-Out Attack

Gain +2 dice on your attack and reduce your Defence by two until your next turn.

### Covering Fire and Suppressive Fire

The Storyteller determines which actions qualify as Covering Fire. The Suppressive Fire benefit of Close Quarters Shooting applies when using Covering Fire.

### Weapon Range

Ranged weapons have individual short, medium and long range increments. Apply the penalty for the distance to the target.

| Range | Attack modifier |
| --- | --- |
| Short | None |
| Medium | −1 die |
| Long | −2 dice |

### Aiming

Spend an Instant Action aiming to add one die to the subsequent attack. Each turn spent aiming increases the bonus by one, to a maximum of +3 dice. Applicable Merits may modify this limit.

### Cover and Penetration

Taking cover is Reflexive if the character can reach it with their available movement. Cover and active Dodge can be used together.

If an attack passes through cover, subtract the cover’s Durability from the damage. If its Durability exceeds the weapon’s damage rating, the attack does not penetrate. A fully covered target cannot be struck directly without bypassing or penetrating the cover.

| Cover | Attack modifier |
| --- | --- |
| None | None |
| Barely covered | −1 die |
| Partially covered | −2 dice |
| Substantially covered | −3 dice |
| Fully covered | Attack fails unless cover is penetrated |

### Autofire

A weapon with the Autofire tag can fire one burst as an Instant Action. For medium and long bursts, subtract one die from each attack for every target beyond the first.

| Burst | Ammunition | Targets | Modifier |
| --- | --- | --- | --- |
| Short | 3 rounds | One | +1 die |
| Medium | 10 rounds | Up to three | +2 dice per attack |
| Long | 20 or more rounds | Storyteller discretion | +3 dice per attack |

**Example:** A medium burst against three targets grants +2 dice per attack and imposes −2 dice per attack for the two additional targets.

### Explosives

Each explosive has a damage rating and a blast radius. Everyone inside the radius takes the damage as Lethal damage. Everyone beyond the radius, out to twice that distance, takes half the damage, rounded down. This is an exception to the rule that damage is not halved.

A character who is not surprised can dive clear with a Reflexive Dexterity + Athletics roll. Each success removes one point of damage. Cover between the character and the blast removes damage equal to its Durability.

Throwing an explosive uses Dexterity + Athletics. On a failed roll, it lands 1d10 metres from the target. Setting a charge with a fuse or timer uses Intelligence + Crafts. On a Complicated Failure, the charge goes off early or fails to go off, at the Storyteller’s choice.

### Ammunition and Reloading

Reloading takes an Instant Action unless a weapon or Merit specifies otherwise. An ammunition capacity written with “+1” includes an additional chambered round.

### Called Shots

A character may target a specific body part by applying the appropriate attack penalty. Apply any relevant Merit modifiers.

| Target | Penalty | Additional effect |
| --- | --- | --- |
| Arm | −2 dice | Arm Wrack if damage exceeds Stamina. |
| Leg | −1 die | Leg Wrack if damage exceeds Stamina. |
| Head | −4 dice | Bashing damage inflicts Stunned; firearm damage is doubled. |
| Heart | −3 dice | Five or more damage pierces the heart; certain supernatural creatures may suffer special effects. |
| Hand | −4 dice | A damaging hit can inflict Arm Wrack. |
| Eye | −5 dice | A successful hit inflicts Blinded; firearm damage is doubled. |

### Off-Hand Attacks

Attacks with the non-dominant hand suffer a −2 dice penalty unless an applicable Merit removes it.

### Grappling

Resolve attempts to restrain, overpower or escape another character using the appropriate Contested or Resisted Action. Apply the effects of relevant Merits.

---

## Health and Recovery

Injuries, wound penalties and natural healing.

### Health and Damage Types

Health equals Stamina + Size. Each point of damage fills one Health box. Record injuries in descending order of severity: Aggravated, Lethal, then Bashing.

When the track is full, further damage upgrades existing injuries as appropriate. If every box contains Bashing damage, additional damage upgrades the leftmost Bashing injury to Lethal. If every box contains Lethal damage, additional Bashing or Lethal damage upgrades the leftmost Lethal injury to Aggravated.

### Wound Penalties

Apply the penalty corresponding to the rightmost filled Health box. The penalties are not cumulative. They apply to actions, including Initiative, but not to Stamina rolls to remain conscious. Some abilities allow characters to ignore wound penalties.

| Health track | Penalty |
| --- | --- |
| Third-last box filled | −1 die |
| Second-last box filled | −2 dice |
| Final box filled | −3 dice |

### Natural Healing

Each point of damage recovers at the rate shown below. Medical treatment and relevant Merits may modify recovery as specified in their own rules.

| Damage | Mark | Natural recovery per point |
| --- | --- | --- |
| Bashing | / | 15 minutes |
| Lethal | X | 2 days |
| Aggravated | * | 1 week |

### Unconsciousness

If the rightmost Health box contains Bashing damage, roll Stamina each turn to remain conscious. Wound penalties do not apply. On a failed roll, the character falls unconscious.

### Dying and Death

If the rightmost Health box contains Lethal damage, the character suffers one additional point of damage per minute until stabilised, upgrading Lethal damage to Aggravated. A character dies when all Health boxes contain Aggravated damage.

### Beaten Down

A character gains Beaten Down when they suffer Lethal damage equal to their Stamina or any Aggravated damage. They must spend Willpower to attack until the Condition resolves.

### First Aid and Stabilisation

First Aid is an Extended Action. Roll Dexterity + Medicine once per minute, accumulating successes equal to the patient’s total damage. On completion, either heal one point of Bashing damage or stabilise the patient to prevent further automatic upgrading of Lethal damage to Aggravated.

Medical treatment may also accelerate healing or downgrade injuries where appropriate. Apply the Extended Action rules and any relevant healing Merits.

| Trait | Value |
| --- | --- |
| Dice pool | Dexterity + Medicine |
| Interval | One minute |
| Required successes | Total damage suffered by the patient |

### Falling

A fall inflicts one Bashing damage per metre. Falls of 30 metres or more instead inflict ten Lethal damage. The Storyteller may convert Lethal damage to Bashing if the character lands on a sufficiently soft surface.

### Suffocation

Under normal conditions, a character can hold their breath for Stamina + 3 turns. After that, they suffer one Bashing damage each turn until unconscious.

### Freezing

Without suitable protection, roll Stamina every ten minutes of exposure to freezing temperatures. A failure inflicts one Bashing damage. After five Bashing damage from cold exposure, further cold damage is Lethal. Extreme Cold and Extreme Heat have their own effects in the Conditions reference; the Storyteller determines which exposure rule applies.

### Fire and Electrocution

Damage depends on the intensity of the exposure, determined by the Storyteller.

| Intensity | Damage per turn |
| --- | --- |
| Small | 2 Bashing |
| Moderate | 2 Lethal |
| Severe | 2 Aggravated |

---

## Magic

Using magical traits and abilities without a separate casting subsystem.

### Casting Magic

Magical Attributes and Skills determine the dice pools used for magical actions. Magical Merits define the abilities available to a character, including their costs, restrictions and effects. A Magical Specialty does not grant additional abilities.

Casting normally takes an Instant Action unless the ability specifies otherwise. Rituals are Extended Actions. The Storyteller determines the appropriate pool and difficulty. Normal Risk and Willpower rules apply.

### Magical Attacks and Influences

Direct damaging magical attacks use combat successes (8+) and subtract Defence. Ordinary magical actions use 6+. Non-damaging influences use the appropriate Contested or Resisted Action rules.

Counterspell uses the same success threshold as the magical action being countered; its other benefits and restrictions remain as stated in the Merit.

---

## Conditions and Tilts

Ongoing effects, complications and opportunities for recovery.

### Using Conditions

Conditions represent injuries, circumstances, emotions or supernatural effects that affect a character. Apply the listed effect until its resolution is met. Resolving a qualifying Condition awards a Beat; follow any specific reward or exclusion listed in its description. Additional Beat opportunities remain subject to the usual safeguards against duplicate rewards for the same event. Resolve Conditions and award Beats manually.

### Amnesiac

The character has lost some or all memories of their past.

**Effect:** Cannot recall information associated with the lost memories.

**Resolution:** The memories are restored.

**Beat:** An additional Beat if restoring the memories profoundly changes the character.

### Arcane Exhaustion

**Effect:** −2 dice to magical actions.

**Resolution:** Appropriate rest or treatment.

### Arcane Instability

**Effect:** +1 situational Risk on magical actions.

**Resolution:** Stabilise the magical disturbance.

### Arm Wrack

A severe injury to one arm.

**Effect:** −2 dice to rolls involving the injured arm. The character cannot wield two-handed weapons.

**Resolution:** The arm heals or receives appropriate treatment.

**Beat:** An additional Beat if the injury significantly hindered an important action.

### Attuned

**Effect:** +2 dice to an appropriate magical action involving a specific object, entity or location.

**Resolution:** Exploit the attunement.

### Beaten Down

Injuries make it difficult to continue fighting.

**Effect:** Spend Willpower to attack.

**Resolution:** Surrender or flee combat.

**Beat:** An additional Beat if surrender places the character in danger.

### Blinded

The character cannot see.

**Effect:** −5 dice to rolls requiring vision. Defence is reduced to zero.

**Resolution:** Remove the cause of blindness.

**Beat:** An additional Beat if blindness caused a serious complication.

### Broken

The character is emotionally devastated.

**Effect:** −2 dice to Social rolls and Resolve rolls.

**Resolution:** Significant therapy, rest or roleplayed recovery.

**Beat:** An additional Beat if the Condition caused the character to back away from a fight.

### Confused

**Effect:** −2 dice to actions requiring judgement or comprehension.

**Resolution:** Establish what is actually happening.

### Deafened

The character cannot hear.

**Effect:** −5 dice to Perception rolls involving sound.

**Resolution:** Remove the cause of deafness.

**Beat:** An additional Beat if deafness caused a serious complication.

### Demoralised

**Effect:** −2 dice to actions directly related to a significant personal setback.

**Resolution:** Achieve a meaningful victory or regain confidence.

### Discredited

**Effect:** −2 dice to attempts to convince people who doubt the character’s credibility.

**Resolution:** Establish credibility again.

### Distracted

**Effect:** −2 dice to actions requiring sustained concentration.

**Resolution:** Remove the source of distraction.

### Drugged

A substance impairs the character’s actions.

**Effect:** −2 dice to all rolls; halve movement Speed.

**Resolution:** The substance wears off or the character receives medical treatment.

**Beat:** An additional Beat if the altered state caused a regrettable mistake.

### Exhausted

**Effect:** −2 dice to strenuous physical actions.

**Resolution:** Appropriate rest.

### Extreme Cold

Exposure to freezing temperatures.

**Effect:** Suffer one Bashing damage every five minutes for the first 30 minutes, then one Lethal damage every five minutes thereafter.

**Resolution:** Find warmth.

**Beat:** An additional Beat if the cold brought the character near death.

### Extreme Heat

Exposure to high temperatures.

**Effect:** Suffer one Bashing damage every five minutes for the first 30 minutes, then one Lethal damage every five minutes thereafter.

**Resolution:** Cool off.

**Beat:** An additional Beat if the heat brought the character near death.

### Focused

**Effect:** +2 dice to an action requiring concentration.

**Resolution:** Attempt the relevant action.

### Guilty

**Effect:** −2 dice to resisting attempts to exploit the character’s guilt.

**Resolution:** Make amends or confront the guilt.

### Haunted

**Effect:** Supernatural disturbances interfere with the character’s activities at the Storyteller’s discretion.

**Resolution:** Resolve the haunting.

### Immobilised

The character is restrained or otherwise unable to move.

**Effect:** Cannot perform physical actions requiring movement.

**Resolution:** Break free or be released.

**Beat:** An additional Beat if the restriction allowed something terrible to happen.

### Indebted

**Effect:** Someone expects a significant favour from the character.

**Resolution:** Repay or otherwise settle the debt.

### Informed

The character possesses useful information about a topic or situation.

**Effect:** +2 dice to rolls directly related to the information.

**Resolution:** Act on the information in a significant way.

### Insane

The character is experiencing a severe mental disturbance or episode. This is a fictional Condition, not a clinical diagnosis.

**Effect:** Once per chapter, the Storyteller may impose a dice penalty equal to 10 minus Integrity on one roll.

**Resolution:** Significant rest or therapy.

**Beat:** An additional Beat if the disturbance hindered an important action.

### Inspired

The character feels particularly motivated.

**Effect:** +2 dice to a specific action related to the character’s goal or Aspiration.

**Resolution:** The relevant action succeeds or fails.

### Leg Wrack

A severe injury to one leg.

**Effect:** Halve movement Speed. Apply −2 dice to rolls involving running or Dodging.

**Resolution:** The leg heals or receives appropriate treatment.

**Beat:** An additional Beat if the injury significantly hindered an important action.

### Leveraged

**Effect:** −2 dice to rolls resisting someone exploiting their leverage over the character.

**Resolution:** Remove the leverage or fulfil the demand.

### Magically Marked

**Effect:** Others gain +2 dice on attempts to magically detect or track the character.

**Resolution:** Remove the mark.

### Notorious

**Effect:** −2 dice to appropriate Social rolls among those aware of the character’s reputation.

**Resolution:** Restore the character’s reputation.

### Obsessed

The character is consumed by a particular goal, idea or object.

**Effect:** −2 dice to actions unrelated to the obsession.

**Resolution:** Achieve the obsession, or have another character succeed on Manipulation + Empathy, contested by the affected character’s Resolve + Composure, to break it.

### Paranoid

**Effect:** −2 dice to Social rolls requiring trust or cooperation.

**Resolution:** Confront or resolve the source of suspicion.

### Poisoned

The character has been exposed to a toxin.

**Effect:** −2 dice to all rolls for the duration. Certain poisons also inflict damage over time.

**Resolution:** Medical treatment or the poison wearing off.

**Beat:** An additional Beat if the poison brought the character near death.

### Prepared

**Effect:** +2 dice to an action benefiting from previous preparation.

**Resolution:** Use that preparation.

### Prone

The character is lying on the ground.

**Effect:** −2 dice to physical actions and −2 Defence. Incoming melee attacks gain +2 dice; incoming ranged attacks suffer −2 dice.

**Resolution:** Stand up.

**Beat:** No Beat for resolving this Condition.

### Shaken

The character has experienced something deeply unsettling.

**Effect:** −2 dice to Resolve or Composure rolls.

**Resolution:** Successfully resolve a confrontation or take action to reduce the fear.

**Beat:** An additional Beat if the Condition caused failure on an important action.

### Sickened

**Effect:** −2 dice to physically demanding actions.

**Resolution:** Recover from the illness.

### Spooked

The character has experienced something strange or disturbing.

**Effect:** −1 die to all actions until resolved.

**Resolution:** Explain or resolve the source of fear.

**Beat:** An additional Beat if the Condition led to conflict with the group.

### Stunned

The character is temporarily dazed or disorientated.

**Effect:** Lose the Instant Action on the next turn. Defence is reduced to zero until that turn ends. Applicable Merits may modify the duration.

**Resolution:** The end of the character’s next turn.

### Swooned

**Effect:** −2 dice to actions directly opposing the object of the character’s affection.

**Resolution:** Overcome or act against those feelings.

---

## Equipment, Resources and Availability

Obtaining and using equipment.

### Equipment and Availability

Tools grant dice bonuses or other advantages when used for their intended purpose. Some actions require suitable equipment, such as medical instruments for surgery. Size, Durability and Structure describe an item’s physical properties.

Availability describes how hard an item is to obtain, from 0 to 5. Items of Availability 0 or 1 cost so little that characters can usually have them without a purchase.

Choose five significant starting items with the Storyteller’s approval, taking Availability, background, living circumstances and relevant Merits such as Resources, Allies or Status into account.

### Resources and Purchases

Once per chapter, a character with Resources may procure a significant item with Availability equal to or lower than their Resources rating, without a roll. Obtaining an item one Availability above Resources reduces the rating by one for a month. Items two or more Availability below Resources may be purchased as often as reasonably needed. Track the chapter purchase on the Resources Merit.

A reward of a one-off purchase at a given Availability grants one extra purchase at that Availability, in addition to the Resources purchase.

Restricted or unusual equipment may require Contacts, Allies, Status, Streetwise or other arrangements. The Resources Merit governs purchases; there is no separate default purchasing roll.

### Equipment Tags

Tags summarise common equipment properties. An item’s description may add further details.

| Tag | Effect |
| --- | --- |
| Concealable | Fits in a pocket or under a coat. |
| Two-handed | Requires both hands. |
| Heavy | Requires Strength 3 or more. Without it, the attack suffers −1 die. |
| Reach | Can strike a target 2 metres away. |
| Thrown | Attack with Dexterity + Athletics. Passive Defence against it is reduced by one. |
| Autofire | Can fire bursts. See Autofire. |
| Explosive | Uses the Explosives rules. |
| Chemical | Releases smoke, gas or an irritant. The item’s description gives its area and effect. |
| Consumable | Used up when it takes effect. |
| Obvious | Cannot be hidden when worn. |
| Mount | A living animal. Uses Health instead of Structure. |
| Aircraft | Flies. See Mounts and Aircraft. |
| Magical | A curio. Cannot be bought in an ordinary shop. |

### Armour

Armour provides a Defence bonus and converts a specified amount of incoming Lethal damage into Bashing. Conversion does not remove damage. Apply any restrictions listed for the particular armour. Armour becomes ineffective when its Structure reaches zero and must be repaired or replaced. The table shows standard examples; the Equipment Compendium lists further armour.

| Armour | Defence | Lethal to Bashing | Structure | Availability |
| --- | --- | --- | --- | --- |
| Reinforced Clothing | +1 | 1 | 14 | 2 |
| Kevlar Vest | +1 | 3 | 16 | 3 |
| Flak Jacket | +2 | 4 | 18 | 4 |
| Full Riot Gear | +4 | 6 | 20 | 4 |
| Military Helmet | +2 (head) | 5 (head) | 15 | 4 |
| Sports Helmet | Not specified | Not specified | 12 | 3 |

**Example:** Reinforced Clothing converts one point of an incoming four Lethal damage to Bashing, leaving three Lethal and one Bashing. A Sports Helmet prevents attacks targeting the head from inflicting Stunned.

### Equipment Dice Bonuses

Apply any attack dice bonus listed for the weapon; shotguns, for example, grant +1 attack die. Only tens explode. Weapon Initiative penalties apply while the weapon is wielded.

### Equipment Quality

Any weapon, tool or kit can be obtained in a better version. An item’s bonus cannot exceed +5, and its Availability cannot exceed 5.

| Quality | Bonus | Availability | Structure |
| --- | --- | --- | --- |
| Fine | +1 | +1 | — |
| Master-forged | +2 | +2 | +2 |

### Objects and Structure

Structure is the equivalent of Health for objects. Armour, vehicles and some large items list their own Structure. For other objects, use the defaults under Durability and Default Structure. An object is destroyed at zero Structure.

Each point of damage removes Structure according to its type.

| Damage type | Structure lost per point |
| --- | --- |
| Bashing | 1 |
| Lethal | 2 |
| Aggravated | 3 |

### Size Reference

These examples illustrate the original Size scale. Use an individual item’s listed Size where available.

| Size | Examples |
| --- | --- |
| 1 | Handheld object or tool; rodent |
| 2 | Infant, cat, sword, skateboard |
| 3 | Medium-sized dog, child, window, two-handed tool, stool |
| 4 | Spear, teenager, chair |
| 5 | Adult, door, electric scooter |
| 6 | Large adult, deer, bicycle |
| 7 | Alligator, bear, coffin |
| 8 | Vault door, compact car |
| 10 | Sports car, moose |
| 12 | Shark, luxury car |
| 15 | SUV, elephant |
| 20 | Light aeroplane, yacht, articulated lorry |

### Durability and Default Structure

Durability measures resistance to damage and is used when penetrating cover. Use an item’s listed Durability and Structure where available. Otherwise, use the defaults below.

| Object | Durability | Structure |
| --- | --- | --- |
| Small item (a watch, a lens, a bottle) | 1 | 2 |
| Tool or weapon | 2 | 6 |
| Large item (a trunk, a door, a crate) | 3 | 10 |
| Iron or steel fitting (a safe, a strong door) | 5 | 15 |

### Crafting and Customisation

Crafting and customising equipment are Extended Actions, usually using Intelligence or Dexterity + Crafts. Other appropriate Skills may be used for specialised work. Suitable tools and materials are required. The Storyteller determines the required successes and interval. The following are suggested crafting benchmarks, not mandatory thresholds.

| Complexity | Typical total successes |
| --- | --- |
| Simple item | 5 |
| Advanced item | 10–15 |
| Complex or custom item | 20+ |

### Equipment and Vehicle Repairs

Repairing damaged equipment is an Extended Action using Intelligence + Crafts. The required successes equal the Structure lost. For vehicles, use Intelligence + Drive; the Storyteller determines required successes according to the severity of damage. Apply any relevant repair Merits.

### Vehicles

Vehicles have Structure, Acceleration, Safe Speed and Maximum Speed. Use the vehicle’s listed Structure; if none is listed, Structure equals Size × Durability + 10. A vehicle is unusable when its Structure reaches zero.

Acceleration is the number of metres per turn by which a vehicle can increase its Speed. A successful Dexterity + Drive roll doubles Acceleration for one turn.

Safe Speed is the highest Speed at which a vehicle can normally be operated without a Dexterity + Drive roll to maintain control. Maximum Speed is the upper limit. Apply −1 die to manoeuvring rolls for every ten metres per turn above Safe Speed.

### Mounts and Aircraft

Riding uses Dexterity + Animal Ken. Driving a cart or carriage uses Dexterity + Drive. Mounts use Health instead of Structure.

Balloons drift with the wind. The pilot can rise or fall but cannot steer. Piloting a balloon uses Wits + Drive.

### Vehicle Collisions

The type of damage depends on the vehicle’s Speed. Apply the corresponding Structure damage rules. The Storyteller determines the amount of damage.

| Speed | Damage type |
| --- | --- |
| Within Safe Speed | Bashing |
| Above Safe Speed | Lethal |
| At Maximum Speed | Aggravated |

---

## Integrity and Breaking Points

How significant experiences affect a character’s Integrity.

### Breaking Points

A Breaking Point is an experience that challenges your character’s personal beliefs, circumstances or sense of self. The Storyteller determines when one applies and how many successes are required. Roll Resolve + Composure using ordinary successes (6+), with normal Risk and Willpower rules.

If you succeed, retain your Integrity. If you fail, lose one dot. Experiencing a Breaking Point awards one Beat under the usual safeguards. If Integrity reaches zero, the character becomes an NPC.

Ordinary magic is not inherently a Breaking Point. Losing a Touchstone may trigger one, but does not automatically cost Integrity or impose Broken.

---

## Chases and Social Maneuvering

Pursuit and longer social encounters.

### Chases

A chase is a contest between a pursuer and a pursued character. Each participant normally needs five accumulated successes, adjusted by the Storyteller for circumstances and applicable Merits.

The participant with the Edge selects an appropriate dice pool for the turn, subject to Storyteller approval, and rolls first. Both participants accumulate successes towards their own targets. Use ordinary 6+ successes and normal Risk, Willpower and Rote rules. The first participant to reach their target wins.

| Environment | Example dice pool |
| --- | --- |
| Crowded street | Dexterity + Athletics |
| Cornfield | Wits + Survival |
| Junkyard with animals | Wits + Animal Ken |

### Seizing the Edge

Before rolling, the participant without the Edge may predict the exact number of successes they will roll, with a minimum prediction of one. If correct, they gain the Edge for the next turn, regardless of whether they outrolled their opponent.

### Chase Outcomes

If the pursuer wins, they catch the pursued character and receive one Instant Action before combat begins. If the pursued character wins, they escape and the chase ends. The Storyteller determines the initial Edge and resolves any ties. Apply relevant chase Merits, including Parkour.

### Social Maneuvering: Doors

State the desired outcome. The Storyteller determines whether the request is reasonable. Base Doors equal the lower of the target’s Resolve or Composure. Add Doors where the request conflicts with their interests or requires a significant sacrifice. Opening all required Doors resolves the attempt towards the agreed goal.

| Circumstance | Additional Doors |
| --- | --- |
| Conflicts with interests or Aspirations | +1 |
| Requires significant sacrifice (such as wealth, Status or relationships) | +2 |

### Impressions

The target’s Impression determines how frequently an attempt to open a Door can be made. Perfect Impression requires significant leverage.

Actively bribing, flattering, tempting or otherwise influencing the target requires an appropriate roll, normally Manipulation + Persuasion or Manipulation + Subterfuge. Success improves Impression by one level.

| Impression | Description | Attempt interval |
| --- | --- | --- |
| Hostile | Active dislike or distrust | None until Impression improves |
| Average (default) | Ordinary initial Impression | Once per week |
| Good | Some trust established | Once per day |
| Excellent | Significant trust or admiration | Once per hour |
| Perfect | Completely won over; significant leverage required | Once per turn |

### Opening Doors

At each permitted interval, roll an appropriate Attribute + Skill, such as Manipulation + Persuasion or Wits + Empathy. Subtract half the lower of the target’s Resolve or Composure, rounded down. This specific resistance penalty is used instead of the general full Resistance Attribute penalty. The Storyteller sets the required successes; use ordinary 6+ successes and normal Exceptional Success rewards.

| Outcome | Effect |
| --- | --- |
| Success | Open one Door |
| Exceptional Success | Open two Doors |
| Failure | Cumulative −1 die on subsequent attempts |

### Failed Attempts and Previous Influence

Each failed attempt imposes a cumulative −1 die penalty on later attempts until a Door opens or Impression improves. Two consecutive failures may worsen Impression by one level at the Storyteller’s discretion. Pressing too aggressively may also worsen Impression. A meaningful setback may qualify for a Beat.

A character who previously succeeded in Social Maneuvering against the same target gains +1 die on future Social Maneuvering rolls involving that target. Apply relevant Social Merits.

---

## Appendix A — Skill and Specialty library

The approved default library contains three Specialties per Skill. The descriptions explain expertise rather than granting new abilities.

### Mental Skills

#### Academics

Humanities, scholarly knowledge and established bodies of learning.

- **History:** Knowledge of historical events, societies and developments.
- **Law:** Understanding legal systems, regulations and legal procedures.
- **Theology:** Knowledge of religious beliefs, doctrines and traditions.

#### Computer

Operation and understanding of computer systems and digital information.

- **Hacking:** Gaining or manipulating access to computer systems.
- **Data Analysis:** Interpreting datasets, patterns and digital information.
- **Digital Forensics:** Recovering and examining digital evidence.

#### Crafts

Creating, maintaining and modifying physical objects.

- **Repair:** Restoring damaged or malfunctioning objects.
- **Fine Craftsmanship:** Producing precise, detailed or high-quality work.
- **Improvisation:** Creating practical solutions using available materials.

#### Investigation

Gathering evidence and drawing conclusions.

- **Forensics:** Analysing physical evidence to establish what occurred.
- **Scene Examination:** Systematically searching locations for clues.
- **Surveillance:** Observing subjects, locations and activities.

#### Medicine

Understanding and treating injury, illness and medical conditions.

- **Emergency Care:** Providing immediate treatment and stabilisation.
- **Surgery:** Performing medical procedures requiring surgical intervention.
- **Diagnosis:** Identifying injuries, illnesses and their underlying causes.

#### Occult

Knowledge of supernatural phenomena, beliefs and traditions.

- **Supernatural Creatures:** Identifying and understanding supernatural beings.
- **Rituals:** Recognising and interpreting occult ceremonies and practices.
- **Spirits:** Knowledge of spiritual entities and associated traditions.

#### Politics

Understanding power, institutions and political relationships.

- **Lobbying:** Influencing political or institutional decision-makers.
- **Intrigue:** Recognising and navigating political schemes and rivalries.
- **Diplomacy:** Managing relationships between factions and institutions.

#### Science

Understanding natural phenomena through systematic knowledge.

- **Chemistry:** Understanding substances, compositions and reactions.
- **Physics:** Understanding forces, energy and physical phenomena.
- **Biology:** Understanding living organisms and biological processes.

### Physical Skills

#### Athletics

Physical movement, coordination and exertion.

- **Swimming:** Moving effectively through water.
- **Acrobatics:** Balancing, tumbling and performing agile movements.
- **Climbing:** Ascending or traversing difficult surfaces.

#### Brawl

Unarmed combat.

- **Grappling:** Restraining, controlling or wrestling opponents.
- **Dirty Fighting:** Using opportunistic and unconventional unarmed techniques.
- **Boxing:** Trained punching techniques and associated footwork.

#### Drive

Operating vehicles.

- **High-Speed Driving:** Maintaining control while travelling at high speeds.
- **Heavy Vehicles:** Operating large or cumbersome vehicles.
- **Stunt Driving:** Executing difficult or unusual vehicle manoeuvres.

#### Firearms

Operating firearms.

- **Long-Range Shooting:** Accurate shooting over extended distances.
- **Handguns:** Operating and firing pistol-type weapons.
- **Long Guns:** Operating rifles, shotguns and comparable shoulder-fired weapons.

#### Larceny

Covert acquisition, unlawful access and related practical techniques.

- **Lockpicking:** Opening locks without their intended keys.
- **Pickpocketing:** Removing possessions without their owner's awareness.
- **Forgery:** Producing convincing false documents or credentials.

#### Stealth

Avoiding detection.

- **Camouflage:** Blending into surroundings to avoid visual detection.
- **Shadowing:** Following a subject without being noticed.
- **Evasion:** Avoiding active searches and attempts to locate the character.

#### Survival

Remaining safe and resourceful in challenging environments.

- **Foraging:** Finding food and useful natural resources.
- **Tracking:** Following physical traces left by creatures or people.
- **Navigation:** Determining routes and maintaining orientation.

#### Weaponry

Using weapons governed by the Weaponry Skill.

- **Melee:** Using weapons designed for close combat.
- **Ranged:** Using ranged weapons governed by Weaponry rather than Firearms or other Skills.
- **Improvised:** Using objects not originally designed as weapons.

### Social Skills

#### Animal Ken

Understanding and interacting with animals.

- **Handling:** Safely and effectively working with animals.
- **Training:** Teaching animals behaviours and responses.
- **Behaviour:** Interpreting animal intentions and behavioural signals.

#### Empathy

Understanding emotions and interpersonal behaviour.

- **Detecting Lies:** Recognising indications of dishonesty.
- **Counselling:** Providing emotional guidance and support.
- **First Impressions:** Assessing people during initial encounters.

#### Expression

Communicating ideas through creative or expressive methods.

- **Acting:** Portraying characters and performing convincingly.
- **Writing:** Communicating through creative or effective written work.
- **Public Speaking:** Addressing audiences clearly and effectively.

#### Intimidation

Influencing others through fear or pressure.

- **Physical Presence:** Using appearance, posture and physical bearing to intimidate.
- **Veiled Threats:** Communicating implied threats.
- **Interrogation:** Applying pressure to obtain information.

#### Persuasion

Influencing opinions and decisions through communication.

- **Negotiation:** Reaching agreements and compromises.
- **Flirting:** Building attraction or romantic rapport.
- **Debate:** Presenting and defending arguments.

#### Socialize

Navigating social occasions and relationships.

- **High Society:** Interacting within prestigious or elite social circles.
- **Small Talk:** Establishing rapport through casual conversation.
- **Hosting:** Organising and facilitating social gatherings.

#### Streetwise

Understanding informal social networks and underground communities.

- **Black Markets:** Locating and navigating illicit trade networks.
- **Criminal Organisations:** Understanding criminal groups and their structures.
- **Local Knowledge:** Obtaining practical information through local communities and informal networks.

#### Subterfuge

Deception and concealment of intentions.

- **Lying:** Communicating false information convincingly.
- **Misdirection:** Diverting attention or encouraging false conclusions.
- **Impersonation:** Convincingly presenting oneself as another person or identity.

### Magical Skills

#### Arcana

Understanding magic itself.

- **Theory:** Understanding underlying magical principles.
- **Mechanics:** Understanding how magical effects function and interact.
- **History:** Knowledge of magical discoveries, traditions and developments.

#### Sensing

Magically perceiving and interpreting information.

- **Detection:** Discovering the presence of magic or magical phenomena.
- **Identification:** Determining the nature or properties of detected magic.
- **Tracking:** Following magical traces or signatures.

#### Attunement

Establishing magical connections with subjects.

- **Living Beings:** Attuning to living people and creatures.
- **Objects:** Attuning to physical objects and materials.
- **Spirits:** Attuning to spiritual or incorporeal entities.

#### Projection

Extending and directing magical effects.

- **Distance:** Directing magical effects across applicable distances.
- **Area:** Directing magical effects over applicable areas.
- **Duration:** Sustaining or controlling the duration of magical effects.

#### Infusion

Channeling magical energy into or between subjects.

- **Augmentation:** Enhancing existing properties or capabilities.
- **Transfer:** Moving magical energy between subjects.
- **Imbuement:** Bestowing magical properties upon objects.

#### Synthesis

Combining and reconciling properties through magic.

- **Integration:** Incorporating magical effects or properties into an existing subject or structure.
- **Combination:** Bringing separate magical effects or properties together.
- **Harmony:** Reconciling properties or effects so they function compatibly.

#### Ritual

Performing structured magical workings.

- **Preparation:** Establishing the arrangements required for a ritual.
- **Components:** Selecting and incorporating appropriate ritual materials.
- **Complexity:** Managing elaborate or intricate ritual procedures.

#### Disjunction

Interfering with or dismantling magic.

- **Effects:** Interfering with active magical phenomena.
- **Enchantments:** Disrupting established enchantments and imbued effects.
- **Connections:** Severing or weakening magical links between subjects.

---

## Appendix B — Merit library

The following entries preserve the prepared approved descriptions and rating-specific abilities. Tracker metadata identifies the existing manual reminders; it does not establish extra benefits.

### Allies (1–5 dots)

Each instance represents a specific group willing to help your character. Per chapter, request favours up to the Ally’s rating without a roll. To extend influence beyond the rating, roll Manipulation + Persuasion + Allies, penalised by the difficulty of the favour. Success: the favour is granted. Failure: lose one dot of Allies, potentially restored by chapter end. Dramatic failure: the ally turns against you. Exceptional success: do not lose a dot.

The following are rating benchmarks; ratings two and four fall between them.

**• Small favours**

**••• Significant influence**

**••••• Major influence**

### Alternate Identity (1–3 dots)

Your character has developed a separate identity.

**• Alias:** Maintain an alias and gain +1 die on appropriate Subterfuge rolls to sustain it.

**•• Established Identity:** The identity has a believable history, supporting records, possessions and acquaintances appropriate to the setting.

**••• Comprehensive Identity:** The identity is comprehensive enough to withstand investigation. Increase the relevant Subterfuge bonus to +2 instead of +1.

### Ambidextrous (1 dot)

Your character is equally capable with either hand. Ignore the ordinary -2 off-hand penalty when using the non-dominant hand. This does not grant an additional action or attack.

### Analytical Mind (2 dots)

**Prerequisites:** Intelligence •••

Once per scene, after a successful relevant Mental Skill roll, ask the Storyteller one additional question about the information uncovered. Where appropriate, you may instead record one additional clue element.

| Usage reminder | Unlock rating | Uses | Reset | Stable key |
| --- | ---: | ---: | --- | --- |
| Additional question or clue | 2 | 1 | scene | `analytical_mind_question` |

### Anonymity (1–5 dots)

**Prerequisites:** Cannot have Fame

Reduce attempts to trace or locate your character by one die per dot. Your character avoids official and financial records or their setting-appropriate equivalents.

### Appraisal (1 dot)

**Prerequisites:** Crafts •• or Expression •• or Academics ••

Gain +2 dice on appropriate rolls to determine an object’s quality, authenticity, value, cultural or historical significance, or creator or origin, where the available evidence permits.

### Arcane Resilience (2 dots)

**Prerequisites:** Fortitude •••

Once per scene, when you fail a roll to resist a hostile magical effect, spend 1 Willpower to reroll the entire resistance roll, including any banked successes. Retain the original dice pool and Risk Dice allocation, and accept the replacement result. This full-roll reroll cannot combine with Rote or ordinary Willpower rerolls. Does not apply to ordinary Defence or damage from successful magical attacks.

| Usage reminder | Unlock rating | Uses | Reset | Stable key |
| --- | ---: | ---: | --- | --- |
| Arcane Resilience | 2 | 1 | scene | `arcane_resilience_reroll` |

### Area of Expertise (1 dot)

**Prerequisites:** (Resolve •• or Fortitude ••), and one Skill Specialty

Choose one Skill Specialty, including a Magical Skill Specialty. When that Specialty applies, its normal +1 dice bonus becomes +2 instead. This Merit can be purchased for different Specialties; bonuses for the same Specialty do not stack.

### Aura Reading (2 dots)

**Prerequisites:** Sensing ••, Empathy •

Spend 1 Willpower and perform a magical action contested by the target’s Resolve + Composure. On success, determine their strongest current emotion or whether they are affected by supernatural mental influence. This does not reveal specific thoughts or memories.

### Bowmanship (1–4 dots)

**Prerequisites:** Dexterity •••, Weaponry ••

Your character is trained in archery.

**• Arcing Fire:** Double the range increments for bows.

**•• Bullseye:** When targeting a specific body part, reduce bow damage by one to gain +2 dice on the attack roll.

**••• Out of Nowhere:** After attacking an unaware target, roll Dexterity + Stealth as a reflexive action against the target’s Wits + Composure. If you win, the target gains Shaken.

**•••• Death from Above:** Arc a shot to bypass horizontal cover, taking a -2 penalty. Overhead protection still applies normally.

### Boxing (1–5 dots)

**Prerequisites:** Strength ••, Dexterity ••, Stamina ••, Brawl ••, Athletics ••

Your character excels in boxing styles.

**• Head Protection:** Gain +1 Defence against unarmed attacks. Attackers targeting your head suffer a -1 penalty.

**•• Defensive Jab:** Once per turn, when an opponent within reach misses an attack, deal 1 Bashing damage ignoring armour. If Dodging, instead deal 1 Bashing per two extra successes over the opponent’s attack roll.

**••• Knockout Artist:** Where a Size-based threshold is used to apply Stunned, treat the target’s Size as one lower, or two lower when aiming for the head.

**•••• Combination:** On a successful Brawl attack, roll Dexterity as a bonus dice pool and add those successes to damage.

**••••• Out for the Count:** When you inflict Stunned, it lasts as many turns as the damage inflicted, to a maximum of three turns, unless the victim spends Willpower to recover.

| Usage reminder | Unlock rating | Uses | Reset | Stable key |
| --- | ---: | ---: | --- | --- |
| Defensive Jab | 2 | 1 | turn | `boxing_defensive_jab` |

### Close Quarters Shooting (1–3 dots)

**Prerequisites:** Composure ••, Dexterity •••, Firearms ••

Your character specialises in practical, high-pressure firearms use.

**• Shoot First:** If your gun is drawn, add Firearms to Initiative. With Quick Draw, you can draw and fire using this enhanced Initiative during the first combat turn.

**•• Suppressive Fire:** When using Covering Fire, opponents cannot benefit from aiming against you. You may apply Defence to incoming Firearms attacks in addition to cover bonuses. This can be used with semi-automatic weapons.

**••• Secondary Target:** Use objects or ricochets instead of directly aiming at the target. The attack deals Bashing damage, ignores cover penalties and does not add the weapon’s damage rating.

### Combat Awareness (2 dots)

**Prerequisites:** Wits •••, and (Brawl •• or Weaponry •• or Firearms ••)

Ignore the first point of cumulative Defence reduction from successive attacks each turn.

### Combat Medic (2 dots)

**Prerequisites:** Medicine ••, Wits ••

Gain +2 dice on appropriate Medicine rolls to stabilise someone under immediate danger. Ignore ordinary combat stress penalties on those rolls, but not penalties from missing tools, injury or environmental hazards. This does not itself heal damage.

### Commanding Presence (1 dot)

**Prerequisites:** Presence •••

Automatically gain the attention of a group where reasonable. Gain +2 dice on appropriate rolls when addressing a distracted, distressed or disorderly group. This does not compel obedience.

### Contacts (1–5 dots)

Each dot represents a contact in a specific sphere or organisation who provides information, not services. Choose distinct contacts within each purchase. Contacts granted by Professional Training may overlap with independently purchased Contacts, but this does not grant a stacking dice bonus. Roll Manipulation + an appropriate Social Skill with modifiers from -3 to +3 based on relationship and difficulty. Successful rolls can discover another character’s Social Merits or relevant Conditions. Contacts cannot exceed five dots in total, including granted dots, and are subject to opposition from Allies or Status.

### Counterattack (3 dots)

**Prerequisites:** Dexterity •••, and (Brawl ••• or Weaponry •••)

Once per scene, when an opponent within reach fails a close attack against you, spend 1 Willpower to make a reflexive close attack against that opponent. A counterattack cannot trigger another counterattack, and the same incoming attack cannot trigger both this Merit and another automatic retaliation such as Defensive Jab.

| Usage reminder | Unlock rating | Uses | Reset | Stable key |
| --- | ---: | ---: | --- | --- |
| Counterattack | 3 | 1 | scene | `counterattack_retaliate` |

### Counterspell (2 dots)

**Prerequisites:** Control ••, Disjunction ••

Once per scene, when you perceive another character performing a magical action, spend 1 Willpower to attempt to interfere reflexively. Make an appropriate magical action using Disjunction, contested by the opposing magical action. Use the same success threshold as the magical action being countered. If you achieve more successes, the opposing action fails. You must be capable of perceiving and interfering with the magic. This does not affect abilities that cannot reasonably be interrupted.

| Usage reminder | Unlock rating | Uses | Reset | Stable key |
| --- | ---: | ---: | --- | --- |
| Counterspell | 2 | 1 | scene | `counterspell_interrupt` |

### Crack Driver (2, 3 dots)

**Prerequisites:** Drive •••

Your character is an exceptionally skilled operator of vehicles appropriate to the setting. Available ratings are two or three dots.

**•• Steady Driver:** When focusing solely on driving, add Composure to Drive rolls. Attempts to disable the vehicle suffer a penalty equal to Composure.

**••• Quick Response:** Once per turn, take a Drive action reflexively.

| Usage reminder | Unlock rating | Uses | Reset | Stable key |
| --- | ---: | ---: | --- | --- |
| Quick Response | 3 | 1 | turn | `crack_driver_quick_response` |

### Direction Sense (1 dot)

Your character always knows which direction they face, never suffers ordinary navigation penalties and can find their way without a roll unless extraordinary circumstances apply, such as magical interference.

### Double Jointed (2 dots)

**Prerequisites:** Dexterity •••

Automatically escape mundane restraints without a roll. When grappled, subtract your Dexterity from an opponent’s rolls to overpower you, provided you are not making aggressive actions.

### Eidetic Memory (2 dots)

Automatically recall relevant experiences without a roll. Gain +2 dice on Intelligence + Composure or other appropriate rolls to recall obscure or complex information.

### Elemental Magic (1–5 dots)

**Prerequisite:** Potency •••

Your character can exert magical control over natural elements, including fire and heat, cold and ice, electricity, air, water, and earth.

**• Minor Influence:** Create tiny, harmless elemental changes. Warm or cool an object slightly, produce sparks, stir water, create a faint breeze, shift loose dirt, or influence a tiny existing flame. These effects cannot deal damage or impose Conditions.

**•• Moderate Influence:** Produce small but useful elemental effects. Light or extinguish a small flame, noticeably chill an object, move a small quantity of water, create a strong localized gust, shift loose earth, or produce a noticeable electrical discharge. These effects cannot directly deal damage.

**••• Greater Influence:** Produce greater but contained effects. Freeze a small surface, shape an ordinary fire, forcefully move loose material, or produce a painful electrical discharge. A direct offensive use can inflict 1 Bashing damage.

**•••• Major Influence:** A direct elemental attack deals Bashing damage equal to successes, with no additional weapon modifier. Instead of damage, an appropriate effect may knock a target Prone or apply a -1 penalty to an appropriate action for one turn.

**••••• Elemental Mastery:** You can manipulate roughly human-sized quantities of appropriate elemental material and maintain particularly difficult effects. Spend 1 Willpower before a direct elemental attack to make its damage Lethal instead of Bashing.

### Enchantment (1–4 dots)

**Prerequisites:** Control ••, Attunement ••, Empathy •

Your character can magically influence emotions, attitudes, and intentions. Enchantment cannot force someone to knowingly cause themselves serious harm, betray a deeply held conviction, or perform an action completely contrary to their established interests.

**• Emotional Nudge:** Subtly strengthen or weaken an emotion already present in a character. This does not force the target to take any particular action.

**•• Beguile:** Make a magical action contested by the target's Resolve + Composure. On a success, positively or negatively influence the target's attitude towards a person, group, or subject for the remainder of the scene. Appropriate social actions that exploit this altered attitude gain +2 dice.

**••• Suggestion:** Spend 1 Willpower and make a magical action contested by the target's Resolve + Composure. On a success, give the target a brief and reasonable instruction they are magically inclined to follow. This cannot require serious self-harm, significant personal sacrifice, or an action strongly opposed to their Aspirations or established interests.

**•••• Emotional Manipulation:** Spend 1 Willpower and make a magical action contested by the target's Resolve + Composure. On a success, instil a powerful emotion in the target, even if that emotion was not previously present. The target suffers a -2 penalty to actions directly opposed to that emotion for the remainder of the scene.

### Encyclopedic Knowledge (2 dots)

Choose a Skill, including a Magical Skill. Your character has extensive factual knowledge about that topic, even without dots in the Skill. Roll Intelligence + Wits when dealing with that field. On success, the Storyteller provides a relevant fact or detail. Your backstory must justify this knowledge.

### Environmental Adaptation (2 dots)

**Prerequisites:** Stamina ••, Survival ••

Double the duration of exposure to environmental hardships before harm occurs or a resistance roll becomes necessary. Reduce associated environmental action penalties by two, to a minimum of zero. This does not grant immunity. Applies generally rather than being purchased separately for each environment.

### Eye for the Strange (2 dots)

**Prerequisites:** Wits ••, and (Occult • or Investigation •)

When successfully examining evidence with an appropriate Investigation or Occult roll, determine whether supernatural activity was involved and uncover one detail about its nature, method or effect that can reasonably be inferred. This does not directly perceive supernatural phenomena.

### Fame (1–3 dots)

**Prerequisites:** Cannot have Anonymity

Choose the sphere in which you are known. Gain +1 die per dot on Social rolls involving those impressed by your fame. Attempts to track or recognise you also gain +1 per dot.

**• Local or subcultural recognition**

**•• Regional recognition**

**••• Global fame within the chosen sphere**

### Fighting Finesse (2 dots)

**Prerequisites:** Dexterity •••, and a Specialty in Brawl or Weaponry

Choose an existing Brawl or Weaponry Specialty. Substitute Dexterity for Strength when making rolls with that Specialty. Purchase separately for different Specialties.

### Force (1–4 dots)

**Prerequisites:** Potency •• or Strength •••

Your character can exert magical kinetic force without physically touching an object, allowing them to push, pull, lift, or suspend things at a distance.

**• Invisible Hand:** Move extremely light unattended objects such as paper, coins, keys, or utensils over a short distance. Simple unopposed movements do not normally require a roll.

**•• Telekinesis:** Manipulate unattended objects that could comfortably be carried in one hand. Retrieve objects from across a room, open unlocked doors, pull levers, or hold small items suspended.

**••• Kinetic Push:** Exert enough force to noticeably affect a person or move heavier objects. An offensive use can inflict 1 Bashing damage, or push an unwilling target a short distance if the magical action overcomes their resistance.

**•••• Impact:** Manipulate roughly human-sized loads for brief periods. On a successful opposed magical action against a person, choose one of the following:

- Deal Bashing damage equal to successes.
- Knock the target Prone.
- Push the target a short distance appropriate to the scene.

### Giant (3 dots)

**Prerequisites:** Stamina •••

Your character is unusually large for their species. Increase Size by one above the adult species baseline, with the corresponding increase to Health.

### Glamour (1–4 dots)

**Prerequisite:** Control ••

Your character can magically manipulate light, appearance, sound, and sensory perception, creating illusions and disguising the appearance of real things. Characters with reason to doubt a Glamour may attempt to see through it with Wits + Composure, contested by the magical action that created it.

**• Trick of the Light:** Create minor sensory alterations. Change colour or brightness, produce a faint sound, cause shadows to move strangely, create harmless light, or alter another similarly insignificant sensory detail.

**•• Simple Illusion:** Create a convincing illusion affecting one sense and no larger than a small object. This could create a false voice, small image, magical light source, or make an object appear to be made from another material.

**••• Deception:** Create a person-sized illusion affecting one sense, or a smaller illusion affecting two senses. When another character acts on false information created by the Glamour, they suffer a -1 penalty to the relevant action.

**•••• Greater Glamour:** Create a convincing person-sized illusion incorporating several senses, or substantially disguise a person or object. Glamour cannot create true invisibility, but when used for concealment it imposes a -2 penalty on attempts to notice or identify the subject. Physical interaction may reveal inconsistencies.

### Good Time Management (1 dot)

**Prerequisites:** Academics •• or Science •• or Crafts ••

When performing an Extended Action, including a magical ritual, halve the time between rolls unless its interval is explicitly fixed.

### Hardy (1–3 dots)

**Prerequisites:** Stamina •••

Add the Merit’s rating to rolls to resist disease, poison, deprivation, unconsciousness and suffocation.

### Heavy Weapons (1–5 dots)

**Prerequisites:** Stamina •••, Strength •••, Athletics ••, Weaponry ••

Your character is trained in heavy two-handed weapons.

**• Sure Strike:** Reflexively remove three dice from the attack pool, after penalties, to increase the weapon damage rating by one for the turn. Minimum pool zero.

**•• Threat Range:** If stationary and not Dodging, one enemy entering your reach per turn suffers 1 Lethal damage and a Defence penalty equal to your weapon’s damage rating for the next turn.

**••• Bring the Pain:** Sacrifice Defence to make a standard attack. Damage dealt imposes an action penalty on the victim’s next turn equal to that damage, capped at three.

**•••• Warding Stance:** Spend 1 Willpower to add the weapon’s damage rating as armour for the turn. Does not protect against Firearms attacks.

**••••• Rending:** Spend 1 Willpower before attacking to inflict one additional Aggravated damage if the attack succeeds. This Willpower expenditure does not also grant ordinary Willpower rerolls.

| Usage reminder | Unlock rating | Uses | Reset | Stable key |
| --- | ---: | ---: | --- | --- |
| Threat Range | 2 | 1 | turn | `heavy_weapons_threat_range` |

### Holistic Awareness (1 dot)

**Prerequisites:** Medicine • or Survival ••

Roll Wits + Survival to obtain suitable materials for basic medical treatment when conventional equipment is unavailable. The Storyteller determines whether appropriate materials exist in the environment.

### Improvisation (2 dots)

**Prerequisites:** Wits ••• or Crafts ••• or Synthesis •••

Reduce penalties caused by improvised or unsuitable equipment by two, to a minimum of zero, where improvisation is reasonably possible.

### Infiltrator (1–3 dots)

**Prerequisites:** Dexterity ••, Stealth ••

Your character specialises in covert access.

**• Silent Movement:** Reduce Stealth penalties caused by noisy or difficult surfaces by two, to a minimum of zero.

**•• Identify Opening:** Once per scene, after successfully observing a guarded location, ask the Storyteller for one opening, blind spot or weakness, if one exists.

**••• Covert Entry:** Once per scene, treat a Stealth roll for entering, moving through or leaving a restricted location as a free Rote Action.

| Usage reminder | Unlock rating | Uses | Reset | Stable key |
| --- | ---: | ---: | --- | --- |
| Identify Opening | 2 | 1 | scene | `infiltrator_opening` |
| Covert Entry | 3 | 1 | scene | `infiltrator_covert_entry` |

### Instructor (2 dots)

**Prerequisites:** Expression ••, and the chosen Skill •••

Choose a Skill in which your character has at least three dots, including Magical Skills. When successfully contributing as a secondary participant in a Teamwork action involving the selected Skill, add one automatic success to your contribution. Purchase separately for different Skills.

### Iron Will (2 dots)

**Prerequisites:** Resolve •••

Once per scene, treat a roll to resist hostile social influence as a free Rote Action.

| Usage reminder | Unlock rating | Uses | Reset | Stable key |
| --- | ---: | ---: | --- | --- |
| Iron Will | 2 | 1 | scene | `iron_will_resist` |

### Language (1 dot)

Your character can speak, read and write fluently in one chosen language beyond their native tongue. Each purchase grants a different language.

### Library (1–3 dots)

Choose a Mental or Magical Skill. Your character has access to extensive knowledge and resources relating to that Skill. Add this Library’s rating to Extended Action rolls involving the chosen Skill where access to the Library is relevant. Other characters may use it with your permission. Purchase separately for different Skills.

### Light Weapons (1–3 dots)

**Prerequisites:** (Wits ••• or Fighting Finesse ••), Dexterity •••, Athletics ••, Weaponry ••

Your character specialises in small, one-handed weapons with a damage rating of two or lower.

**• Rapidity:** Sacrifice weapon damage for the turn to add Weaponry to Initiative. The weapon counts as +0 damage for the turn.

**•• Thrust:** Trade Defence one-for-one for attack dice. Cannot be used after Defence has been used earlier in the turn, or with an all-out attack.

**••• Feint:** On a successful attack, deal no damage. Your next attack against that target by the end of your next turn ignores up to three points of Defence and deals two additional damage if successful.

### Marksmanship (1–4 dots)

**Prerequisites:** (Composure ••• or Resolve •••), and (Firearms •• or Weaponry ••)

Your character has mastered precise ranged weapons. Use the relevant Skill, with at least two dots in that Skill. These manoeuvres require aiming and sacrificing Defence for the turn.

**• Through the Crosshairs:** Maximum aiming bonus becomes the higher of Composure or Resolve plus the relevant ranged weapon Skill, rather than the ordinary +3.

**•• Precision Shot:** For a called shot, reduce weapon damage by one for each point of called-shot penalty removed.

**••• A Shot Rings Out:** Shoot into crowds without risk of accidentally hitting unintended targets; a miss goes wide.

**•••• Ghost:** Apply the relevant ranged weapon Skill rating as a penalty to rolls to notice or investigate your vantage point.

### Martial Arts (1–5 dots)

**Prerequisites:** Resolve •••, Dexterity •••, Athletics ••, Brawl ••

Your character is skilled in unarmed martial arts.

**• Focused Attack:** Reduce called-shot penalties by one and ignore one point of armour.

**•• Defensive Strike:** Add one or two points to Defence and subtract the same amount from your attack roll. Cannot be used with Dodge.

**••• Whirlwind Strike:** While Defence is active, deal 1 Bashing damage to each enemy within reach each turn they remain close. Spend 1 Willpower to increase this to 2 Bashing for one turn.

**•••• The Hand as Weapon:** Your unarmed strikes deal Lethal damage.

**••••• The Touch of Death:** Your strikes count as weapons with a damage rating of 2.

### Meditative Mind (1, 2, 4 dots)

Your character gains increased benefits from meditation. Available ratings are one, two or four dots; the higher ratings retain the earlier benefits.

**• Meditative Focus:** Ignore environmental penalties and wound penalties while meditating.

**•• Inner Calm:** After successful meditation, gain +3 dice on Resolve + Composure rolls for the rest of the day.

**•••• Deep Meditation:** A single success is sufficient to gain the daily meditation benefits instead of the usual four.

### Mental Communication (2 dots)

**Prerequisites:** Control ••, Attunement ••

Your character can communicate mentally with a willing individual within sight. Neither participant can read the other’s thoughts.

### Mental Fortitude (2 dots)

**Prerequisites:** Composure ••• or Fortitude •••

Reduce dice penalties caused by fear, panic or psychological distress by two, to a minimum of zero. Examples include penalties associated with Shaken, Spooked or Broken. This does not remove Conditions or grant a bonus to resist supernatural effects.

### Mentor (1–5 dots)

Choose a mentor and three Skills they can assist with. Once per session, request a favour involving those Skills or resources. The mentor’s effective successes equal the rating. They may act independently to help you and expect favours in return, with higher-rated mentors demanding more significant favours.

| Usage reminder | Unlock rating | Uses | Reset | Stable key |
| --- | ---: | ---: | --- | --- |
| Mentor favour (reset each session) | 1 | 1 | manual | `mentor_session_favour` |

### Methodical (2 dots)

**Prerequisites:** Intelligence •• or Resolve ••• or Fortitude •••

Once per Extended Action, freely reroll an entire failed roll, including any banked successes. Retain the original dice pool and Risk Dice allocation, and accept the replacement result. This full-roll reroll cannot combine with Rote or ordinary Willpower rerolls.

| Usage reminder | Unlock rating | Uses | Reset | Stable key |
| --- | ---: | ---: | --- | --- |
| Reroll (reset each Extended Action) | 2 | 1 | manual | `methodical_extended_reroll` |

### Minor Imbuement (1–3 dots)

**Prerequisites:** Infusion ••, Crafts •

Temporarily imbue ordinary objects with minor magical properties. Each object may hold only one imbuement from this Merit at a time. Imbuements cannot directly inflict damage, improve equipment ratings or perform complex independent actions. The following examples are illustrative rather than exhaustive.

**• Minor Property:** Imbue a touched object with a harmless magical property for the remainder of the scene. Examples: a stone that glows enough to illuminate a room; a comfortably warm blanket; a container that keeps its contents cool; an object emitting a scent or quiet repetitive sound; a surface that changes colour.

**•• Conditional Imbuement:** Imbue an object with a minor property that activates when a simple specified physical condition is met. Examples: a bell rings when a chest opens; a handle glows when touched; a marker changes colour when moved; a stone lights up in darkness; a container sounds when contents are removed.

**••• Lasting Imbuement:** Spend 1 Willpower to extend a minor or conditional imbuement until the end of the chapter instead of the scene. Examples: a chapter-long light source, an overnight alarm within the chapter’s duration, or supplies kept cool during a journey lasting no longer than the chapter.

### Nature Magic (1–5 dots)

**Prerequisites:** Attunement ••, and either Animal Ken • or Survival •

Your character possesses a supernatural connection to plants and mundane animals, allowing them to communicate with, influence, and manipulate living nature. Nature Magic does not control elemental forces such as fire, stone, or water.

**• Green Sense:** Sense the health and condition of nearby plants and the broad emotional state of mundane animals. Recognize whether a plant is diseased, dying, poisoned, or flourishing. Gain +2 dice on appropriate Animal Ken or Survival rolls involving living plants or animals.

**•• Natural Communion:** Communicate simple intentions, emotions, and questions to mundane animals and understand their responses. You may also rapidly encourage the growth of small plants, including germinating viable seeds.

**••• Wild Growth:** Rapidly manipulate existing vegetation, creating dense growth, thorns, vines, or roots. A successful offensive magical action can inflict 1 Bashing damage or impose a -2 penalty on a target's movement-related actions for one turn.

Alternatively, gain +2 dice on Animal Ken rolls made to persuade a mundane animal to perform an action it would ordinarily be willing to undertake.

**•••• Bind and Command:** Use existing vegetation to restrain a single target through a successful magical action. The target remains restrained until they succeed on a Strength + Athletics roll meeting the successes of the original magical action.

Alternatively, gain +2 dice on Animal Ken rolls made to command a mundane animal, even if the animal would not ordinarily be willing to perform the action. On a successful roll, the animal follows your commands for the remainder of the scene.

This may include attacking, defending, following, scouting, or retrieving an object. Your character may only command one animal at a time. Commanding another animal releases the previous one. An animal cannot be commanded to perform a knowingly suicidal action.

**••••• Nature's Dominion:** Spend 1 Willpower to rapidly transform existing vegetation across a localized area, creating difficult terrain, living cover, or barriers of tangled growth.

Alternatively, spend 1 Willpower to extend your Bind and Command ability to a small group of mundane animals. Make a single Animal Ken roll with the existing +2 bonus. On a success, the animals perform a shared task for the remainder of the scene.

**Bonus stacking:** The +2 dice bonuses at the first, third and fourth dots are not intended to stack with one another when performing the same action.

### Negotiator (2 dots)

**Prerequisites:** Persuasion •••

Gain +2 dice on appropriate Persuasion rolls when negotiating a mutually beneficial agreement between willing participants. Does not apply to coercion or deception.

### Parkour (1–5 dots)

**Prerequisites:** Dexterity •••, Athletics ••

Your character is skilled in free running and agile movement.

**• Flow:** Reduce the successes required in foot chases by your Parkour rating, to a minimum of one. Ignore environmental penalties to Athletics rolls equal to your Parkour rating.

**•• Cat Leap:** When able to control your landing, reduce Bashing damage from falling by your Parkour rating, to a minimum of zero. This does not reduce Lethal or Aggravated falling damage.

**••• Wall Run:** Instantly scale 10 feet plus 5 feet per Athletics dot on a suitable surface without rolling.

**•••• Expert Traceur:** Once per scene, treat an Athletics roll for running, jumping or climbing as a free Rote Action. You cannot apply Defence that turn.

**••••• Freeflow:** Once per turn, perform an Athletics action for running, jumping or climbing reflexively. Spend 1 Willpower to gain three automatic successes on an Athletics roll for running, jumping or climbing instead of ordinary Willpower rerolls. This does not grant additional attacks or unrestricted movement.

| Usage reminder | Unlock rating | Uses | Reset | Stable key |
| --- | ---: | ---: | --- | --- |
| Expert Traceur | 4 | 1 | scene | `parkour_expert_traceur` |
| Freeflow | 5 | 1 | turn | `parkour_freeflow` |

### Physical Alteration (1–3 dots)

**Prerequisites:** Fortitude ••, Synthesis •

Your character can magically manipulate their own physical appearance and biological characteristics.

**• Alter Appearance:** Perform an instant action to change minor physical characteristics, such as hair colour, skin pigmentation, eye colour, minor facial features or voice, for the remainder of the scene. Gain +2 dice on appropriate Subterfuge rolls to disguise your identity. This does not allow precise impersonation or alter fingerprints, significant facial structure, height or build.

**•• Biological Adaptation:** Spend 1 Willpower and perform an instant action to develop a physical adaptation suited to a particular task or environmental challenge. Gain +2 dice on rolls where the chosen biological adaptation provides a direct physical or sensory advantage for the remainder of the scene. The player describes the adaptation and the Storyteller determines its applications. Only one may be active at a time; activating another replaces it and costs another Willpower. Adaptations cannot directly alter Attributes, Skills or derived Traits, grant additional attacks, natural weapons, armour or entirely new movement capabilities such as flight.

**••• Transformation:** Spend 1 Willpower and perform an instant action to substantially alter your physical appearance for the remainder of the scene, including facial structure, apparent age, height, build, voice and fingerprints within reasonable humanoid limits. Gain +3 dice on appropriate Subterfuge rolls to conceal your identity or impersonate a person whose appearance you know. This replaces rather than stacks with Alter Appearance’s +2. Size, Attributes and derived Traits are unchanged; clothing and equipment are unaffected. You do not gain the other person’s memories, knowledge, Skills, supernatural abilities or mannerisms.

### Physician (1–2 dots)

**Prerequisites:** Intelligence ••, Medicine •••

Your character is trained in medical treatment.

**• Effective Treatment:** A successful First Aid action that restores Bashing damage restores two points instead of one.

**•• Medical Care:** With regular appropriate medical care, halve the patient’s natural Lethal recovery time.

### Powerful Build (2 dots)

**Prerequisites:** Strength •••

Treat Strength as one higher for lifting and carrying capacity. Gain +2 dice on appropriate feats of strength involving inanimate objects. This does not increase attack pools, damage, Speed or other derived Traits.

### Professional Training (1–5 dots)

Choose a profession and two relevant Asset Skills, which may include Magical Skills. Higher ratings retain earlier benefits.

**• Networking:** Gain two dots of Contacts relevant to the profession.

**•• Continuing Education:** Gain +1 die on rolls using Asset Skills.

**••• Breadth of Knowledge:** Choose a third Asset Skill and gain two Specialties in Asset Skills.

**•••• On-the-Job Training:** Gain one dot in an Asset Skill. Whenever you subsequently purchase an Asset Skill dot, earn one Beat.

**••••• The Routine:** Once per scene, treat an Asset Skill roll as a free Rote Action.

| Usage reminder | Unlock rating | Uses | Reset | Stable key |
| --- | ---: | ---: | --- | --- |
| The Routine | 5 | 1 | scene | `professional_training_the_routine` |

### Protective Instinct (2 dots)

**Prerequisites:** Wits ••, Athletics ••

Once per turn, spend 1 Willpower before an incoming attack is rolled to intercept an attack against an adjacent ally, where physically possible. You become the target and use your own Defence and armour.

| Usage reminder | Unlock rating | Uses | Reset | Stable key |
| --- | ---: | ---: | --- | --- |
| Intercept attack | 2 | 1 | turn | `protective_instinct_intercept` |

### Psychometry (2 dots)

**Prerequisites:** Sensing ••, Attunement •

By touching an object and performing a successful magical action, perceive an impression of a significant past event associated with it. The impression is fragmentary and does not necessarily reveal the identities of those involved.

### Quick Draw (2 dots)

**Prerequisites:** Wits ••• or Dexterity •••

Gain +3 Initiative when carrying an accessible weapon at the beginning of combat.

### Quick Recovery (2 dots)

**Prerequisites:** Stamina •••

Halve the time required to recover Bashing damage naturally. This does not affect Lethal or Aggravated recovery or magical or medical healing.

### Read the Room (1 dot)

**Prerequisites:** Empathy ••

On a successful appropriate roll, gain one insight into the atmosphere or dynamics of a group or social situation. This does not reveal thoughts or automatically detect lies.

### Relentless (1 dot)

**Prerequisites:** Athletics ••, Stamina •••

In a chase, opponents must obtain two additional successes beyond the normal threshold to catch or escape your character.

### Repair Specialist (2 dots)

**Prerequisites:** Crafts •• or Drive •••

Each successful roll in an Extended Action to repair equipment gains one additional success. Automatically identify ordinary mechanical faults when performing an appropriate inspection of familiar equipment.

### Resources (1–5 dots)

Your Resources rating represents your disposable wealth. Once per chapter, procure an item with Availability equal to or lower than your Resources. Obtaining an item one Availability above your Resources reduces Resources by one for a month. Items two Availability below your Resources may be purchased without limit, within reason.

**• Small amount of extra money**

**•• Middle-class income**

**••• Upper-middle-class income or equivalent wealth**

**•••• Wealthy**

**••••• Extremely wealthy**

| Usage reminder | Unlock rating | Uses | Reset | Stable key |
| --- | ---: | ---: | --- | --- |
| Chapter purchase | 1 | 1 | chapter | `resources_chapter_purchase` |

### Restoration (1–4 dots)

**Prerequisites:** Fortitude ••, Infusion ••, Medicine •

Your character can channel magic into a living body to stabilize injuries and accelerate its natural healing processes. Restoration cannot regrow lost body parts, reverse death, heal Aggravated damage, or instantly eliminate serious illnesses.

**• Healing Touch:** Gain +2 dice on Medicine rolls to perform First Aid or stabilize an injured character while using Restoration as part of the treatment.

**•• Mend:** With at least one minute of uninterrupted treatment, heal 1 Bashing damage. A character can benefit from Mend only once per scene. No roll is required.

**••• Revitalize:** Spend 1 Willpower to reduce a character's wound penalties by 1 for the remainder of the scene. Alternatively, suppress the mechanical effects of ordinary physical exhaustion for the remainder of the scene. This does not remove the underlying damage or exhaustion. No roll is required.

**•••• Restore:** With ten minutes of uninterrupted treatment, spend 1 Willpower to heal 1 Lethal damage. A character can benefit from Restore only once per chapter. No roll is required.

### Retainer (1–5 dots)

Your character has a loyal assistant or follower. For actions within their specialty, use twice the Merit rating as the dice pool. For other actions use the rating itself. This Merit can be purchased multiple times for separate retainers.

The following are rating benchmarks; ratings two and four fall between them.

**• Simple helper**

**••• Professional**

**••••• Top-tier expert**

### Ritual Adept (1–3 dots)

**Prerequisites:** Arcana ••, Ritual ••

Your character has extensive training in structured magical rituals and understands how to maintain complicated workings over long periods. This Merit applies only to magical Rituals performed as Extended Actions.

**• Careful Preparation:** When beginning a magical Ritual with appropriate tools, time, and components, gain +1 die on the first roll of the Extended Action.

**•• Salvage the Working:** Once per Ritual, preserve accumulated successes after a failed Extended Action roll without accepting a Condition. The failed roll still consumes an attempt, and Risk complications remain applicable. Cannot salvage a Dramatic Failure.

**••• Practiced Working:** Once per Ritual, treat a roll contributing towards the Ritual as a free Rote Action.

| Usage reminder | Unlock rating | Uses | Reset | Stable key |
| --- | ---: | ---: | --- | --- |
| Salvage the Working | 2 | 1 | ritual | `ritual_adept_salvage_working` |
| Practiced Working | 3 | 1 | ritual | `ritual_adept_practiced_working` |

### Safe Place (1–5 dots)

Gain an Initiative bonus equal to the Merit rating inside your Safe Place. Attempts to breach it suffer a penalty equal to the rating. With Crafts 1 or higher, the Safe Place may have traps that deal Lethal damage up to its rating; avoid them with Dexterity + Larceny penalised by the Safe Place rating. Multiple characters may pool dots into one Safe Place.

### Security Specialist (1–2 dots)

**Prerequisites:** Wits ••, and (Larceny •• or Disjunction ••)

Your character understands conventional or magical security mechanisms. Use the appropriate Skill for the mechanism involved.

**• Security Assessment:** Gain +2 dice on appropriate rolls to identify security measures, traps and weaknesses, including magical security mechanisms.

**•• Circumvention:** Reduce penalties from complex locks, traps and conventional or magical security mechanisms by two when attempting to bypass or disable them.

### Silver Tongue (2 dots)

**Prerequisites:** Manipulation ••, Wits ••

Gain +2 dice on appropriate Persuasion or Subterfuge rolls when responding to unexpected questions, challenges or accusations without preparation. This does not apply to speeches, rehearsed lies or ordinary negotiations.

### Small-Framed (2 dots)

**Prerequisites:** Stamina •••

Your character is unusually small for their species. Reduce Size by one below the adult species baseline, with the corresponding decrease to Health. Gain +2 dice to hide, go unnoticed or perform other actions where being smaller is a genuine advantage.

### Social Chameleon (2 dots)

**Prerequisites:** Socialize ••

Blend into a social gathering without a roll where it is reasonable to do so. Attempts to identify you as an outsider suffer a penalty equal to Socialize. This does not grant access to restricted areas or allow impersonation of a specific person.

### Spirit Sight (1–2 dots)

**Prerequisites:** Sensing ••

Your character possesses an unusual connection to spiritual and incorporeal entities.

**• Spiritual Perception:** Perceive nearby spiritual or incorporeal entities that would ordinarily be invisible. This does not automatically reveal their nature, intentions or capabilities.

**•• Spirit Communion:** Communicate with spiritual entities you can perceive, even when they cannot ordinarily communicate with the physical world. This does not compel a response, cooperation or truthfulness.

### Staff (1–5 dots)

For each dot, choose one type of assistant and one Skill they specialise in. Staff automatically gain one success on non-contested tasks using that Skill, guaranteeing success on minor routine tasks. They do not assist with contested actions.

### Staff Fighting (1–4 dots)

**Prerequisites:** Strength ••, Dexterity •••, Weaponry ••

Your character specialises in staff-like weapons.

**• Short Grip:** Gain +1 die to attack rolls, but lose the staff’s +1 Defence bonus. Change grip reflexively once per turn.

**•• Thwack Weapon:** Contest Strength + Weaponry against the opponent’s Strength + Athletics. Winning disarms the opponent. On an exceptional success the weapon flies a number of metres equal to your successes.

**••• Vaulting Defence:** Spend 1 Willpower to add Weaponry to Defence against one attack, once per turn.

**•••• Tornado Strike:** Spend 1 Willpower and an instant action to make separate attacks against up to three targets within reach. No additional multi-target penalty applies.

| Usage reminder | Unlock rating | Uses | Reset | Stable key |
| --- | ---: | ---: | --- | --- |
| Change grip | 1 | 1 | turn | `staff_fighting_grip` |
| Vaulting Defence | 3 | 1 | turn | `staff_fighting_vault` |

### Status (1–5 dots)

Choose an organisation. Add rating to relevant Social rolls within the organisation and gain access to its resources, subject to protocols. Once per chapter, block another Merit lower than your Status if appropriate. Neglecting duties may temporarily remove access to Status.

The following are rating benchmarks; ratings two and four fall between them.

**• Basic membership or respect**

**••• Authority to command**

**••••• Leadership or high influence**

| Usage reminder | Unlock rating | Uses | Reset | Stable key |
| --- | ---: | ---: | --- | --- |
| Block another Merit | 1 | 1 | chapter | `status_block_merit` |

### Striking Looks (1–2 dots)

Apply the bonus below to relevant Social rolls influenced by appearance, including Expression, Intimidation, Persuasion or Subterfuge. Attempts to notice or identify your character gain +1 die, and unwanted attention may cause complications.

**• +1 die**

**•• +2 dice instead of +1**

### Thrown Weapons (1–3 dots)

**Prerequisites:** Dexterity •••, and (Athletics •• or Weaponry ••)

Your character is skilled in throwing weapons accurately.

**• Range Control:** Reduce range penalties for thrown weapons by one.

**•• Precision Throw:** Reduce called-shot penalties with thrown weapons by one.

**••• Deadly Throw:** Once per scene, treat a called-shot attack with a thrown weapon as a free Rote Action and reduce its called-shot penalty by one additional point.

| Usage reminder | Unlock rating | Uses | Reset | Stable key |
| --- | ---: | ---: | --- | --- |
| Deadly Throw | 3 | 1 | scene | `thrown_weapons_deadly_throw` |

### Tracker (1–3 dots)

**Prerequisites:** Wits ••, Survival ••

Your character is experienced in following physical tracks.

**• Trail Sense:** Gain +2 dice to locate or follow physical tracks.

**•• Persistent Trail:** Reduce tracking penalties from weather, terrain or age by two, to a minimum of zero.

**••• Read the Trail:** On a successful roll examining a trail, determine two additional pieces of information about it where the evidence permits.

### Two-Weapon Fighting (1–4 dots)

**Prerequisites:** Wits •••, Weaponry •••, and (Ambidextrous • or Fighting Finesse ••)

Your character fights with a weapon in each hand.

**• Balanced Grip:** Ignore the additional off-hand Initiative penalty if it is equal to or lower than the main weapon’s penalty. The main weapon’s penalty remains.

**•• Protective Striking:** Add the off-hand weapon’s Defence bonus against the first attack each turn, or +1 Defence if it provides no such bonus.

**••• Dual Swipe:** Perform an all-out attack, adding the off-hand weapon’s bonus to the attack roll and reducing the target’s Defence by one.

**•••• Double Strike:** Spend 1 Willpower and an instant action to make separate attacks against two targets within reach. No additional multi-target penalty applies.

### Warding (1–4 dots)

**Prerequisites:** Fortitude ••, and either Infusion •• or Ritual ••

Your character can create protective magical barriers around people, objects, and locations, defending against both mundane and supernatural threats.

A character may maintain only one Protective Mark at a time. Creating another removes their previous Mark, regardless of whether it is a Lasting Ward. A subject may not benefit from multiple Protective Marks.

**• Protective Mark:** As an instant action, place a Ward on yourself, another willing character, or an object you can touch. Before the end of the scene, the subject may gain +1 die on a resistance roll or impose a -1 penalty on an incoming attack. The Ward is then consumed. No Willpower expenditure or magical action roll is required.

**•• Lasting Ward:** When applying a Protective Mark, you may spend 1 Willpower to make it last for the entire scene. The Ward is not consumed when used, but its benefit may only be applied once per turn. You may still apply ordinary Protective Marks without spending Willpower.

**••• Arcane Shield:** Spend 1 Willpower as a reflexive action when you or a character within reach is attacked. The attacker suffers a -2 penalty to their attack roll. Arcane Shield may only be used once per turn and cannot stack with Protective Mark against the same attack.

**•••• Barrier:** Spend 1 Willpower and an instant action to create a stationary magical barrier protecting yourself or one adjacent character until the start of your next turn. The barrier has Durability 2, reducing damage from attacks passing through it by 2.

**Protective Mark:** Protective Mark may be cast an unlimited number of times per scene, but each application requires an instant action.

| Usage reminder | Unlock rating | Uses | Reset | Stable key |
| --- | ---: | ---: | --- | --- |
| Arcane Shield | 3 | 1 | turn | `warding_arcane_shield` |

---

## Source notes (development only)

- Original PDF: *Worlds of Darkness*, personal simplified CofD 2e rules, pp. 2–10, 17–28, including the embedded Size and Durability table on p. 9.
- Approved Phase 2 character creation, advancement and Specialties handover; Dice Mechanics and Action Economy handover; final core mechanics handover; supplementary original rules handover.
- Latest prepared data: `rules_sections_complete_paste.txt`, `skill_definitions_96_paste.txt`, `merits_83_core_mechanics_final.json`, `conditions_39_paste.txt`.
- This is the reviewed core rules and approved libraries, not a rewrite of the original PDF’s complete setting, NPC, investigation and supernatural-power appendices. Those areas and campaign-specific equipment are not independently rebalanced here.
