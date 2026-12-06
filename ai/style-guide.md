# Owner tooltip style guide (Stardust / StardustD2), v4.13

# PART A. ACTIVE DRAFTER KIT
## First principle: explain this perk for the player

Work out what the perk does for the player, then write the clearest, most concise explanation for that item, flowing smoothly and logically.
Do not mirror the Compendium cell’s order or phrasing: its sheet layout is evidence, not a tooltip outline. Choose a bespoke
structure ordered by how the perk plays: trigger, effect, limits, and exceptions, keeping related mechanics together.
Be creative with connective wording and organization; keep stat names, numeric/tier formats, tags, and links consistent.
The formats and examples below are scaffolds, not mandatory prose structures. This does not override a class item’s explicit requirement
to reuse its base exotic tooltip’s wording: that is the owner’s writing, rather than the Compendium’s layout.

## v4.13 HARD owner directions
- No one-item lists; write a sentence. Trivial stat pairs also use sentences.
- Known additive damage increases read `X% additional Base <stat> Damage`; never imply a multiplicative bonus.
- Combined improvements are unmistakable TOTALS (e.g. `70% total with Ember`), not another 70% on top. Keep natural source verbs such as Hurls.
- Percentages over ratios: `0.33x normal damage` is `33% of normal damage`; `1.2x precision damage` is `120% of normal damage`. These explicit x100 conversions are allowed only as percentages OF normal damage/rate for that source ratio; duration/accuracy decreases keep their earlier named conversions.
- For every number, preserve `?` and never change additive/multiplicative semantics.
- Use `refresh` for duration resets. Do not add generic refresh narration: when the tooltip already says an action grants a benefit for a duration, do not also say repeating the action refreshes it. Keep refresh explanations only for complex trigger/refresh patterns (e.g. Golden Tricorn), source-specific exceptions, or owner-requested ones.
- Never name a buff before introducing it; otherwise say `the buff`.
- Generic buffs and debuffs are lowercase. Preserve source buff names exactly (`Resist x4`).
- Drop a line that merely restates the activation condition. Do not over-specify beyond source/owner corrections.
- Do not say an effect persists through stow unless the contrast matters, such as one part of the perk being removed on stow while another specifically is not. Being able to activate or proc an effect while stowed is notable: write `Can be activated while stowed.` or `This works even while stowed.`; write `Stowing the weapon removes the buff.` when it is removed.
- Keyword explanations belong in the keyword tooltip, not parent perks. Gyrfalcon: `Exiting <void Invisibility /> grants <void Volatile Rounds /> for <pve 9 /> <pvp [3] /> seconds.`
- Blind: Champions, Hive Lightbearers, Bosses, and non-single-seater Vehicles are immune to Disoriented but still count as Blinded for other interactions; one Combatant Classifications link covers the list.
- One-tick 0.03-second timings get `(one game tick)`. Needlestorm Damage Resistance applies during the cast animation. First Ascent's 6% has no approximately.
- Drop "Void" from "Void Invisibility" for brevity; the void tagging stays. Write `<void Invisibility />`, never `<void Void Invisibility />`. This applies ONLY to Invisibility: keep `<void Void Overshield />`, because generic overshields exist and readers who cannot see symbols or element tints would not know which one is meant.
- Enhanced explanations state the CHANGE in a separate enhanced-only arrow line; keep native value pairs. Add `(old<arrow/>new)` only when the change alone is ambiguous, such as whether a 30% buff rises to 33% or a 1.3x multiplier becomes 1.43x; otherwise the change sentence stands alone. No result-only explanation. Name each changed value when that fits in a short line ("reach maximum strength 2 and 5 shots sooner, respectively"); when it would not, summarise the change in one line instead of spreading it over several. Stunloader: `<enhanced/> Refill amount is increased by 10% (50%<arrow/>60%).`
- No redundant `around the impact site`.
- No conditional refresh requiring a block when raising the guard is sufficient.

