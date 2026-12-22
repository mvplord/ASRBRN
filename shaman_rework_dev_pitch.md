# Shaman Rework Proposal — Azeroth Survivors Reborn

## Overview & Goals
This is a proposal to rework Shaman for the main game so all three specs have a clear, cohesive identity and stronger synergies between abilities, talents, and legendaries:

- **Elemental** becomes a **Shock + Lightning Shield** caster built around **Chain Lightning**, **Flame Shock** uptime, and **Fulmination** stack dumps, but can easily support Lava Burst or other casts too.
- **Enhancement** becomes a fast **melee-proc & permanent Spirit Wolf** brawler with **Windfury Weapon**, **Flametongue** Flame Shock spreading, **Flurry** across all three melee buttons, and **Frostbrand** crowd control.
- **Restoration** becomes a **haste, HoT, and totem** spec anchored by **Earth Shield**, **Earthbind Totem**, **Healing Stream Totem**, **Earthliving Weapon**, and true **CDR + Echo scaling** on pets and totems. This allows flexibility to play as a support totem build, totem healer, or full damage totem build.
- All three specs are designed so there is flexibility in between them. For example, you may want to play an melee pet style build but take the **Restoration** Capstone talent, so your wolves scale with your CDR. Or, you may want to spec down to the bottom of **Enhancement** as a **Chain Lightning** melee/caster hybrid, preferring the wolves duplicating **Chain Lightning** over the **Lightning Shield** talent.
- All specs designed to have appealing talents to all builds near the top, so there is real choice between which tree you want to spend your remaining points in once you've finished your main tree.

---

## 1. Ability Changes

