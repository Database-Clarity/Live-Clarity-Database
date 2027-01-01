# Owner tooltip style guide (Stardust / StardustD2), v4.20

# PART A. ACTIVE DRAFTER KIT
## First principle: explain this perk for the player

Work out what the perk does for the player, then write the clearest, most concise explanation, flowing smoothly and logically. Never mirror the Compendium cell's order or phrasing: it is evidence, not an outline. Order by how the perk plays — trigger, effect, limits, and exceptions — keeping related mechanics together. Be creative with wording and structure; keep stat names, numeric/tier formats, tags, and links consistent. Examples below are scaffolds, not rigid templates. Class items still reuse their base exotic's wording (owner writing, not sheet layout).

## Huge priority: condense long tooltips
- **Long tooltips: condensing them without losing information is a huge priority.** Once the facts are right, rewrite the draft until every sentence is the shortest one that is still clear and easy to understand. Be creative. Name a repeated unit or label once (`100 Grenade, Melee, and Class stats`).
- **Hover notes (`title name ( … )`):** only for supplementary information. The tooltip itself explains the mechanic and has everything a player needs to judge their own roll (weapon stats, the effect of each element, the values of each weapon type); never move these into a note just to fit the limit. Hang `<title text [name] />` on words that belong to the sentence, never on extra words in brackets: some apps don't show hover notes.
- **Upper limit: about 1,000 visible characters.** A tooltip may run a little longer if every part is useful. If a draft stays clearly above the limit, look for another way to make it shorter. If you find none, note what makes it long.
- **Short tooltips: readability takes precedence.** Never squeeze a short tooltip just to save a few words.
- This is for new drafts and requested rewrites. On an update, condense only the text you add or change.

## Correcting existing tooltips
- On updates (not fresh drafts or requested rewrites), change ONLY what the factual mismatch requires.
- Leave owner wording, sentence/paragraph order, capitalisation (including `Stack`/`Stacks`), and working markup untouched everywhere else, even within a line where a number changes.
- Keep untouched value markup as written: never convert between `<enhanced/>${…}` math blocks, `{{base}{<enhanced/>enh}}` pairs, and plain numbers; leave untouched `#d` unbraced (`<enhanced/>${10-#d}`).
- Apply the rules below only to new/changed text; keep existing extra details and useful `//` notes unless contradicted, replaced, or answered.

