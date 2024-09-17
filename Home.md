Welcome to the CleverObjectsDocumentation wiki!

The Clever Objects system is a custom implementation similar to Unreal Engine’s Smart Objects, designed to allow both AI NPCs and Players to interact with in-game objects through predefined slots. Unlike Unreal’s SmartObjects, Clever Objects supports non-AI characters and doesn't require WorldPartition to be enabled.

Clever Objects facilitates dynamic behaviors where NPCs or players perform actions such as sitting in chairs, using computers, or sleeping in beds. These actions are slot-based and defined through GameplayTags, which help govern the conditions under which certain NPCs or players can interact with these objects. For example, only security NPCs can occupy "Guard" slots, while engineers may use slots tagged for "Computer Interaction."

The system also allows developers to add additional conditions via interfaces, such as restricting the use of a bed during the day or ensuring users can unlock all doors leading to a Clever Object.

