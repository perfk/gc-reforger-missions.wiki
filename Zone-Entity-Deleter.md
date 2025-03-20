# Adding the Entity Deleter to Your Mission
* Drag the "PK_EnityDeleter" object into the gameworld.

If you don't see the Create list, check if it's selected under "Window".
![image](https://github.com/user-attachments/assets/547857f7-caf8-470e-9f6e-06baa5bc2caa)

![image](https://github.com/user-attachments/assets/998d0b26-e0d9-4caa-b22b-fa07f3413b8d)
![image](https://github.com/user-attachments/assets/40fddf68-3a8e-4d85-a2f7-b45893891a05)

# Configuration
* The only adjustable property is the radius for object removal.
* Note: Some prefabs have large bounding boxes and may be removed even if they appear fine in the editor.
You may need to experiment with the radius or use the "PK_EntityProtectorComponent".

# Adding Protector Component
To prevent specific prefabs from being removed:

* Add the "PK_EntityProtectorComponent" to the prefab.

![Example 1](https://github.com/user-attachmene 2](https://github.com/user Protecting Prefabs from Deletion

If your prefab contains other prefabs, add the component to all of them.

Currently, it's not possible to add components to multiple prefabs simultaneously.
![image](https://github.com/user-attachments/assets/9279ebf8-b556-486b-b772-568ad2ac076b)

![image](https://github.com/user-attachments/assets/f14a53fc-47e6-4080-9c2c-3d70a491e6c4)

# Known issues
- Currently adding vehicles under the PK_EnityDeleter seems to crash the game.