# Welcome to the RPG Footstep System Documentation.


## The footstep system is a constituent component-system from RPG Series, so it much likely will be included in big template.
The Footstep system allows you to play sound and visual effects during the movement of the character, depending on the surface on which he steps. 

What does this system offer compared to other similar ones? 
It Includes more than 300 high-quality footstep sounds, as well as lands sounds for each surface type. 
The list of surface types:
* Grass
* Metal
* Wood
* Dirt
* Concrete
* Carpet
* Deep Water
* Puddles
* Shallow
* Sand
* Grit
* Grave
* Mud

The system is also data-driven, so all the setup for each character type, leg and surface is carried out by Data Table. 

# Migrate to the Existing Project 
First, you need to migrate Physical Surfaces either with file DefaultEngine or manually. 
![image](https://github.com/user-attachments/assets/1f3310d4-cd7c-436d-bb2c-a4039284b0e1)

## Then you need to add BP_FootstepManager component, one for each leg. Each footstep component can be configured separately and all the data is loaded from Preset Data Table. 

![image](https://github.com/user-attachments/assets/3c140644-59f1-4b0f-8a0f-adbbc6930cfe)
![image](https://github.com/user-attachments/assets/a1f6e928-e116-4c63-801d-0f25f3011480)


Additionaly, you need to write a ball socket name for each leg in the Component details, it is neccessary for footprints.
## Footstep type can be determined by the Anim Notify or Track the speed of the character, if required and set to True.

![image](https://github.com/user-attachments/assets/6c006fea-16ca-4c3e-b1ae-f5b07eafe19f)
 
## Component Updates Transform on each tick and determine velocity state based on the Speed Range Table.

![image](https://github.com/user-attachments/assets/a139e801-7ab8-41d9-bd0c-b751dbc5c3ab)

Note: the speed value does not represent the walk speed from Character Movement Components, it calculates transform of the foot bone in the movement.

## Footstep Event is triggered by the Anim Notifies in the animation, Footstep Event is the main event that contains all the spawn logic: Sound, EFfect and Decal

![image](https://github.com/user-attachments/assets/2fbbac77-48f3-424a-b44a-8782e83823ab)

## Tweak the settings based on the current foot bone and footstep type

![image](https://github.com/user-attachments/assets/95f26e2c-239d-44e6-887a-1b7aa838b7c0)


### You can setup Anim Notifies in animation with the Anim Modifiers, Add MotionExtractor Anim Modifiers to character, it will make curves for each foot and then apply AddFootstep anim modifier. All you need is change right footstep bone name
![image](https://github.com/user-attachments/assets/b7aaf59c-f403-47f0-a86e-78343d0167c7)
 
![image](https://github.com/user-attachments/assets/7d67475d-a519-4fb9-9d09-aee5649e6f85)


## If you want to add a new Surface, you need to add Name of the surface in the NamedSurfaces variable (BP_FootstepManager). And then configure new surface within the Data Table

![image](https://github.com/user-attachments/assets/c51eae46-1d32-4d06-bd29-8cfed5e6d159)