## A1. Non-negotiable output contract
- Explain the individual perk clearly and naturally. Look up owner-authored editor-data precedents for EVERY item and use the supplied exact excerpts. Precedents supply wording, not facts or numbers; do not copy another author's voice.
- Never write "throws your", "with Primary ammo", "multiplier", "fixed energy", "over X meters" for a damage radius, or uppercase "additional" mid-sentence. Fire "a burst", not "bursts of". If a bonus is limited to a Primary Ammo weapon variant, name that variant; do not imply equipping ammo activates a perk.
- Empty separator paragraphs (`\n\n`) are mandatory between restrictions, the core mechanic, independent cooldown/lockout blocks, and global disclaimers. Related expiry/refresh facts may stay beside their effect. Do not squash paragraphs to satisfy length checks; a list header and its bullets stay together.
- Binary effects use their verb: "immediately <stasis Freezing /> them", "<arc Blinds /> the target". Stackable effects may "apply N stacks of …". Never "apply Freeze".
- Fragment improvements show the resulting value in parentheses, with the fragment name and NO + sign or unit inside: `for 2s (4 with <stasis Whisper of Durance />)`. Follow owner examples `2978966579` and `2204713148`. Compute a displayed total only from an explicit, verified base+bonus pair, record it as guide-derived evidence, and never guess the fragment behind an unexplained bonus.
- Cooldown wording: `1 second cooldown after Orb spawns before additional damage instances are counted.` Keep what starts it and what is excluded during it. Plain cooldown: `3 second cooldown between activations.` Give an independent cooldown its own paragraph.
- Exotic Class Item perks LIFT the relevant current base exotic sentences. Delete unsupported base-only effects, substitute cell numbers, and update markup if necessary; do not paraphrase a better owner-written sentence. Source cell values win over base values. Missing or ambiguous base: flag it and draft only supported facts.
- Spell out rank thresholds: "enemies of the <link Elite Tier or higher [#CombatantClassifications] />", not bare "Elite or higher". Use ONE Combatant Classifications link around a whole rank list, including Vehicles.
- Flag suspicious source math or unclear mechanics in page warning metadata; NEVER silently correct the numbers. Preserve unknown `?` values. Distinguish source uncertainty from a drafting question; never ask the owner to resolve avoidable prose problems.
- Fixed energy is source terminology, not tooltip prose: name the energy gain. Globals express scaling once, at the owning item. If a tooltip only modifies another item's energy gain, the disclaimer belongs to that item, not both.
- Owner-approved, harmless easter-egg phrasing may stay. Remove needless narration, redundant retrigger arithmetic, and redundant "of the first"/"of each other". Keep lower-case "stacks", "mods", and "additional".
- Every candidate, including previously ok texts, must pass mechanical phrase/paragraph lint before page assembly. An independent read-only critic checks the whole sample against this kit, source, owner precedents, and feedback; fix ALL findings before display. One bounded repair; exclude unresolved failures with reasons.

## A2. Scope and facts
- Categories: Weapon Perks (weapon-trait, weapon-trait-origin, weapon-frame, weapon-perk, weapon-mod); Armor Mods (armor-mod-general/combat/activity); Subclass (subclass-*, verbs); Set Bonuses (armor-set-bonus); Exotic Class Items (armor-trait-exotic-class-item).
- Facts come from the cell, explicit item-specific owner corrections, or supplied verified supplemental cells. Unconfirmed owner hypotheses remain unconfirmed; never guess undocumented mechanics.
- Preserve every applicable value, condition, limit, and exception unless the owner explicitly asked to omit it. Drop ability cooldown metadata, Chunk Scalar rows, and bare datasheet headlines. Grenade trajectory may be integrated concisely into a mechanical sentence, rather than dropped or listed as a datasheet label.
- Output raw Clarity markup, never HTML entities. No item title. Unknown values stay `?`. Useful `//` notes can stay, but page warnings are preferred for unresolved source mechanics.

