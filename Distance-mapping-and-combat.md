# Background 

A _distance map_ gives qw an integer value distance in terms of the number of steps required to reach a chosen fixed location on the map. This lets us walk towards that location, taking the shortest number of steps to do so.

There is a [floodfill](https://github.com/crawl/qw/tree/floodfill) branch that contains generalizations of the approach used by qw to find upstairs. The branch uses this functionality to implement movement towards stairs, branch entrances, altars, or monster locations when locally `LOS_NO_TRANS` unreachable but globally reachable monsters prevent travel and autoexplore. It also implements the basics of movement towards progression items like runes and the orb of zot, where we might prioritize movement towards these items over engaging distance monsters in combat. 

This map can work in tandem with qw's existing `will_tab()` function, which is a less computationally intensive way of finding a path between two positions given a traversal test function. Since this approach can't handle more circuitous paths that may need to veer relatively far from the the shortest path vector, we can follow up `will_tab()` with distance mapping when necessary.

# Combat with unreachable monsters
 
The most complicated piece of functionality I want to implement using this tech is resolving combat with monsters that are reachable in a `LOS_NO_TRANS` sense but aren't reachable via terrain we can traverse because of deep water, lava, or iron grates or statues. This is challenging because these monsters must be fought using ranged attacks or temporary-flight-based movement, or they must be excluded entirely, all of which some specific plan implementations. Additionally, it's a challenge to perform distance mapping at the right time so that we have the minimum required information as to whether such plans are necessary yet we're not performing too many distance maps with every turn.

# Outline of the algorithm

Some terminology for sake of describing this algorithm:

* **attacking enemy**: A monster that can move to reach the player for melee according to `will_tab()` *and* where qw can close any final one-square gap between the monster should the monster have reach and qw doesn't. Hence this considers the monster's traversal capabilities and its melee range, as well as qw's melee range and it's traversal for moving one step closer to the monster.
* **enemy target** A monster that qw can itself move sufficiently close to in order to melee. This only considers qw's traversal capabilities and qw's melee range.

The new plans and plan changes

1. The plan_wait_throw now uses a copy of the attack plan's `get_target()` modified to consider conditions only relevant to throwing attacks. This will improve its target selection by prioritizing.
2. We can use `spells.path` to test whether throwables and eventually wand spells can actually hit a given target. For now we'll use Magic Dart (LOS-range and non penetrating) for boomerangs and large rocks and Quicksilver Breath (LOS-range and penetrating) for javelins.
3. 