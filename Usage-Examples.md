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

# Behavior Tree

To make our NPCs go and actually use CleverSlots we need to make Behavior Tree and Behavior Tree Task

Here is an example of how a simple Behavior Tree looks

![image](https://github.com/user-attachments/assets/f4bec4e6-40f5-49a7-978e-e040e9c79fa6)

***

First we will find valid NavMesh location and move our character to the NavMesh using BTT_FindUnsticLocation. After that we find random location using BTT_FindRandomLocation move our NPC to add some randomness

Here is an example of how BTT_FindUnsticLocation works. This is a good practice to avoid our characters stopping if they walk off the navmesh

![image](https://github.com/user-attachments/assets/ec51e5cf-5189-4ec1-b0a4-60daed4ea747)

***
And then we can find CleverSlot for our NPC, claim it, move there and use it.
This is how BTT_FindAndUseCleverSlot works:
We use FindActorsWithSlotsForSpecificActor to find all slots withn radius from the location with GameplayTags from our NPCs and CleverSlots
![image](https://github.com/user-attachments/assets/4213557b-e037-4f5c-be1c-fd9e171e4d0c)

