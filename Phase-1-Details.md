# List of Changes
(as of 8d80d9cb364c557c498206bb520293dc5779706a `Fixed expert systems description for ship construction cost`)
<br>Bugfixes listed with **[B]**

### Misc
- Updated player colors 15 instead of 10
  - Shrank text in game setup screen so 15 colors will fit.
- Altered fleet maintenance color
- [B] Fixed some ship preview window positioning (not comprehensive)
- [B] Standardized racial single engine ships speed/range  (conform to fission or fusion or antimatter speeds)
- Added more AI ship/faction name options
- Added a brief summary of racial differences to the game setup screen
- Added more default fleet names
- [B] Redesigned keybinds. Common commands are easy, less common commands are harder. No Steam conflicts.
  - (stored in sots.ini.keybinds)
- Base Slave death rate can be 0 if you have 3 levels of language tech + low climate hazard


### Starmap
- Increased maximum map stars to 700 (from 350)
  - This has the side effect of allowing the Helix map to be much thicker (more balanced) even at only 350 stars.
- Rift
  - [B] MAXSEP increased to 10 (so that LY scale means more)
  - RIFT_WIDTH increased to 18 (makes it more meaningful to finally cross the divide)
- Clusters
  - Name => Filaments
  - Configured as many small clusters with a tiny cluster separation distance
  - Effect creates several long branching strings of stars (kinda like Helix, but not in a tube shape)
  - 7LY scaling is recommended to prevent node lines from being too long
- Globular Clusters
  - Name => Real Space
  - Configured as many small clusters with a tiny cluster separation distance
  - Effect creates a roughly spherical blob similar to the old "mini-clusters" and "real-space"
  - 7LY scaling is recommended to prevent node lines from being too long
- Mini Clusters
  - Name => Globular Clusters
  - Increased stars in Mini Clusters from 5 -> 22
  - Since this one has map-gen constraints it allows for more balanced starting positions under all LY scaling factors.
  - Effect creates a more balanced version of the old "globular clusters" template
- Collision
  - Collision is now 2 parallel galaxies
  - 7LY Scaling is recommended to prevent node lines from being too long and to maintain galactic shape definition
- Changed star-system names so that each word is 11char or less (to help with word wrapping in the UI)
- Unfortunately no other maps can be reconfigured.


### Ships
- [B] Hiver:: Fixed flagship command quota outlier (was slightly higher than others)
- [B] Tarka:: Added missing armor upgrades to FireControl CR sections (consistent with other races)
- [B] Tarka:: Standardized some engine hp and construction costs (so they scale logically)
- [B] Liir:: Added missing armor upgrades to FireControl CR sections (consistent with other races)
- [B] Zuul:: repair point adjustments
  - CR repair ship slight reduction (still more than other races)
  - DN support increased
  - Repair Station increased
  - Devourer can now also repair ships (between CR & DN amount)
- Zuul:: Slight buff to wraith abductors (1cp down from 2)
- [B] Zuul:: Buffed flagship command quota (20% higher than other races as intended)
- [B] Morrigi:: Applied sanity to gravboat stats (mass,crew,cost,hitpoints)
- All races: DN support repair capacity = 2x Cruiser
- [B] Fixed outlier cost for human police cutters
- Massively buffed command station's command quota
- Added all armor upgrades to Asteroid Monitors
- Added reasonable armor upgrades to all stations (all races)
- Added basic armor upgrades to `Police Cutters`
- [B] Fixed several DE mission sections that had turning stats as if they were command sections (Absorber, Deflector, Disruptor)
- [B] Toned down turning speed for DE AI command sections (they were at least double the next fastest section)
- [B] Brought Tanker/ER/Refinery/Support explosion damage inline with each other (no more outliers)
- Modified turret HP to hopefully make it less likely that auto-resolve tanker explosions will disarm the opponent

### Weapons
- Shrank icon size for tiny weapon mounts slightly <<< TODO: confirm this worked?  Which changelog was this?
- PD re-balancing
- Green/UV beamer damage increased
- Tightened up laser family ranges
- Tweaked dumbfire racks to reduce lag (fewer missiles, but higher dmg per missile)
- [B] Adjusted some comparison tooltips to be more accurate (not comprehensive)


### Techtree
- [B] Standardized costs for all Xeno Technologies. (Races with more tech options is NOT enough reason to justify higher costs).
  - Zuul remains more expensive because there are fewer levels.
  - Morrigi remain more expensive because they grant extra benefits (like disarming traps). However the 15% xnc research bonus does not exist.
