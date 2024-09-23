# Materials
Minecraft has 6 materials in the base game. These are carried over as true to form as I could be bothered. Beyond that an additional 5 materials have been added ( hoping for many more in the future ). 

## Early game

### Wood
```
{
  "id": "btools:material/wood",
  "durability": 59,
  "mining_speed": 2.0,
  "mining_level": "WOOD",
  "damage": 4
}
```
All eleven wood types fall under this category: ( alphabetically )

Acacia, Bamboo, Birch, Cherry, Crimson, Dark Oak, Jungle, Mangrove, Oak, Spruce, and Warped. 

Tool stats match vanilla exactly.

### Soft Metal
```
{
  "id" : "btools:material/soft_metal",
  "durability": 32,
  "mining_speed": 12.0,
  "mining_level": "WOOD",
  "damage": 4
}
```
Renamed from gold, this material includes Gold and Copper tools.
While this might be controversial, copper is a very soft metal that was used for it's low melting point, not its strength or durability.
Statistics match vanilla.

### Soft Stone
```
{
  "id" : "btools:material/soft_stone",
  "durability": 78,
  "mining_speed": 4.0,
  "mining_level": "STONE",
  "damage": 5
}
```
The first new category on the list, soft stone tools have the same mining speed and attack damage as stone with lower durability. 

Currently soft stone crafting ingredients include Sandstone, Red sandstone, Calcite, Netherrack and Flint.

### Stone
```
{
  "id" : "btools:material/stone",
  "durability": 131,
  "mining_speed": 4.0,
  "mining_level": "STONE",
  "damage": 5
}
```
Stats match vanilla ( there is a chance the attack speed of the axe is very slightly different for ease of implementation ).

In vanilla stone tool ingredients include cobblestone, cobbled deepslate and blackstone (did you know that?).

Added to this list are andesite, basalt, diorite, endstone, granite and tuff. 

## Midgame

### Gemstone
```
{
  "id" : "btools:material/gemstone",
  "durability": 201,
  "mining_speed": 9.0,
  "mining_level": "STONE",
  "damage": 6
}
```
The next new tool type, this one takes components from other resources and combines them.

Quartz, Emerald, and Amethyst are all ingredients used to make gemstone tools. 

They have 201 durability (iron is 250),

The mining speed of netherite tools,

The mining level of stone tools, 

and the damage of iron tools.

Overall a decent option for easily farmable ingredients.

### Iron
```
{
  "id" : "btools:material/iron",
  "durability": 250,
  "mining_speed": 6.0,
  "mining_level": "IRON",
  "damage": 6
}
```
Old faithful, nothing changed or added.

### Obsidian
```
{
  "id" : "btools:material/obsidian",
  "durability": 2031,
  "mining_speed": 4.0,
  "mining_level": "DIAMOND",
  "damage": 6
}
```
A new tool material made from either obsidian or crying obsidian, these tools have the damage of iron, the mining speed of stone, the mining level of diamond, and the durability of netherite. Making them a powerful work pick that is very useful in situations where durability is more important than mining speed.

### Diamond
```
{
  "id" : "btools:material/diamond",
  "durability": 1561,
  "mining_speed": 8.0,
  "mining_level": "DIAMOND",
  "damage": 7
}
```

Another classic, nothing added or changed (yet :).

## Late Game

### Echo shard
```
{
  "id" : "btools:material/echo_shard",
  "durability": 1061,
  "mining_speed": 12.0,
  "mining_level": "DIAMOND",
  "damage": 7
}
```
The first smithing recipe. Echoing tools are made using a netherite smithing template ( subject to change ) on gemstone tools with an echo shard.

Echoing tools are powerful digging tools with the same mining speed as gold. But much higher durability. They match mining tier and damage with diamond.

Another classic. Nothing changed or added.

### Netherite
```
{
  "id" : "btools:material/netherite",
  "durability": 2031,
  "mining_speed": 9.0,
  "mining_level": "NETHERITE",
  "fire_resistant": true,
  "damage": 8
}
```
Another faithful port, nothing changed or added.

### Nether Star
```
{
  "id" : "btools:material/nether_star",
  "durability": 3006,
  "mining_speed": 6.0,
  "mining_level": "DIAMOND",
  "damage": 7
}
```

The final tool, made from smithing a nether star onto obsidian tools with a smithing template, these tools have unmatched durability of 3000. But a mining speed matching iron and level and damage of diamond. A substantial upgrade over their counterpart and far and away the longest lasting material.

# Tool Handles
The mod currently has 13 tool handles, none of which are the minecraft/stick.

Most of these handles modify the durability, damage and/or mining speed of the tools made with them.

Along with this, most tool handles are crafted with 2 wood planks of the corresponding wood type in a "shears" crafting pattern.

The exceptions, Bamboo chutes ( the plant ) and bones, are used directly in the tool crafting recipe. ( for clarity, tool handles crafted with bamboo planks are named "bamboo" while those using the bamboo chute itself are called "green_bamboo").

Oak and Cherry - No stat modification
Birch and Acacia - mining speed +10%
Spruce and Jungle - mining speed +20%
Bamboo and Green Bamboo - damage +20%
Dark oak and Mangrove - durability +20%
Crimson and Warped - durability +10%, mining sped + 10%
Bone - durability -10%, mining speed -20%, damage +40%

These increases stack with enchantments. ( not thoroughly playtested, may need to be reduced across the board if they turn out too powerful ).



