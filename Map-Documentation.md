Divided maps into 3 categories. Initial testing at 9LY 250stars with followups at smaller LY and more stars.
<br>_These are my opinions, but are reasonably objective observations._
<br>Things that would be nice to tweak if possible are in `<>`

# Well balanced

### Sinusoid
- Well spread out, 2 players per wave.

### Cubes
- Edges of the cube are exactly 9LY 
- (Could use a maximum node length)
- Player starting positions are not exactly well spread out, but decent most of the time.
- More stars didn't really effect starting position distribution.
- Several Players may be clustered into one corner or another.
- Players tend to be weighted more toward the bottom of the map than the top.
- ??? What is the distance from cube -> cube

### Barred
- Well distributed start positions. 
- @ 9LY Its pretty spread out, but nothing too extreme.
- Sometimes by random chance a player with human may be screwed on Node line length.
- @ 7LY no human was screwed over.

### Ring 
- Best distribution of starting positions of any map. Everyone is positioned in the center of the taurus EVENLY spaced out.
- Start positions are a tad close with 250 stars
- @ 9LY Distances are a bit on the long side for some players, but nothing too insane.
- RECOMENDATION: 8 player 8LY with 350 stars

### Stellar Nursery 
- Pretty evenly spread out starting positions. 
- At 9LY A few start positions (near the top of the pillars) have a bit of a derth of near by systems, but nothing too insane.
- RECOMENDATION: 8LY to avoid random chance screwed players.

### Tube
- Generally well distributed, although one player seems to be kinda weakly positioned at one of the far edges.
- @ 9LY The weaker player only had one system less than distance 9... but it could be a lot worse.

### Mini Clusters
- Fairly well distributed players, though similar problem with cubes.
- each cluster is a group of 4 or 5 stars (configurable in datafiles)
- central star in cluster is 6 from the other 4 (configurable)
- clusters are minimum of 10 apart (configurable) @ 7LY scaling

### Hollow Sphere
- Distribution of players is not exactly perfect, usually the top of the bottom has more players (5 vs 3)
- @ 9LY center is 25 away while in the outer shell each player has a few targets each less than 9
- RECOMENDATION: safest to play at 8LY

### Rift 
- positions are evenly spread (mostly) 4v4
- @ 9LY everyone has multiple systems under 7 away (configurable)
- Central gap distance is 18 (configurable)

### Collision
- @ 5LY With proper tweaks in the configuration it is playable

***

# Questionable

### Helix
TODO: try reconfigure  (which options control it?)
- @ 9 LY 2 human player are totally screwed at the bottom. (or top). 
- There are A LOT of starting node lines that are 9.1 distance... just a bit too long!
- This map sometimes has node lines that are a waste (90 units long).
- Map is not exactly balanced starting positions. Someone will be at the very top or bottom, while their counter part on the opposite side will not be, thus giving them a "secure rear" to expand into.
- @ 8LY players can still be screwed on nodeline connections.
- Changing number of players down did not fix unbalanced start positions
- More stars helped with node line connections, but not perfect.
- `< need to cap the distances somehow >`

### Clouds
- @ 9LY Humans are fucked probably... the satellite clusters are too spread out.
- clusters are ALWAYS 15 distance from center, no matter the LY scale
- @ 5LY the center is is far too compact
- @ 7LY its 1 Human is still screwed (due to random chance in the node lanes). To be safe, must start with 2-3 colonies.
- To be safe, must start players with 2-3 colonies to avoid being screwed over by distances early game.
- `<If we could squash the distances in the satellite clusters while introducing a minimum separation value for the central cluster, this could be a good map>`

### Barbell 
- For a map that is clearly divided into 2 pieces the start positions are not well balanced. 5 vs 3. (3 out of 4 times)
- Star distances could be worse
- Adding more stars (350) didn't help balance the starting locations.
- Might be good for 4 players?
- Need to use 8LY to avoid screwed up start positions.
- `<Needs a re-balance of start positions>`

### Disk
- Sometimes has systems with zero node line connections.
- One player will often be started in the center of the disk. Not ideal for balance. (even with 7 or 6 players)
- Some players can be have extra long distances (dumb luck)
- Should use 8LY to be safer.

### Arm 
- 2 players are just screwed over by being on the "central" portion of the arm, where the stars more too spread out.
- 350 stars improves the situation slightly.
- With a reduced number of players, 1 may still be in the bad position.
- @ 7LY All Start positions barely playable
- `<Needs a max separation>`

***

# Unfair/Bad

### Mountain 
- A large portion of players are started at the base of the mountain around the far far edges.
- Up to 5 players may be screwed in those starting conditions.
- Positions are not necessarily evenly distributed (weighted toward one side or the other)
- `<Needs a max separation parameter>`

### Real Space
- @ 9LY this map is garbage.
- Most players are around the outer edge and have vast distances to travel. 
- often at most 1 node line connects inward, and even then they are very long.
- Adding more stars or lessening the distances did not help much.
- `<NEED To cap distances>`
- Maybe playable with 4+ colony start.

### Sphere 
- @ 9LY this map is garbage.
- Most players are around the outer edge and have vast distances to travel. 
- @ 7LY the node lines were even worse!
- `<Needs capped distance (or min separation)>`

### 2D 
- 1 player will likely be in the center
- Edges are more un-even than in *disk* therefore even at 8LY the edges are too spread out
- `<needs max separation>`
- This probably also has issues with disconnected node lines.

### Hourglass
- This map is clearly designed for a 2 team battle.
- However 1 player starts in the center?
- @ 7LY might be playable
- @ 5 LY shape is kinda deformed
- CRIPPLED: the 2 halves of the hourglass are NOT necessarily connected by nodeline!!!

### Spiral
- most starting positions are at the very tip of the arm (some slight randomness)
- Unfortunately not configurable in the same way that Collision is.
- Everyone starts in an arm, which limits their expansion prospects and easily screws over human factions.
- @ greater than 6LY the arms are unplayable, and at 5/6LY the center is too dense to be navigable.
- `<It needs configuration params like collision>`

### Clusters
TODO: try reconfigure
- most starting positions are on the far edges of clusters where distances are extreme.
- @9LY Cluster distance is 17
- @7LY cluster distance is 15
- Maybe playable at 6LY where cluster distance is 14
- `<Needs max separation parameter (or minsep)>`

### Globular Clusters 
TODO: try reconfigure
- Similar problems to *Clusters*
- @9LY distance between clusters is 18
- Found a human with zero node line connections. This cannot be allowed.