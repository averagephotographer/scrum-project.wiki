Functionality: 
This feature is a UI that allows the user to select the desired game mode then runs an instance of the game in that mode.

UI:
The UI is straight forward and was heavily based off the one that I created for the start menu. 

Technical: 
For the programming side I had to create the functionality of the buttons and then implement my game mode in the code as well. 

The new game mode that I added was ghost mode which is just where all of the enemies were invisible. Myself and Sadiat had a little bit of overlap in her feature so I was able to use that when adding in this feature. 

* Since Sadiat implemented a function that would make the enemies visible I was able to add a simple if statement that would run that only if the classic game mode was being played.
* This required a global variable that is set true when the ghost mode is selected.

In the code:
```
if (invisibleEnemies == false)
      {
        RandomEnemies();
      }
      else
      {
        picEnemyPoisonPacket.Visible = false;
        picEnemyCheeto.Visible = false;
        picEnemyDorittoMan.Visible = false;
        picEnemyKnife.Visible = false;
        picEnemyGrapeKoolAid.Visible = false;
      }
```