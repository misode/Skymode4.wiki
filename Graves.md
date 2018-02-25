The graves module builds a grave that holds all your items whenever you die. It doesn't destroy any terrain and you can still stand on the grave.

## Collecting items
After dying, you can come back to the location and left click the top of the grave. The items will pop out and the grave will be destroyed. If you died outside the world the grave will spawn at y=0.

To prevent graves building up and causing too much lag, a grave will despawn after being loaded for more than 10 minutes.

## Technical details
All items are constantly tagged `graveFlag`. This makes sure to only collect the newly dropped items when a player dies.
A grave consists of an area effect cloud with 10 hopper minecarts as passengers, a shulker, a falling block and a slime.

|Clocks                  |20Hz  |
|------------------------|------|
|Commands run            |12    |
|Commands run per grave  |-     |

## Gallery
![grave](https://i.imgur.com/OxOqbiK.png)
![grave_items](https://i.imgur.com/33kHEpJ.jpg)