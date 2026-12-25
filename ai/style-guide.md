# Owner tooltip style guide (Stardust / StardustD2), v4.16

# PART A. ACTIVE DRAFTER KIT
## First principle: explain this perk for the player

Work out what the perk does for the player, then write the clearest, most concise explanation for that item, flowing smoothly and logically. Do not mirror the Compendium cell's order or phrasing: its sheet layout is evidence, not a tooltip outline. Choose a bespoke structure ordered by how the perk plays: trigger, effect, limits, and exceptions, keeping related mechanics together. Be creative with connective wording and organization; keep stat names, numeric/tier formats, tags, and links consistent. The formats and examples below are scaffolds, not mandatory prose structures. This does not override a class item's explicit requirement to reuse its base exotic tooltip's wording: that is the owner's writing, rather than the Compendium's layout.

## Correcting existing tooltips
- When updating or correcting an existing tooltip (not drafting from scratch or doing a requested rewrite), change ONLY what the factual mismatch requires.
- Leave the owner's wording, sentence and paragraph order, capitalisation (including existing `Stack`/`Stacks`), and working markup alone everywhere else, even within a line where a number changes.
- Keep existing markup forms on untouched values: never convert between `<enhanced/>${…}` math blocks, `{{base}{<enhanced/>enh}}` pairs, and plain numbers, and leave untouched `#d` unbraced (`<enhanced/>${10-#d}` stays as written).
- Apply the drafting conventions below only to new or necessarily changed text. Keep existing extra details and comments unless they contradict the source or are replaced by the fix.

## v4.16 HARD owner directions
- No one-item lists; write a sentence. Trivial stat pairs also use sentences.
- Known additive damage increases read `X% additional Base <stat> Damage`; never imply a multiplicative bonus.
- Combined improvements are unmistakable TOTALS (e.g. `70% total with Ember`), not another 70% on top. Keep natural source verbs such as Hurls.
- Percentages over ratios: `0.33x normal damage` is `33% of normal damage`. Exception: `Precision Multiplier` is an established stat name, written as a ratio (e.g. `1.2x Precision Multiplier`), never a percentage. Every other multiplier still becomes a percentage OF normal damage/rate for that source ratio; duration/accuracy decreases keep their A3 conversions.
- For every number, preserve `?` and never change additive/multiplicative semantics.
- Use `refresh` for duration resets. Do not add generic refresh narration: when the tooltip already says an action grants a benefit for a duration, do not also say repeating the action refreshes it. Keep refresh explanations only for complex trigger/refresh patterns (e.g. Golden Tricorn), source-specific exceptions, or owner-requested ones.
- Never name a buff before introducing it; otherwise say `the buff`.
- Generic buffs and debuffs are lowercase. Preserve source buff names exactly (`Resist x4`).
- Drop a line that merely restates the activation condition. Do not over-specify beyond source/owner corrections.
- Do not say an effect persists through stow unless a contrast matters (e.g. another part is removed on stow). Activating while stowed is notable: write `Can be activated while stowed.` or `This works even while stowed.`; write `Stowing the weapon removes the buff.` when removed.
- Keyword explanations belong in the keyword tooltip, not parent perks. Gyrfalcon: `Exiting <void Invisibility /> grants <void Volatile Rounds /> for <pve 9 /> <pvp [3] /> seconds.`
- Blind: Champions, Hive Lightbearers, Bosses, and non-single-seater Vehicles are immune to Disoriented but still count as Blinded for other interactions; one Combatant Classifications link covers the list.
- One-tick 0.03-second timings get `(one game tick)`. Needlestorm Damage Resistance applies during the cast animation. First Ascent's 6% has no approximately.
- Drop "Void" from "Void Invisibility" for brevity; the void tagging stays. Write `<void Invisibility />`, never `<void Void Invisibility />`. This applies ONLY to Invisibility: keep `<void Void Overshield />` (generic overshields exist, so readers without symbols/tints need the qualifier).
- Enhanced explanations state the CHANGE in a separate enhanced-only arrow line; keep native value pairs. Add `(old<arrow/>new)` only when the change alone is ambiguous (e.g. a % increase to a % buff, as in Stunloader: `<enhanced/> Refill amount is increased by 10% (50%<arrow/>60%).`); never add it to unambiguous flat/duration changes or enhanced-only additions. No result-only explanation. Name each changed value when that fits in a short line; otherwise summarise in one line.
- No redundant `around the impact site`.
- No conditional refresh requiring a block when raising the guard is sufficient.

