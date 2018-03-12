Energy cables are a technical block that are used to create energy networks. Machines will by default transfer energy if they are next to each other, but energy cables give an easy method of enlarging an energy network.

## Obtaining

|Ingredients|Recipe|
|-----------|------|
|3 Copper Ingots <br> 3 Steel Ingots|![energy_cable_recipe](https://i.imgur.com/o6TLigX.png)|

## Usage
When placing an energy cable, it will automatically connect to all other cables or machines. From that point on, energy will be able to be transferred between machines on the same network.

Remove an energy cable by breaking it using a pickaxe or by left-clicking a [wrench](https://github.com/misode/Skymode4/wiki/Wrench).

## Technical details
The energy cable uses `structure_void` as item. When placed it is converted to `prismarine_slab`, `prismarine_bricks_slab` or `dark_prismarine` depending on its shape. No entity is summoned to avoid lag. The whole network is recalculated when placing or breaking an energy cable. This makes it very lag-friendly.

|Clocks                    |20Hz  |1.25Hz|
|--------------------------|------|------|
|Commands run              |4     |3     |

## Gallery
![energy_cable_farming_station](https://i.imgur.com/i40Hiw4.png)
![energy_cable_electric_furnace](https://i.imgur.com/drONv0G.png)