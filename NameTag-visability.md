Nametags are by default showed to any faction that is friendly to your unit.

**_Note that i have not tested this on a live server only through peer tools._**

Seems like we have 4 options when it come
* Faction Manager
* PS_GameMode_Lobby
* TagComponent
* SCR_NametagConfigComponent

# Faction Manager
[<img width="415" height="264" alt="image" src="https://github.com/user-attachments/assets/333d8600-1f19-4bf1-8ae9-79980b59fd8b" />](https://github.com/user-attachments/assets/333d8600-1f19-4bf1-8ae9-79980b59fd8b)

Default faction manager setup.

Civ is friendly to all

[<img width="1321" height="1050" alt="image" src="https://github.com/user-attachments/assets/bac5978e-9c86-4531-ac33-59401b15a96f" />](https://github.com/user-attachments/assets/bac5978e-9c86-4531-ac33-59401b15a96f)

[<img width="833" height="300" alt="image" src="https://github.com/user-attachments/assets/cbac963b-71cc-494e-9487-af9430b17697" />](https://github.com/user-attachments/assets/cbac963b-71cc-494e-9487-af9430b17697)

As seen here, Civ is friendly to both US and RUS, so they can see the names of both.
And RUS is not friendly to US, so they can't se their nametag and vice versa

[<img width="580" height="318" alt="image" src="https://github.com/user-attachments/assets/4cf868a9-6ab7-49e4-8bfd-608ac9991833" />](https://github.com/user-attachments/assets/4cf868a9-6ab7-49e4-8bfd-608ac9991833)


_Quick note, this also handles how AI react, if we removed US from the CIV friendly faction list, and added CIV to the US list. US would see CIV as friendly, but the CIV AI would still be afraid of the US and run away._

# PS_GameMode_Lobby
Nametags can be completly turned off by unticking this:

[<img width="707" height="424" alt="image" src="https://github.com/user-attachments/assets/4fa4ffd8-9250-4d44-b9ef-a9ebad5dc41e" />](https://github.com/user-attachments/assets/4fa4ffd8-9250-4d44-b9ef-a9ebad5dc41e)

# TagComponent
The character prefab will most likely have a TagComponent, here the tag can be turned off. The unit can still see Nametags, but no one can see the units Nametag. _Remember if you go down this route, that you most likely need to make a inherited Charather prefab._

[<img width="697" height="441" alt="image" src="https://github.com/user-attachments/assets/e4c21148-9eb5-4bba-b30e-67acc74d086e" />](https://github.com/user-attachments/assets/e4c21148-9eb5-4bba-b30e-67acc74d086e)

[<img width="973" height="301" alt="image" src="https://github.com/user-attachments/assets/009821fa-4fa1-4833-9b65-e58a51ca02b9" />](https://github.com/user-attachments/assets/009821fa-4fa1-4833-9b65-e58a51ca02b9)

# SCR_NametagConfigComponent
The nuclear option seems to be just turn of nametags for everything. That can bone in the SCR_NametagConfigComponent in the PS_GameMode_Lobby

[<img width="698" height="247" alt="image" src="https://github.com/user-attachments/assets/c06128a4-0f14-4473-907f-1e07f4f148a1" />](https://github.com/user-attachments/assets/c06128a4-0f14-4473-907f-1e07f4f148a1)

