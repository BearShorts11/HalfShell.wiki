Any tricky code explain here. **This does not replace commenting your code.**

<details>

<summary> Notes & Reminders </summary>
Notes & Reminders:

* Separate functionality: only code that relates to a script should go in that script. Ex. enemy behavior code should not go in a game manager script
* Use summary on custom functions if it's confusing (/// to generate a summary) to explain what the function does or what parameters it needs

</details>


# Using Enemy Prefabs (WIP)

## Setting Patrol Points
Swarmer/Melee enemies can have list of waypoints or patrol points so they will move around & appear lively when not chasing the player.

<img width="1919" height="400" alt="image" src="https://github.com/user-attachments/assets/79c94892-a514-4522-96bb-84a3e1b0d606" />
Figure 1

**To Use:**
1. Create an empty GameObject. You can change the icon in the top left corner of the Inspector next the the object name so you can see it in world space with Gizmos on. (See Figure 2)
2. Add the empty game objects to the enemy's list **in the order you want the enemy to traverse them in** as seen in Figure 1

Enemies will loop through the list, traversing to each point, then starting at the top of the list once it has reached the end. An example of this loop can been seen in Figure 3

**IMPORTANT NOTE:** If you do not fill up all spaces of a list with a waypoint, it will throw an error. I have added a Debug.Log() error check right before it would hit that error, so check the Console as it will tell you exactly what's wrong. 

<img width="1919" height="400" alt="image" src="https://github.com/user-attachments/assets/32f46e01-1d6f-4290-a0c2-8c46472dd388" />
Figure 2
<br>
<br>

<img width="1063" height="557" alt="image" src="https://github.com/user-attachments/assets/e12a7722-7970-44eb-a690-477364be1bc9" />
Figure 3

## Ranged Enemies

<img width="1921" height="400" alt="image" src="https://github.com/user-attachments/assets/f3821c89-804c-4a3a-8bab-5225c739a0aa" />

Ranged enemies have 2 important variables: **Bullet prefab**, which is given the **EnemyBullet** prefab as shown, and **Fire Rate**. How often the enemy fires is determined by 1 / FireRate. Therefore a fire rate of 0.5 actually means the enemy shoots every 2 seconds. This can be adjusted by whatever feels right, just make sure you know decimal division! <sub>(hint, you can work backwards. Aka if you want it to fire every 5 seconds, divide 1 by 5 and the result is what you put in Fire Rate)<sub>

Shooting Points for ranged enemies work exactly the same as Waypoints for melee enemies when assigning them. However the behavior is different. A ranged enemy will go to the closest shooting point & shoot at the player. If the player gets too close, the enemy will find a new shooting point to shoot from in the list, currently randomly. 

<img width="1919" height="400" alt="image" src="https://github.com/user-attachments/assets/d98172bd-126d-41da-b7af-d2f48e5ecbe6" />
How fast the bullets go is determined by the **speed** variable in the EnemyBullet prefab. This can be adjusted to whatever feels right. 


<br>
<br>

<details>

<summary> Animation Event Handler </summary>

# Animation Event Handler (WIP)

This is a script component that you can attach to game objects that have an animator component using animations with events that call a method at a specific animation frame/time.

It can:
* Play Sounds
* Spawn particles

## PlaySound (string path)
It plays a one shot sound attached to the game object that has this component.
### Path
This utilizes FMOD's functions, to get a path to the sound event you want, you open up the FMOD Event browser from the FMOD menu bar located between Jobs and Services



<img width="335" height="109" alt="A screenshot of the Unity Editor showing the dropdown context menu leading to the event browser" src="https://github.com/user-attachments/assets/65b98dd0-1c4e-41ce-ae86-b6ee85e2a09c" />

## Spawning Particles (WIP)
WIP - Right now, it's only hard coded to spawn shotgun shells. This section title will change to the method name when it's done.

</details>

