# Welcome to the CleverObjectsDocumentation wiki!

The Clever Objects system is a custom implementation similar to Unreal Engine’s Smart Objects, designed to allow both AI NPCs and Players to interact with in-game objects through predefined slots. Unlike Unreal’s SmartObjects, Clever Objects supports non-AI characters and doesn't require WorldPartition to be enabled and is in general not as complicated.

Clever Objects facilitates dynamic behaviors where NPCs or players perform actions such as sitting in chairs, using computers, or sleeping in beds. These actions are slot-based and defined through GameplayTags, which help govern the conditions under which certain NPCs or players can interact with these objects. For example, only security NPCs can occupy "Guard" slots, while engineers may use slots tagged for "Computer Interaction."

The system also allows developers to add additional conditions via interfaces, such as restricting the use of a bed during the day or ensuring users can unlock all doors leading to a Clever Object.

***

# Core Workflow:

Define Slots on Actors:

Add the CleverSlot component to objects (e.g., chair, bed) to create an interactive "slot."
Specify the action to perform when the slot is used (e.g., sit down).

Actors Claim and Use Slots:

Characters (NPCs or players) with the CleverObjectsUser component can Claim and then Use CleverSlots.
Slots are searched and claimed based on GameplayTags in CleverUserComponent and/or CleverSlot, ensuring only certain types of users can use specific slots.

Action Execution:

When a slot is claimed, an associated CleverAction is triggered, which controls the behavior (e.g., playing an animation).
The action continues for a defined duration or can end based on custom conditions.

Dynamic Conditions:

Using CleverObjectsInterface and CleverUserInterface, developers can add extra conditions (e.g., time of day or access to doors) for when slots can be used.

Subsystem Management:

The CleverObjectsSubsystem manages all active slots and allows the system to search for available slots and match them with eligible users using GameplayTags in real time.