## A3. Numbers and notation (fixed conventions)
| Source | Draft |
|---|---|
| `46 [20]` | `<pve 46 /> <pvp [20] />`, except item tiers explicitly identified by the owner |
| damage with no PvP value | `<pve N /> <pvp [?] />` |
| `7 ↑7.5` | categories with catalog-linked enhanced items only: `{{7}{<enhanced/>7.5}}` (plain numbers, never a `${…}` math block around a literal; the enhanced side always starts with `<enhanced/>`; a % may sit inside or outside the pair) plus enhanced block; all categories without enhanced items use base 7 |
| calculated value | a math block only when the value is really computed (e.g. from a variable), and then on its own: `<enhanced/>${10+#{d}}`, never wrapped in a `{{…}{…}}` pair |
| existing correct value (updates) | keep its markup form exactly: `<enhanced/>${10-#d}` stays as written; never convert between math blocks, `{{…}{…}}` pairs, and plain numbers |
| enhanced-only line | enhanced-capable category: `<enhanced/> …` inside closing `enhanced ( … )`; categories without enhanced items drop it |
| `x3 Buff` | `3 stacks of Buff` |
| mod count tiers | `10%|13%|15% … with 1|2|3 mods equipped`; identify the selector from source or owner evidence, never guess |
| unlabeled two-row mod tiers | first row PvE, second PvP; pair EACH tier, never “Alternatively” |
| owner-confirmed item tiers | select this item's tier, not PvE/PvP or equipped copies (Nightmare Breaker 66%, higher item 133%, highest 200%) |
| `0.Nx … Duration Multiplier` | `(1-N)*100% decreased … Animation Duration`, keeping `?`; Reload, Ready/Stow, Handling, ADS, and Melee always name Animation |
| `0.Nx Accuracy Cone Size` | `(1-N)*100% decreased Accuracy Cone Size` |
| `0.Nx Draw Time` | `(1-N)*100% decreased Draw Time` (no Animation) |
| `2x Vent Rate` | `doubles the Vent Rate` |
| verified fragment `base+bonus` | base duration plus parenthesized RESULT, without units there, e.g. `7s (9 with <stasis Whisper of Durance />)` |
| `x60+30 Scorch` | name the verified fragment and resulting value, e.g. `60 stacks … (90 with <solar Ember of Ashes />)`; unknown attribution goes to a page flag |
| fragment stat lines / Base Cooldown / Chunk Scalar | drop |
- PvE/PvP values are written with the pair markup, `<pve X /> <pvp [Y] />`. The bare `normalValue [pvpValue]` form is essentially never used; use the pair in normal situations.
- Keep `?`, bounds, PvE/PvP distinctions, and actual cooldowns. Explicit guide arithmetic is allowed, but numbers from another item's precedent/base are never numerical evidence.
- Repeated time units may use `s` once the meaning is clear. Keep meaningful durations; omit redundant arithmetic-derived restatements if the owner requested it.