## v4.20 HARD owner directions
- No one-item lists or trivial stat-pair lists; write a sentence.
- Known additive damage increases read `X% additional Base <stat> Damage`; never imply a multiplicative bonus.
- Combined improvements are unmistakable TOTALS (`70% total with Ember`); keep natural source verbs (Hurls).
- Percentages over ratios: `0.33x normal damage` -> `33% of normal damage`. Exception: `Precision Multiplier` stays a ratio (`1.2x Precision Multiplier`). Other multipliers become percentages OF normal damage/rate; duration/accuracy decreases use A3.
- Preserve `?` (one is enough, even if the cell has `??`) and never change additive/multiplicative semantics.
- Use `refresh` for duration resets. Omit generic refresh narration when it would essentially just restate the normal trigger condition with the same duration; keep it only for complex patterns (e.g. Golden Tricorn), source exceptions, or owner requests.
- Never name a buff before introducing it; otherwise say `the buff`. Generic buffs/debuffs are lowercase; preserve source buff names (`Resist x4`). Never merge distinct buff types (Weapon Surge, Activity Surge, and general weapon damage).
- Stackable effects (Bolt Charge, Frost Armor, Slow, and Scorch) and a perk's own named stacks that build up or run down one by one use `N stack(s) of [name]`, never `xN` (`1 stack of <arc Bolt Charge />`, `At 3 stacks of Vanishing Shadow`). Non-stackable or fixed-level buffs and debuffs use `[name] xN`, with `xN` inside any element tag (`<solar Restoration x2 />`, `<solar Cure x1 />`, `<arc Arc Weapon Surge x4 />`, `Resist x2`, `Golden Tricorn x2`, `Master of Arms x2`). Apply this even to wording kept from the saved tooltip.
- Drop lines merely restating the activation condition; never over-specify beyond source/owner corrections.
- Omit stow persistence unless contrasting with a part removed on stow. Activating while stowed is notable (`Can be activated while stowed.` / `This works even while stowed.`); write `Stowing the weapon removes the buff.` when removed.
- **Keywords and durations**: Keyword explanations belong in keyword tooltips, not parent perks. Keyword tooltips omit how long the keyword lasts, keeping inherent timings (cooldowns, tick intervals, pickup field lifetime). Exceptions: Suspend, Freeze, and Transcendence keep durations in their keyword tooltips; tooltips applying Suspend or Freeze state a duration only when it differs from normal. Every tooltip granting/applying any other timed keyword states its duration there (Gyrfalcon: `Exiting <void Invisibility /> grants <void Volatile Rounds /> for <pve 9 /> <pvp [3] /> seconds.`); instant/stack-only keywords are exempt. If the entry's cell omits a duration, take the keyword's stated default duration (not an extension cap) from its supplied Compendium cell; if either is absent, write `?` and note it rather than guessing.
- Write `"within [duration] of each other"` (e.g. `within 3 seconds of each other`), never `"of each"` alone.
- Blind: Champions, Hive Lightbearers, Bosses, and non-single-seater Vehicles are immune to Disoriented but still count as Blinded for other interactions; one Combatant Classifications link covers the list.
- One-tick 0.03-second timings get `(one game tick)`. Needlestorm Damage Resistance applies during the cast animation. First Ascent's 6% has no approximately.
- Drop redundant element prefixes on `<void Invisibility />` (never `<void Void Invisibility />`) and `<solar Ignition />` (never `Solar Ignition`). Keep `<void Void Overshield />` (generic overshields exist).
- Enhanced explanations state the CHANGE on a separate arrow line; keep native pairs. Add `(old<arrow/>new)` ONLY when ambiguous (e.g. % increase to a % buff, Stunloader: `<enhanced/> Refill amount is increased by 10% (50%<arrow/>60%).`); never on unambiguous flat/duration changes or enhanced-only additions. No result-only lines. Name each change if brief; else summarise in one line.
- No redundant `around the impact site`, and no conditional refresh block when raising the guard suffices.
- There are 4 base enemy tiers. Elites of the same enemy model are generally treated identically to Minors of that model a tier above. `Tier 1 Combatants` turns into `Tier 1 Minors`, `Tier 2 Combatants` turns into `Tier 2 Minors and Tier 1 Elites`. T4 Elites are generally the equivalents of Minibosses. If source data doesn't perfectly fit the baseline model (not uncommon with T3 Elites), we simply do as usual and specify everything as usual. Baseline enemy rank hierarchy:
  - T1 Minors < T2 Minors, T1 Elites < T3 Minors, T2 Elites < T4 Minors, T3 Elites < T4 Elites, Minibosses (including Champions) < Bosses
- If higher enemy tiers add nothing unique, simply cut the line short: `• T3 Minors, T2 Elites, and higher: [values]`

