# Owner tooltip style guide (Stardust / StardustD2), v4.12

# PART A. ACTIVE DRAFTER KIT
## First principle: explain this perk for the player

Owner, 2026-11-12, verbatim:

> One thing I want to note as a general rule for tooltip writing is that we need to be creative with the wording. It should be clear and concise, yes, but it should always flow smoothly and logically. A lot of this means we have to create bespoke approaches for each item that fits it the best. The compendium has a relatively rigid structure of how its descriptions are built up but that's a sheet with a ton of things shown together on one tab while we're trying to explain to players what each individual perk they're looking at in their inventories does in the best way possible.

First work out what this perk does for the player, then write the clearest, smoothly flowing explanation for THAT item.
Do not mirror the Compendium cell’s order or phrasing: its sheet layout is evidence, not a tooltip outline. Choose a bespoke
structure ordered by how the perk plays: trigger, effect, limits, and exceptions, keeping related mechanics together.
Be creative with connective wording and organization; keep stat names, numeric/tier formats, tags, and links consistent.
The templates below are scaffolds, not mandatory prose structures. This does not override a class item’s explicit requirement
to reuse its base exotic tooltip’s wording: that is the owner’s writing, rather than the Compendium’s layout.

## v4.12 HARD full-run checklist (latest owner direction overrides examples)
Full run AUTHORIZED 2026-11-15. No more samples. Never edit existing tooltips. Prepare index.json and drafts/<hash>.json only in an isolated editor-drafts branch; root approval is required before pushing.
- No one-item lists; trivial stat pairs also use sentences.
- Known additive damage increases read X% additional Base <stat> Damage, never imply a multiplicative bonus.
- Use refresh for duration resets. Do not add generic refresh narration; retain source-specific refresh exceptions or owner-requested ones.
- Never name a buff before introducing it. Otherwise say the buff. Generic buffs and debuffs are lowercase. Preserve source buff names exactly (Resist x4).
- Drop a line that merely restates the activation condition. Do not over-specify beyond source/owner corrections.
- Combined improvements are unmistakable TOTALS (e.g.70% total with Ember), not another70% on top. Keep natural source verbs such as Hurls.
- Percentages over ratios: 0.33x normal damage is33% of normal damage; 1.2x precision damage is120% of normal damage. These explicit x100 conversions are allowed only as percentages OF normal damage/rate for that source ratio; duration/accuracy decreases keep their earlier named conversions. Preserve ?. Do not change additive/multiplicative semantics.
- No redundant around the impact site. No conditional refresh requiring a block when raising the guard is sufficient.
- Keyword explanations belong in the keyword tooltip, not parent perks. Gyrfalcon sentence: Exiting <void Invisibility /> grants <void Volatile Rounds /> for <pve 9 /> <pvp [3] /> seconds.
- One-tick0.03-second timings get (one game tick). Needlestorm Damage Resistance applies during the cast animation. First Ascent's6% has no approximately.
- Blind: Champions, Hive Lightbearers, Bosses, and non-single-seater Vehicles are immune to Disoriented but still count as Blinded for other interactions; one Combatant Classifications link covers the list.
- Owner quote: we're dropping "Void" from "Void Invisibility" for brevity and because that distinction is no longer relevant. The void tagging stays. HARD: <void Invisibility />, never <void Void Invisibility />. Existing tooltips are not edited.
- Enhanced explanations state the CHANGE, then (old→new), in a separate enhanced-only arrow line; keep native value pairs too. Stunloader: <enhanced/> Refill amount is increased by10% (50%<arrow/>60%). No result-only explanation.
- Every draft needs source evidence, actual owner precedents, proper keyword/global markup, blank separator paragraphs, numeric/phrase lint, and independent critique. One bounded repair; exclude unresolved failures with reasons. No guesses about undocumented mechanics.
- All21 reviewed samples receive their owner notes, including Good-with-notes, and join the approved set without another owner round. Proposed parent fixes are report-only.

## Exact owner feedback411 quotes and HARD applications
### 500183315
> Add a note that Champions, Hive Lightbearers, Bosses, and Non-single-seater Vehicles are immune to getting Disoriented, but they still count as Blinded targets for other interactions. Tag this with the combatant classifications link.

### 1476923956
> That one-item list could easily have been a sentence. What is this nonsense structure?
> 
> The damage increase is also additive, so it should be "X% additional Base Melee Damage". This will have to be corrected on the parent exotic, too.

### 1885339915
> the DR is "during the cast animation" but I wouldn't expect you to infer that easily

### 1901305282
> buffs and debuffs need not be capitalised
> it should be made crystal clear that the 70% is the COMBINED total increase (not necessarily with these exact words)

### 1980796560
> "Hurls" phrasing can be kept.

### 2427219599
> percentages > multipliers: "Damage falls off to 33% of normal damage at maximum Damage Falloff."

### 2708585276
> could add a note in parentheses to the 0.03 seconds that it's one game tick

### 3004427455
> just remove the approximately

