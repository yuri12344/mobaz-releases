# DotA v6.83d MobaZ v1.8

Map release for Warcraft III: The Frozen Throne **1.26a**.

- **[⬇ Download MobaZ 1.8 (`dota683d_mobaz_v1_8.w3x`)](https://github.com/yuri12344/mobaz-releases/releases/download/mobaz-v1.8/dota683d_mobaz_v1_8.w3x)** — `8,179,791 bytes`
- **SHA-256:** `543de261f0e9048b7dbe33ebb71070344021291da6cd154873e3f10cf34047fb`
- **[Previous Versions](https://github.com/yuri12344/mobaz-releases/releases)**

---

## Complete Feature & Balance Snapshot (DotA 6.83d / MobaZ 1.2 → 1.8)

### New Items (Black Market & Shops)
- **Black Market NPC** added to both bases.
- **Octarine Core (`6000g`):** +25 INT, +450 HP, +400 Mana, +4 HP/s, +100% mana regen; **-25% cooldown reduction** on abilities and items, **spell lifesteal** (25% heroes / 5% creeps), and **0.0s spell cast point** *(requires MobaZ Helper; backswing, channeling and intrinsic delays preserved)*.
- **Spirit Vessel (`2940g`):** Urn of Shadows + Vitality Booster + Recipe; +2 All Stats, +250 HP, +2 Armor, +75% mana regen, +6% MS (stacks with boots). Heals allies 400 HP over 8s; on enemies deals `25 + 4%` current HP/s for 8s and applies **-60% healing & lifesteal reduction** (basic dispellable).
- **Silver Edge:** invisibility attack applies **Break** and **-40% outgoing damage** for 6s.
- **Lotus Orb:** basic dispel + reflects targeted spells for its duration.
- **Echo Sabre:** melee double-attack with slow (5s CD).
- **Dragon Lance & Hurricane Pike:** +140 attack range for ranged heroes; Hurricane Pike pushes units and grants 4 attacks up to 900 range.
- **Glimmer Cape:** temporary invisibility and magic resistance (castable on allies).
- **Guardian Greaves:** active heals 250 HP + 160 mana in 900 AoE, dispels user, and provides defensive aura.
- **Solar Crest:** armor & evasion; active buffs an ally or debuffs an enemy.
- **Moon Shard:** +120 AS equipped or +60 AS permanent when consumed.
- **Boots of Travel 2:** teleports directly to allied heroes.
- **Ohmic Boots (`4625g`):** Tranquil Boots + Hood of Defiance + Recipe; +60 MS and absorbs up to 200 damage from a spell >70 damage (18s CD).
- **Enchanted Mango:** +1 HP/s; consume to restore 150 mana to self or an ally.
- **Aghanim Upgrader (`3000g`):** consumes Aghanim's Scepter to keep its upgrade + stats permanently and free the inventory slot; subsequent purchases grant +10 All Stats (+1000g per step: 4000, 5000...).

### Item Rebalance
- **Pipe of Insight:** adds a non-stacking **+10% multiplicative magic resistance aura** in 925 AoE (30% individual MR, +9 HP/s, +4 HP/s aura, 400 Barrier preserved).
- **Radiance:** burn aura applies **15% non-stacking miss chance**.
- **Blade Mail:** reflects **100% pre-reduction damage** preserving the original damage type (does not reflect to spell-immune attackers).
- **Battle Fury:** 55 damage, **60% non-stacking cleave**; recipe uses Quelling Blade (destroys enemy wards in one use).
- **Quelling Blade:** destroys enemy Observer/Sentry wards in one use; can be equipped by Kunkka.
- **Basic Item Bonuses (inherited by upgrades):** Null Talisman `+3%` spell amp (inherited by Dagon 1–5), Wraith Band `+6` AS (inherited by Ring of Aquila), Bracer `+6%` magic resistance (inherited by Drum of Endurance).
- **Scythe of Vyse (Guinsoo):** Hex applies **Break** for its duration.
- **Butterfly:** evasion can be toggled on/off.
- **Vladmir's Offering:** lifesteal works on ranged attacks too.
- **Aura & Active Ranges:** Arcane Boots 900 AoE; Buckler & Mekansm 900 AoE; Crimson Guard 1200 AoE.
- **Economy & Recipes:** Stout Shield `200g`, Ghost Scepter `1500g`, Ring of Health `850g`, Void Stone `850g`, Energy Booster `900g`, Desolator Recipe `700g` (`3900g` total), Vanguard `2150g`. Bloodstone, Diffusal, BKB and Drum can be sold; 10s full-price sellback window; shop sell range `850`.
- **Quick Disassembly:** double right-click compatible items off cooldown to disassemble.
- **Combo Wards:** Observer and Sentry Wards share one slot (double-click to switch) and merge cleanly even with a full inventory.

### Hero Balance
- **Tauren Chieftain:**
  - *Echo Stomp:* `80/100/120/140` physical + `80/100/120/140` magical (`160/200/240/280` combined), `1.5s` uninterruptible sleep grace, `14/13/12/11s` CD, `1.2s` channel, `525` damage & sleep radius.
  - *Ancestral Spirit:* `6/9/12/15` bonus dmg/creep, `12/24/36/48` bonus dmg/hero, `80/90/100/110` mana, `12s` bonus duration.
  - *Natural Order:* `325` aura radius.
  - *Earth Splitter:* `30/40/50%` max HP damage (50/50 phys/mag), `4/5/6s` slow (`5/6/7s` slow + disarm with Aghanim).
- **Broodmother:** *Insatiable Hunger* grants **20% PRD Bash** (`1.0s` BKB-piercing stun, `2.0s` ICD, 0 extra damage, blocked by Break, does not stack with Skull Basher/Abyssal passive).
- **Sand King:** *Epicenter* `1.2s` channel, `130` damage/pulse (`780/1040/1300`; Aghs `1040/1300/1560`), and `0.01s` ministun on every pulse (does not pierce BKB); *Caustic Finale* also explodes on 8s expiry (half damage + 25% slow for 3s).
- **Morphling:** *Replicate* illusions deal **80% damage**.
- **Pugna:** *Life Drain* can be channeled on **allied heroes** to transfer life (with and without Aghanim); *Decrepify* slows enemies by 50%.
- **Ursa:** removed the 500-damage cap on *Fury Swipes* globally.
- **Bloodseeker:** *Blood Rite* deals pure damage with 2.6s delay.
- **Jakiro:** attack range `500`, cast point `0.25s`, *Ice Path* range `1300`.
- **Pudge:** *Meat Hook* deals pure damage and reaches `1000/1100/1200/1300`.
- **Earthshaker:** *Echo Slam* initial damage `200/265/340`.
- **Enigma:** *Black Hole* cooldown `150s` at all levels.
- **Pit Lord:** *Firestorm* deals 33% damage to structures; *Atrophy Aura* duration `105s`; *Pit of Malice* reveals 800 AoE and roots enemies whose spell immunity ends inside.
- **Techies:** *Land Mines* unlimited count, `225` trigger radius, `0.5s` arm time, hits ground couriers.
- **Disruptor:** *Static Storm* `500` AoE; *Kinetic Field* holds >650 MS units.
- **Legion Commander:** *Duel* victory bonus `10/14/18`; *Press the Attack* targets spell-immune allies.
- **Other Hero Adjustments:** Clockwerk *Rocket Flare* speed `1760`; Earth Spirit stone replenish `19.5s`; Invoker INT gain `4.0`; Lion & Shadow Shaman *Hex* applies Break; Oracle *False Promise* `30s` CD; Sniper *Assassinate* `30/25/20s` CD; Terrorblade *Reflection* `600` range; Tidehunter *Kraken Shell* block `12/24/36/48`; Bristleback counts tower/fountain damage; Wisp *Overcharge* drain `2.5%/s` & *Tether* `14/15/16/17%` MS; Batrider *Lasso* `175` range; Brewmaster *Primal Split* `17/19/21s`; Lifestealer *Open Wounds* `300/400/500/600` range; Slark *Shadow Dance* `3/4/5%` regen; Venomancer *Plague Ward* bounty `14-17/18-21/22-25/26-30g`; Juggernaut *Healing Ward* auto-follows hero.

### Aghanim's Scepter Upgrades
- **Alchemist:** can grant permanent Aghanim's Scepter to an allied hero.
- **Anti-Mage:** Blink +300 range + 2s origin illusion; Mana Void `0.8/1.1/1.4x`.
- **Arc Warden:** Tempest Double lasts `30s`.
- **Batrider:** Flaming Lasso `4/5/6s`, 1400 displacement tolerance, allows attacks, `75/100/125` magic DPS.
- **Bloodseeker:** Rupture `150/250/350` initial damage + `15s` duration.
- **Bounty Hunter:** Shuriken Toss applies Jinada damage & slow.
- **Bristleback:** +8% rear / +4% side damage reduction.
- **Broodmother:** Spin Web `6/8/10/12` webs, `3/4/5/6` charges, `25s` recharge.
- **Centaur Warchief:** Stampede `-40%` incoming damage.
- **Chaos Knight:** Reality Rift `850/900/950/1000` range.
- **Clinkz:** Death Pact can consume eligible Ancients (excluding Roshan).
- **Disruptor:** Static Storm `280/350/420` max DPS, `7s` duration, mutes items.
- **Dragon Knight:** Red / Blue / Bronze Dragon (`150/225/300` splash, 30 poison DPS, +15% MR).
- **Drow Ranger:** Marksmanship stays active near enemies (Break still disables).
- **Ember Spirit:** 5 Fire Remnant charges, `3.5x` travel speed.
- **Invoker:** +1 effective level to Quas/Wex/Exort on spells (up to 8) + 360° Deafening Blast.
- **Jakiro:** Macropyre `30s` duration, `280` radius.
- **Kunkka:** Ghost Ship arrives in `2s` (`460/575/690` dmg) with shark visuals.
- **Legion Commander:** Duel continues until death regardless of distance; silence pierces BKB.
- **Lifestealer:** Infest & Take Control on Ancients (excluding Roshan).
- **Lone Druid:** Spirit Bear attacks globally and survives Lone Druid's death.
- **Luna:** Eclipse `6/12/18` beams, `1500` range, ground or ally target, `140s` CD.
- **Lycan:** Wolves +40% dmg, +300 HP, +3 armor, `-2` armor/bite (`-4` day / `-8` night + 50% night MR).
- **Magnus:** Reverse Polarity launches 3 Shockwaves (`125/150/175` dmg each).
- **Medusa:** Split Shot +1 target (`3/4/5/6`), 100% primary / 90% secondary damage.
- **Mirana:** Sacred Arrow `4000` range with uncapped stun/damage (~12.5s / 670 raw).
- **Morphling:** self/ally Replicate, **90s** duration, **120s** creation CD (reset by Refresher Orb), **30s** swap CD keeping replica alive.
- **Naga Siren:** Song heals allies `6%` max HP/s.
- **Nature's Prophet:** Wrath of Nature spawns Treants (Greater Treant on heroes) on kill within 4s.
- **Nyx Assassin:** Spiked Carapace `200%` reflection, `+6` HP/s, `+15%` MR.
- **Oracle:** Fate's Edict does not disarm allies.
- **Phantom Assassin:** Stifling Dagger adds a full physical attack (crits/modifiers/cleave).
- **Phantom Lancer:** Juxtapose `45/50/55%` hero, `10%` illusion, max `20` illusions.
- **Pit Lord:** Atrophy Aura reflects `25%` damage taken in 1000 AoE.
- **Death Prophet:** Witchcraft progressive refresh (`25%` spells / `15%` ultimates).
- **Riki:** Smoke Screen `+10%` AoE / `+2s` duration; hero kill restores 1 Blink Strike charge.
- **Shadow Demon:** Demonic Purge 3 charges (`40s` replenish) + **5s Break**.
- **Shadow Fiend:** Necromastery `35/42/49/56` souls (up to 28 Requiem lines).
- **Slardar:** Sprint `16s` CD with no extra damage taken; Bash `15/20/25/30%` and `90/120/150/180` dmg.
- **Slark:** 2 Pounce charges (`700` range, `20/16/12/8s` recharge).
- **Sniper:** Assassinate `+500` range, `1.5s` cast time, `350` AoE.
- **Spectre:** Dispersion `14/18/22/26%`.
- **Storm Spirit:** Ball Lightning `15 + 5%` init mana, `10 + 0.6%/100` travel mana.
- **Tauren Chieftain:** Earth Splitter `5/6/7s` slow + disarm.
- **Templar Assassin:** Psionic Traps charge instantly (50% MS + 20% AS slow).
- **Terrorblade:** Reflection hits enemies in `750` AoE.
- **Tidehunter:** Gush becomes a `1200`-range AoE wave (`12s` CD).
- **Tinker:** Laser bounces to up to 2 extra enemy heroes (`550` range); Heat-Seeking Missile fires 4 missiles.
- **Treant Protector:** Eyes in the Forest (enchanted trees grant vision & Overgrowth AoE damage).
- **Troll Warlord:** Fervor max stacks `16` (works on Roshan and structures).
- **Tuskarr:** grants *Walrus Kick* (`200` dmg, `900` knockback, 40% slow 5s, `12s` CD).
- **Undying:** Decay steals **10 Strength** + Flesh Golem amplifies up to `30/35/40%` with `10%` hero / `3%` creep death heal.
- **Ursa:** Enrage uses `5/6/7%` max HP + Fury Swipes `+50%` dmg/stack (`22.5/30/37.5/45`).
- **Viper:** Viper Strike `80/120/160` DPS + **Break** for its duration.
- **Weaver:** Time Lapse can target allied heroes (`1000` range).
- **Wisp:** Relocate `30s` CD.
- **Winter Wyvern:** Winter's Curse `400` AoE, `3.5/3.75/4s` duration.
- **Wraith King (Leoric):** Mortal Strike `+1` effective level (`2.0/2.5/3.0/4.0x` crit) + Vampiric Aura `+5%` allies / `+10%` self.

### Gameplay & Economy
- **Wards & Dust (sold individually):**
  - *Observer Ward:* `75g`, `180s` replenish (2 per 6 min), max stock `4`, `7 min` duration; enemy kill grants `50 + 1.5/min` gold (capped at `100g`) and `100` XP.
  - *Sentry Ward:* `80g`, unlimited stock, `4 min` duration; enemy kill grants `25g` and `0` XP.
  - *Dust of Appearance:* `80g` per charge.
  - Summons and illusions properly credit ward gold to the owning player and XP to the real hero; ally denies and natural expirations grant 0g/0 XP.
- **Towers & Respawn:** Tower HP `1550 / 2050 / 2050 / 2100` (T1–T4); normal hero respawn `-5%`.
- **Courier:** every courier death grants gold to enemies and `349` XP to the killer; ground couriers cannot pick up Aegis.
- **Catapults & Jungle Golems:** Catapults targetable by spells/Midas/Devour (80% MR); jungle golem magic immunity removed.
- **Repick:** `50g` fee in all modes allowing `-repick`.

### Quality of Life & Commands
- **Reconnect (`MobazHelper.dll`):** automatic 300s reconnect window without lag screen when both host and player use MobaZ.
- **Ping Wheel (`MobazHelper.dll`):** 4 directional pings (*Danger*, *On My Way*, *Back*, *Missing*), 12 languages (`-pwlang`), volume (`-pwvol 0-100`), toggle (`-pw`).
- **Per-Player Chat Mute:** `-mute N`, `-unmute N`, `-muteall`, `-unmuteall` (mutes All/Team chat without affecting game audio).
- **Game Modes & Commands:** `-fastneutrals` (`-fn`), `-unlimitedlevel` (`-ul`), `-fastfinish` (`-ff`), fractional `-cam` (e.g. `-cam 3.5`), `-es`/`-ds` (auto-select summons/wards/illusions), `-acoff` (mute optional announcer extras), `-fc`/ESC (clear text), `!ping` / `!pingall`.
- **Audio & Visuals:** Sniper 3D AWP sound on Assassinate, organized kill announcer cadence, borderless window support, full HD mipmaps on loading screen & icons, red pre-mitigation critical text.

### Classic 6.83d Bug Fixes
- Fixed Sentinel mega creep waves getting stuck in base.
- Fixed Sonic Wave and Wall of Replica map-edge crashes.
- Fixed 240+ inaccurate 6.83d hero ability tooltips to match actual values.
- Fixed Phase Boots suppressing Slardar/Void Bash, MKB + critical strike stacking, Bloodstone double-refund on sell, Linken's Sphere recharging after drop, and Hold Position chasing.
