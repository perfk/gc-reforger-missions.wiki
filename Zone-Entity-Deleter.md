The 

The Entity Deleter can be added to your mission by dragging the "PK_EnityDeleter" object into the gameworld.
Ensure you are on the "Create" list, and not the "Hirearchy". If you don't have the Create list, check if it's selected under "window"
![image](https://github.com/user-attachments/assets/547857f7-caf8-470e-9f6e-06baa5bc2caa)

Currently the only property that can be changed is the radius the game will remove objects from. Sadly some prefabs have large bounding boxes so may be removed even though it looks fine in the editor. So you may need to play around with the radius, or try adding the component "PK_EntityProtectorComponent"
![image](https://github.com/user-attachments/assets/bf5e6afe-e1fa-4b09-a9b0-5f40fb50b35f)


![image](https://github.com/user-attachments/assets/998d0b26-e0d9-4caa-b22b-fa07f3413b8d)


![image](https://github.com/user-attachments/assets/40fddf68-3a8e-4d85-a2f7-b45893891a05)

Now, if you have prebabs you don't want to have removed, you can add the "PK_EntityProtectorComponent" to the prefab
![image](https://github.com/user-attachments/assets/9279ebf8-b556-486b-b772-568ad2ac076b)

![image](https://github.com/user-attachments/assets/f14a53fc-47e6-4080-9c2c-3d70a491e6c4)

