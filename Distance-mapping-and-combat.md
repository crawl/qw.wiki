# Background 

A _distance map_ gives qw an integer value distance in terms of the number of steps required to reach a chosen fixed location on the map. This lets us walk towards that location, taking the shortest number of steps to do so.

There is a [floodfill](https://github.com/crawl/qw/tree/floodfill) branch that contains generalizations of the approach used by qw to find upstairs. The branch uses this functionality to implement movement towards stairs, branch entrances, altars, or monster locations when locally `LOS_NO_TRANS` unreachable but globally reachable monsters prevent travel and autoexplore. It also implements the basics of movement towards progression items like runes and the orb of zot, where we might prioritize movement towards these items over engaging distance monsters in combat. 

# Combat with unreachable monsters
 
The last major piece of functionality I want to implement using this tech is resolving combat with monsters that are reachable in a `LOS_NO_TRANS` sense but aren't reachable via terrain we can traverse because of deep water, lava, or iron grates or statues. This is challenging because these monsters must be fought using ranged attacks or temporary-flight-based movement, or they must be excluded entirely, all of which some specific plan implementations. Additionally, it's a challenge to perform distance mapping at the right time so that we have the minimum required information as to whether such plans are necessary yet we're not performing too many distance maps with every turn.

# Outline of the algorithm

This algorithm is a set of pre-turn calculations as well as combat and movement plans that work in tandem to resolve these unreachable monster situations. The aim is to either kill the monsters or exclude them and then retreat if killing isn't possible. The exclusions must be handled in a way that doesn't prevent forward progress.

# Pre-turn calculations
 
1. Loop through monsters, distance mapping each until we find one that's reachable.
   * If at least one is reachable, we stop. The plan cascade will use the normal attack plans.
   * If none are reachable, the two unreachable monsters plans for ranged attack or temporary flight movement become active.
2. If we have cause to retreat due to HP or status etc. after engaging unreachable monsters with ranged attacks or having attempted flight movement yet not yet reached the monsters, the combat is aborted. The unreachable monsters in LOS are excluded, and we move out of the exclusion.

## Finding a reachable monster

This will be a LOS-only distance map so the computational cost is not high, essentially as little as 25% more distance mapping than we normally do unconditionally for the up to three upstairs. This traversal check will use the relatively new `:can_traverse()` monster method, mapping to our position, since we're concerned primarily whether the monster can reach us, not whether we can take a shortest path to the monster. Furthermore we only need a boolean value about being reachable. This means that as turns progress and our distance mapped monster moves, as long as it's in LOS we can re-use our distance map simply by checking the map at its new position. We can use a monster's full name to sufficiently identify it, since all monsters with that name should have the same traversal capabilities.

If we change our position, things get slightly complicated in terms of using the distance map since we may no longer be able to reach our old position. Hence we may need to do a double map, making the usual distance map of ourselves to reach the monster and using the usual traversal cache, but only after we've first distance mapped the monster.

If a monster by that name can no longer found (e.g. it dies), we'll to start the reachable monster search over again, starting with a distance mapping of the closest monster.

## Exclusions

Making exclusions outside of the cascade makes the most sense as exclusions can never consume turns, and we already have all information we'd need as to whether we'd need to retreat.

We may want to record whether we found an unreachable monster. This way we can elect to flee out of los of monsters via the "coward" tactical step that's currently triggered only if we have any reason to rest and monsters aren't too close. Here we might not have a reason to rest, but we have a reason to wait out of los of unreachable monsters until the reachable ones come to fight us. This way we won't be subject to ranged attacks or summons from unreachable monsters.

# Range attack plan

Try ranged attacking with thrown items or evocables, recording that we're in a ranged attack phase. If the pre-turn calculations have us exclude the unreachable monsters due to our player state, this plan is de-activated.

For this plan, we'd like to use wands such as acid, iceblast, mindburst, the hex wands, and evocables, but this requires coordinating movement to get within range. And for iceblast it requires knowledge of the explosion targeter. Even if we can do these, we'd have to have a way to compare and prioritize wand type, evoker type, and throwing type to choose the best ranged attack.

# Temporary flight plan

The temporary flight plan has us quaff a potion of flight and move towards an unreachable monster. The ranged attack plan has priority, so this plan would only be used if that plan fails due to not having a ranged attack. If we reach the monster, the normal plan cascade takes over, in terms of any attack or retreat. If pre-turn calculations have us exclude the unreachable monster before we reach it, this plan is de-activated.

In addition to this plan, we'll need a corresponding plan for temporary flight movement when stuck. This way we can reach the terrain we'll need to progress.