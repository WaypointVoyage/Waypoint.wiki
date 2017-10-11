# Ship Statistics

All ship statistics are tracked in [WPTShip](https://github.com/axis7818/Waypoint/blob/master/Waypoint/WPTShip.swift). The WPTShip class outlines a template that describes a ship type, not a particular instance of a ship. 

Each stat has a base value that is multiplied by a scale that is clamped between a minimum and maximum value. This clamping cannot be overridden by items and controls the minimum and maximum values a stat can possibly have. Each stat's base value, minimum scale, and maximum scale are the same for all ships. Individual ships have a scale value inherent to that ship that is further modified by items. 

| Stat | baseValue  | minStatScale | maxStatScale | Description | 
|:-----|:-----------:|:-------------:|:-------------:|:------------|
| speed | 3500.0 | 0.4 | 10.0 | Determines how quickly a ship moves |
| damage | 20.0 | 0.5 | 20.0 | How much damage the cannon balls apply |
| health | 100.0 | 0.5 | 50.0 | How much health a ship has |
| range | 350.0 | 0.2 | 50.0 | How far cannon balls are shot |
| shotSpeed | 1000.0 | 0.1 | 5.0 | How quickly the cannon balls move after being shot |
| size | 0.3 | 0.5 | 2.5 | The physical size of the ship | 
| turnRate | 1.0 | 0.4 | 10.0 | How quickly the ship can make a turn |
| fireRate | 2.0 | 0.2 | 10.0 | How quickly the ship can fire cannons |
| itemRadius | 250.0 | 1.0 | 100.0 | The distance from an item before it starts moving towards the ship to be collected |

_All values shown at the time of writing this. Check [WPTShip.swift](https://github.com/axis7818/Waypoint/blob/master/Waypoint/WPTShip.swift) for actual values_

## Testing Statistics

Currently, when WPTConfig's testing flag is true, two special ships will be selectable when starting a game. One has all stats set to the minimum possible value, and the other has max stats.