## A1. Non-negotiable output contract
- Explain the individual perk clearly and naturally. Use any supplied owner-authored precedents for wording only, never facts or numbers; do not copy another author's voice.
- Never write "throws your", "with Primary ammo", "multiplier" (except the stat name "Precision Multiplier"), "fixed energy", "over X meters" for a damage radius, or uppercase "additional" mid-sentence. Fire "a burst", not "bursts of". If a bonus is limited to a Primary Ammo weapon variant, name that variant; do not imply equipping ammo activates a perk.
- Use blank separator paragraphs (`\n\n`) between restrictions, the core mechanic, independent cooldown/lockout blocks, and global disclaimers. Related expiry/refresh facts may stay beside their effect; keep a list header with its bullets.
- Binary effects use their verb: "immediately <stasis Freezing /> them", "<arc Blinds /> the target". Stackable effects may "apply N stacks of …". Never "apply Freeze".
- Fragment improvements show the resulting value in parentheses, with the fragment name and NO + sign or unit inside: `for 2s (4 with <stasis Whisper of Durance />)`. Compute a displayed total only from an explicit, verified base+bonus pair, note guide-derived calculations in notes, and never guess the fragment behind an unexplained bonus.
- Cooldown wording: `1 second cooldown after Orb spawns before additional damage instances are counted.` Keep what starts it and what is excluded during it. Plain cooldown: `3 second cooldown between activations.` Give an independent cooldown its own paragraph.
- Exotic Class Item perks LIFT the relevant base exotic sentences: delete unsupported base-only effects, substitute cell numbers (cell wins over base), and update markup without paraphrasing good owner prose. Missing or ambiguous base: flag in notes and draft only supported facts.
- Spell out rank thresholds: "enemies of the <link Elite Tier or higher [#CombatantClassifications] />", not bare "Elite or higher".
- Flag suspicious source math or unclear mechanics in notes; NEVER silently correct the numbers. Preserve unknown `?` values. Distinguish source uncertainty from a drafting question; never ask the owner to resolve avoidable prose problems.
- Fixed energy is source terminology, not tooltip prose: name the energy gain; put scaling disclaimers only on the item that owns the gain.
- Owner-approved, harmless easter-egg phrasing may stay. Remove needless narration, redundant retrigger arithmetic, and redundant "of the first"/"of each other".

## A2. Scope and facts
- Applies to drafted and updated tooltips (Weapon Traits/Origin Traits/Frames/Parts/Mods, Armor Mods, Subclass/Keywords, Set Bonuses, Artifact Perks, Exotic Armor/Weapons/Class Items); base/enhanced syntax applies only to categories with catalog-linked enhanced items.
- Weapon Parts/Mods: no tooltip if stat-only; with a separate, notable effect, list plain stats, then the effect (`Passively grants 30 Reload Speed with 10% decreased Reload Animation Duration.`).
- Facts come from the cell, explicit item-specific owner corrections, or supplied verified supplemental cells. Unconfirmed owner hypotheses remain unconfirmed; never guess undocumented mechanics.
- Preserve every applicable value, condition, limit, and exception unless the owner explicitly asked to omit it. Drop ability cooldown metadata, Chunk Scalar rows, and bare datasheet headlines. Grenade trajectory may be integrated concisely into a mechanical sentence, rather than dropped or listed as a datasheet label.
- Output raw Clarity markup, never HTML entities. No item title. Unknown values stay `?`. Useful `//` notes may stay, and unresolved source mechanics go in notes.

