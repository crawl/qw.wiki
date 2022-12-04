# Overview 
A _distance map_ gives qw an integer value distance in terms of the number of steps required to reach a chosen fixed location on the map. This lets us walk towards that location, taking the shortest number of steps to do so.

There is a [floodfill](https://github.com/crawl/qw/tree/floodfill) branch that contains generalizations of the approach used by qw to find upstairs. The branch uses this functionality to implement movement towards stairs, branch entrances, altars, or monster locations when locally `LOS_NO_TRANS` unreachable but globally reachable monsters prevent travel and autoexplore. It also implements the basics of movement towards progression items like runes and the orb of zot, where we might prioritize movement towards these items over engaging distance monsters in combat. 

# Combat with unreachable monsters
 
The last major piece of functionality I want to implement using this tech is resolving combat with monsters that are reachable in a `LOS_NO_TRANS` sense but aren't reachable via terrain we can traverse because of deep water, lava, or iron grates or statues. This is challenging because these monsters must be fought using ranged attacks or temporary-flight-based movement, or they must be excluded entirely, all of which some specific plan implementations. Additionally, it's a challenge to perform distance mapping at the right time so that we have the minimum required information as to whether such plans are necessary yet we're not performing too many distance maps with every turn.

Outline of algorithm: 

1. During pre-turn calculations, loop through monsters, distance mapping each until we find one that's reachable.
   * If one is reachable, we stop. The plan cascade will use the normal attack plans.
   * If none are reachable, the three unreachable monsters for ranged attack, flight-movement, and exclusion become active.
2. Try ranged attacking with thrown items or evocables, recording that we're in a ranged attack phase. If this phase has to end when we retreat/escape due to HP loss, we'd like to skip to the exclusion plan "next time".
3. The temporary flight approach similarly has a phase where we attempt to get close, and if we have to retreat, we'll not try this plan "next time". The ranged attack plan has priority, so this plan would only be used if that plan fails due to not having a ranged attack.
4. The exclusion plan would exclude the monster's position.

## Turn calculations
We may want this loop through monsters to be by proximity and record whether we found an unreachable monster. This way we can elect to flee out of los of monsters via the "coward" tactical step that's currently triggered only if we have any reason to rest and monsters aren't too close. Here we might not have a reason to rest, but we have a reason to wait out of los of unreachable monsters until the reachable ones come to fight us. This way we won't be subject to ranged attacks or summons from unreachable monsters.

## Ranged attack plan
For this plan, we'd like to use wands such as acid, iceblast, mindburst, the hex wands, and evocables, but this requires coordinating movement to get within range. And for iceblast it requires knowledge of the explosion targeter. Even if we can do these, we'd have to have a way to compare and prioritize wand type, evoker type, and throwing type to choose the best ranged attack.

## Temporary flight plan
For temporary flight movement, if we're able to reach a monster, the attack resolution would be normal from that point. We will need a new corresponding plan for temporary flight movement when stuck. This way we can reach the terrain we'll need to progress.
