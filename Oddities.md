This is where i add random issues.

## Missing Scenario ID
If a mission does not have a Scenario ID on https://reforger.armaplatform.com/workshop/62D55563549DA97A/scenarios, that mission cannot be loaded on the server.

<img width="845" height="291" alt="image" src="https://github.com/user-attachments/assets/38f7f61c-ce74-41c8-acaf-9b60da25a34e" />

The Scenario ID comes from the .conf file in `gc-reforger-missions\Missions\{Author}\{MissionName}.conf`

To Fix:

Right click and select `Register`. (If you don't have the Register option, then it's something completely different.)
`RESOURCES    : Resource file successfully registered (C:/Users/Perfk/Documents/GitHub/gc-reforger-missions/Missions/Perfk/NagalamTrafficJam.conf)`

Another sign that it worked is that the .meta file will have been updated

<img width="585" height="107" alt="image" src="https://github.com/user-attachments/assets/9ca36054-5193-4d8e-97f9-bfeda5ea4ca5" />



Once merged with GC, and missions have been pushed, your missions should now have a Scenario ID again