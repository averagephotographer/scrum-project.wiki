First, I added a label named **lblPlayerHealthFull** in _FrmLevel.Design.cs_ file.

Then I created a function called **PlayerHealthBar** in _FrmLevel.cs_ file that does not take in any parameter nor return anything. This function will update the player's current health and display it as the label's width.
```
public void PlayerHealthBar()
    {
        float playerHealthPer = player.Health / (float)player.MaxHealth;
        
        const int MAX_HEALTHBAR_WIDTH = 226;
        lblPlayerHealthFull.Width = (int)(MAX_HEALTHBAR_WIDTH * playerHealthPer);

        lblPlayerHealthFull.Text = player.Health.ToString();
    }
```

Then, I added another label named **lable1** in _FrmLevel.Design.cs_ file. This label is black in color and has the same width as the label **lblPlayerHealthFull**'s original width (226) (this width will not change). It is placed behind the label **lblPlayerHealthFull** as a background for the purpose of observing the change of the player's health bar.

Finally, in the _FrmLevel.cs_ file, I called the function **PlayerHealthBar** inside the function **FrmLevel_Load** to show the player's health bar in the _FrmLevel_ form when the form was first loaded. I also call the function **PlayerHealthBar** inside the function **tmrPlayerMove_Tick** to update the health bar everytime the player moves.