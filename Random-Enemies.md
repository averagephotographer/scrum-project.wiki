# Random Enemies
In this feature, all the enemies except for **koolaidbossbattle** are randomized. This means an enemy may or may not appear when the player plays the game. The enemy that doesn’t appear during the game can still attack the player. 

## Changes Made to the Code
I added three enemies to the battle by adding three images called **Knife**, **GrapeKoolAid**, and **DorittoMan** to the **FrmLevel **Design using the toolbox in visual studio. I set the properties of each of the images, and visual studio generated the code in **FrmLevel.Designer** class. I added three new enemy instances called **Doritto**, **Knife**, and **GrapeKoolAid** to the **FrmLevel** class, added the background image and color for each of the three enemies in the **FrmLevel** class and checked the collision of the player with the three enemies created. Added a function called **Generate_RandomNumbers()** which generates a list of four unique random numbers. Added another function called **RandomEnemies()** this function calls the **Generate_RandomNumbers()**, initially sets the visibility of all the enemies expect for the **KoolAidBossBattle **to false, and then loops through the list of 4 unique numbers gotten from **Generate_RandomNumbers()** function and then maps each number to an enemy and based on the random numbers, it sets the visibility of the enemies to true. The **RandomEnemies () **function is called in the **FrmLevel_Load** function in the **FrmLevel **class.



