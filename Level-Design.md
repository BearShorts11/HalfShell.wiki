This is the page for all things level design: philosophy, inspiration, theme, tools, unification with art, etc.

<details>
  <summary>Boomer-Shooter Research</summary>
   <details>
   <summary>Rey (Template Here!)</summary>

## Entry Template  - Blocklist or List, or just do normal headers

**BEGIN TEMPLATE**

   ### GameName (This should be constant)
> Topic
  >> **Description**

* Topic
  * Description

### Topic
&nbsp;&nbsp;&nbsp;&nbsp;Description, extra characters are for indentation.

**END OF TEMPLATE**

***

 <details>
 <summary>Cultic</summary>

### Cultic
> Encounters
  >> Groups of enemies are typically within a larger play-space, while during exploration, enemies are typically found in small groups of 3-5, with only 1 or 2 being ranged while the rest are melee/ranged.

  >> Fights take place in 'longer' play spaces, allowing the player to dash backward. There is also typically clutter or walls for the player to jiggle-peek ranged enemies. The timing between these encounters, at least for the first few areas, is quite frequent, averaging less than a minute between them.

> Level Design

  >> While exploration is told to be a major part of the game, it's not much different compared to Quake, except that Cultic using larger areas, grabbable objects, and clever use of separation of space to make the areas feel much larger than they are. An example being the mines, you remain on-level with the third portion of the map but have to commit to a large drop, and barely a minute later, you're already going up a long staircase so the designer doesn't have to build too far vertically.

  >> Tree line of about 2 tree depth creates enough visual clutter to make a hillside path feel entirely separate from the lower road path, both leading to a drawbridge. A note that ties into this is LOS; while completely invisible (metaphorically) during gameplay, trucks and fortifications play a _heavy_ role in dividing space. Trucks block LOS and force movement around them, revealing a simple fortification, and within that could be a small encampment behind a short wall; This is then repeated frequently just using different materials (Mine tunnel opening up to fortified crevice). A small note about pathing is that levels follow very smooth lines that lead to encounters/areas. 


 </details>

 </details>
   <details>
    <summary>Alex</summary>
   </details>
</details>

<details>
<summary> Using Enemy Prefabs </summary>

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

</details>
