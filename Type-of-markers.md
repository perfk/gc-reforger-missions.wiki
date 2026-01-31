# Types of Markers

Here's a breakdown of the different marker types available.

---

## `EditableMarker.et`
This marker type is for editable map markers.

| Type | Example |
| :--- | :--- |
| **Standard** | ![image](https://github.com/user-attachments/assets/735df3a8-578e-4cdf-aaac-c5e794bf679c) |
| **Mouse Over** | ![image](https://github.com/user-attachments/assets/bc3c11dc-c408-43f4-8362-f02ad95a1903) |
| **With 90-degree Angle**<br>(Set "Change Angle Y" to 90) | ![image](https://github.com/user-attachments/assets/5e8853bc-ab2f-4864-b1fd-742772b649bf) |

---

## `Slotmarker.et`
> **Note:** These must be inside an `area.et` to function.

| View | Example |
| :--- | :--- |
| **Default (Standard)** | ![image](https://github.com/user-attachments/assets/462895f7-e7e8-45aa-a549-19d7ec31d140) |
| **Default (Custom)** | ![image](https://github.com/user-attachments/assets/97a02356-25f9-4771-8e97-6b34239188a3) |
| **Zoomed Out**<br>(Text disappears) | ![image](https://github.com/user-attachments/assets/1e1f8f1d-522a-4c46-82c1-82c96a95ed6a) |
| **Mouse Over**<br>(Left is standard, right is custom. Custom does not have the extra text.) | ![image](https://github.com/user-attachments/assets/fcfa9258-708a-482d-8014-25c166a2c1db) |
| **Other Examples** | ![image](https://github.com/user-attachments/assets/25b770e4-81fd-4a77-9d74-a4b18155f292) <br> ![image](https://github.com/user-attachments/assets/37d88fd8-341a-4934-8f81-2de5a696ea4d) |

---

## Tills Framework Markers

### Custom Image
- Make sure you read https://github.com/Global-Conflicts-ArmA/gc-reforger-missions/wiki/Mission-guidelines#images before adding images to your mission

1.  Add an `EditableMarker.et`.
2.  Drag your JPG into your world's mission folder. It will ask you something; say yes.

![image](https://github.com/user-attachments/assets/c1b59a1f-0c3e-422a-8cef-7b8f90bf7458)

This will create an `.edds` file:

![image](https://github.com/user-attachments/assets/7c7a5d21-c2ea-4048-8e5e-302879364108)

The `.edds` file path is what you add to "Image Set" and "Image Glow" in the marker's properties:

![image](https://github.com/user-attachments/assets/d8908807-a241-493d-b4b7-e2764cd36851)


### Map overlay - Map Lines

TILW_MapShape.et, This can make lines and overlay an area.

1. Grab TILW_MapShape.et from the Resource Browser and place it where you want one of the corners of the overlay
2. Select the Vector Entity Tool (hotkey "V") and Shift click where you placed the MapShape.et (it's not important that it's 100% on top, it just makes it easier to move it around if needed)
3. Now Shift click where you want the map overlay spline to be. It can has as many points as you want.

<img width="689" height="695" alt="image" src="https://github.com/user-attachments/assets/3835463b-4509-4097-87c9-e91b65d77575" />

<img width="971" height="410" alt="image" src="https://github.com/user-attachments/assets/d5e1ea1f-ca77-4f03-a094-6cfa98d137b7" />

<img width="361" height="399" alt="image" src="https://github.com/user-attachments/assets/16aa217f-64ad-429e-84e8-6c70201a51f5" />



---

## `SCR_MapDescriptorComponent`

This component controls map marker visibility based on zoom.

![image](https://github.com/user-attachments/assets/25029b53-ebe4-4fd4-814d-92fd137311b7)

*At +1 zoom, `Name Generic`, `Name Hill`, and `Name Water Minor` disappear.*

This can be done in two ways:
Option 1 - Find any of the many existing map markers and copy it.
Option 2 - Create a `GenericEntity` and add the `SCR_MapDescriptorComponent` to it.

![image](https://github.com/user-attachments/assets/ec977272-e795-4b9d-afad-810f652bcf75)



Type of markers you could put on your map
- FLET - Forward Line of Enemy Troops (This will make it clear when players will encounter enemies)
- FLOT - Forward Line of Own Troops (Can be used if you want to make it clear an area is safe to travel through)
