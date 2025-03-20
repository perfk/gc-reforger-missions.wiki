# Adding the Entity Deleter to Your Mission
* Drag the "PK_EnityDeleter" object into the gameworld.

If you don't see the Create list, check if it's selected under "Window".
[[https://github.com/user-attachments/assets/547857f7-caf8-470e-9f6e-06baa5bc2caa|alt=octocat]]

![image](https://github.com/user-attachments/assets/547857f7-caf8-470e-9f6e-06baa5bc2caa)

![image](https://github.com/user-attachments/assets/998d0b26-e0d9-4caa-b22b-fa07f3413b8d)
![image](https://github.com/user-attachments/assets/40fddf68-3a8e-4d85-a2f7-b45893891a05)

Confiration: 
* The only adjustable property is the radius for object removal.
Note: Some prefabs have large bounding boxes and may be removed even if they appear fine in the editor.
You may need to experiment with the radius or use the "PK_EntityProtectorComponent".



![Example 1](https://github.com/user-attachmene 2](https://github.com/user Protecting Prefabs from Deletion

To prevent specific prefabs from being removed:

Add the "PK_EntityProtectorComponent" to the prefab.

![Adding Protector Component](https://github.com/user-attachmentsor Component Added](https://github.com/usetant Notes:

If your prefab contains other prefabs, add the component to all of them.

Currently, it's not possible to add components to multiple prefabs simultaneously.



The Entity Deleter can be added to your mission by dragging the "PK_EnityDeleter" object into the gameworld.
Ensure you are on the "Create" list, and not the "Hirearchy". If you don't have the Create list, check if it's selected under "window"


Currently the only property that can be changed is the radius the game will remove objects from. Sadly some prefabs have large bounding boxes so may be removed even though it looks fine in the editor. So you may need to play around with the radius, or try adding the component "PK_EntityProtectorComponent"
![image](https://github.com/user-attachments/assets/bf5e6afe-e1fa-4b09-a9b0-5f40fb50b35f)




Now, if you have prebabs you don't want to have removed, you can add the "PK_EntityProtectorComponent" to the prefab
![image](https://github.com/user-attachments/assets/9279ebf8-b556-486b-b772-568ad2ac076b)

![image](https://github.com/user-attachments/assets/f14a53fc-47e6-4080-9c2c-3d70a491e6c4)

Note that if your prefab contains other prefabs, all of them must have the component added. And no, currently it's not possible to add components to multiple prefabs at once. 
