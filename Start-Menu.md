Functionality: 
This feature adds an interface that the user can interact with to start the game rather than being thrown directly into is from the beginning.

User Interface:
The interface was created by creating a Windows for and adding multiple panels onto that form. After adding in the panels, each of them were assigned background picture that describes what they do as well as adding functionality based on which button they click.

Start Button: When clicked will send you to the mode selection game page. This pages looks similar to the start screen and contains the different modes that are available to play.

Exit Button: This will just close out all instances of the game when clicked.

Settings Icon: When clicked this will send you to the options screen, the only option I implemented for this project was a slider that would adjust the volume for the game.

** Each screen that you are sent to also has a back button that sends you back to the main menu ** 

Technical Stuff: 

The technical side of this feature is pretty straight forward as most of it was done using the GUI provided by Visual Studio. To add the functionality of the buttons I added the onCLick action code that would do what we wanted for each respoctive button:

Exit: Gave the command `System.Windows.Forms.Application.Exit();` to close out the game.

Start: This one closes the current main menu you are on to avoid having multiple instances then it will create an instance of the mode selection page and show it.

Options: Does the same thing as the start button but sends you to the options form.