### New Abilities
- **Earth Shield** *(Nature · 15s CD · 30 yd)* — Absorbs the next `x%` of max health in damage and renews whenever ready. In co-op, shields the most wounded unshielded hero within 30 yd (self on a tie). *(Mirrors Priest's Power Word: Shield, using existing WoW 3.3.5 Earth Shield assets.)*
- **Earthbind Totem** *(Nature · 10s CD · 20 yd)* — Drops a totem beside you that pulses every 2s, applying a 40% slow for 3s. Max 5 active.
- **Healing Stream Totem** *(Nature · 12s CD · 25 yd)* — Drops a totem beside you that ticks every 3s, healing the most wounded ally in range for 1% of their max health. Max 5 active.
- **Shamanistic Rage** *(Nature · 30s CD · Self)* — Take 20% less damage and deal 10% more damage for 10s.

### Reworked & Tweaked Abilities
- **Lightning Shield** *(Self-only, range 0 yd)* — Retains its current damage-when-hit (thorns) functionality, reworked into a stacking buff on the player that gains a stack whenever you deal damage (+10% thorns damage per stack, cap 20, max 1 stack per 0.2s lowered by CDR). Resets to 1 when hit. Recasting while active adds 1 stack. Cannot be cast on allies.
- **Chain Lightning** — Cooldown `2.4s → 3.0s`. Remove damage falloff per bounce (baked talent into the base spell).
- **Earth Shock** — Add a 15% reduced enemy attack speed debuff for 3s (or fallback: 10% reduced enemy damage dealt, matching Druid's Insect Swarm).
- **Searing Totem** — Allow `+targets` upgrades from the card pool. The Lava Burst set bonus firing from Searing Totem should also strike multiple targets scaling with the ability's target count (adjust inherited % as needed if it ends up too strong).
- **Lava Burst** — Deal +100% critical strike damage to enemies affected by Flame Shock.
- **Lava Lash** — Cooldown `4.5s → 6.5s`. Deal +50% damage to enemies affected by Flame Shock.
- **Riptide** — Cooldown `6.0s → 10.0s`. Add a 10% direct heal on top of the heal-over-time.
- **Feral Spirit** — Cooldown `38.0s → 45.0s`. Significantly increase Spirit Wolf damage, it does very little at the moment. (starting goal: +300% or higher).
  - Spirit Wolves should **no longer gain duration** and should have a **hard cap of 5 wolves** (2 base + 3 from talent).
  - Should work similarly to **Kill Command**: learning Feral Spirit permanently summons your wolves up to the cap (resummoning on ability level-up if they snapshot stats).
  - Recasting Feral Spirit while your wolves are active **enrages them**, granting **+100% increased damage for 5s**.
  - **Question to check:** does `+targets` actually work for Spirit Wolf attacks? If not, remove `+targets` from Feral Spirit's upgrade pool. Leaving only Cooldown (for the enrage) and Damage.
- **Fire Nova** — Also support an enemy-centered variant for *Flametongue Weapon* procs.

### Removed Abilities
- **Call of Flame** — Remove completely from Shaman's spell pool. It is a useless ability and poor design.

---

## 2. Proposed Legendary Changes
- **Shamanistic Rage** — Keep default effect until a stronger concept is locked in. Scaling: **Duration, Cooldown, Strength**.
- **Healing Stream Totem** — Add an absorb shield for **10%** of the amount healed (scaling up). Scaling: **Duration, Area, Healing**.
- **Lava Burst** — Lava Burst has a chance to strike again for **30%** damage. Scaling: **Damage, Cooldown**. *(Replacing guaranteed crit, which feels bad with how much crit players already get from gear.)*
- **Rockbiter** — Shields you for **1%** (scaling) of damage dealt, up to **30%** maximum HP. **+2 Targets**. Scaling: **Damage** (starts at 35%).
- **Lava Lash** — Hits burn for **80%** more damage over 6s. **+4 Targets, +50% damage**. *(Takes over the old Rockbiter Legendary.)*
- **Earth Shield** — Same core as Power Word: Shield's legendary, plus it **bursts for the remaining absorb amount** when recast or when it expires/falls off.
- **Lightning Shield** — Adds **+X max stacks** and stacks **50% faster** (non-scaling). Scaling: **Strength (damage)**.
- **Feral Spirit** — Casting Feral Spirit while your wolves are active causes them to **Howl**, making all enemies within `X` area take **`x%` more damage per wolf** (starting at **2%**). Scaling: **Cooldown, Area, Damage**. *(Similar Template: Azeroth Survivors' Kill Command legendary.)*
- **Earthbind Totem** — Has a **20%** chance (scaling) to root for **0.1s** (scaling). Scaling: **Area, Cooldown**.
- **All other legendaries** — Unchanged at this stage.

---

## 3. Talent Tree Changes

### Elemental
- **Elemental Warding** *(Row 1 · 3 → 5 ranks)* — Reduces all damage taken by **2 / 4 / 6 / 8 / 10%**.
- **Elemental Overload** *(Row 2 · 1 rank · Milestone, was Lightning Overload)* — You, your totems, and your pets gain **30% Echo Chance**.
- **Reverberation** *(Row 2 · 5 → 3 ranks)* — Shock cooldowns recover **7 / 14 / 20%** faster, and you deal **5 / 10 / 15%** increased damage to targets affected by a Shock spell (Earth, Flame, or Frost Shock).
- **Call of Thunder** *(Row 3 · 5 ranks)* — Critical strike chance reduced from 7.5% max to **1 / 2 / 3 / 4 / 5%**.
- **Lava Flows** *(Row 3 · 2 ranks · was Improved Fire Totems)* — Prerequisite removed. Searing and Magma Totem cooldowns are **20%** shorter. Lava Burst and Lava Lash cooldowns are reduced by **0.1 / 0.2s** each time Flame Shock deals direct or periodic damage. (At most **2** times per second)
- **Elemental Mastery** *(Row 4 · 1 rank · Milestone, replaced Elemental Fury)* — Start every run with Chain Lightning. Chain Lightning casts itself once every 3s. *(Chain Lightning's no-falloff is baked into the base spell.)*
- **Storm Reach** *(Row 5 · 2 ranks)* — Chain Lightning reaches **20 / 40%** farther. Lightning Bolt and Earth Shock hit **1 / 2** additional targets.
- **Fulmination** *(Row 6 · 1 rank · Capstone, replaced Elemental Mastery)* — Lightning Shield deals **200%** increased damage and its stacks no longer reset when hit. Upon reaching maximum stacks, your next Lightning Bolt or Earth Shock deals your full Lightning Shield damage (including stack bonuses) to each target hit, then resets Lightning Shield stacks to 1.

### Enhancement
- **Improved Shields** *(Row 0 · 5 ranks · was Thundering Strikes)* — Lightning Shield gains **2 / 4 / 6 / 8 / 10** additional maximum stacks. Earth Shield reduces damage taken by **2 / 4 / 6 / 8 / 10%**.
- **Earthen Bulwark** *(Row 0 · 5 ranks)* — Replaces close-range DR with **3 / 6 / 9 / 12 / 15%** increased maximum health.
- **Elemental Favor** *(Row 1 · 5 ranks · was Resonant Shocks)* — Increases luck by **5 / 10 / 15 / 20 / 25%**.
- **Elemental Reach** *(Row 1 · 3 ranks · was Shattering Elements)* — Increases melee ability range by **3 / 6 / 9 yds**, and increases the range of all other spells and totems by **7 / 14 / 20%**. *(idc melee range sucks, enhance should be a longer range melee)*
- **Windfury Weapon** *(Row 2 · 1 rank · Milestone, replaced Rockbiter Initiation)* — Start every run with Rockbiter Weapon. Rockbiter, Lava Lash, and Stormstrike have a **25%** chance to strike 2 additional times (This effect can chain off itself). *(I assume talent can chain off itself anyway, but it's nice to have it clarified in tooltip)*
- **Elemental Fury** *(Row 2 · 3 ranks · was Windfury Weapon)* — Deal **10%** increased damage to elites and bosses at max rank.
- **Flametongue Weapon** *(Row 3 · 3 ranks)* — Each Lava Lash on a Flame Shocked target spreads Flame Shock to **1 / 2 / 3** nearby targets (15 yd range). Every 4th Rockbiter Weapon casts a free Fire Nova on each target afflicted by Flame Shock for **+33 / 66 / 100%** increased damage.
- **Ancestral Swiftness** *(Row 3 · 5 ranks · was Frostbrand Weapon)* — Prerequisite removed. Gain **1 / 2 / 3 / 4 / 5%** movement speed, doubled while at least one Spirit Wolf is active.
- **Maelstrom Weapons** *(Row 4 · 1 rank · Milestone)* — Every 10th melee cast empowers your next melee ability to cast a free spell at 50% effectiveness: **Lava Lash → Lava Burst**, **Stormstrike → Chain Lightning**, **Rockbiter → Healing Wave**.
- **Frostbrand Weapon** *(Row 4 · 3 ranks · replaced Ancestral Fortitude)* — Frost Shock has a 100% chance to root each target hit for **0.4 / 0.8 / 1.2s**. Stormstrike has a **10 / 20 / 30%** chance to cast Frost Shock on up to 3 enemies.
- **Flurry** *(Row 5 · 3 ranks)* — Now requires *Maelstrom Weapons*. Melee critical strikes make Rockbiter, Stormstrike, and Lava Lash cooldowns recover **10 / 20 / 30%** faster for 4s.
- **Ancestral Fortitude** *(Row 5 · 5 ranks · replaced Sweeping Storm)* — Prerequisite removed. Overheal from all sources up to **2 / 4 / 6 / 8 / 10%** of your max health, doubled while under Shamanistic Rage.
- **Stormbound Echoes** *(Row 6 · 1 rank · Capstone)* — All Enhancement Shaman procs have a **20%** chance to trigger an additional time. Stormstrike causes your active Spirit Wolves to each cast a free Chain Lightning at 20% effectiveness.

### Restoration
- **Ancestral Harmony** *(Row 0 · 5 ranks · was Improved Healing Wave)* — Increases all healing done and taken by **2 / 4 / 6 / 8 / 10%**.
- **Tidal Focus** *(Row 0 · 5 ranks)* — Periodic damage ticks **4 / 8 / 12 / 16 / 20%** faster. Pets and totems attack **4 / 8 / 12 / 16 / 20%** faster.
- *NEW* * **Spiritual Focus** *(Row 1 · 5 ranks · was Totemic Focus)* — Your totems' cooldowns are **3 / 6 / 9 / 12 / 15%** shorter. Your Feral Spirits summons **1 / 1 / 2 / 2 / 3** extra wolves.
- **Nature's Guidance** *(Row 1 · 3 → 5 ranks)* — Increases critical strike chance by **1 / 2 / 3 / 4 / 5%**.
- **Call of the Elements** *(Row 2 · 1 rank)* — Unchanged.
- **Earthliving Weapon** *(Row 3 · 5 ranks · was Healing Way)* — Prerequisite removed. Direct healing spells heal for an extra **4 / 8 / 12 / 16 / 20%** of the initial heal over 5s and reduce damage taken by **2 / 4 / 6 / 8 / 10%**.
- **Totemic Mastery** *(Row 5 · 3 ranks)* — Magma Totem and Earthbind Totem reach **10 / 20 / 30%** farther. Searing Totem and Healing Stream Totem hit **1 / 2 / 3** additional targets.
- **Ancestral Healing** *(Row 5 · 3 → 5 ranks)* — Reduces all damage taken by **1 / 1.8 / 2.6 / 3.4 / 5%**.
- **Totemic Wrath** *(Row 6 · 1 rank · Capstone)* — Totems and pets have their attack and cast speed reduced by your cooldown reduction, and their attacks and casts benefit from your Echo chance.

---

## 4. Implementation Notes (Existing Support vs. Needs Implementation)

### Already supported or close to existing mechanics
- **Earth Shield** (cloned from Priest's Power Word: Shield)
- **Earth Shield legendary burst** — burst for remaining absorb when recast or expiring (can be pulled from Power Word: Shield's legendary)
- **Earthbind Totem** (slow-pulsing totem)
- **Chain Lightning** (3s CD, no bounce falloff)
- **Earth Shock** (`weaken` debuff matching Druid's Insect Swarm)
- **Shamanistic Rage** — combined damage reduction % + damage dealt % self-buff
- **Feral Spirit legendary Howl debuff** — +% damage taken per wolf (can be pulled from Azeroth Survivors' Kill Command neck template)
- **Lava Burst / Lava Lash vs. Flame Shock** — bonus crit damage / damage against Flame Shock targets (default Lava Burst neck already checks Flame Shock)
- **Elemental Reach** — global melee range (already on the *Long Blade* glyph) and spell/totem range (already on existing talents)
- **Call of Flame** removal (no cross-pack references)
- **Elemental Warding**, **Call of Thunder**, **Elemental Mastery**, **Earthen Bulwark**, **Elemental Favor**, **Elemental Fury**, **Windfury Weapon**, **Flurry**, **Reverberation**, **Nature's Guidance**, **Totemic Mastery**, **Ancestral Healing**

### Needs Implementation
- **Lightning Shield** — keeps its damage-when-hit (thorns) behavior; gains a stacking buff on damage dealt (CDR-scaled ICD) that boosts thorns damage per stack, resets to 1 when hit, and +1 stack on recast.
- **Fulmination** — Lightning Shield no longer resets when hit; at max stacks, adds full Lightning Shield damage (including stack bonuses) to every target hit by your next Lightning Bolt or Earth Shock, then resets stacks to 1.
- **Healing Stream Totem** — ally-healing pulse on a totem.
- **Totem cap** — max 5 active totems for Earthbind Totem and Healing Stream Totem.
- **Feral Spirit permanent recast behavior** — permanent wolves up to cap (5, no duration scaling) and recast enrage (+100% increased damage for 5s).
- **Searing Totem / Lava Burst set bonus** — scale Searing Totem's inherited Lava Burst targets with the ability's target count.
- **Healing Stream Totem legendary** — absorb shield for a % of healing done.
- **Lava Flows** — refund cooldown on Lava Burst and Lava Lash from Flame Shock direct and periodic ticks (max 2x/sec).
- **Flametongue Weapon** — spread Flame Shock to nearby targets on Lava Lash hit.
- **Fire Nova (enemy-centered proc)** — trigger Fire Nova originating from each Flame Shocked enemy.
- **Maelstrom Weapons** — per-ability free spell mapping at 50% effectiveness on every 10th melee cast.
- **Frostbrand Weapon** — talent-granted root rider on Frost Shock.
- **Stormbound Echoes** — command active Spirit Wolves to each cast Chain Lightning at 20% effectiveness on Stormstrike.
- **Improved Shields** — increase Lightning Shield max stacks and grant DR while Earth Shield is active.
- **Ancestral Swiftness** — double movement speed bonus while at least one Spirit Wolf is active.
- **Ancestral Fortitude** — overheal buffer up to % max HP (doubled under Shamanistic Rage).
- **Ancestral Harmony** — global healing done and healing taken %.
- **Earthliving Weapon** — apply a 5s HoT + DR buff on direct heals.
- **Tidal Focus** — talent-accessible periodic damage tick haste + pet/totem attack speed.
- **Elemental Overload / Totemic Wrath** — totem Echo inheritance and totem/pet CDR scaling.
