# Overview
These are small and medium sized projects that fix bugs or add smaller features
to qw.
# Branches
## Abyss
### Moving to the sensed abyssal rune
Might want to make sense items properly show via `items.get_items_at()` with
some kind of appropriate item representation.

### Moving to abyss objectives with hostile monsters in view
Review how we're doing this. Maybe do so as long as hp is 2/3 full?

## Tomb
Use distance mapping to move to hatches instead of map mode. Traps make map
mode travel unreliable.
### Waypoints
Eventually we'd like to not recreate the waypoint every time we enter a Tomb
level and record state for which hatch is which. This is complicated by the
fact that for Tomb:1 gauntlet and Tomb:2 arrival we can't be 100% certain which
is which. We may get teleported off our usual arrival position for these areas
by an exploration teleport trap.

# Exploration and Travel
## Resolve discrepancies between traversal data and the map memory
Due to the way autotravel works, we may have incorrect traversal data if qw
wasn't interrupted as it moved through an area. This happens often for highly
enclosed areas near corners where there's a chance nothing of interest has
generated. Hence `plan_move_towards_unexplored()` often has qw move pointlessly
to explore areas that are actually fully explored.

To fix this, during `plan_move_towards_unexplored()`, for unseen square that's
seen as adjacent adjacent to an explored square, check that the map memory
agrees that the square is unseen. If not, do something like
`update_map_cells()` but with a starting set that's just the cells with a
discrepancy. Then select the closest of the remaining cells that are confirmed
as unseen and adjacent to an explored cell.

## Exclusions and travel finalization
If we haven't found a branch in a level range and all levels in that range are
explored, visit the levels that have exclusions in order. Clear the exclusions
upon arrival for each of these levels so we can autoexplore any missing areas.
This way making exclusions won't prevent us from finding required branch
entrances.

Probably indicate that the exclusions of a level should be cleared directly in
the `c_persist` exclusion state data. Then have `update_exclusions()` check
this and remove any exclusions for the level marked for removal.
# Gods
## Cheibriados
Try some Cheibrodos runs and possibly implement plans for Step from Time and
Temporal Distortion.

# Items
## Use of scrolls of revelation
When looking for portals and possibly in other cases.

# Movement
## Retreating to corridors
Especially for ranged and melee without cleave, try to efficiently and
correctly retreate to corridors or choke points when we see many incoming
enemies. This would probably be a tactical step, but even if not it would need
to coordinate with the hiding and surrounded tactical steps to some degree.

## Don't step on traps when possible
The code to do this for distance map may be broken, or the `get_move_towards()`
code may be broken, or both.

# Ranged
## Plan for heavier armours
When is the delay for heavier armours worth in terms of the delay added (based
on armour ER, Str, armour and ranged skill)

## Use of wands and other evocables
Attack wands, hex wands, all the unrand evokers

## Comparing ranged attacks to each other and melee.
When is it better to use e.g. penetrating throwing attack or wand compared to
our normal ranged or melee weapon.
