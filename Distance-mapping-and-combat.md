# Background 

A _distance map_ gives qw an integer value distance in terms of the number of steps required to reach a chosen fixed location on the map. This lets us walk towards that location, taking the shortest number of steps to do so.

There is a [floodfill](https://github.com/crawl/qw/tree/floodfill) branch that contains generalizations of the approach used by qw to find upstairs. The branch uses this functionality to implement movement towards stairs, branch entrances, altars, or monster locations when locally `LOS_NO_TRANS` unreachable but globally reachable monsters prevent travel and autoexplore. It also implements the basics of movement towards progression items like runes and the orb of zot, where we might prioritize movement towards these items over engaging distance monsters in combat. 

This map can work in tandem with qw's existing `will_tab()` function, which is a less computationally intensive way of finding a path between two positions given a traversal test function. Since this approach can't handle more circuitous paths that may need to veer relatively far from the the shortest path vector, we can follow up `will_tab()` with distance mapping when necessary.

# Combat with unreachable monsters
 
The most complicated piece of functionality I want to implement using this tech is resolving combat with monsters that are reachable in a `LOS_NO_TRANS` sense but aren't reachable via terrain we can traverse because of deep water, lava, or iron grates or statues. This is challenging because these monsters must be fought using ranged attacks or temporary-flight-based movement, or they must be excluded entirely, all of which some specific plan implementations. Additionally, it's a challenge to perform distance mapping at the right time so that we have the minimum required information as to whether such plans are necessary yet we're not performing too many distance maps with every turn.

# Outline of the algorithm

Some terminology for sake of describing this algorithm:

* **ranged enemy**: A monster with a ranged attack.
* **incoming melee enemy**: A monster that is not currently in qw's melee range but can move to reach the player for melee according to `will_tab()`. This currently considers deep water and lava to be unpassable for all monsters and doesn't consider whether monsters have reach. Found via `will_tab()`
* **enemy target** A monster that qw can itself move sufficiently close to in order to melee. This only considers qw's traversal capabilities and qw's melee range. Found via `will_tab()`
* **disconnected enemy** A monster that is neither an incoming melee enemy nor an enemy target. These are monsters we can't reach for melee.

Note that a monster can meet any combination of these traits. Currently qw has the following aspects:

1. If an incoming melee enemy exists and a ranged enemy exists, qw will retreat out of its LOS and wait for up to 10 turns for the incoming melee enemy.
2. If an incoming melee enemy exists and no enemy is ranged. qw will execute one of its wait plans, which are to throw a projectile, spit poison (for Naga), or simply perform a single-turn wait. These are executed until the incoming melee enemy is in qw's melee range.
3. If no incoming melee enemy exists and qw finds an enemy target, it will move towards that target

The new plans and plan changes

1. Have `will_tab()` for monsters consider the monster's unique traversal capabilities as well as its melee range. If the monster has reach and qw doesn't, even if `will_tab()` is true, only a monster an incoming melee enemy if qw can close the final one-square gap itself to melee the monster. 
1. The plan_wait_throw now uses a copy of the attack plan's `get_target()` modified to consider conditions only relevant to throwing attacks. This will improve its target selection by prioritizing.
2. We can use `spells.path` to test whether throwables and eventually wand spells can actually hit a given target. For now we'll use Magic Dart (LOS-range and non penetrating) for boomerangs and large rocks and Quicksilver Breath (LOS-range and penetrating) for javelins.
3. Add a `plan_throw_disconnected_enemy()` to attempt throwing at disconnected enemies. Once this plan is activated, set a `phase_attack_disconnected_enemy` variable that gets unset when no such monsters exist. If we don't have sufficient health, this plan is skipped.
4. Add a `plan_quaff_flight()` that quaffs flight if distance mapping with flight shows we could reach a monster and when distance mapping without flight shows that we can't reach any.
5. Add a `plan_move_to_disconnected_enemy()` for when all visible monsters are disconnected enemies. If any monster can be reached according to distance mapping, move towards it.
6. Add a `plan_exclude_and_flee_disconnected_enemies()` that excludes all monsters in LOS if `phase_attack_disconnected_enemy` is true yet we are in emergency conditions. As its actions, it will move qw closer to the nearest stairs. This will be in the emergency cascade.

6. Add a `plan_exclude_and_flee()` for when we meet some set of emergency conditions