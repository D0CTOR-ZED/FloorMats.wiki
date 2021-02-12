## Welcome to the FloorMats wiki!

_Thank you for taking an interest in my first Minecraft mod._    
https://www.curseforge.com/minecraft/mc-mods/floor-mats

There are now at least fifteen types of multiblock pressure plates called Floor Mats in five categories:

**Wooden:** Wooden floor mats are activated just like wooden pressure plates.  Basically, any player, mob or dropped item can trigger a wooden floor mat.

**Stone:** Stone floor mats are similar, but are not triggered by items.

**Metal:** Metal floor mats are a bit different.  Instead of using the vanilla mechanic of weighted pressure plates, metal floor mats are triggered only by players.  _Finally, the convenience of a pressure plate outside your doors that won't let mobs inside!_

**Gilded Wood:** Gilded wood floor mats have the appearance of, well...., gilded wood, but with the function of the gold floor mats.

**Treated Wood:** Treated wood floor mats are added when Immersive Engineering is present.  They come in both treated wood and gilded treated wood (oh, the fancy!) varieties.

***

## Special features:

### Gold floor mats: v1.0
Gold floor mats are only triggered by players who placed the floor mat.  The floor mat keeps track of any player who placed any of its blocks, even if those blocks are removed later.  This means that a small floor mat can be linked to a large group.

### External power: v1.0
Floor mats pulse when a block they are on is powered by an external source.  While this makes them a cheap way of sending redstone signals long distances, it was a feature designed with trap doors in mind.  While simply walking on a floor mat is a fine way to open a row of trap doors covering a set of stairs descending into your _questionably lit_ basement or mine entrance, this feature allows a well placed button to trigger a floor mat above you, opening that row of trap doors.... _or lava dispensers, I won't judge._

### Connection control: v1.1
Break and re-establish connections between individual floor mat blocks by right-clicking adjacent floor mat blocks with a stick (or any item with a `floormats:connectors` tag).  Floor mats can be separated while remaining touching if all connections are broken.  _This can also be used for aesthetics by making interesting patterns in a larger floor mat._  The default tag includes a random sampling of items found in other mods.  To see a list of acceptable tools, use the command `/floormats tools`

### Remote linking: v1.1
Link multiple floor mats, within the same dimension, by right-clicking floor mats with an ender pearl (or any item with a `floormats:linkers` tag).  The first click will _mark_ that floor mat.  The second click will link the two floor mats.  To remove a link from a linked floor mat, simply right-click a floor mat twice.  If it was linked with more than one other floor mat, the remaining floor mats will still be linked to each other.  If a linked floor mat is divided into multiple floor mats, each resulting floor mat will be part of the link.  `/floormats:tools` will show a list of items that can be used.  Items that stack will be consumed when links are made.  Non-stacking items with durability will lose durability.

### Gilded wood: v1.2
Gilded wood floor mats have the appearance of gilded wood and the activation of gold floor mats.

### Treated wood: v1.3
Treated wood floor mats require Immersive Engineering to be present.  They are crafted using a bucket of creosote.  Version 1.15 requires an actual bucket of creosote.  In version 1.16, you should be able to use just about any fluid container (including a bucket), as long as it contains a bucket or more of creosote.  Both versions use a tag called `forge:creosote`.  In 1.15, it is an item tag.  This tag can be modified to change what is considered a valid center item for the recipe.  In 1.16, it is a fluid tag.  The fluid tag could be altered to change what is considered a valid fluid for the crafting.

***

## Features by Version:

**v1.0**: Introduced the nine types of floor mats and the special features of *[Gold floor mats](https://github.com/D0CTOR-ZED/FloorMats/wiki#gold-floor-mats-v10)* and *[External power](https://github.com/D0CTOR-ZED/FloorMats/wiki#external-power-v10)*.    
**v1.1**: Added the special feature of *[Connection control](https://github.com/D0CTOR-ZED/FloorMats/wiki#connection-control-v11)* and *[Remote linking](https://github.com/D0CTOR-ZED/FloorMats/wiki#remote-linking-v11)*.  Two tags are added to configure those features.    
**v1.2**: Added *[Gilded wood](https://github.com/D0CTOR-ZED/FloorMats/wiki#gilded-wood-v12)* floor mats.    
**v1.3**: Added *[Treated wood](https://github.com/D0CTOR-ZED/FloorMats/wiki#treated-wood-v13)* floor mats, when used with Immersive Engineering.    
**v?.?**: [Click here for potential future content](https://github.com/D0CTOR-ZED/FloorMats/wiki/Future-Content)