# Custom Name and the FactionManager
The easiest way to grasp this is that the Custom Name is used on the Lobby Screen, while the FactionManager is used for in-game identification. 

It's recommended to set up your mission so that the Custom Name describes the group and the FactionManager displays the "call-sign"

# How to add Callsigns to groups

1. Locate the group, and navigate to it's properties. Here you can set the Custom Name in the "Reforger Lobby" Category.

![image](https://github.com/user-attachments/assets/cba408a0-f1a1-4676-b431-b663fbcfc6e9)

2. Add the "PS_GroupCallsignAssigner" component to the group. Leave this for now. Just know that each of your groups should have this.

![image](https://github.com/user-attachments/assets/f81f6aaa-ca5f-4720-9533-6f5b4b9b3d56)

3. Locate the FactionManager and understand the property setup

 Note that sometimes the FactionManager is not named "FactionManager_Editor_1", sometimes it's some odd uuid like "648E5A614DD6F9A7". But you can always find it by the class "SCR_FactionManager"

![image](https://github.com/user-attachments/assets/372c7e02-6f02-4199-b932-38db0db3a99c)

Currently the Reforger Lobby suppports 13 factions out of the box. (Please note that Blufor/opfor as we know it from Arma 3 is not really a thing. Factions can be alligned or they can all be against each others.)

![image](https://github.com/user-attachments/assets/85213abb-b53e-46e9-9d39-2158eceba250)

Currently most of our factions are already added, just open each of the SCR_Faction and find the one your group is currently in. 
> note that some groups like the "Rangers_2019 " are in RHS_USAF, even though their prefab name is "US". So always check the groups faction. (note while this can be changed, it's much easier to just run with it's current faction.)

In this example am i using "Army_1980_Rifles", that are in the US faction.

![image](https://github.com/user-attachments/assets/3f15e7df-5817-4912-b6e9-ada46e60fe41)

So i will look for the SCR_Factions that for the US faction as defined in the "Faction Key".

Open the Callsign Info category

![image](https://github.com/user-attachments/assets/01196f04-c9be-4ee6-9a00-4883d08853ec)

Looking at the Callsign info, we have 3 cateogries
- Company Names
- Platoon Names
- Squad Names

Each of these lists start at 0 and will corrospond to their namesake in the PS_GroupCallsignAssigner

![image](https://github.com/user-attachments/assets/3f5c7ba4-5072-418a-88fc-ed8707c8577a)

We also need to look at the Callsign Group and Character Format.

%1 is from Company Names, #2 is from Platoon Names and #3 is from Squad Names

![image](https://github.com/user-attachments/assets/7815587c-7b96-490d-94f6-ac1cf7dc67bc)

Now we can understand that this group would be named "A 1'2"
> If you expected the last 2 to be a 1, remember each list starts from 0. So 0 would be 6, and 2 is 2.

![image](https://github.com/user-attachments/assets/e05f4c81-af59-473f-a75f-9f1b4a5d365f)



# The order
The order on the slotting list is also based on the PS_GroupCallsignAssigner.

# Putting it all togeather

![image](https://github.com/user-attachments/assets/7205c0ff-1650-4c60-8b8c-152f3f79959d)

> Only the "A 1'2" will be visible when you look at another player inside the mission.




# Example
![image](https://github.com/user-attachments/assets/89de40c2-d375-4bec-8685-e60bfa11224a)



