Barrels is a complex module that allows the obtaining of multiple basic resources. There are different types of barrels that all do their own thing.

## Obtaining

|Ingredients|Recipe|
|-----------|------|
|6 Planks <br> 1 Wooden slab|Wooden Barrel<br><img width="300px" alt="wooden_barrel_recipe" src="https://i.imgur.com/KRjNdZb.png">|
|6 Stone <br> 1 Stone slab|Stone Barrel<br><img width="300px" alt="stone_barrel_recipe" src="https://i.imgur.com/VG6DivG.png">|
|7 Seared Bricks|Seared Barrel<br><img width="300px" alt="seared_barrel_recipe" src="https://i.imgur.com/ho5i5XV.png">|
|7 Seared Bricks|Seared Casting Table<br><img width="300px" alt="seared_cast_recipe" src="https://i.imgur.com/PTHNzcZ.png">|

## Usage
To add materials to a barrel, throw them on top. To take items out, left click the top. Depending on the type of barrel and the material currently in it, you are able to add certain items or remove them. Some items can also be taken out using a hopper.

Destroy a barrel by left-clicking a [wrench](https://github.com/misode/Skymode4/wiki/Wrench).

### Composting
Add any natural item in a wooden or stone barrel. When 8 items have been added, the barrel is full and it will slowly convert into 8 dirt. Stone barrels compost twice as fast.

### Clay
Throw sand on a barrel filled with water. The sand will consume 1 layer of water and will be converted into a clay ball.

### Cobblestone
Add cobblestone in a wooden or stone barrel and place a [heat source](#Heat-Source) below the barrel. When 8 items have been added, the cobblestone will slowly convert to hot cobble, and then to lava.

### Fluids
Add water or lava by placing them above. Remove it by dropping an empty bucket on top. The bucket will be filled with the corresponding fluid. A barrel will start to collect water when it is raining.

### Obsidian
Place water on top of a barrel that is filled with lava to convert the lava into obsidian. Just like with dirt and cobblestone, you can take the obsidian out by left clicking.

### Ores
Add iron ore, gold ore, or an [ore chunk](Ore-Chunk) in a seared barrel and place a [heat source](#Heat-Source) below the barrel. The ore will slowly convert to the hot variant, and then to the molten variant. When the metal is in its molten state it can be poured out into another seared barrel or seared casting table using the drain.

### Alloys
Alloys can be made by combining different metals together in a seared barrel. Alloys have usually better qualities. There are currently three alloys implemented. Bronze can be made with tin and copper, brass is made with zinc and copper and steel is made by adding [coal dust](Crusher#Coal) to molten iron

### Molds
Throw a stone tool part on a seared casting table. It will now display the tool part in the casting table. To make a mold pour some gold from a seared barrel onto the casting table. The stone tool part will be destroyed when making a mold. You can remove and add molds after making them.

## Technical details
The wooden barrel uses `white_glazed_terracotta` as item, the stone barrel `magenta_glazed_terracotta`, the seared barrel `light_blue_glazed_terracotta` and the seared casting table `yellow_glazed_terracotta`. When placed it is converted to a barrier block and an armor stand with the `barrel` tag is summoned. Every barrel type also has its own tag: `barrelWooden`, `barrelStone`, `barrelSeared` and `barrelCast`

|Clocks                          |20Hz  |1.25Hz|
|--------------------------------|------|------|
|Commands run                    |1     |13    |
|Commands run per barrel (idle)  |+14   |+22   |
|Commands run per barrel (active)|+14   |+42   |