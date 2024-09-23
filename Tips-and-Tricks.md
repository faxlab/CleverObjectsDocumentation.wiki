
During CA_MoveAndPlayMontage Action player is moved to something like a chair which normally has collision, so we need to disable character and the chair from colliding or else player will not move directly on the chair. 
So we can disable Characters Capsule from colliding with WorldDynamic objects (which in the example project, all Actors with Clever Slots are configured to have).
To do that, we can make a base class for our clever objects which will disable the collision when some actor starts using it.

![image](https://github.com/user-attachments/assets/c135e6fa-1219-4219-8c9e-e7fa00ef36b1)
