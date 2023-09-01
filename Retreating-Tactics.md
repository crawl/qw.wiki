The [retreating branch](https://github.com/crawl/qw/tree/retreating) has an implementation of retreating tactics for qw. These tactics have qw determine whether monsters in current LOS warrant retreating to a better position to reduce incoming damage, and if so calculate a best retreat position, then move to that location. The algorithms for both determining when to retreat and where to retreat both need tuning and possibly other substantial changes.

### When to Retreat

The current approach is to score all viable enemies in LOS from 0 to 3 points, using a score of 0/1/2/3 for trivial/easy/dangerous/extremely dangerous monsters as determined by threat level. If the total score of all enemies is at least 5, we want to retreat. 

To be viable, an enemy must have a path to a position near the player's current position where it can melee. This is calculated base on the current terrain and the monsters traversability requirements for each monster. The monster must also not be on a list of specially designated "never consider for retreat" monsters that currently only includes a few monsters whose only pose a threat via full-LOS ranged attacks, like centaurs, yaktaurs, merfolk javelineers, DE master archers, etc. Unviable monsters do not contribute to the retreat score but don't prevent other viable monsters in LOS from triggering a retreat. 

### Where to Retreat

We search in a radius of LOS if we have monsters adjacent to our position, or if not, we use a radius of the distance to the nearest upstairs to which we can flee, or if was have no such upstairs, we search the entire map. To begin with, we only consider squares that are reachable by qw, that have no more than 5 adjacent non-solid squares, and are not adjacent to unexplored squares. The non-solid square condition is to put a good enough upper bound on how many monsters might attack us so that we can avoid further processing on many squares that almost certainly won't be good retreat positions.

Each potential retreat position is scored by (1) the number of "blocking" monsters on the path we would take to that square, (2) the number of monsters that would be able to melee attack us at that position, and (3) the distance to that square. Squares that would have more than 4 monsters melee attacking us are discarded as unviable. Squares are scored to minimize properties (1) through (3) in order of precedence, so property (2) breaks ties for (1) and (3) breaks ties for (2). 

If, at any point in our search, our best position has no blocking monsters and (b) has one or zero monsters able to melee attack us at that position and (c) is no further away than the last location we searched, we stop the search and use that best result. Otherwise we keep searching the full radius. 

Finally, we also assess our current position with the same algorithm and use that as the initial best result. If our current position has the best overall score, we don't retreat. Since our current position will always have 0 blocking monsters, other positions with blocking monsters will only be considered if our current position has more than 4 melee attacking monsters and is hence unviable.