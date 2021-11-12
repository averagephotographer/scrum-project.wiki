Implementation: Visual Studio has a GUI that allows the user to add features such as Windows Form and buttons, and it creates a class automatically for that window form. I added the functionality to these buttons and a background image. 


The Win screen appears when the player defeats KoolAidMan. I added a boolean `bool bossFightStarted = false;` at the top of the `FrmBattle`. It checks whether the player is fighting KoolAidMan and if they are, then it would be set to true. I added this part in `FrmBattle`:

```
if (bossFightStarted == true) {
   if (enemy.Health <= 0) {
      instance = null;
      Close();
      winScreen = new WinScreen();
      winScreen.Show();
   }
}
```

The second if-statement checks if the KoolAidMan's health is 0 and if it is, then close the FrmBattle window and open the WinScreen. 
The WinScreen window has a background image and 2 buttons, Main Menu and Exit. 

Inside _WinScreen.cs_:
* The background image was added using `this.BackgroundImage = Properties.Resources.WinScreenPicture;` 
* `Application.Restart();` was used for the Main Menu button to go back since it is the first screen that opens when the game starts. 
* `System.Windows.Forms.Application.Exit();` was used for the Exit button to exit out of the program entirely.
* There is also `this.ControlBox = false;`, which hides the resize and exit button so that the user is forced to use the buttons to exit or go back to the main menu normally. 