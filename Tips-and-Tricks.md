# Managing collisions with objects when doing actions or playing montages

During CA_MoveAndPlayMontage Action player is moved to something like a chair which normally has collision, so we need to disable character and the chair from colliding or else player will not move directly on the chair. 
So we can disable Characters Capsule from colliding with WorldDynamic objects (which in the example project, all Actors with Clever Slots are configured to have).
To do that, we can make a base class for our clever objects which will disable the collision when some actor starts using it.
To be able to detect when player stops colliding with CleverObjects we also have an array inside the character that contains all currently overlapping CleverObjects.

![image](https://github.com/user-attachments/assets/c4254956-e6af-4fcb-8609-052fe3ba5bcf)

After the end of the action, character will still be able to walk through the meshes, until the character stops colliding
When character exists CleverObject we see if there are no more CleverObjects overlapping and if so, we set capsule to block WorldDynamic again.

![image](https://github.com/user-attachments/assets/35241917-60a1-49a0-aaff-afd80cb454eb)

***

# Stopping character movement during Montages

To avoid our characters moving while the Montage is playing we can simply enable "Root Motion Animation" in Animation Asset Details

![image](https://github.com/user-attachments/assets/21d9e79d-9848-437f-825e-87709b130b50)

Or we can do it for all our animations at once using Edit Selection in a Property Matrix

![image](https://github.com/user-attachments/assets/c3f76230-3c87-43b6-819a-16c5aa7db584)
![image](https://github.com/user-attachments/assets/d5d91216-5a95-4e14-abd7-e7801d74aaab)

There is still some ability to move left like jumping, which we can check using Is Playing Anim Root Motion node 

![image](https://github.com/user-attachments/assets/7c5a13e0-15d0-4cb3-a5b1-3206731421d4)

***

# Debug Options

To enable or disable the slot Visual Mesh from showing, open Project Settings>Plugins>Clever Objects Settings and change Show Visual Mesh in Game 

![image](https://github.com/user-attachments/assets/b663e4d6-fa42-4050-af4f-c61482e08e6d)
![image](https://github.com/user-attachments/assets/ecdf3606-6020-4b13-b579-a2d382d9e180)