## A3. Numbers and notation (fixed conventions)
| Source | Draft |
|---|---|
| `46 [20]` | `<pve 46 /> <pvp [20] />`, except item tiers explicitly identified by the owner |
| damage with no PvP value | `<pve N /> <pvp [?] />` |
| `7 ↑7.5` | enhanced-capable categories only: `{{7}{<enhanced/>7.5}}` (plain numbers, never `${…}` around a literal; enhanced side starts with `<enhanced/>`; `%` inside or outside) plus enhanced block; non-enhanced categories use base 7 |
| calculated value | a math block only when the value is really computed (e.g. from a variable), and then on its own: `<enhanced/>${10+#{d}}` (renders both base and enhanced; never wrap it in `{{…}{…}}` or repeat the base number before it) |
| existing correct value (updates) | keep its markup form as written (`<enhanced/>${10-#d}`); never convert between math blocks, `{{…}{…}}` pairs, and plain numbers |
| enhanced-only line | enhanced-capable category: `<enhanced/> …` inside closing `enhanced ( … )`; categories without enhanced items drop it |
| `x3 Buff` | `3 stacks of Buff` |
| mod count tiers | `10%|13%|15% … with 1|2|3 mods equipped`; identify the selector from source or owner evidence, never guess |
| unlabeled two-row mod tiers | first row PvE, second PvP; pair EACH tier, never "Alternatively" |
| owner-confirmed item tiers | select this item's tier, not PvE/PvP or equipped copies (Nightmare Breaker 66%, higher item 133%, highest 200%) |
| `0.Nx … Duration Multiplier` | `(1-N)*100% decreased … Animation Duration`, keeping `?`; Reload, Ready/Stow, Handling, ADS, and Melee always name Animation |
| `0.Nx Accuracy Cone Size` | `(1-N)*100% decreased Accuracy Cone Size` |
| `0.Nx Draw Time` | `(1-N)*100% decreased Draw Time` (no Animation) |
| `2x Vent Rate` | `doubles the Vent Rate` |
| verified fragment `base+bonus` | base duration plus parenthesized RESULT, without units there, e.g. `7s (9 with <stasis Whisper of Durance />)` |
| `x60+30 Scorch` | name the verified fragment and resulting value, e.g. `60 stacks … (90 with <solar Ember of Ashes />)`; unknown attribution goes to notes |
| Subclass fragment stat lines (not Parts/Mods) / Base Cooldown / Chunk Scalar | drop |
- PvE/PvP values use `<pve X /> <pvp [Y] />`. Bare `normalValue [pvpValue]` is essentially never used.
- Keep `?`, bounds, PvE/PvP distinctions, and actual cooldowns. Explicit guide arithmetic is allowed, but numbers from another item's precedent/base are never numerical evidence.
- Repeated time units may use `s` once clear. Keep meaningful durations; omit redundant arithmetic-derived restatements if the owner requested it.

