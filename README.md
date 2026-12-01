# DotA v6.83d MobaZ v1.8

Map release for Warcraft III: The Frozen Throne 1.26a.

- Download: [dota683d_mobaz_v1_8.w3x](https://github.com/yuri12344/mobaz-releases/releases/download/mobaz-v1.8/dota683d_mobaz_v1_8.w3x) (8,179,791 bytes)
- SHA-256: `543de261f0e9048b7dbe33ebb71070344021291da6cd154873e3f10cf34047fb`
- Previous releases: [Releases](https://github.com/yuri12344/mobaz-releases/releases)

## Heroes

- Batrider: Flaming Lasso cast range 100 -> 175.
- Bloodseeker: Blood Rite damage type magical -> pure, delay 3s -> 2.6s. Rupture adds a visible bleeding effect on the target and blocks Blink Dagger. Bloodrage shows bonus damage and wraps the target's hands in blood.
- Brewmaster: Primal Split duration 15/17/19s -> 17/19/21s.
- Bristleback: tower and fountain damage now count toward Bristleback reduction and Quill Spray triggers.
- Broodmother: Spin Web regeneration 0 -> 2/4/6/8 HP/s inside a web (overlapping webs do not stack). Insatiable Hunger adds a 20% PRD chance to bash for 1.0s (pierces BKB, 2.0s internal cooldown, 0 bonus damage, disabled by Break, does not stack with Skull Basher or Abyssal Blade passive).
- Clockwerk: Rocket Flare missile speed 1200 -> 1760.
- Disruptor: Static Storm damage area 475 and silence area 450 -> 500. Kinetic Field holds units moving above 650 MS (blinks, spell-immune units and Meat Hook still cross it).
- Doom: `-skills on/off` controls whether Devour captures neutral abilities.
- Earth Spirit: Stone Remnant replenish time 30s -> 19.5s.
- Earthshaker: Echo Slam initial damage 160/210/270 -> 200/265/340 (echo damage unchanged).
- Enigma: Black Hole cooldown 200/190/180s -> 150s.
- Invoker: Intelligence gain per level 2.5 -> 4.0.
- Jakiro: attack range 400 -> 500, cast point 0.65s -> 0.25s, Ice Path range 1100 -> 1300.
- Juggernaut: Healing Ward follows the hero automatically when summoned.
- Kunkka: can equip Quelling Blade.
- Legion Commander: Press the Attack can target spell-immune allies, including herself under BKB.
- Lifestealer: Open Wounds cast range 200/300/400/500 -> 300/400/500/600.
- Lion: Hex applies Break for the duration of the transformation.
- Morphling: Replicate illusion damage dealt 50% -> 80% (damage taken unchanged at 100%).
- Night Stalker: Darkness reduces enemy vision on every unit except couriers (800 -> 672, higher vision -> ~700-780, restored when night ends).
- Omniknight: Purification deals pure damage (still blocked by magic immunity).
- Oracle: False Promise cooldown 20s -> 30s; healing accumulation and net-offset damage settlement modernized.
- Pit Lord: Firestorm deals 33% damage to enemy structures. Atrophy Aura bonus damage duration 30/35/40/45s -> 105s. Dark Rift delay 5/4/3s -> 6/5/4s. Pit of Malice corpses 0 -> 5, reveals 800 AoE, and roots units if their spell immunity ends inside the pit.
- Pudge: Meat Hook deals pure damage and range increases 900/1000/1100/1200 -> 1000/1100/1200/1300.
- Pugna: Decrepify slow on enemies 25% -> 50% (allies stay at 25%). Life Drain can now be channeled on allied heroes to transfer life (with and without Aghanim's Scepter).
- Riki: Permanent Invisibility regeneration 4/4/4/4 -> 4/5/6/7 HP/s.
- Sand King: Epicenter channel time 2.0s -> 1.2s, pulse damage 110 -> 130 (total 780/1040/1300; Aghanim 1040/1300/1560), and each pulse applies a 0.01s ministun (does not pierce BKB). Caustic Finale also explodes on 8s expiry for half damage and a 25% slow for 3s.
- Shadow Shaman: Hex applies Break for the duration of the transformation.
- Slark: Shadow Dance passive regeneration 3/5/7% -> 3/4/5%.
- Sniper: Assassinate cooldown 20/15/10s -> 30/25/20s; added directional 3D AWP firing sound on launch.
- Tauren Chieftain: Echo Stomp damage 80/90/100/110 -> 80/100/120/140 physical and magical (160/180/200/220 -> 160/200/240/280 combined), uninterruptible sleep 0.65s -> 1.5s, cooldown 15s -> 14/13/12/11s, channel 1.4s -> 1.2s, damage/sleep radius 500/475 -> 525. Ancestral Spirit bonus damage 3/6/9/12 -> 6/9/12/15 per creep and 10/20/30/40 -> 12/24/36/48 per hero, mana 110 -> 80/90/100/110, bonus duration 9s -> 12s. Natural Order aura radius 300 -> 325. Earth Splitter max HP damage 35% -> 30/40/50% (half physical, half magical) and slow duration 3/4/5s -> 4/5/6s.
- Techies: Land Mines limit 20 -> unlimited, trigger radius 200 -> 225, arm delay 0.5s, hits ground couriers.
- Templar Assassin: Psi Blades spill length fixed to 590/630/670/710.
- Terrorblade: Reflection range 275 -> 600 (single target). Sunder minimum enemy HP fixed at 20% at all levels.
- Tidehunter: Kraken Shell damage block 10/20/30/40 -> 12/24/36/48.
- Timbersaw: Whirling Death deals pure damage when cutting trees (still blocked by magic immunity).
- Undying: Soul Rip max units counted 11/13/15/17 -> 10/12/14/16.
- Ursa: Fury Swipes 500-damage cap removed globally.
- Venomancer: Plague Ward bounty 14-17 at all levels -> 14-17/18-21/22-25/26-30 gold.
- Wisp: Overcharge HP and mana drain 4.5%/s -> 2.5%/s; Tether bonus MS 17% -> 14/15/16/17% and heal transfer 1.5x -> 1.25/1.35/1.40/1.50x.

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
- Morphling: Replicate can copy Morphling himself and allied heroes, duration 30/45/60s -> 90s, creation cooldown 80s -> 120s (reset by Refresher Orb, not reset by selling/dropping Scepter or early replica death), and Morph Replicate swaps places keeping the replica alive (30s swap cooldown).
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

## New items

- Black Market NPC: added to both bases.
- Aghanim Upgrader (3000g): combines with Aghanim's Scepter so consuming it keeps the upgrade, +10 all attributes and +200 HP permanently while freeing the slot; later purchases grant +10 all attributes immediately at +1000g per step (4000, 5000...).
- Boots of Travel 2: can teleport directly to allied heroes.
- Dragon Lance: +140 attack range for ranged heroes.
- Echo Sabre: melee double-attack with slow, 5s cooldown.
- Enchanted Mango: +1 HP/s; consume to restore 150 mana to self or an ally.
- Glimmer Cape: temporary invisibility and magic resistance, castable on allies.
- Guardian Greaves: active heals 250 HP and 160 mana in 900 AoE, dispels the user, and provides a defensive aura.
- Hurricane Pike: pushes target and user apart and grants 4 attacks up to 900 range.
- Lotus Orb: dispels the target and reflects targeted spells while active.
- Moon Shard: +120 AS equipped or +60 AS permanently when consumed.
- Octarine Core (6000g): +25 INT, +450 HP, +400 mana, +4 HP/s, +100% mana regen; -25% ability and item cooldowns, spell lifesteal (25% heroes / 5% creeps), and 0.0s spell cast point (requires MobaZ Helper / NAT1; NAT0 keeps original cast point).
- Ohmic Boots (4625g): Tranquil Boots + Hood of Defiance + recipe; +60 MS and absorbs up to 200 damage from a spell dealing over 70 damage (18s cooldown).
- Silver Edge: invisibility attack applies Break and -40% outgoing damage for 6s.
- Solar Crest: armor and evasion; active buffs an ally or debuffs an enemy.
- Spirit Vessel (2940g): Urn of Shadows + Vitality Booster + recipe; +2 all stats, +250 HP, +2 armor, +75% mana regen, +6% MS (stacks with boots); heals allies 400 HP over 8s, or deals 25 + 4% current HP/s for 8s to enemies with -60% healing and lifesteal reduction (basic dispellable).

## Item changes

- Arcane Boots: mana restore radius 600 -> 900.
- Battle Fury: damage 65 -> 55, cleave 35% -> 60% (does not stack across multiple copies); recipe includes Quelling Blade.
- Blade Mail: reflects 100% of incoming damage before reductions in its original damage type; does not reflect to spell-immune attackers.
- Bracer: +6% magic resistance (inherited by Drum of Endurance).
- Buckler and Mekansm: armor and heal radius 750 -> 900.
- Butterfly: evasion can be toggled on and off.
- Combo Wards: Observer and Sentry Wards share one inventory slot (double-click to switch) and merge cleanly even with a full inventory.
- Crimson Guard: active radius 750 -> 1200; switches melee/ranged block automatically on morph.
- Desolator: recipe cost 900g -> 700g (total 4100g -> 3900g).
- Energy Booster: cost 1000g -> 900g.
- Ghost Scepter: cost 1600g -> 1500g.
- Helm of the Dominator: dominated creep bonus HP 500 -> 250; dominating restores full HP.
- Null Talisman: +3% spell damage (inherited by Dagon 1-5).
- Pipe of Insight: added a non-stacking +10% multiplicative magic resistance aura in 925 AoE (30% individual MR, +9 HP/s, +4 HP/s aura and 400 Barrier unchanged).
- Quelling Blade: destroys enemy Observer and Sentry Wards in one use (cannot target allied wards).
- Radiance: burn aura applies a 15% non-stacking miss chance.
- Ring of Health: cost 875g -> 850g.
- Scythe of Vyse (Guinsoo): Hex applies Break for its duration.
- Sellable items: Bloodstone, Diffusal Blade, BKB and Drum of Endurance can now be sold; full-price sellback within 10s; shop sell range 150 -> 850.
- Stout Shield: cost 250g -> 200g.
- Vanguard: total cost 2225g -> 2150g.
- Vladmir's Offering: lifesteal also works on ranged attacks.
- Void Stone: cost 875g -> 850g.
- Wraith Band: +6 attack speed (inherited by Ring of Aquila).
- Disassemble: double right-click compatible items off cooldown to split into components.

## Gameplay and economy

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

## Quality of life and commands

- Reconnect (MobazHelper.dll): 300s automatic reconnect window without lag screen when both host and player use MobaZ.
- Ping Wheel (MobazHelper.dll): 4 directional pings (Danger, On My Way, Back, Missing), 12 languages (`-pwlang`), volume (`-pwvol 0-100`), toggle (`-pw`).
- Chat mute: `-mute N`, `-unmute N`, `-muteall`, `-unmuteall` mute All and Team chat per player without muting game audio.
- Game modes: added `-fastneutrals` (`-fn`), `-unlimitedlevel` (`-ul`) and `-fastfinish` (`-ff`).
- Camera: `-cam` accepts fractional values (such as `-cam 3.5`) without darkening the view, also available to observers and referees.
- Controls and UI: `-es`/`-ds` toggles auto-selection of summons, wards and illusions; ESC or `-fc` clears screen text; `-acoff` mutes extra announcer voices; `!ping` and `!pingall` show player latency; `-recreate` and `-unstuck` wait 60s (`-recreate` works anywhere on the map).
- Visuals and audio: borderless window support, full HD mipmaps on loading screen and icons, red pre-mitigation critical strike numbers, organized kill announcer cadence, and restrained gore/extreme impact effects.

## Classic 6.83d bug fixes

- Fixed Sentinel mega creep waves getting stuck in base.
- Fixed Sonic Wave and Wall of Replica crashes at the map edge.
- Audited and fixed 240+ inaccurate 6.83d hero ability tooltips.
- Fixed Phase Boots suppressing Slardar and Faceless Void Bash.
- Fixed Monkey King Bar and Sange & Yasha not working together with critical strikes.
- Fixed Bloodstone and other charged items paying double gold when sold.
- Fixed Linken's Sphere recharging after selling or dropping the last copy.
- Fixed Hold Position letting heroes walk off to chase targets.
- Fixed buyback losing gold or triggering cooldown on failed resurrection.
- Fixed Spectre Spectral Dagger and Centaur Stampede cliff pathing.
- Fixed Exorcism losing spirits on long-distance teleports and Shapeshift leaving speed lock after ending.
- Fixed BKB losing immunity during Manta or Troll/Dragon Knight transformations.
- Fixed basic dispels removing positive buffs, skills or auras.
- Fixed items on cooldown being immovable in inventory, and long cooldowns delaying shorter ones.
- Fixed timer and handle leaks in long matches.
