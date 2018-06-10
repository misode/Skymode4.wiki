A block that is used to transfer power. Can be upgraded with [mystic crystals](Mystic-Crystals) to make them destroy blocks, transform blocks or attract items.

## Obtaining
|Ingredients|Recipe|Result|
|-----------|------|------|
|2 Mystic Crystals<br>2 Logs<br>3 Mystic Stone|![mystic core recipe](https://i.imgur.com/VMuMuXH.png)|![mythic core](https://i.imgur.com/JVI3qei.png)|

## Usage
Every mystic crystal can hold up to 100 units of power. Left clicking the crystal will show the amount of power it currently holds in the actionbar. Mystic cores will transfer power to nearby mystic cores and send out a ray. Throw a [mystic crystal](Mystic-Crystals) on a mystic core to change it's functionality.

### Mystic Core
The base mystic core has a light gray crystal spinning. It will continuously collect power from flowers around it.

### Destruction Core
The destruction core has a red crystal spinning. It will randomly destroy blocks around it that are breakable. Check the code for a full [list](https://github.com/misode/Skymode4/blob/master/datapacks/Skymode4/data/skymode4/tags/blocks/mystic_destructible.json) of blocks that are breakable by a destruction core.

### Transformation Core
The transformation core has a yellow crystal spinning. It will randomly transform blocks around it.

|Original Block|Transformed Block |
|--------------|------------------|
|Sand          |Soul Sand         |
|Netherrack    |Nether Quartz Ore |
|Dirt          |Mycelium          |
|Cobblestone   |Mossy Cobblestone |
|Stone Bricks  |Mossy Stone Bricks|

### Attraction Core
The attraction core has a blue crystal spinning. It will attract blocks in a 9x5x9 area around it. The only items it will not pick up are [mystic crystals](Mystic-Crystals) as those could change the functionality of the core.

### Mystic Placer
Throwing a crystal of creation on any mystic core will convert the item to a [mystic placer](Mystic-Placer)


## Technical details
The mystic core uses `tube_coral_block` as item. When placed it is converted to a player head and an armor stand with the `mysticCore` tag is summoned. Additionally two more entities are summoned: an armor stand which is used to make the crystal spin and a slime which is used to detect left clicking.

|Clocks                          |20Hz  |1.25Hz|
|--------------------------------|------|------|
|Commands run                    |3     | 2    |
|Commands run per mystic core    |      |+10   |
|Commands run per ray            |+4    |      |