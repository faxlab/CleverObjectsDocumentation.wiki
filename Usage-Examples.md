# Simple Actor with Clever Slot

For a simple actor with clever slot like computer desk:

Create an Actor, add your meshes and add CleverSlot component

![image](https://github.com/user-attachments/assets/953a9a39-037e-4129-9307-ec4ad0563f5f)
***
Adjust its overlap radius (good practice is to make sure overlap volume is intersecting with NavMesh)

![image](https://github.com/user-attachments/assets/bd3f592e-5876-42a2-b923-de8a3cc7bbfa)
***
Next step is to create action that will be used when user uses the slot. In this case we want to play an Animation Montage of using the computer. We will use CA_MoveAndPlayMontage CleverAction class

![image](https://github.com/user-attachments/assets/27a044e6-8f28-4821-930b-c604ef9d08e2)

Set the Montage

![image](https://github.com/user-attachments/assets/01768d6e-c6e1-4538-a6bd-1c7097c412c1)

***
Select our Class on the slot and lets test it out by selecting AutoClaimOnOverlap and AutoUseWhenClaimed. This will make our character do the action when we overlap with the slot.

![image](https://github.com/user-attachments/assets/66f307c3-c788-49b2-bd79-49850221ea5e)
![UnrealEditor_vkU3AAFU09](https://github.com/user-attachments/assets/4097c6f1-f4fb-4c55-8283-ba5a137fe94a)

***

# GameplayTags

To tell which certain users can use what certain objects CleverObjectsSubsystem uses GameplayTags. Both on CleverObjectsUser component in our Characters and on the CleverSlot.

![image](https://github.com/user-attachments/assets/b7e7391a-f910-4649-b16f-bc1fa56e4e6d)
![image](https://github.com/user-attachments/assets/91a4ed27-fba0-4a33-a906-50e05f6e304b)

CleverSlots also grant custom tags or their own tags during Occupied state or can grant them permanently
We can also add tags that all users can use to plugins settings in Project Settings or simply add them during gameplay via CleverObjectsSubsystem
![image](https://github.com/user-attachments/assets/625385d7-50e9-4ab1-bfe4-e5016d91d235)
![image](https://github.com/user-attachments/assets/db7ae39b-e7fd-4b69-ac9a-6c7214bbd154)


***

# AI Logic

## Behavior Tree

To make our NPCs go and actually use CleverSlots we need to make Behavior Tree and Behavior Tree Task

Here is an example of how a simple Behavior Tree looks

![image](https://github.com/user-attachments/assets/f4bec4e6-40f5-49a7-978e-e040e9c79fa6)

***

First we will find valid NavMesh location and move our character to the NavMesh using BTT_FindUnstickLocation. After that we find random location using BTT_FindRandomLocation move our NPC to add some randomness

Here is an example of how BTT_FindUnsticLocation works. This is a good practice to avoid our characters stopping if they walk off the navmesh

![image](https://github.com/user-attachments/assets/ec51e5cf-5189-4ec1-b0a4-60daed4ea747)

***
And then we can find CleverSlot for our NPC, claim it, move there and use it.
This is how BTT_FindAndUseCleverSlot works:
We use FindActorsWithSlotsForSpecificActor to find all slots withn radius from the location with GameplayTags from our NPCs and CleverSlots
![image](https://github.com/user-attachments/assets/4213557b-e037-4f5c-be1c-fd9e171e4d0c)

Bind to the Overlap event of CleverSlot and Claim it. We need to bind Overlap before we Claim the slot for a scenario when we claim the slot when our NPCs is already overlapping the slot.

![image](https://github.com/user-attachments/assets/bdfd5f54-6153-4575-a809-1dded0cb59ba)

We also need to bind to all other events from the CleverSlot for scenarios where if it gets Claimed or destroyed while we move towards it. Then move our NPC to the location of the slot

![image](https://github.com/user-attachments/assets/4f238e81-5ec1-4439-b498-3815032c6470)

Use the slot when we reach and overlap it

![image](https://github.com/user-attachments/assets/28e8f485-a479-4e37-9436-193e1c331f8f)

When the Action stops and out slot gets Unoccupied, we finish our task successfully

![image](https://github.com/user-attachments/assets/53439e97-0ea2-4b7e-a6b4-ca3cd73bc2ca)

Here is full Blueprint code https://blueprintue.com/blueprint/2nam6_88/

***

## State Tree

State trees can be done in same way like Behavior Tree. 
Here is an example of how State Tree looks:

![image](https://github.com/user-attachments/assets/e9983c95-49bf-499f-9bf2-ede3af8d3c84)

The Blueprint code is pretty much the same like from Behavior Tree
Here is the code for STT_FindAndUseCleverObject https://blueprintue.com/blueprint/j2f2dxoh/

### Important note:

All bound events have to be unbound when task finishes or as soon as possible because task objects don't get destroyed after task finishes. 

![image](https://github.com/user-attachments/assets/3d05ef3e-f3a3-4eda-a22c-cc96c03e7f96)

***

# Custom conditions

We can use CleverObjectsInterface for objects and CleverUserInterface for NPCs to create certain use conditions based on for example time of day or if player has access to certain room.

## Custom condition for object

To use these interfaces we must Add them in our Class Defaults:

![image](https://github.com/user-attachments/assets/dee2f3b9-9ba3-4599-bae5-28cbdd82eb03)


Then we override the Function CanActorWithSlotsBeUsedByAnActor:

![image](https://github.com/user-attachments/assets/fd19a86b-a884-4c83-a700-42fd05cb0345)

Lets see how logic in BP_StudioLight works. It will output False if it is day and True if it is night. Also If it is off and it is day, it will output false and vice versa. During day/night cycle NPCs will turn on or off lights if its day or night. This check is performed when finding slots for actors or trying to use them.

Here is how BP_StudioLight is handling request if it can be used:

![image](https://github.com/user-attachments/assets/bee2f105-f115-49a2-871e-b39108e0d2dd)

***

## Custom condition for NPC

We can also perform this check based on NPCs properties. For example can it go through all doors to reach a slot.

For that we implement CleverUserInterface for our NPC and override the CanUserUseCleverSlotOnAnActor

![image](https://github.com/user-attachments/assets/b745d52d-ffd4-43fa-aa7a-70acc1ae70eb)

In this case we are checking if the NPC can reach the Slot based on custom Sectors logic involving going through different sectors doors

![image](https://github.com/user-attachments/assets/9b0e04db-b0c8-4e6c-8aba-11b2d0d158cf)

