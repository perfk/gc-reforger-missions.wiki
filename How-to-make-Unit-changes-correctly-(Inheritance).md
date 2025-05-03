If you want to make changes to a unit's gear, name or any other setting you have two options
Both are solid options but have different impact.

## Duplicate
If you duplicate to "GlobaclConflictsMissions" This makes a local copy of the prefab. Any updates made to the original prefab in GlobalConflictsUnits will not be updated on your duplicated version.

> Please move it so it's under "GlobalConflictsMissions/worlds/[YourName]/[MissionName]" 

This is great if you want to have 100% control, but it also means that if something breaks and the dev of the unit fixes the problem. Only missions that use Inherit will be fixed. You will be required to update your mission.

## Inherit (Recommended)
If the Inherit option is not available, see the guide below to add it.

If you Inherit, a "reference" is created that you can have local. It will only contain the changes that you make to the unit. This means that if a change is made to the prefab in GlobalConflictsUnits, your local Prefab will also inherit that change. This is great when you just want to make small changes and is the recommended way to work.

> Please move it so it's under "GlobalConflictsMissions/worlds/[YourName]/[MissionName]/Prefabs/Groups or Characters" If it's a change you want to use in multiple missions, feel free to add a Prefab folder under /[YourName]/ for easier organisation


# How to enable "Inherit"
You can only Inherit from modpacks where you have the "soruce files" locally.
> This statement may not be 100% true. The main takeawy is if you don't have the Inherit option. The below should add it, if you already have the Inherit option. you can skip this. Just double check that any changes you make are only in the "GlobalConflictsMissions" repository

1. Fork https://github.com/Global-Conflicts-ArmA/gc-reforger-units/fork to your local Github account.

2. Clone the repository to your computer

![image](https://github.com/user-attachments/assets/41087a5b-4280-4aba-8ae6-e9ef3d66ad0a)

3. Open Reforger Tools, in the launcher click "Add project" and "Add Exsting Project"

![image](https://github.com/user-attachments/assets/531ca73c-8d92-49b2-b2ff-3e406689008f)

4. Navigate to the addon.gproj file where you cloned the github repository to.

![image](https://github.com/user-attachments/assets/6376e229-19b1-49a0-bb8b-38882d4a2f99)

5. Add "Global Conflicts Units" to the "Global Conflicts Missions" project by right clicking on "Global Conflicts Missions" and selecting "Open with Addons"

![image](https://github.com/user-attachments/assets/4d15a844-5198-4dc3-8311-dc94ea4bbd01)
6. Tick "Global Conflicts Missions", there will be two options. If you mouse over them, they will show the location on your drive. Tick the you cloned.

![image](https://github.com/user-attachments/assets/23c9ea59-8621-465a-8efe-2778e82eabfb)

7. Now open the "Global Conflicts Missions" project, and it the "Inherit" should now be avaible for prefabs in the "Global Conflicts Units" list

![image](https://github.com/user-attachments/assets/c186f0af-4a0d-4a48-ae6d-6f19d1421985)

# Examples

## How to change the name of a Character on the Lobby Screen

1. Locate the Prefab in the Resource Browser
2. Inherit and move to "GlobalConflictsMissions/worlds/[YourName]/[MissionName]/Prefabs/Groups or Characters"
3. From the Resource Browser drag out the prefab that you moved.
4. Locate "SCR_EditableGroupComponent" or "SCR_EditableCharacterComponent" and the "Name" option under "Visualization"
5. Make changes as you want and click "Apply to Prefab"
6. Remove the prefab you dragged into the world.
7. Find the group and replace Unit Prefab slots with your version

Se video example: https://youtu.be/SmQQiXAvje8

## How to add extra gear to Character

1. Locate the Prefab in the Resource Browser
2. Inherit and move to "GlobalConflictsMissions/worlds/[YourName]/[MissionName]/Prefabs/Groups or Characters"
3. From the Resource Browser drag the prefab that you moved.
4. Locate "SCR_InventoryStorageManagerComponent" 
5. Make changes as you want and click "Apply to Prefab".
6. Remove the prefab you dragged into the world.
7. Find the group and replace Unit Prefab slots with your version

Se video example: https://youtu.be/TDT9tQRr4YA



