# WPTBrain

Each WPTLevelEnemyNode has a [WPTBrain](https://github.com/axis7818/Waypoint/blob/master/Waypoint/WPTBrain.swift) reference that controls the enemy's behavior. This WPTBrain is made from a [WPTBrainTemplate](https://github.com/axis7818/Waypoint/blob/master/Waypoint/WPTBrainTemplate.swift) that is loaded from an entry in the brains.plist file. 

The WPTBrain is a [state machine](https://developer.apple.com/documentation/gameplaykit/gkstatemachine) that has one of 4 active states at a time. The 4 states are: nothingState, offenseState, defenseState, and fleeState. Only the nothingState is required, and there can be 0 or 1 of the other state types.

See the [Brain State Diagram](https://github.com/axis7818/Waypoint/blob/master/docs/WPTBrain_state_diagram.pdf) for more detail on how these states are transitioned. In general, the brains will shift states based on an enemy's distance to the player and the enemy's current health.

## Brain States

Each brain state needs to be a subclass of [WPTBrainState](https://github.com/axis7818/Waypoint/blob/master/Waypoint/WPTBrainState.swift), and set its appropriate WPTBrainStateType internally. Additionally, a case to the switch statement in [WPTBrainStateFactory](https://github.com/axis7818/Waypoint/blob/master/Waypoint/WPTBrainStateFactory.swift) must be implemented for each brain state that is made.

<dl>
<dt>Nothing State</dt><dd>This state is the default state and defines what an enemy will do when it doesn't really care about the player's position.</dd>
<dt>Offense State</dt><dd>Generally describes how the enemy will attack the player.</dd>
<dt>Defense State</dt><dd>When the enemy feels that it would be better to take a defensive stance, this will describe its behavior.</dd>
<dt>Flee State</dt><dd>When the enemy feels that it should flee for its safety, this will describe its behavior.</dd>
</dl>

----

## brains.plist

This is an array of brains with the following properties:

**name**: a uniquely identifying name.

**brainStates**:

- nothing: the name of the WPTBrainState subclass that defines the Nothing state. This is required.
- defense: the name of the WPTBrainState subclass that defines the Defense state. Optional.
- offense: the name of the WPTBrainState subclass that defines the Offense state. Optional.
- flee: the name of the WPTBrainState subclass that defines the Flee state. Optional.

# Debugging

In WPTConfig, setting the 'showBrainRadii' flag to true will render circles that represent the 4 cutoff distances around each enemy. 