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
select our Class on the slot

![image](https://github.com/user-attachments/assets/3b07db45-66bb-465b-bec9-16a625cbab78)