## A4. Terminology and structure
- Use "you/your", "Players", "enemies", "meters", "intrinsic", "Damage Resistance", "Hip-fire". Use "Elemental Melee" for any melee dealing elemental damage and "Powered Melee" only when a Melee Ability charge is consumed (on updates, change the term only if the mismatch is about it). Expand SMG/HC to Submachine Gun/Hand Cannon, and write "Aim Down Sights" out at its first mention; "ADS" is fine after that. Title Case stat/effect names, with lowercase increased/decreased, stacks, mods, additional, and ordinary direct damage.
- Drop positive + signs from stats; keep penalties. `-30% Accuracy Cone Size` becomes `30% decreased Accuracy Cone Size`. Use `<arrow/>`, not `→` or legacy arrow glyphs.
- "Starting" for manual actions. "at the target's location". Match each statement's source-supported scope precisely.
- Prefer direct damage to impact damage when they are the same hit component. Do not rename a distinct explosion or precision component. Describe falloff as "scaling down to N% … at the edge of the R meter splash radius", not "damage over R meters".
- Requirements first, then trigger, effect, and limits/exceptions beside their effect. Use bullets for multiple mechanics, stat bonuses, or per-weapon/step values; do not mix unrelated mechanics in one bullet. Same-value stats may share a bullet: "• 30 Handling and Reload Speed". Never an "Upon X:" header; fold triggers into a sentence: "Dealing Melee damage while an enemy is within 15 meters grants the following benefits for 10 seconds:".
- Caps, cooldowns, refreshes, and expiry are short sentences. State the buff and player in lockouts: "You cannot regain 'Radiolaria Breach' until you have healed back to full HP."
- Quote a named stacking buff once at first mention. Use "3 or more enemies"; retain 35+ meters and below-30% HP type thresholds. Explain geometry in plain directions.
- Costs first: "Each healing shot consumes 2% Weapon Energy and restores 13.3 HP on impact." Name an ammo cost only when it is above 1; other costs (such as Weapon Energy per shot) stay. Refill a weapon's magazine, not the weapon itself. Keep one buff name instead of swapping between a buff and an alternate bullet label.
- Tick totals flow naturally: "resulting in 22 damage ticks in total", not ", up to 22 times". Keep genuine uncertainty/maximums. Separate independent Health stat and spawned-object effects; put spawned-object details with that effect or outside the list.
- Integrate useful trajectory, dimensions, and timing. Never narrate the obvious act of using an ability. Keep useful pickup/refund loops and restrictions. Owner-approved easter eggs are optional, not a license for new jokes.

## A5. Markup (fixed conventions)
- Whole elemental keywords: `<stasis Frost Armor />`, `<arc Jolt />`, `<solar Throwing Hammer />`; repeated short mentions stay tagged. Element on generic nouns: `<arc Arc /> damage`, not an icon prefix in new text. Retained base wording may have its markup modernized without rewording the sentence.
- Other icons stay standalone: `<primary/>Primary`, `<special/>Special`, `<heavy/>Heavy`, `<barrier/>Shield-Piercing`, `<hunter/>Hunters`.
- Ranks: `<link Elites, Minibosses, Bosses, and Vehicles [#CombatantClassifications] />`, ONE link per whole list (including Vehicles). A rank-based bullet list gets one "based on <link Enemy Rank [#CombatantClassifications] />:" header.
- Other exotic names: `<exotic Telesto />`, not the item's own name or a legendary perk. `<yellow>` is retired. Magazine refill: `<title refills [G_refill] />`.
- Ability-energy gains get a final separate `#ChunkEnergyScalars` paragraph, or `#ChunkEnergyUnaffected` if fixed/unscaled, ONLY at the item that owns that gain (omit when no specific % is given and always for Prismatic Grenades). "reloads your weapon" effects get `#Reload`. No duplicated disclaimer when only modifying another item.
- Bullets are `• `, introduced by a colon. Do not author retired markup: blue/green/purple, yellow, center/centre, background, break-spaces, catalyst/exotic-perk blocks, tables, or `export hidden`.
- Write new/edited variable references braced (`#{name}`), including before letters/digits and inside formulas; leave untouched `#name` as-is during updates. Enhanced arrow is plain `<enhanced/>`; `#e` and the `e` global are retired.

## A6. Before returning a draft
1. If updating an existing tooltip, confirm you changed only what the mismatch requires and left the owner's wording, order, capitalisation, and working markup untouched everywhere else.
2. Match source facts and owner-specific corrections; supplied precedents guide wording only. Check unknowns and unconfirmed claims.
3. Apply this kit first for new or rewritten text; no Compendium phrasing overrules it.
4. Check every number against source, an explicit owner correction, or a recorded guide conversion. Do not silently repair suspicious math.
5. Verify valid Clarity markup syntax, tags, links, stat casing, lowercase exceptions, selectors, and retired-markup bans.
6. Check blank separator paragraphs, forbidden phrases, lists, condition scope, cooldown exclusions, and the actual player loop.
7. For Class Items, compare against the supplied base and preserve supported sentences, not an unnecessary paraphrase.