## A4. Terminology and structure
- Use "you/your", "Players", "enemies", "meters", "intrinsic", "Damage Resistance", "Hip-fire", "Elemental Melee". Expand SMG/HC to Submachine Gun/Hand Cannon, and write "Aim Down Sights" out at its first mention; "ADS" is fine after that. Title Case stat/effect names, with lowercase increased/decreased, stacks, mods, additional, and ordinary direct damage.
- Drop positive + signs from stats; keep penalties. `-30% Accuracy Cone Size` becomes `30% decreased Accuracy Cone Size`. Use `<arrow/>`, not `→` or legacy arrow glyphs.
- "Starting" for manual actions. "at the target's location". Match each statement's source-supported scope precisely.
- Prefer direct damage to impact damage when they are the same hit component. Do not rename a distinct explosion or precision component. Describe falloff as "scaling down to N% … at the edge of the R meter splash radius", not "damage over R meters".
- Trigger first, effect next, limits and exceptions beside their effect. Requirements first. Use bullets when several mechanics or stat bonuses stack; do not combine unrelated mechanics in one bullet. Stats with the same value may share one bullet: "• 30 Handling and Reload Speed". Never an "Upon X:" header line; fold the trigger into a real sentence: "Dealing Melee damage while an enemy is within 15 meters grants the following benefits for 10 seconds:".
- Caps, cooldowns, refreshes, and expiry are short sentences. State the buff and player in lockouts: "You cannot regain 'Radiolaria Breach' until you have healed back to full HP."
- Quote a named stacking buff once at first mention. Use "3 or more enemies"; retain 35+ meters and below-30% HP type thresholds. Explain geometry in plain directions.
- Costs first: "Consumes 1 Ammo to fire a burst of 5 projectiles." Refill a weapon's MAGAZINE, not the weapon itself. Keep one buff name instead of swapping between a buff and an alternate bullet label.
- Tick totals flow naturally: "resulting in 22 damage ticks in total", not ", up to 22 times". Keep genuine uncertainty/maximums. Separate independent Health stat and spawned-object effects; put spawned-object details with that effect or outside the list.
- Integrate useful trajectory, dimensions, and timing. Never narrate the obvious act of using an ability. Keep useful pickup/refund loops and restrictions. Owner-approved easter eggs are optional, not a license for new jokes.

## A5. Markup (fixed conventions)
- Whole elemental keywords: `<stasis Frost Armor />`, `<arc Jolt />`, `<solar Throwing Hammer />`; repeated short mentions stay tagged. Element on generic nouns: `<arc Arc /> damage`, not an icon prefix in new text. Retained base wording may have its markup modernized without rewording the sentence.
- Other icons stay standalone: `<primary/>Primary`, `<special/>Special`, `<heavy/>Heavy`, `<barrier/>Shield-Piercing`, `<hunter/>Hunters`.
- Ranks: `<link Elites, Minibosses, Bosses, and Vehicles [#CombatantClassifications] />`, ONE link per whole list. A rank-based bullet list gets one "based on <link Enemy Rank [#CombatantClassifications] />:" header.
- Other exotic names: `<exotic Telesto />`, not the item's own name or a legendary perk. `<yellow>` is retired. Magazine refill: `<title refills [G_refill] />`.
- Ability-energy gains get a final separate `#ChunkEnergyScalars` paragraph, or `#ChunkEnergyUnaffected` if fixed/unscaled, ONLY at the item that owns that gain. "reloads your weapon" effects get `#Reload`. No duplicated disclaimer when only modifying another item.
- Bullets are `• `, introduced by a colon. Do not author retired markup: blue/green/purple, yellow, center/centre, background, break-spaces, catalyst/exotic-perk blocks, tables, or `export hidden`. Base/enhanced syntax belongs to categories with catalog-linked enhanced items and cannot go live before converter cut-over.
- Variable references are written `#{name}`, including before following letters/digits and inside formulas. Plain `#name` stays readable but raises a merge warning; every insertion writes braces. The enhanced arrow is the plain symbol `<enhanced/>`; the legacy `#e` spelling and the `e` global are retired.

## A6. Before returning a draft
1. Match source facts and owner-specific corrections; precedents guide wording only. Check unknowns and unconfirmed claims.
2. Apply this kit first; no source phrase or historical example overrules it.
3. Check every number against source, an explicit owner correction, or a recorded guide conversion. Do not repair suspicious math.
4. Check all tags, links, stat casing, lowercase exceptions, and selectors.
5. Check blank separator paragraphs, lists, condition scope, cooldown exclusions, and the actual player loop.
6. For Class Items, compare against the supplied base and preserve supported sentences, not an unnecessary paraphrase.
7. Pass the real core parser, retired-markup, numeric/reference checks, phrase/separator lint, and the independent full-pass critique. No "ok" verdict bypasses lint; no unverified draft reaches the owner.
