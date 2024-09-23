
During CA_MoveAndPlayMontage Action player is moved to something like a chair which normally has collision, so we need to disable character and the chair from colliding or else player will not move directly on the chair. 
So we can disable Characters Capsule from colliding with WorldDynamic objects (which in the example project, all Actors with Clever Slots are configured to have).
To do that, we can make a base class for our clever objects which will disable the collision when some actor starts using it.
To be able to detect when player stops colliding with CleverObjects we also have an array inside the character that contains all currently overlapping CleverObjects.

![image](https://github.com/user-attachments/assets/c4254956-e6af-4fcb-8609-052fe3ba5bcf)

After the end of the action, character will still be able to walk through the meshes, until the character stops colliding
When character exists CleverObject we see if there are no more CleverObjects overlapping and if so, we set capsule to block WorldDynamic again.

![image](https://github.com/user-attachments/assets/35241917-60a1-49a0-aaff-afd80cb454eb)