- Intangibility removed. The AI cannot handle it properly, and the battles aren't really fun.
- Removed Assimilation plague. Not a fun mechanic.
- [B] Fixed technology benefit hints for several technologies. (Expert Systems, Cybernetic Interfaces, Gravity Control)
- [B] Fixed technology descriptions to use consistent terms: "Industrial Output" and "ship construction cost"
- Human `Node Pathing` is now 100% chance
- Morrigi `Gravitational Synergy` is now 80% chance.
- [B] Changed HCL to guaranteed unlock from x-ray instead of UV (because the opposite makes no sense)
- FTL broadband cheaper (it doesn't do much)
- Added new types tech tree benefit hints
  - TECHBEN_COMMAND, TECHBEN_SELFREPAIR, TECHBEN_RESEARCHSPD, TECHBEN_ECONOMIC, TECHBEN_BOMBARD_DMG
- [B] Added many ship sections and weapons to tech tree hints
- [B] Added special ship section hints for single section ships
- [B] Fixed some ship section hints that were not properly highlighting the relevant ship sections
- [B] Fixed icon for PD research.
- Added tech prerequisite requirements for several techs that the AI always beelines.(to give more scripting control)
  - For example, AI would beeline level 2 language techs which is a waste of time in the extreme early game.
- [B] Many tech/section descriptions updated to better match in game behavior.
- [B] Removed mention of "Modular Construction" benefit "Civilian Generated Income" as it doesn't actually exist.


### Ship movement and FTL
- Renamed several drive systems to be shorter more clearer in upgrade. EG "improved stutter warp" => "blink"
- [B] Added plasma focusing upgrade to several sections that were missing it: Hiver & Liir DNs
- [B] Fixed many inconsistencies in engine attributes within each race. (E.G. earlier drive is faster than later drive, or one random drive section is faster than other similar engines in sequence)
- [B] Adjusted MASS of engine sections to scale more logically as engines upgrade.
- In tactical combat DN should be slower than CR which are slower than DE, within each specific race.
- [B] Fixed `Police Cutters` to have standard range & speed for Fusion level of their race.
- Increased human basic node-drive to range 10. This should reduce the cases where human players are "stuck" in early game behind long node lines (especially on 9LY scale maps)
- Made Extended Range CR and DE sections consistent in their range boost. (whichever one was greater)
- Adjusted FTL retreat timers
- Re-standardized Tarka engine speed/range
- Node missiles require fusion and speed adjusted to fusion level


### Encounters
- Swarm
  - Tightened up spread in swarm (& queen) death credit bonus. The average value remains the same.
  - Diverged swarm emitter weapon. Not the same definition as VN emitters.
  - More swarm drones
  - Swarm weapons cannot target planets (they don't care about planets, only asteroids)
  - Buffed swarm queen head HP
- Slightly later random encounter min-turn (35 from 25)
- Adjusted how early/quickly endgame menaces will appear
- Nerfed `The Herald` severely 
    - Reduces moral damage
    - Checks for new threats less often (might be able to get ahead of his path)
    - Much slower DN speed
    - Much slower DE rider speed
    - Reduce number of point defense sections
    - Herald is lazier about noticing new threats (too busy preaching)
    - Reduced DE rider hit points

### Freighters
- 1 freighter per route instead of 5, Increased monetary cost to match.
- Boosted freighter capture bonus to encourage capture.
- [B] Fixed freighter HP so that DE < CR < CRQ by reasonable scaling amounts.
- Increased construction cost for CR freighters. AI doesn't build them, so this is a nerf to players. DE were not adjusted.
- [B] Standardized range and made them consistent in speed for a given race.
- Trade sector size is now 15 (from 10)


### Imported "Grand Campaign" or another mod
- Merged in Starmap names from: *Ultimate Starname Compilation* by pndrev Version 1.03b for Distant Worlds, 08.10.2009
- Boosted LOD distances from another mod
- Increased locust resource bonus
- Tweaked VN fighters, satellites
- Adjusted VN arrive/flee distances
- VN homeworld can be slightly further away
- Adjusted swarm arrive distance
- Tweaked `Asteroid Monitors` location to be more consistent whether owned or not. And increased hold-fire timer so that you can still escape.
- Added variance to swarmer spread rate & crow ruins spawns


### AI changes
- [B] Added several missing ship sections to the AI affinities list: Morrigi War, Support, Slaver ships, Flagships, EW, Devourer, Boarding, Asteroid Monitor (maybe still ignored)
- re categorized all techs for the AI (weapon, empire, engine)
- Adjusted weapon damage estimates in an attempt to get the AI to use more different types of weapons
- Several changes to increase the likelihood that the AI will get Pulsed Fission quickly (and some other economic techs)