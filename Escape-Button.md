# **Escape Button**
Escape Button allows the player to escape from an enemy attack.

##  **Changes in the Code**
I added a new button to the **FrmBattle** Design using a toolbox provided by visual studio. I changed some properties of the button such as the design name to **Escape_btn**, the size of the button was set to (172,53), changed the button text to Escape, and the event which is a click event was named **Escape_Click**. After setting the properties of the button, visual studio generated the code in **FrmBattleDesigner** class.

Added a function in **FrmBattle** class called **Escape_Click** which is triggered whenever the player clicks on the escape button. The function closes the **FrmBattle** window allowing the player to escape from an enemy.

`private void Escape_Click(object sender, EventArgs e)
        {
            instance = null;
            Close();
        }`
