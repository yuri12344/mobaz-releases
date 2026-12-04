# DotA v6.83d MobaZ v1.8.5

Map release for Warcraft III: The Frozen Throne 1.26a.

- Download: [dota683d_mobaz_v1_8_5.w3x](https://github.com/yuri12344/mobaz-releases/releases/download/mobaz-v1.8.5/dota683d_mobaz_v1_8_5.w3x) (8,197,342 bytes)
- SHA-256: `7e4d65dee354dd5012938d8fd5df4e63fea3b531ad99d52eb736fa4068516a53`
- Previous releases: [Releases](https://github.com/yuri12344/mobaz-releases/releases)

## What's new in v1.8.5 (since v1.8)

- **Ironwood Branch — Plant Tree:** active target-point ability (400 cast range, 0 mana, 0 cooldown) that consumes the Ironwood Branch transactionally on tree creation to plant a 15-second temporary tree with full natural tree collision, vision blocking, and interactions (Tango, Timbersaw Whirling Death pure damage & Timber Chain, Windrunner Shackleshot, Nature's Prophet Force of Nature), no post-expiry regeneration, and Hold Position preservation. Price (50g) and +1 All Attributes unchanged.
- **Windrunner (Aghanim's Scepter):** Focus Fire now allows attacking the target while moving (single-clock controller with full proc/aggro/disarm/channeling/invisibility gates and NAT0 fallback).
- **Wards & Item Combines:** independent wards no longer reflect damage via Blade Mail, show a lifetime mana bar, and items on cooldown can be combined cleanly.
- **Responsiveness & Order Preservation:**
  - Set `ReactionDelay=0.0` (matching Allstars 6.85n/7.03b2) for snappier hero auto-acquire.
  - **Abaddon Borrowed Time:** removed 9ms Wind Walk invisibility flicker (`DataA=40.001`) and eliminated order loss on auto-trigger (NAT1 native cooldown + NAT0 order-protected fallback).
  - **Slark Shadow Dance & Troll Warlord Berserker's Rage:** fixed Move and Attack order preservation across transformation and ShowUnit resets.
  - **Active Items (`ItemOrderPreservation`):** fixed Blink Dagger, self-displacing Force Staff / Hurricane Pike (preserving ally-cast and all 4 unlimited-range Pike attacks), Glimmer Cape self-cast (preserving Move, downgrading Attack-Move to Move, leaving ally-cast intact), Shadow Blade / Silver Edge / Shadow Amulet stealth fade, and offensive/dual-use targeted items (Dagon 1–5, Scythe of Vyse, Orchid, Abyssal Blade, Eul's, Rod of Atos, Heaven's Halberd, Veil, Midas, Dominator, Bloodstone; and enemy-only cancellation for Diffusal Blade, Ethereal Blade, Medallion, Solar Crest, Urn, and Spirit Vessel so self/ally casts keep movement).

## 6.83d bug fixes

- Pugna: Decrepify slow on enemies 25% -> 50% to match its tooltip (allies stay at 25%).
- Earthshaker: Echo Slam initial damage 160/210/270 -> 200/265/340 to match its tooltip (echo damage unchanged).
- Broodmother: Spin Web regeneration 0 -> 2/4/6/8 HP/s inside a web (overlapping webs do not stack), and fixed movement, invisibility and web updates when leveling Spin Web.
- Riki: Permanent Invisibility regeneration 4/4/4/4 -> 4/5/6/7 HP/s, and illusions no longer deal Backstab bonus damage.
- Night Stalker: Darkness enemy vision reduction was broken and now reduces enemy vision on all units except couriers (800 -> 672, higher vision -> ~700-780, restored when night ends).
- Disruptor: Static Storm damage radius 475 and silence radius 450 -> 500 to match its cast preview and tooltip. Kinetic Field now holds units moving above 650 MS (blinks, spell-immune units and Meat Hook still cross it).
- Omniknight: Purification now deals pure damage as its tooltip states (still blocked by magic immunity).
- Timbersaw: Whirling Death now deals pure damage when cutting trees as its tooltip states (still blocked by magic immunity).
- Pudge: Meat Hook deals pure damage and reach 900/1000/1100/1200 -> 1000/1100/1200/1300 to match its cast range.
- Terrorblade: Sunder minimum enemy HP fixed at 20% at all levels (previously worked only at level 2).
- Templar Assassin: Psi Blades spill length no longer depends on map position, fixed at 590/630/670/710, and Psi Blades properly hits Chaos Knight illusions.
- Undying: Soul Rip max units counted 11/13/15/17 -> 10/12/14/16.
- Pit Lord: Dark Rift delay 5/4/3s -> 6/5/4s; Pit of Malice corpses 0 -> 5.
- Bloodseeker: Rupture movement damage blocks Blink Dagger; Thirst vision and speed work properly above the speed limit, at night and during Darkness, and low-HP targets no longer flicker out of vision (including in Wind Walk).
- Queen of Pain and Dark Seer: casting Sonic Wave or Wall of Replica at the map edge no longer crashes Warcraft III.
- Axe and Razor: Berserker's Call and Eye of the Storm (with and without Aghanim) no longer target invulnerable units.
- Bounty Hunter: reapplying Maim refreshes its duration.
- Dark Seer: Ion Shell keeps the damage of the level used at cast time.
- Dazzle: overlapping Weaves stack properly and each application removes only its own armor.
- Death Prophet: Exorcism no longer loses spirits on long teleports.
- Dragon Knight and Winter Wyvern: using Manta Style during transformation preserves the form.
- Drow Ranger: Trueshot Aura uses the highest valid allied source and updates properly when a unit changes owner.
- Earth Spirit: Petrify blocked by Linken's Sphere leaves no stone, and acquiring Aghanim during Rolling Boulder grants Petrify.
- Enigma: Black Hole properly ends channeling and its granted vision.
- Jakiro: Macropyre fixes tick count and cast-time dummy so overlapping casts do not interfere.
- Juggernaut and hero visuals: Omnislash, Eye of Skadi and reflected Snowball restore each hero's original vertex tint.
- Luna: Moon Glaives works with Monkey King Bar, stops stacking stray slow effects, and identifies bounce packets cleanly so primary-target switches and evasion rolls work properly.
- Lycan: Shapeshift ends its speed lock when returning to human form.
- Medusa: Split Shot works with Monkey King Bar.
- Oracle: reapplying Fate's Edict replaces the previous one without ending protection early; Fortune's End dispels only the target hit.
- Rubick: stolen Flaming Lasso lasts 3/3.5/4s and uses the correct level with or without Aghanim.
- Shadow Fiend: fixed Requiem angular spacing (`360.0 / lines`) eliminating the 24-degree dead gap, and fixed a memory leak when dying without Requiem learned.
- Skywrath Mage: fixed removing and reapplying Ancient Seal across Time Lapse, Manta Style and dispels.
- Slardar: one Bash no longer deals repeated damage at high attack speed.
- Slark: resumes attacking cleanly after Shadow Dance and properly protects against Rocket Barrage and Zeus's reveal.
- Spectre and Centaur: Spectral Dagger and Stampede properly allow crossing cliffs.
- Spectre and Nyx Assassin: Dispersion and Spiked Carapace reduce incoming hits before application and protect against lethal hits.
- Spirit Breaker: Charge of Darkness blocked by Linken's Sphere properly starts its 12s cooldown.
- Storm Spirit: Ball Lightning cast on himself or at very short range no longer overshoots the target.
- Sven: God's Strength with Aghanim keeps Sven's own bonus on repeated casts.
- Treant Protector: fixed Eyes in the Forest detection by Gem and Sentry and removal when the tree is cut.
- Troll Warlord: switching to ranged updates attack range immediately without needing to stop first.
- Ursa: Enrage applies its bonus damage properly at high HP, and fixed the 0.31s Fury Swipes target-switch bleed window.
- Weaver: Time Lapse removes Sticky Napalm charges.
- Wraith King (Leoric): ranged Vampiric Aura no longer heals when attacking illusions (matching melee lifesteal).
- Blink Dagger and limited Blinks: queued Blinks (such as during Pounce) can no longer land past their maximum range.
- Phase Boots: no longer suppresses Slardar and Faceless Void Bash.
- Wind Walk: backstab bonus damage no longer crits.
- Monkey King Bar and Sange & Yasha: work properly together with critical strikes (including Jinada), and MKB true-strike handles concurrent high-AS swings cleanly.
- Linken's Sphere: no longer recharges after selling or dropping the last sphere.
- BKB: keeps spell immunity during Manta Style and Troll/Dragon Knight transformations without granting immunity to illusions.
- Manta Style: no longer prints a chat message on every use.
- Shiva's Guard: optimized blast hits and slows every enemy in range, including invisible units.
- Items and orders: activating items (such as Mjollnir) while auto-attacking no longer pulls your hero back to an old move point; selling a Scepter only removes the Aghanim upgrade when it was the last Scepter.
- Courier: death is announced once instead of twice; fixed combining items with a full inventory and delivering a Bottle with a rune.
- Hold Position: no longer lets heroes walk off to chase targets.
- Buyback: a failed resurrection refunds the gold and does not trigger cooldown.
- Leavers and modes: a kicked player's gold is split once (and kept if no teammate remains), and Single Draft (`-sdso`) hero selection works past 3 minutes.
- Multi-target spells and long matches: fixed an issue that could interrupt spell effects with many simultaneous targets, and fixed timer, temporary-unit and handle leaks.
- Tooltips: audited and fixed 240+ inaccurate 6.83d hero ability tooltips to match actual values, and removed outdated orb-stacking warnings.

## Balance

### Heroes
- Batrider: Flaming Lasso cast range 100 -> 175.
- Bloodseeker: Blood Rite damage magical -> pure, delay 3s -> 2.6s.
- Brewmaster: Primal Split duration 15/17/19s -> 17/19/21s.
- Bristleback: tower and fountain damage count toward Bristleback reduction and Quill Spray triggers.
- Broodmother: Insatiable Hunger adds a 20% chance to bash for 1.0s (pierces BKB, 2.0s cooldown; does not stack with Basher/Abyssal while active).
- Clockwerk: Rocket Flare speed 1200 -> 1760.
- Doom: `-skills on/off` controls whether Devour captures neutral abilities.
- Earth Spirit: Stone Remnant replenish 30s -> 19.5s.
- Enigma: Black Hole cooldown 200/190/180s -> 150s.
- Invoker: Intelligence gain per level 2.5 -> 4.0.
- Jakiro: attack range 400 -> 500, cast point 0.65s -> 0.25s, Ice Path range 1100 -> 1300.
- Juggernaut: Healing Ward follows the hero automatically when summoned.
- Kunkka: can equip Quelling Blade.
- Legion Commander: Press the Attack can target spell-immune allies, including herself under BKB.
- Lifestealer: Open Wounds cast range 200/300/400/500 -> 300/400/500/600.
- Lion: Hex applies Break for its duration.
- Morphling: Replicate illusion damage dealt 50% -> 80% (damage taken unchanged at 100%).
- Oracle: False Promise cooldown 20s -> 30s.
- Pit Lord:
  - Firestorm: deals 33% damage to structures.
  - Atrophy Aura: bonus damage duration 30/35/40/45s -> 105s.
  - Pit of Malice: reveals 800 AoE and roots units if spell immunity ends inside.
- Pugna: Life Drain can now be channeled on allied heroes to transfer life (with and without Aghanim's Scepter).
- Sand King:
  - Epicenter: channel 2.0s -> 1.2s, pulse damage 110 -> 130, and 0.01s ministun per pulse (blocked by BKB).
  - Caustic Finale: explodes on 8s expiry for half damage and 25% slow for 3s.
- Shadow Shaman: Hex applies Break for its duration.
- Slark: Shadow Dance passive regen 3/5/7% -> 3/4/5%.
- Sniper: Assassinate cooldown 20/15/10s -> 30/25/20s.
- Tauren Chieftain:
  - Echo Stomp: damage 80/90/100/110 -> 80/100/120/140 per type, grace sleep 0.65s -> 1.5s, cooldown 15s -> 14/13/12/11s, channel 1.4s -> 1.2s, radius 500/475 -> 525.
  - Ancestral Spirit: bonus damage 3/6/9/12 -> 6/9/12/15 per creep and 10/20/30/40 -> 12/24/36/48 per hero, mana 110 -> 80/90/100/110, duration 9s -> 12s.
  - Natural Order: aura radius 300 -> 325.
  - Earth Splitter: max HP damage 35% -> 30/40/50%, slow duration 3/4/5s -> 4/5/6s.
- Techies: Land Mines limit 20 -> unlimited, trigger radius 200 -> 225, arm delay 0.5s, hits ground couriers.
- Terrorblade: Reflection range 275 -> 600 (single target).
- Tidehunter: Kraken Shell damage block 10/20/30/40 -> 12/24/36/48.
- Ursa: Fury Swipes 500-damage cap removed globally.
- Venomancer: Plague Ward bounty 14-17 -> 14-17/18-21/22-25/26-30 gold.
- Wisp: Overcharge HP/mana drain 4.5%/s -> 2.5%/s; Tether MS 17% -> 14/15/16/17% and heal transfer 1.5x -> 1.25/1.35/1.40/1.50x.

### Gameplay and economy
- Observer Ward: sold individually (150g for 2 -> 75g each), replenish 180s (2 per 6 min), max stock 4, duration 7 min; enemy kill grants 50 + 1.5/min gold (capped at 100g) and 100 XP.
- Sentry Ward: sold individually (200g for 2 -> 80g each), unlimited stock, duration 4 min; enemy kill grants 25g and 0 XP.
- Ward credit: summons and illusions credit enemy ward gold to the owning player and XP to the real hero; ally denies and natural expirations grant 0g and 0 XP.
- Dust of Appearance: sold individually (180g for 2 -> 80g each).
- Towers: HP increased to 1550 / 2050 / 2050 / 2100 (T1-T4); normal hero respawn time reduced by 5%.
- Courier: every enemy courier death grants gold to all enemy players and 349 XP to the killer; ground couriers cannot pick up Aegis.
- Catapults: magic immunity replaced by 80% magic resistance (can be targeted by spells, Midas and Devour).
- Jungle golems: magic immunity removed.
- Mega creeps: reduced bonus gained after destroying all three lanes of barracks.
- Repick: fee 100/150/400g -> 50g in every mode that allows `-repick`.
- Neutrals and Ancients: spawn blocking areas adjusted.

## Items

- Arcane Boots: mana restore radius 600 -> 900.
- Battle Fury: damage 65 -> 55, cleave 35% -> 60% (non-stacking); recipe includes Quelling Blade.
- Blade Mail: reflects 100% pre-reduction damage in its original damage type; does not reflect to spell-immune attackers.
- Bracer: +6% magic resistance (inherited by Drum of Endurance).
- Buckler and Mekansm: radius 750 -> 900.
- Butterfly: evasion can be toggled on/off.
- Crimson Guard: active radius 750 -> 1200.
- Desolator: recipe cost 900g -> 700g (total 4100g -> 3900g).
- Energy Booster: cost 1000g -> 900g.
- Ghost Scepter: cost 1600g -> 1500g.
- Helm of the Dominator: dominated creep bonus HP 500 -> 250; dominating restores full HP.
- Null Talisman: +3% spell damage (inherited by Dagon 1-5).
- Pipe of Insight: added a non-stacking +10% magic resistance aura in 925 AoE.
- Quelling Blade: destroys enemy Observer and Sentry Wards in one use (cannot target allied wards).
- Radiance: burn aura applies a 15% non-stacking miss chance.
- Ring of Health: cost 875g -> 850g.
- Scythe of Vyse (Guinsoo): Hex applies Break for its duration.
- Sellable items: Bloodstone, Diffusal Blade, BKB and Drum of Endurance can now be sold; full-price sellback within 10s; shop sell range 150 -> 850.
- Stout Shield: cost 250g -> 200g.
- Vanguard: total cost 2225g -> 2150g.
- Vladmir's Offering: lifesteal works on ranged attacks.
- Void Stone: cost 875g -> 850g.
- Wraith Band: +6 attack speed (inherited by Ring of Aquila).

## New items

- Black Market NPC: added to both bases with new items.
- Aghanim Upgrader (3000g): combines with Aghanim's Scepter so consuming it keeps the upgrade, +10 all attributes and +200 HP permanently while freeing the slot; later purchases grant +10 all attributes immediately at +1000g per step (4000, 5000...).
- Octarine Core (6000g): +25 INT, +450 HP, +400 mana, +4 HP/s, +100% mana regen; -25% ability and item cooldowns, spell lifesteal (25% heroes / 5% creeps), and 0.0s spell cast point (requires MobaZ Helper / NAT1; NAT0 keeps original cast point).
- Spirit Vessel (2940g): Urn of Shadows + Vitality Booster + recipe; +2 all stats, +250 HP, +2 armor, +75% mana regen, +6% MS (stacks with boots); heals allies 400 HP over 8s, or deals 25 + 4% current HP/s for 8s to enemies with -60% healing and lifesteal reduction (basic dispellable).
- Silver Edge: invisibility attack applies Break and -40% outgoing damage for 6s.
- Lotus Orb: basic dispel and reflects targeted spells while active.
- Echo Sabre: melee double-attack with slow, 5s cooldown.
- Dragon Lance: +140 attack range for ranged heroes.
- Hurricane Pike: pushes target and user apart and grants 4 attacks up to 900 range.
- Glimmer Cape: temporary invisibility and magic resistance, castable on allies.
- Guardian Greaves: active heals 250 HP and 160 mana in 900 AoE, dispels the user, and provides a defensive aura.
- Solar Crest: armor and evasion; active buffs an ally or debuffs an enemy.
- Moon Shard: +120 AS equipped or +60 AS permanently when consumed.
- Boots of Travel 2: can teleport directly to allied heroes.
- Ohmic Boots (4625g): Tranquil Boots + Hood of Defiance + recipe; +60 MS and absorbs up to 200 damage from a spell dealing over 70 damage (18s cooldown).
- Enchanted Mango: +1 HP/s; consume to restore 150 mana to self or an ally.
- Combo Wards: Observer and Sentry Wards share one inventory slot (double-click to switch) and merge even with a full inventory.

## Aghanim's Scepter upgrades

- Alchemist: can permanently apply Aghanim's Scepter to an allied hero.
- Anti-Mage: Blink gains +300 range and leaves a 2s illusion at the origin (35% damage dealt, 225% taken); Mana Void multiplier 0.6/0.85/1.1 -> 0.8/1.1/1.4 per missing mana point.
- Arc Warden: Tempest Double duration 20s -> 30s.
- Batrider: Flaming Lasso duration 3/3.5/4s -> 4/5/6s, per-update displacement tolerance 400 -> 1400, allows attacks, and deals 75/100/125 magic DPS.
- Bloodseeker: Rupture adds 150/250/350 initial damage and duration 12s -> 15s.
- Bounty Hunter: Shuriken Toss applies Jinada's bonus physical damage and 3s 25% slow.
- Bristleback: rear damage reduction +8% and side reduction +4%.
- Broodmother: Spin Web max webs 2/4/6/8 -> 6/8/10/12, max charges 1/2/3/4 -> 3/4/5/6, charge replenish 40s -> 25s.
- Centaur Warchief: Stampede reduces incoming damage by 40%.
- Chaos Knight: Reality Rift cast range 550/600/650/700 -> 850/900/950/1000.
- Clinkz: Death Pact can consume eligible Ancient creeps (Roshan excluded).
- Death Prophet: Witchcraft can refresh eligible spells (25%) and ultimates (15%) with progressive probability.
- Disruptor: Static Storm max DPS 200/250/300 -> 280/350/420, duration 5s -> 7s, and mutes items.
- Dragon Knight: Elder Dragon Form advances one tier (Green/Red/Blue -> Red/Blue/Bronze); Bronze Dragon adds 150/225/300 splash radii, 30 primary-target poison DPS, and +15% magic resistance.
- Drow Ranger: enemy proximity no longer disables Marksmanship (Break still disables it).
- Ember Spirit: Fire Remnant max charges 3 -> 5 and travel speed 2.5x -> 3.5x movement speed.
- Invoker: +1 effective level to Quas, Wex and Exort on invoked spells (up to level 8) and 360-degree Deafening Blast.
- Jakiro: Macropyre duration 7s -> 30s and radius 225 -> 280 (125/175/225 DPS).
- Kunkka: Ghost Ship arrival 3s -> 2s, damage 400/500/600 -> 460/575/690, with shark impact visuals.
- Legion Commander: Duel continues until a participant dies regardless of distance; Duel silence pierces BKB.
- Lifestealer: Infest can enter and Take Control of Ancient creeps (Roshan excluded).
- Lone Druid: Spirit Bear can attack at any distance and survives Lone Druid's death.
- Luna: Eclipse beams 5/8/11 -> 6/12/18, cast range 500 -> 1500, can target ground or allied heroes, cooldown 160/150/140s -> 140s.
- Lycan: Wolves gain +40% base damage, +300 max HP, +3 armor, and -2 armor per bite (15s, stacks up to -4 by day); at night wolves also gain +50% multiplicative magic resistance and bites stack up to -8 armor.
- Magnus: Reverse Polarity releases 3 Shockwaves forward (125/150/175 damage each).
- Medusa: Split Shot hits +1 target (3/4/5/6), 100% primary damage, secondary damage 80% -> 90% (extended by Dragon Lance and Hurricane Pike).
- Mirana: Sacred Arrow range 3000 -> 4000 and removes distance caps on stun and bonus damage (up to ~12.5s stun and 670 raw damage at max range).
- Morphling: Replicate can copy Morphling and allied heroes, duration 30/45/60s -> 90s, cooldown 80s -> 120s, and Morph Replicate swaps places keeping the replica alive (30s swap cooldown).
- Naga Siren: Song of the Siren heals nearby allies for 6% of max HP per second.
- Nature's Prophet: enemies hit by Wrath of Nature spawn Treants if they die within 4s (heroes spawn a Greater Treant).
- Nyx Assassin: Spiked Carapace reflection 100% -> 200%, permanent +6 HP/s regeneration, and +15% magic resistance.
- Oracle: Fate's Edict no longer disarms allied targets.
- Phantom Assassin: Stifling Dagger adds a full physical attack (crits, lifesteal, cleave and attack modifiers) on top of base Dagger damage.
- Phantom Lancer: Juxtapose hero chance 40/45/50% -> 45/50/55%, illusion chance 8% -> 10%, illusion limit 6/8/10 -> 20.
- Pit Lord: Atrophy Aura returns 25% of damage Pit Lord takes to enemies within 1000 range (full within 300).
- Riki: Smoke Screen area +10% and duration 6s -> 8s; enemy hero kills credited to Riki restore 1 Blink Strike charge.
- Rubick: Spell Steal grants the Aghanim version of stolen spells according to Rubick's own Aghanim (including Reality Rift, Gush, Blink, Death Pact, Sprint, Infest and Time Lapse).
- Shadow Demon: Demonic Purge gains 3 charges (40s replenish) and applies Break for 5 seconds.
- Shadow Fiend: Necromastery max souls 15/22/29/36 -> 35/42/49/56 (up to 28 Requiem lines).
- Slardar: Sprint removes the +15% incoming damage penalty and cooldown 23s -> 16s; Bash chance 10/15/20/25% -> 15/20/25/30% and physical damage 60/80/100/120 -> 90/120/150/180.
- Slark: Pounce gains 2 charges at 700 range with sequential 20/16/12/8s charge recovery.
- Sniper: Assassinate range +500, cast time 1.7/1.65/1.5s -> 1.5s, and hits enemies in a 350 AoE.
- Spectre: Dispersion reflection and reduction 10/14/18/22% -> 14/18/22/26%.
- Storm Spirit: Ball Lightning activation cost 15 + 7% -> 15 + 5% max mana and travel cost 12 + 0.7% -> 10 + 0.6% max mana per 100 distance.
- Tauren Chieftain: Earth Splitter slow and disarm duration 4/5/6s -> 5/6/7s.
- Templar Assassin: Psionic Traps charge immediately to 50% MS slow and add a 20% AS slow.
- Terrorblade: Reflection affects enemies in a 750 AoE around the target.
- Tidehunter: Gush becomes a 1200-range ground-targeted AoE wave with a 12s cooldown.
- Tinker: Laser bounces within 550 range to up to 2 extra enemy heroes; Heat-Seeking Missile fires 2 -> 4 missiles.
- Tiny: War Club cleave also hits flying units.
- Treant Protector: grants Eyes in the Forest (enchanted trees give vision and propagate Overgrowth with damage).
- Troll Warlord: Fervor max stacks 4 -> 16 (works on Roshan and structures).
- Tuskarr: grants Walrus Kick (200 magic damage, 900 knockback, 40% slow for 5s, 12s cooldown).
- Undying: Decay steals 4 -> 10 Strength per hero and Flesh Golem amplifies damage up to 30/35/40% with 10% hero / 3% non-hero death heal.
- Ursa: Enrage uses 5/6/7% of max HP instead of current HP and Fury Swipes damage per stack increases by 50% (15/20/25/30 -> 22.5/30/37.5/45).
- Viper: Viper Strike DPS 60/100/145 -> 80/120/160 and applies Break for its duration.
- Weaver: Time Lapse can target allied heroes within 1000 range.
- Winter Wyvern: Winter's Curse radius 350 -> 400 and duration 2.5/2.75/3s -> 3.5/3.75/4s.
- Wisp: Relocate cooldown 90/75/60s -> 30s.
- Wraith King (Leoric): Mortal Strike gains +1 effective level (1.5/2.0/2.5/3.0x -> 2.0/2.5/3.0/4.0x crit) and Vampiric Aura lifesteal 15/20/25/30% -> 20/25/30/35% for allies (25/30/35/40% for Leoric).

## Features and quality of life

- Quick Disassembly: double right-click compatible items off cooldown to split into components.
- Inventory and cooldowns: items on cooldown can be moved and dropped, and long cooldowns no longer delay shorter ones.
- Reconnect (MobazHelper.dll): 300s automatic reconnect window without lag screen when both host and player use MobaZ.
- Ping Wheel (MobazHelper.dll): 4 directional pings (Danger, On My Way, Back, Missing), 12 languages (`-pwlang`), volume (`-pwvol 0-100`), toggle (`-pw`).
- Per-player chat mute: `-mute N`, `-unmute N`, `-muteall`, `-unmuteall` mute All and Team chat without muting game audio.
- Game modes: added `-fastneutrals` (`-fn`), `-unlimitedlevel` (`-ul`) and `-fastfinish` (`-ff`).
- Custom announcer combos and kill audio: queued kill-audio cadence (First Blood, Streak, Multikill / Ownage, UT2004-style Multikill Bonus and Beyond Godlike / Skaarj / Ludicrous Kill combos, Shutdown, Denied, and Full HP Delete / `OBLITERATED!` when killed from 100% HP) playing in order without overlap; pregame countdown; end-of-game victory/defeat announcements removed; `-acoff` mutes all optional MobaZ voice extras locally without affecting gameplay.
- Hero, skillshot and clutch sounds/callouts: Sniper 3D distance-attenuated AWP shot on Assassinate launches (including Rubick Spell Steal) and `Headshot` on Assassinate kills, Pudge `Get over here!` on max-range level 4 Meat Hook catches, Mirana and Clockwerk `Nice catch!` on long-range Sacred Arrow and Hookshot hits, Buyback audio cue, and clutch save callouts (`NICE TRY!`, `DAMAGE? WHAT DAMAGE?`, `NOT YET!`, `NOPE!`, `RIGHT BACK AT YOU!`) for Shallow Grave, Backtrack, Borrowed Time, Linken's Sphere and Lotus Orb on ultimates.
- Gore and visual feedback: red pre-mitigation crit numbers, restrained blood/impact effects on heavy crits and kills (80%/90% HP extreme impacts, Dagger/Culling Blade/Aghanim Dismember finishers), and visual/audio cues on permanent Aghanim Upgrader and Moon Shard consumption.
- Commands and UX: fractional `-cam` (such as `-cam 3.5`, also for observers/referees), `-es`/`-ds` auto-selection of summons/wards/illusions, ESC or `-fc` clear text, `!ping`/`!pingall`, `-recreate` anywhere on the map (60s wait), observer minimap color cycling, borderless window support, and full HD mipmaps on loading screen and icons.
