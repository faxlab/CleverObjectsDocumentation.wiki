# Function Library:

### UseCleverSlot
Allows an actor to use a specified CleverSlot with an optional duration override.

### FindUsableCleverSlotsOnAnActor
Finds usable CleverSlots on a target actor and returns the closest one.

### StopUsingCleverSlot
Stops the actor from using a CleverSlot, indicating if the action completed successfully.

### FindActorsWithCleverSlots
Finds actors within a radius that have CleverSlots, with options for reachability and claimed status.

### IsActorUsingCleverObject
Checks if a specific actor is currently using a CleverSlot.

### CanUserUseCleverSlot
Determines if an actor can use a specified CleverSlot based on conditions such as tags.

### StopAllCleverSlots
Stops all ongoing actions in CleverSlots, optionally indicating success.

### StopUsingCleverSlots
Stops the use of multiple CleverSlots by multiple actors.

### UnclaimCleverSlots
Unclaims specified CleverSlots, freeing them for future use.

### GetAllCleverSlots
Returns all CleverSlots currently registered in the system.

### GetAvailableCleverSlots
Returns available CleverSlots that meet the specified tag conditions.

### GetOccupiedCleverSlots
Returns currently occupied CleverSlots that meet the specified tag conditions.

### FindActorsWithSlotsForSpecificActor
Finds actors with slots that can be used by a specific actor, considering location and reachability.

### GetClosestCleverSlotFromActorsWithSlots
Returns the closest CleverSlot from a set of actors with slots, based on the provided location.

# CleverSlot

## Delegates:

### FOnCleverSlotOverlapped
Triggered when another actor overlaps with the CleverSlot.

### FOnCleverSlotOccupied
Triggered when the CleverSlot is occupied by an actor.

### FOnCleverSlotUnoccupied
Triggered when the CleverSlot is unoccupied by an actor.

### FOnCleverSlotClaimed
Triggered when the CleverSlot is claimed by an actor.

### FOnCleverSlotUnclaimed
Triggered when the CleverSlot is unclaimed by an actor.

## Blueprint Functions:

### UseCleverSlot
Allows an actor to use the CleverSlot with an optional duration override.

### ClaimCleverSlot
Claims the CleverSlot for a specific actor.

### StopUsingCleverSlot
Stops the actor from using the CleverSlot, with an option to indicate success.

### UnclaimCleverSlot
Unclaims the CleverSlot, making it available for other actors.

### GetAction
Retrieves the current action associated with the CleverSlot.

ClearLastUsedActor
Clears the reference to the last actor that used the CleverSlot.