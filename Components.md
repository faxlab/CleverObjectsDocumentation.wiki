## 1. CleverSlot Scene Component
This is the primary component added to an actor (e.g., a chair or bed) to define the slot that can be used. A CleverSlot claims the slot when it's available and allows actors to perform actions associated with it, such as sitting, sleeping, or interacting with other objects.

![image](https://github.com/user-attachments/assets/693a22ab-d90f-49c1-a260-2fbacbcd983f)
![image](https://github.com/user-attachments/assets/f1f7b47a-25bc-4abc-8737-aac0d9832565)
![image](https://github.com/user-attachments/assets/064d22e5-482d-4142-b279-da5a1e93f5e9)
![image](https://github.com/user-attachments/assets/a0ff9e4d-b00f-4a51-a024-f0be6c9d1b5f)


### Settings:

* ActionClass: The class of the action performed when the slot is used.
* ActionDurationOverride: Optionally override the action's duration.
* ActionDurationVarianceOverride: Override variance in the action's duration.
* bCanBeUsedTwiceInARowBySameActor: Determines if the same actor can use the slot consecutively.
* AcceptableNavigationRadius: The radius for navigable area around the slot.
* bUseBoxCollision: Enable box collision for slot interactions.
* BoxCollisionSize: Specify the size of the box collision area.
* bAutoUseWhenClaimed: Automatically use the slot when claimed.
* bAutoUseOnlyAI: Restrict auto-use of the slot to AI characters only.

### Event Dispatchers:

* OnSlotOccupied: Triggered when the slot is occupied.
* OnSlotUnoccupied: Triggered when the slot is unoccupied.
* OnSlotClaimed: Triggered when the slot is claimed.
* OnSlotUnclaimed: Triggered when the slot is unclaimed.
* OnSlotOverlapped: Triggered when another object overlaps with the slot.

***

## 2. CleverAction Object
This object defines the specific action to be executed when a CleverSlot is occupied, such as playing an animation or triggering game logic. Actions automatically start when the slot is claimed and can finish based on specified durations or when manually triggered.

![image](https://github.com/user-attachments/assets/c21d8775-164f-4390-82a5-a1bc665a9863) 
![image](https://github.com/user-attachments/assets/62e1b09e-6f6e-40be-835c-477c09cac13a)



### Settings:

* MySlot: The reference to the associated CleverSlot.
* bIsActionStarted: A flag indicating if the action has started.
* Duration: The duration for the action.
* DurationVariance: The variance in action duration.

### Events:

* OnActionStart: Called when the action begins.
* OnActionFinish: Called when the action finishes.
* OnActionTick: Continuously triggered throughout the action (e.g., for updates every frame).

***

## 3. CleverObjectsUser Component

This component is added to players or NPCs to enable interaction with CleverSlots. It contains a tag container that determines which slots the actor can interact with and manages the claiming and usage of slots.

![image](https://github.com/user-attachments/assets/253be396-0563-44d1-8fe3-5888d960b88f)
![image](https://github.com/user-attachments/assets/66065298-8b08-457c-a0f5-d0fda69cfa2e)



### Settings:

* CleverUserTags: Gameplay tags used by this user (e.g., "Engineer" or "Security").
* SlotMustHaveAllTags: The tags a slot must possess to be usable by this user.
* SlotMustHaveAnyTags: The tags the slot can have for partial compatibility.
* SlotsCantHaveTags: Tags the slot should not have to be used by this user.
* CleverSlotReference: Reference to the slot the user is attempting to use.
* ClaimedCleverSlotReference: Reference to the currently claimed slot.

### Event Dispatchers:

* OnUserClaimed: Triggered when the user claims a slot.
* OnUserOccupied: Triggered when the user occupies a slot.
* OnUserUnclaimed: Triggered when the user unclaims a slot.
* OnUserUnoccupied: Triggered when the user unoccupies a slot.

***

## 4. CleverObjectsSubsystem

The CleverObjectsSubsystem manages all active CleverSlots and handles the search and retrieval of available slots for actors. It maintains references to all slots within the game world and provides functionality to find available, occupied, or nearest slots based on various conditions.
All needed functions are rerouted through CleverObjectsBPFuncLib Function library so you don't need to get the CleverObjectsSubsystem everytime.

![image](https://github.com/user-attachments/assets/ee936df3-6cfc-46c2-90a1-1d23aadecd49)

### Subsystem Features:

AllUsersCanUseTags Container: Contains a set of tags that all users can use. This tag container can be updated at runtime to include additional tags that all users are allowed to use.

***

## CleverObjectsBPFuncLib Function Library

![image](https://github.com/user-attachments/assets/5fc46062-fd9e-4d01-80ab-20eae776039a)


Functions to use:

* UseCleverSlot: Uses a CleverSlot with an actor, optionally overriding the duration
* FindUsableCleverSlotsOnAnActor: Finds usable CleverSlots on a specified actor
* StopUsingCleverSlot: Stops using a CleverSlot, with an option to specify if it was successful
* FindActorsWithCleverSlots: Finds actors with CleverSlots within a specified radius and other criteria
* IsActorUsingCleverObject: Checks if an actor is using a CleverObject
* CanUserUseCleverSlot: Checks if an actor can use a specified CleverSlot
* StopAllCleverSlots: Stops all CleverSlots, with an option to specify if it was successful
* StopUsingCleverSlots: Stops using multiple CleverSlots for multiple actors, with an option to specify if it was successful
* UnclaimCleverSlots: Unclaims multiple CleverSlots for multiple actors
* GetAllCleverSlots: Gets all CleverSlots
* GetAvailableCleverSlots: Gets available CleverSlots based on specified tags
* GetOccupiedCleverSlots: Gets occupied CleverSlots based on specified tags
* FindActorsWithSlotsForSpecificActor: Finds actors with slots for a specific actor within a specified radius and other criteria
* GetClosestCleverSlotFromActorsWithSlots: Gets the closest CleverSlot from a list of actors with slots based on a specified location

***

## Interfaces:

![image](https://github.com/user-attachments/assets/a5d9eaf7-4ca1-4bfa-8099-5051fd15889d)

### 1. CleverObjectsInterface
Used by actors (such as beds or chairs) to add logic for whether a slot can be used by an actor. The interface is typically used to handle special conditions such as the time of day or other environmental factors.

Function:

CanActorWithSlotsBeUsedByAnActor (bool): Checks whether the actor with slots can be used by a specific actor. For example, if it’s day, you may prevent a bed from being used.

![image](https://github.com/user-attachments/assets/5386f58c-191c-4ab0-b7e4-02bd46b8bdb7)

### 2. CleverUserInterface
Used by actors like NPCs or players to add custom logic when interacting with CleverSlots. This is typically used to check conditions such as whether the user has access to certain areas or if they meet specific requirements for using a slot.

Function:

CanUserUseCleverSlotOnAnActor (bool): Determines whether a user can interact with a specific slot based on various factors (e.g., can the user open all doors to reach the slot?).

![image](https://github.com/user-attachments/assets/f41f622d-3afd-44b1-b40c-1be0ea99073b)
