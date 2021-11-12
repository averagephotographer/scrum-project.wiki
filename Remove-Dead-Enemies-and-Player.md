In the _FrmLevel.Design.cs_ file, I added a small PictureBox called **picOffScreen** and another PictureBox called **picOffScreenPlayer**; then hide them behind the wall PictureBox. The **picOffscreen** will be used to store dead enemies and the **picOffScreenPlayer** stores the dead player.

In the _FrmLevel.cs_ file, I initialized an instance of class Enemy called **offScreen** and an instance of class Player called **offScreenPlayer** and set their positions to the PictureBoxes **picOffScreen** and **picOffScreenPlayer** respectively.

```
private Enemy offScreen;
private Player offScreenPlayer;

private void FrmLevel_Load(object sender, EventArgs e) {
   offScreen = new Enemy(CreatePosition(picOffScreen), CreateCollider(picOffScreen, 0));
   offScreenPlayer = new Player(CreatePosition(picOffScreenPlayer), CreateCollider(picOffScreenPlayer, 0));
}
```

I created a function called **IsDead** that takes in a BattleCharacter instance. This function will check for the health of the character and return true if health = 0, otherwise, false.
```
public bool IsDead(BattleCharacter character) {
   bool isDead = false;
   if (character.Health <= 0)
   {
       isDead = true;
   }
   return isDead;
}
```
If an enemy or the player is dead, I hide their current PictureBox and add their images into the PictureBoxes **picOffScreen** and **picOffScreenPlayer** and move their colliders into the instances **offScreen** and **offScreenPlayer**.

```
private void tmrPlayerMove_Tick(object sender, EventArgs e) {
   // Remove dead player's image
   if (IsDead(player)){
      picPlayer.Hide();
      player = offScreenPlayer;
      player.Die();
   }
   // Remove dead enemies' image
   if (IsDead(enemyPoisonPacket))
   {
      picEnemyPoisonPacket.Hide();
      enemyPoisonPacket = offScreen;
   }
   else if (IsDead(enemyCheeto))
   {
      picEnemyCheeto.Hide();
      enemyCheeto = offScreen;
   }
   else if (IsDead(bossKoolaid))
   {
      picBossKoolAid.Hide();
      bossKoolaid = offScreen;
   }
}
```
NOTE: In the class **BattleCharacter** (_BattleCharacter.cs_ file), I created a new function called **Die** to set the character's health to 0. This will prevent the dead player reset his health to maximum when his collider is moved to the instance **offScreenPlayer**.
```
public void Die()
    {
        Health = 0;
    }
```