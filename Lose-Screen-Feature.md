Implementation: Visual Studio has a GUI that allows the user to add features such as Windows Form and buttons, and it creates a class automatically for that window form. I added the functionality to these buttons and a background image. 


The Lose Screen appears when the player's health reaches zero. I added this part in `FrmBattle`:
```
else if (player.Health <= 0) {
   instance = null;
   Close();
   loseScreen = new LoseScreen();
   loseScreen.Show();
}
```

This if-statement checks if the player's health is 0 and if it is, then close the FrmBattle window and open the loseScreen window. 
The LoseScreen window has a background image and 2 buttons, Main Menu and Exit.

Inside _LoseScreen.cs_:
* The background image was added using `this.BackgroundImage = Properties.Resources.GameOverPicture;` 
* `Application.Restart();` was used for the Main Menu button to go back since it is the first screen that opens when the game starts. 
* `System.Windows.Forms.Application.Exit();` is used to exit out of the program entirely.
* There is also `this.ControlBox = false;`, which hides the resize and exit button so that the user is forced to use the buttons to exit or go back to the main menu normally. 
