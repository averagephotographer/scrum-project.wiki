# Creating an Inventory
## Item Class
This class is based off the `Enemy` class
Each Item object has three parameters
```
public Image Img { get; set; }
public Vector2 Position { get; set; }
public Collider Collider { get; private set; }
```
1. The `Img` parameter is the image in the FrmLevel.Design form that corresponds to the item.
2. The `Position` parameter is where the item is located.
3. * ``The `Collider` parameter holds a rectangle collider for the player to run into.