## A1. Non-negotiable output contract
- Use supplied owner-authored precedents for wording only, never facts or numbers; do not copy another author's voice.
- Never write "throws your", "with Primary ammo", "multiplier" (except "Precision Multiplier"), "fixed energy" (name the energy gain instead), "over X meters" for a damage radius, or uppercase "additional" mid-sentence. Fire "a burst", not "bursts of". If limited to a Primary Ammo weapon variant, name it; never imply equipping ammo activates a perk.
- Use blank separator paragraphs (`\n\n`) after lists, and between restrictions, core mechanic, independent cooldown/lockout blocks, and global disclaimers, also inside hover notes. Related expiry/refresh facts may stay beside their effect; keep list headers with their bullets.
- Binary effects use their verb (`immediately <stasis Freezing /> them`, `<arc Blinds /> the target`; never `apply Freeze`); stackable effects may `apply N stacks of …`. Name debuffed targets with the participle (`<stasis Slowed /> or <stasis Frozen /> enemies`, not `enemies affected by Slow or Freeze`).
- Fragment improvements show the RESULT in parentheses with the fragment name and NO `+` or unit: `for 2s (4 with <stasis Whisper of Durance />)`, `60 stacks … (90 with <solar Ember of Ashes />)`. Compute totals only from an explicit `base+bonus` pair; note guide-derived math. For unexplained `+N`, use ONLY this owner-verified Fragment list (never guess outside it; it means durations unless noted): `<void Echo of Persistence />` (`Devour`, `Invisibility`, `Void Overshield`), `<void Echo of Remnants />` (Vortex Grenade, Void Wall, Void Spike, and Axion Bolt), `<solar Ember of Solace />` (`Radiant`, `Restoration`), `<solar Ember of Ashes />` (`Scorch` stacks), `<arc Spark of Magnitude />` (Lightning, Pulse, and Storm Grenades), `<stasis Whisper of Durance />` (`Slow`, `Duskfield`, `Bleak Watcher`, and lingering abilities like Silence and Squall's storm), `<strand Thread of Continuity />` (`Sever`, `Suspend`, `Unravel`). The Prismatic copy of an ability never names Fragments or Aspects of the original subclass.
- Cooldown wording: `1 second cooldown after Orb spawns before additional Hits are counted.` Keep what starts it and what is excluded. Plain cooldown: `3 second cooldown between activations.` An ability's cost belongs in its first sentence (`consuming … per use`), and its cooldown in a short sentence of the same paragraph. Independent cooldowns get their own paragraph.
- Exotic Class Items LIFT relevant base exotic sentences: drop unsupported base-only effects, swap in cell numbers (cell wins), and update markup without paraphrasing good owner prose. Missing/ambiguous base: flag in notes; draft supported facts only.
- Spell out prose rank thresholds: `<link Elite or higher tier enemies [#CombatantClassifications] />`, not bare `Elite or higher`.
- Flag suspicious source math or unclear mechanics in notes; NEVER silently fix numbers. Distinguish source uncertainty from drafting questions; never ask the owner to resolve avoidable prose issues.
- Remove needless narration, redundant `"of the first"`, retrigger arithmetic, obvious filler (`recharges quickly` beside a cooldown), and calculable totals/thresholds (`675 total`, `at least 9 Precision Hits and 1 bodyshot`; tick totals per A4 and `For example, …` lines stay).

## A2. Scope and facts
- Covers Weapon Traits/Origin Traits/Frames/Parts/Mods, Armor Mods, Subclass/Keywords, Set Bonuses, Artifact Perks, Exotic Armor/Weapons/Class Items; base/enhanced syntax applies only to catalog-linked enhanced categories.
- Weapon Parts/Mods: no tooltip if stat-only; with a separate, notable effect, list plain stats first, then the effect (`Passively grants 30 Reload Speed with 10% decreased Reload Animation Duration.`).
- Facts come from the cell, explicit item-specific owner corrections, or supplied verified supplemental cells. Unconfirmed owner hypotheses stay unconfirmed; never guess undocumented mechanics.
- Keep every applicable value (radii/distances too), condition, limit, and exception unless owner-omitted. Drop ability cooldown metadata, Chunk Scalar rows, and bare datasheet headlines. Integrate grenade trajectory concisely into a mechanical sentence.
- Always include every damage value the cell gives for what an item or ability does (shots, pellets, bolts, beam ticks, explosions, damage over time, charge levels, and melee hits) along with its Precision Multiplier, PvP value, hit count or rate, and falloff, placing each once on the perk it belongs to (normal shot damage goes on the main exotic perk, never the Catalyst). "Bare datasheet headlines" means only weapon-archetype headers (such as `Solar 150RPM Hand Cannon`), not damage lines, and a missing damage value in an existing tooltip is never treated as owner-omitted.
- Output raw Clarity markup, never HTML entities; no item title. Remove `//` question comments once answered; keep only useful editorial `//` notes (unresolved source mechanics and drafting doubts go in notes, not new `//` lines).

## A3. Numbers and notation (fixed conventions)
| Source | Draft |
|---|---|
| `46 [20]` | `<pve 46 /> <pvp [20] />`, except owner-identified item tiers |
| damage, no PvP value | `<pve N /> <pvp [?] />` |
| `7 ↑7.5` | enhanced categories: `{{7}{<enhanced/>7.5}}` (plain numbers, no `${…}` around literals; enhanced starts with `<enhanced/>`; `%` inside/outside) + enhanced block; others use base `7` |
| calculated value | math block only when computed (e.g. from a variable), alone: `<enhanced/>${10+#{d}}` (renders both; never wrap in `{{…}{…}}` or repeat base before it) |
| enhanced-only line | enhanced categories: `<enhanced/> …` inside closing `enhanced ( … )`; others drop it |
| `x3 Effect` / `Effect x3` | `3 stacks of Effect` if stackable; `Effect x3` if fixed-level or non-stackable (`x3` inside any element tag) |
| mod count tiers | `10%\|13%\|15% … with 1\|2\|3 mods equipped`; identify selector from source/owner evidence, never guess (drop the `\`s in the draft, this is only to format the style guide correctly) |
| unlabeled 2-row mod tiers | first row PvE, second PvP; pair EACH tier, never "Alternatively" |
| owner-confirmed item tiers | select this item's tier, not PvE/PvP or copies (Nightmare Breaker 66%, higher 133%, highest 200%) |
| `0.Nx … Duration Multiplier` | `(1-N)*100% decreased … Animation Duration`, keeping `?`; Reload, Ready/Stow, Handling, ADS, Melee always name Animation |
| `0.Nx Accuracy Cone Size` | `(1-N)*100% decreased Accuracy Cone Size` |
| `0.Nx Draw/Charge Time` | `(1-N)*100% decreased Draw/Charge Time` (no Animation) |
| `2x Vent Rate` | `doubles the Vent Rate` |
| fragment `base+bonus` / `x60+30` | base + `(RESULT with <elem Fragment />)` (no `+`/unit); for unexplained `+N` use A1's verified list only, else flag in notes |
| Subclass fragment stats (not Parts/Mods) / Base Cooldown / Chunk Scalar | drop |
- Use `<pve X /> <pvp [Y] />`; bare `normalValue [pvpValue]` is essentially never used. Keep `?`, bounds (`1|2+`), PvE/PvP splits, and actual cooldowns. Explicit guide arithmetic is allowed; repeated time units may use `s` once clear.
- Every number says what it is (`consumes 4.8% Super Energy`, not `(4.8% Super Energy)`), and an example says that it is one (`For example, …`). State final values, not differences (`scaling up to 40s at 200 Super Stat`, not `up to 10s longer`). A cost that takes what is left, but never below 0%, is `up to 50%`.

## A4. Terminology and structure
- Use "you/your", "Players", "PvE Combatants" (never "Guardians"; prefer "PvE Combatants" over bare "Combatants"), "Minors" (never "Rank-and-File"), "enemies", "meters", "intrinsic", "Damage Resistance", "Hip-fire", "Precision Aim Cone Angle" (not "Precision Angle Threshold"), and "Micro-Missile" (proper noun/damage source). In rank-tier bullet lists, spell out `Tier` first and shorten after: `Tier 1 Minors`, `T2 Minors and T1 Elites`. Expand SMG/HC to Submachine Gun/Hand Cannon; spell out "Aim Down Sights" on first mention ("ADS" after). Title Case stat/effect names; lowercase increased/decreased, stacks, mods, additional, plain ammo (`1 ammo`, but `Special Ammo`), and ordinary direct damage.
- Use "Powered Melee" (never "Elemental Melee" or "Charged Melee") and "Unpowered Melee" (never "Basic Melee"); if both count, simply say "Melee"; if some melees trigger the perk despite fitting neither (e.g. Knockout not being powered since it doesn't consume a melee charge and not exactly being unpowered due to being Arc), list them individually.
- Drop positive `+` signs from stats; keep penalties (`-30% Accuracy Cone Size` -> `30% decreased Accuracy Cone Size`). Use `<arrow/>`, not `→` or legacy glyphs.
- "Starting" for manual actions; "at the target's location". Match each statement's source-supported scope precisely. Never drop the word that names the thing (`Large Crystal`, `matching the Weapon's element`, `from Players`, `the <exotic Synthoceps /> buff`).
- Prefer direct damage to impact damage when the same hit component; never rename a distinct explosion or precision component. Describe falloff as `scaling down to N% … at the edge of the R meter splash radius`, not `damage over R meters`.
- Requirements first, then trigger, effect, and limits/exceptions beside their effect. A special case that changes the main effect comes right after it. One idea per paragraph. Split a sentence that runs on when smaller ones read better.
- Use bullets for multiple mechanics, stat bonuses, or per-weapon/step values; never mix unrelated mechanics in one bullet. Every stat gets its own bullet, unless stats share the same value (`• 20 Range and Stability`) or the tooltip has no space left at all. Each bullet reads as a statement by itself (`• Increases RPM to 225`, not `• 225 RPM`). Never an `Upon X:` header; fold triggers into a sentence: `Dealing Melee damage while an enemy is within 15 meters grants the following benefits for 10 seconds:`.
- Caps, cooldowns, refreshes, and expiry are short sentences of their own (`Maximum of 6 Charges.`, not `(max 6)`). State buff and player in lockouts: `You cannot regain 'Radiolaria Breach' until you have healed back to full HP.`
- Quote a named stacking buff once at first mention. Use `3 or more enemies`; retain `35+ meters` and `below-30% HP` thresholds. Explain geometry in plain directions.
- Costs first: `Each healing shot consumes 2% Weapon Energy and restores 13.3 HP on impact.` Name an ammo cost only above 1; other costs (e.g. Weapon Energy per shot) stay. Refill a weapon's magazine, not the weapon itself. Magazines get overfilled, not overflowed. Keep one buff name instead of swapping to an alternate bullet label.
- Tick totals flow naturally (`resulting in 22 damage ticks in total`, not `, up to 22 times`); keep genuine uncertainty/maximums. Separate independent Health-stat and spawned-object effects; keep spawned-object details with that effect or outside the list.
- Keep useful trajectory, dimensions, timing, and pickup/refund loops/restrictions; never narrate obvious ability use. Owner-approved easter eggs are optional, not license for new jokes.

## A5. Markup (fixed conventions)
- Tag every element name — `<kinetic Kinetic />` too — even where no symbol appears today (`<arc Arc /> damage`, `<kinetic Kinetic /> damage`; no icon prefix in new text). Tag whole elemental keywords and elemental Weapon Surge in full, including any `xN` (`<stasis Frost Armor />`, both words of `<void Volatile Rounds />`, `<arc Arc Weapon Surge x4 />`, never `<arc Arc /> Weapon Surge x4`), abilities (also every grenade in a list), pickups, fragments, aspects, short Super names (`<solar Golden Gun />`, `<void Nova Bomb />`, `<void Shadowshot />`), and `<prismatic Transcendence />`/`<prismatic Transcendent />` (not inside perk names); repeated short mentions stay tagged. Leave an ability's name in its own tooltip, `Weapon Surge` without an element in its name, and `Truesight` untagged. Retained base text may modernize markup without rewording.
- Standalone icons (weapon ammo types, Champion types, classes): `<primary/>Primary`, `<special/>Special`, `<heavy/>Heavy`, `<barrier/>Barrier`/`<barrier/>Shield-Piercing`, `<overload/>Overload`, `<unstoppable/>Unstoppable`, `<hunter/>Hunters`, `<warlock/>Warlocks`, `<titan/>Titans` (use Champion icons for Barrier/Overload/Unstoppable Champions, not a Combatant Classifications link).
- Ranks: `<link Elites, Minibosses, Bosses, and Vehicles [#CombatantClassifications] />`, ONE link per whole list (including Vehicles). A rank-based bullet list gets one `based on <link Enemy Rank [#CombatantClassifications] />:` header.
- Other exotic names: `<exotic Telesto />`, not the item's own name or a legendary perk. Magazine refill: `<title refills [G_refill] />`.
- Ability-energy gains get a final separate `#ChunkEnergyScalars` paragraph, or `#ChunkEnergyUnaffected` if fixed/unscaled, ONLY on the owning item (never on modifiers; omit without a specific % and for Prismatic Grenades). "reloads your weapon" effects get `#Reload`.
- Bullets are `• `, introduced by a colon; omit trailing periods on short/label bullets (keep on full-sentence bullets).
- Brace new/edited variable refs (`#{name}`), including before letters/digits and inside formulas; leave untouched `#name` as-is during updates. Enhanced arrow is plain `<enhanced/>`.

## A6. Before returning a draft
1. Updates: only the mismatch changed; untouched wording, order, capitalisation, and markup intact.
2. Source facts, owner corrections, and `?` unknowns; for new/rewritten text (or duration fixes), keyword durations (omitted in keywords, stated in granting tooltips); precedents for wording only.
3. Kit applied first for new/rewritten text; numbers checked against source/owner/guide math (never silently fix suspicious math).
4. Valid markup, tags, links, casing, selectors, blank lines, forbidden phrases, resolved `//` notes, and player loop.
5. Class Items: supported base sentences preserved, not needlessly paraphrased.
6. Long new or rewritten text: as short as it can be while every sentence is clear, with every value, condition, limit, and exception still there, and nothing important hidden in a hover note.
