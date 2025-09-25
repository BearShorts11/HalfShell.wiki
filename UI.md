This is the page for all things UI: scripts, aesthetics, animations, etc.

# Shell Selection Menu
_Last updated 9/19/2025_

The Shell Selection wheel is a pop-up menu that allows the user to deliberately choose what shells they want to load into the shotgun tube. The Shell Selection Wheel disables camera movement, activates the cursor, and slows real-time to a fraction of its normal value. There are several buttons around the wheel. Selecting one button will load the shell into the "queue". Hovering over a button will highlight it and present the corresponding Shell Name in the center of the wheel.

The menu can be accessed by holding down [TAB] and will disappear after [TAB] is released.

<img width="479" height="440" alt="image" src="https://github.com/user-attachments/assets/9a922fdc-527e-40d7-95fe-ea045d1fe31d" />

Early Iteration 1

***

## Essential Scripting
1. In the canvas for each Scene, the individual buttons must be set to trigger **OnClick()**, grabbing the **Player Object** from the scene and calling the respective Shell Loading Method (e.g. **"AddBuckshot()"** for the Buckshot Button")

<img width="253" height="254" alt="image" src="https://github.com/user-attachments/assets/38aebd42-974f-4acf-894f-cbd302b7f2c2" /> <img width="387" height="146" alt="image" src="https://github.com/user-attachments/assets/773f788f-4034-4bcb-9766-5a02c6543651" /> 

2. Both the **Shell Selection Wheel** and the individual **Shell Buttons** require an animator and their respective scripts to work. Each Shell Button requires an **Event Trigger** component that is linked to the animator.

3. Animation times and speed must be set by directly modifying the various animations.

4. **ALL ANIMATOR COMPONENTS MUST BE SET TO "UNSCALED TIME"**. This is so the UI is not affected by the time dilation and will always run at normal speed.

<img width="433" height="196" alt="image" src="https://github.com/user-attachments/assets/ab7753aa-aa92-45d5-821b-0793846eb34f" />

5. In each Shell Button, set the "Item Text" field to be the central text inside the Shell Selection Menu.

<img width="399" height="66" alt="image" src="https://github.com/user-attachments/assets/476532a8-3cff-4db7-bfd9-35245c1f8e82" /> 
<img width="281" height="69" alt="image" src="https://github.com/user-attachments/assets/f7de7801-bd95-4cf3-8c37-15832749e520" />

6. The **Time Dilation** values and methods are not located within the UI scripts. They are located within the **Player Behavior** script and are linked to the **Update()** method, which constantly checks if the player is pressing the input key ([TAB]). The value can be tweaked in-editor under **"Slowed Time"** within the **Player** object.

<img width="417" height="79" alt="image" src="https://github.com/user-attachments/assets/b2a0fb4a-209a-46c5-8b83-046e7403dc67" />

***

# Player Shooting & UI Components
<img width="455" height="279" alt="image" src="https://github.com/user-attachments/assets/ccd9e17f-193f-41c8-a8d1-3c63a6236fef" />

The PlayerShooting.cs script has several Serialized Fields which are used to change & update UI components. Most components are named to be easily understood. For example, the fields **Single Shot Crosshair** and **Multi Shot Crosshair** are named the same as their UI counterparts. All UI can be found under the Canvas component in the Hierarchy. Components are shown below: 

<img width="1479" height="500" alt="image" src="https://github.com/user-attachments/assets/09587d8e-c1c9-420a-8330-27157591f506" />

1. Crosshairs are in the middle of the screen. Only one crosshair should be active at a time. The default active crosshair is the Single Shot Crosshair due to it's small size.

<img width="1919" height="600" alt="image" src="https://github.com/user-attachments/assets/ea79e1c0-eac8-4610-87b9-c15d068db9cb" />

2. MagazineUI displays what shells are in the chamber. All shells are children of the MagazineUI component. **All shells should be set as not active by default.** Shell display is controlled by the PlayerShooting script. The MagazineUI component pairs with the Magazine UI field in the PlayerShooting script.

3. ChamberUI displays what shell is currently in the chamber. Like MagazineUI, updates to Chamber UI are via the PlayerShooting script. Chamber Shell is a child of ChamberUI and corresponds to the Chamber Shell field in the PlayerShooting script. 
