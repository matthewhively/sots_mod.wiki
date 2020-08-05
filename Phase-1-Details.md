# List of Changes
(as of 6c3230416936475679ef383691bc7e75152f4c38)

### Misc
- Updated player colors 15 instead of 10
  - Shrank text in game setup screen so 15 colors will fit.
- Many tech/section descriptions updated to better match in game behavior.
- Altered fleet maintenance color
- Fixed some ship preview window positioning
- Standardized racial single engine ships speed/range  (conform to fission or fusion or antimatter speeds)
- Added more AI ship/faction name options
- Added a brief summary of racial differences to the game setup screen



### Starmap
- Increased maximum map stars to 700 (from 350)
- Modifications to (Globular) Clusters, Mini Clusters, Collision
  - Globular Clusters and Clusters are now many small clusters, and Mini Clusters is now larger clusters (it ends up being more balanced that way)
  - Collision is now 2 parallel galaxies
- Increased stars in Mini Clusters from 5 -> 15 (half that of regular clusters)***

### Ships
- Hiver:: Fixed flagship command quota outlier (was slightly higher than others)
- Tarka:: Added missing armor upgrades to FireControl CR sections (consistent with other races)
- Tarka:: Standardized some engine hp and construction costs (so they scale logically)
- Liir:: Added missing armor upgrades to FireControl CR sections (consistent with other races)
- Zuul:: devourer can now also repair ships
- Zuul:: repair ship had same repair points as support
- Zuul:: Slight buff to wraith abductors
- Zuul:: Buffed flagship command quota (20% higher than other races as intended)
- Morrigi:: Applied sanity to gravboat stats (mass,crew,cost,hitpoints)
- Fixed outlier cost for human police cutters
- Massively buffed command station's command quota
- Added all armor upgrades to Asteroid Monitors
- Added reasonable armor upgrades to all stations (all races)
- Added basic armor upgrades to `Police Cutters`

### Weapons
- Shrank icon size for tiny weapon mounts slightly
- PD re-balancing
- Green/UV beamer damage increased
- Tightened up laser family ranges
- Tweaked dumbfire racks to reduce lag (fewer missiles, but higher dmg per missile)


### Techtree
- Standardized costs for all Xeno Technologies. (Races with more tech options is NOT enough reason to justify higher costs).
  - Zuul remains more expensive because there are fewer levels.
  - Morrigi remain more expensive because they grant extra benefits (like disarming traps)
- Intangibility removed. The AI cannot handle it properly, and the battles aren't really fun.
- Removed Assimilation plague. Not a fun mechanic.
- Fixed technology benefit hints for several technologies. (Expert Systems, Cybernetic Interfaces, Gravity Control)
- Fixed technology descriptions to use consistent terms: "Industrial Output" and "ship construction cost"
- Human `Node Pathing` is now 100% chance
- Morrigi `Gravitational Synergy` is now 80% chance.
- Changed HCL to guaranteed unlock from x-ray instead of UV
- FTL broadband cheaper (it doesn't do much)
- Added new types tech tree benefit hints
- Added many ship sections and weapons to tech tree hints
- Added special ship section hints for single section ships
- Fixed some ship section hints that were not properly highlighting the relevant ship sections
- Fixed icon for PD research.
- Added tech prerequisite requirements for several techs that the AI always beelines.(to give more scripting control)
  - For example, AI would beeline level 2 language techs which is a waste of time in the extreme early game.


### Ship movement and FTL
- Renamed several drive systems to be shorter more clearer in upgrade. EG improved stutter warp => blink
- Added plasma focusing upgrade to several sections that were missing it: Hiver & Liir DNs
- Fixed many inconsistencies in engine attributes within each race. (E.G. earlier drive is faster than later drive, or one random drive section is faster than other similar engines in sequence)
- Adjusted MASS of engine sections to scale more logically as engines upgrade.
- In tactical combat DN should be slower than CR which are slower than DE, within each specific race.
- Fixed `Police Cutters` to have standard range & speed for Fusion level of their race.
- Increased human basic node-drive to range 10. This should reduce the cases where human players are "stuck" in early game behind long node lines (especially on scaling 9LY maps)
- Made Extended Range CR and DE sections consistent in their range boost. (whichever one was greater)
- Adjusted FTL retreat timers
- Restandardized tarka engine speed/range
- Node missiles require fusion and speed adjusted to fusion level


### Encounters
- Tightened up spread in swarm (& queen) death credit bonus. The average value remains the same.
- Slightly later random encounter min-turn *****
- Adjusted how early/quickly endgame menaces will appear
- Nerfed `The Herald` severely 
    - Reduces moral damage
    - Checks for new threats less often (might be able to get ahead of his path)
    - Much slower DN speed
    - Much slower DE rider speed
    - Reduce number of point defense sections
    - Herald is lazier about noticing new threats (too busy preaching)
    - Nerfed DE rider hit points

### Freighters
- 1 freighter per route instead of 5, Increased monetary cost to match.
- Boosted freighter capture bonus to encourage capture.
- Fixed freighter HP so that DE < CR < CRQ by reasonable scaling amounts.
- Increased construction cost for CR freighters. AI doesn't build them, so this is a nerf to players. DE were not adjusted.
- Standardized range and made them consistent in speed for a given race.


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
- Added several missing ship sections to the AI affinities list: Morrigi War, Support, Slaver ships, Flagships, EW, Devourer, Boarding, Asteroid Monitor
- re categorized all techs for the AI (weapon, empire, engine)
- Adjusted weapon damage estimates in an attempt to get the AI to use more different types of weapons
- Several changes to increase the likelihood that the AI will get Pulsed Fission quickly (and some other economic techs)