# Inventory

## User Experience
The player has the option to pick up heart boxes. If picked up, they will appear in the inventory at the bottom of the screen and use the `1` and `2` keys to use them and gain health.

## Functionality
### Item Class
This class is based off the `Enemy` class.

Each Item object has three parameters:
* Image Img
    * The image in the FrmLevel.Design form
* Vector2 Position
    * Where the item is located.
* Collider Collider
    * Holds a rectangle collider for the player to run into

### UI
Heart Container: an Item object that the player can collide with
Inventory: a pictureBox on the bottom of the screen that shows if the user has available hearts to use