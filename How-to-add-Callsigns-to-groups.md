# Custom Name and the FactionManager
The easiest way to understand it is the Custom Name is for the Lobby Screen, and the FactionManager is for ingame identification.

It's recomended to set your mission up so the Custom name describes the group, and the FactionManager shows the "call-sign"

# How to add Callsigns to groups

1. Locate the group, and navigate to it's properties. Here you can set the Custom Name in the "Reforger Lobby" Category.

![image](https://github.com/user-attachments/assets/16cee5e8-9d1f-4be5-a514-04105110d487)

2. Add the "PS_GroupCallsignAssigner" component to the group. Leave this for now. Just know that each of your groups should have this.

![image](https://github.com/user-attachments/assets/f81f6aaa-ca5f-4720-9533-6f5b4b9b3d56)

3. Understand the FactionManager Callsigns
 Note that sometimes the FactionManager is not named "FactionManager_Editor_1", sometimes it's some odd uuid like "648E5A614DD6F9A7". But you can always find it by the class "SCR_FactionManager"

![image](https://github.com/user-attachments/assets/372c7e02-6f02-4199-b932-38db0db3a99c)

3.1 tst
![image](https://github.com/user-attachments/assets/85213abb-b53e-46e9-9d39-2158eceba250)




Example
![image](https://github.com/user-attachments/assets/89de40c2-d375-4bec-8685-e60bfa11224a)