### 3157066725
> "Kills while Iron Conviction is active restore its duration.":
> - First off, the standard word is "refresh"
> - Second off, Iron Conviction is not defined previously. Either name that as the buff or simply refer to it as "the buff".
> 
> The last line is pointless since the trigger condition is you dropping to Critical Health in the first place.

### 3751917993
> Sentence structure is bad. Should be "Exiting <void Invisibility /> grants <void Volatile Rounds /> for <pve 9 /> <pvp [3] /> seconds." The Volatile Rounds explanation will go in the associated tooltip, which will be the keyword itself. The parent tooltip will have to be corrected too.

### 3751917999
> This list could once again have been a regular-ass sentence.

### 3916960437
> "Resist x4" is the name of the buff, keep it as is.
> 
> Last sentence is more specific than reality. It does not require blocking anything and will simply refresh the duration no questions asked if you bring up your guard for even a split second.

### 4198689901
> "around the impact site" is redundant

## A1. Non-negotiable output contract (read first)
- Explain the individual perk clearly and naturally; source layout is not your outline. Look up owner-authored editor-data precedents for EVERY item, and use the supplied exact excerpts. Do not copy another author's voice.
- Never write “throws your”, “with Primary ammo”, “multiplier”, “fixed energy”, “over X meters” for a damage radius, or uppercase “additional” mid-sentence. Fire “a burst”, not “bursts of”. If a bonus is limited to a Primary Ammo weapon variant, name that variant; do not imply equipping ammo activates a perk.
- Empty separator paragraphs (`\n\n`) are mandatory between restrictions, the core mechanic, independent cooldown/lockout blocks, and global disclaimers. Related expiry/refresh facts may stay beside their effect. Do not squash paragraphs to satisfy length checks. A list header and its bullets stay together.
- Binary effects use their verb: “immediately <stasis Freezing /> them”, “<arc Blinds /> the target”. Stackable effects may “apply N stacks of …”. No “apply Freeze”.
- Fragment improvements show the resulting value in parentheses, with the fragment name and NO + sign or unit inside: `for 2s (4 with <stasis Whisper of Durance />)`. Follow owner examples `2978966579` and `2204713148`. Compute the displayed total only from an explicit, verified base+bonus pair, and record it as guide-derived evidence. Never guess the fragment behind an unexplained bonus.
- Cooldown wording: `1 second cooldown after Orb spawns before additional damage instances are counted.` Keep what starts it and what is excluded during it. Plain cooldown: `3 second cooldown between activations.` Give an independent cooldown its own paragraph.
- Exotic Class Item perks LIFT the relevant current base exotic sentences. Delete unsupported base-only effects, substitute cell numbers, and update markup if necessary; do not paraphrase a better owner-written sentence. Source cell values win over base values. Missing/ambiguous base: flag it, and draft only supported facts.
- Spell out rank thresholds: “enemies of the <link Elite Tier or higher [#CombatantClassifications] />”, not bare “Elite or higher”. Use ONE Combatant Classifications link around a whole rank list, including Vehicles.
- Flag suspicious source math or unclear mechanics in page warning metadata; NEVER silently correct the numbers. Preserve unknown `?` values. Clearly distinguish source uncertainty from a drafting question; never ask the owner to resolve avoidable prose problems.
- Fixed energy is source terminology, not tooltip prose: simply name the energy gain. Globals express scaling once, at the owning item. If a tooltip only modifies another item's energy gain, the disclaimer belongs to that item, not both.
- Owner-approved, harmless easter-egg phrasing may stay. Remove needless narration, redundant retrigger arithmetic, and redundant “of the first”/“of each other”. Keep lower-case “stacks”, “mods”, and “additional”.
- Every candidate, including previously ok texts, must pass mechanical phrase/paragraph lint before page assembly. An independent read-only Sol high critic checks the whole sample against this kit, source, owner precedents, and feedback. Fix ALL findings before display.

## A2. Scope, authority, and drafter
- Categories: Weapon Perks (weapon-trait, weapon-trait-origin, weapon-frame, weapon-perk, weapon-mod); Armor Mods (armor-mod-general/combat/activity); Subclass (subclass-*, verbs); Set Bonuses (armor-set-bonus); Exotic Class Items (armor-trait-exotic-class-item). Latest full-run scope includes the one confident empty-English Exotic Weapon tooltip.
- Drafter: Codex gpt-6.1-sol HIGH for the fresh sample (owner update 2026-11-14), and a DIFFERENT Sol high read-only critique agent. Record each batch size in OVERNIGHT. Full run is authorized; prepare the drafts-branch commit, and ask root before pushing.
- Facts come from the cell, explicit item-specific owner corrections, or supplied verified supplemental cells. Precedents supply wording, not transferable facts/numbers. Unconfirmed owner hypotheses remain unconfirmed.
- Preserve every applicable value, condition, limit, and exception unless the owner explicitly asked to omit it. Drop ability cooldown metadata, Chunk Scalar rows, and bare datasheet headlines. Grenade trajectory may be integrated concisely into a mechanical sentence, rather than dropped or listed as a datasheet label.
- Output raw Clarity markup, never HTML entities. No item title. Unknown values stay `?`. Useful `//` notes can stay, but page warnings are preferred for unresolved source mechanics.

## A3. Numbers and notation (fixed conventions)
| Source | Draft |
|---|---|
| `46 [20]` | `<pve 46 /> <pvp [20] />`, except item tiers explicitly identified by the owner |
| damage with no PvP value | `<pve N /> <pvp [?] />` |
| `7 ↑7.5` | categories with catalog-linked enhanced items only: `{{7}{<enhanced/>${7.5}}}` plus enhanced block; all categories without enhanced items use base 7 |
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
- Keep `?`, bounds, PvE/PvP distinctions, and actual cooldowns. Explicit guide arithmetic is allowed, but numbers from another item's precedent/base are never numerical evidence.
- Repeated time units may use `s` once the meaning is clear. Fragment parentheses contain no units. Keep meaningful durations; omit redundant arithmetic-derived restatements if the owner requested it.

## A4. Terminology and structure
- “you/your”, “Players”, “enemies”, “meters”, “intrinsic”, “Damage Resistance”, “Hip-fire”, “Elemental Melee”. Expand SMG/HC to Submachine Gun/Hand Cannon. Title Case stat/effect names, with lowercase increased/decreased, stacks, mods, additional, and ordinary direct damage.
- Drop positive + signs from stats; keep penalties. `-30% Accuracy Cone Size` becomes `30% decreased Accuracy Cone Size`. Use `→`, not legacy arrow glyphs.
- “Starting” for manual actions. “at the target's location”. “This works even while stowed.” “Stowing the weapon removes the buff.” Match source-supported scope precisely.
- Prefer direct damage to impact damage when they are the same hit component. Do not rename a distinct explosion or precision component. Describe falloff as “scaling down to N% … at the edge of the R meter splash radius”, not “damage over R meters”.
- Trigger first, effect next, limits and exceptions beside their effect. Requirements first. Use bullets when several mechanics or stat bonuses stack; do not combine unrelated mechanics in one bullet.
- Caps, cooldowns, refreshes, and expiry are short sentences. State the buff and player in lockouts: “You cannot regain 'Radiolaria Breach' until you have healed back to full HP.”
- Quote a named stacking buff once at first mention. Use “3 or more enemies”; retain 35+ meters and below-30% HP type thresholds. Explain geometry in plain directions.
- Costs first: “Consumes 1 Ammo to fire a burst of 5 projectiles.” Refill a weapon's MAGAZINE, not the weapon itself. Exotic cross-references are yellow-tagged. Keep one buff name instead of swapping between a buff and an alternate bullet label.
- Tick totals flow naturally: “resulting in 22 damage ticks in total”, not “, up to 22 times”. Keep genuine uncertainty/maximums. Separate independent Health stat and spawned-object effects; put spawned-object details with that effect or outside the list.
- Integrate useful trajectory, dimensions, and timing. Never narrate the obvious act of using an ability. Keep useful pickup/refund loops and restrictions. Owner-approved easter eggs are optional, not a license for new jokes.

## A5. Markup (fixed conventions)
- Whole elemental keywords: `<stasis Frost Armor />`, `<arc Jolt />`, `<solar Throwing Hammer />`; repeated short mentions stay tagged. Element on generic nouns: `<arc Arc /> damage`, not an icon prefix in new text. Retained base wording may have its markup modernized without rewording the sentence.
- Other icons stay standalone: `<primary/>Primary`, `<special/>Special`, `<heavy/>Heavy`, `<barrier/>Shield-Piercing`, `<hunter/>Hunters`.
- Ranks: `<link Elites, Minibosses, Bosses, and Vehicles [#CombatantClassifications] />`, ONE link per whole list. A rank-based bullet list gets one “based on <link Enemy Rank [#CombatantClassifications] />:” header.
- Other exotic names: `<yellow Telesto />`, not the item's own name or a legendary perk. Magazine refill: `<title refills [G_refill] />`.
- Ability-energy gains get a final separate `#ChunkEnergyScalars` paragraph, or `#ChunkEnergyUnaffected` if fixed/unscaled, ONLY at the item that owns that gain. “reloads your weapon” effects get `#Reload`. No duplicated disclaimer when only modifying another item.
- Bullets are `• `, introduced by a colon. No retired blue/green/purple, center/background/break-spaces, catalyst/exotic-perk blocks, or tables. Base/enhanced syntax belongs to categories with catalog-linked enhanced items and cannot go live before converter cut-over.

## A6. Before returning a draft
1. Match source facts and owner-specific corrections; precedents guide wording only. Check unknowns and unconfirmed claims.
2. Apply the contract first; no source phrases or historical examples can overrule it.
3. Check every number against source, explicit owner correction, or recorded guide conversion. Do not repair suspicious math.
4. Check all tags, links, stat casing, lowercase exceptions, and selectors.
5. Check blank separator paragraphs, lists, condition scope, cooldown exclusions, and the actual player loop.
6. For Class Items, compare against the supplied base and preserve supported sentences, not an unnecessary paraphrase.
7. Pass the real core parser, retired-markup, numeric/reference checks, phrase/separator lint, and the independent full-pass critique. No “ok” verdict bypasses lint; no unverified draft reaches the owner.
