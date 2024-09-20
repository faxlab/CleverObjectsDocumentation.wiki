# Simple Actor with Clever Slot

For a simple actor with clever slot like computer desk:

Create an Actor, add your meshes and add CleverSlot component
![image](https://github.com/user-attachments/assets/953a9a39-037e-4129-9307-ec4ad0563f5f)

Next step is to create action that will be used when user uses the slot. In this case we want to play an Animation Montage of using the computer. We will use CA_MoveAndPlayMontage CleverAction class that is designed to do just that
![image](https://github.com/user-attachments/assets/27a044e6-8f28-4821-930b-c604ef9d08e2)
![image](https://github.com/user-attachments/assets/8a24abe0-202f-45dc-8453-4fd998d403b5)



select ActionClass 
![image](https://github.com/user-attachments/assets/3b07db45-66bb-465b-bec9-16a625cbab78)
Adjust its overlap radius (good practice is to make sure overlap volume is intersecting with NavMesh)
![image](https://github.com/user-attachments/assets/bd3f592e-5876-42a2-b923-de8a3cc7bbfa)
