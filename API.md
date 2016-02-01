## **Getting started**  
The WorldControlManager gives you access to my handler class and some custom events.  
To use this api do the following:
* Add the jar for this plugin to your build path.
* Add WorldManagement as a dependices in your plugin.yml
* Then obtain the api/handler class like below.  

## **API Class/Handler Classes:**  
`WorldControlHandler api = new WorldControlHandler();`      
`WorldInfo info = new WorldInfo(world);`  
`WorldData data = new WorldData(world);`  

## **Example Usage Of Api Classes:**  
### Setting World Flags
`WorldControlHandler api = new WorldControlHandler();`      
`api.setWorldFlag(player, world, flag, value);`
* `player` - The player that the flag succession should be sent to.
* `world` - The world the flag should be appilied to (__global__ to set flag globally)
* `flag` - The flag you are gonna set, use this as the flag param: WorldFlagConvertor.translateFlag(WorldFlag)
* `value` - The value that should be set for that flag.  

### Creating Portals
`WorldControlHandler api = new WorldControlHandler();`      
`api.createPortal(player, world, portal, dest, loc1, loc2, replacementBlock);`
* `player` - The player that the portal succession should be sent to.
* `world` - The world the portal will be created in.
* `portal` - The portal name for the portal you are creating (Can use exisitng portals, it will just replace the old one)
* `dest` - The portal destation as a string.
* `loc1` - Pos 1 for the portal.
* `loc2` - Pos 2 for the portal.
* `replacementBlock` - The block that should replace the goldblocks.

### Getting per world enderchest
`WorldControlHandler api = new WorldControlHandler();`      
`api.getWorldEnderChest(player, world)`
* `player` - The player's enderchest you are trying to retrieve.
* `world` - The spefic world for the enderchest.

### Setting a player's per world inv
`WorldControlHandler api = new WorldControlHandler();`      
`api.setCurrentWorldInventory(player, mode);`
* `player` - The player's inventory you are trying to set.
* `mode` - The spefic gamemode inventory (Will still work if mode is null)

## **Events**
### WorldControlPortalEvent:
This event is called when a player enters a wcm portal.
Methods 
* getPlayer() - Returns the player that is in the portal.
* getFrom() - Returns the location the player is being tped from.
* getTo() - Returns the location the player is going to.
* getPortalName() - Returns the name of the portal.
* setCancelled(boolean) - Cancels the portal from tpping the player

### WorldControlCreateWorldEvent:
This event is called when a world is added to the server.
Methods 
* getCreatedWorldName() - Returns the name of the world created.

### WorldControlDeleteWorldEvent:
This event is called when a world is deleted from the server.
Methods 
* getDeletedWorldName() - Returns the name of the world deleted.

### WorldControlLoadWorldEvent:
This event is called when a world is loaded.
Methods 
* getLoadedWorldName() - Returns the name of the world loaded.
* getPlayer() - Returns the player that loaded the world (Can be null)

### WorldControlPreUnloadWorldEvent:
This event is called just before a world is going to start to unload.
Methods 
* getUnloadedWorldName() - Returns the name of the world that is going to be unloaded.
* getUnloader() - Returns the player that is about to unload the world (Can be null)
* getPlayers() - Gets all the players in the world. (Can be empty)

### WorldControlUnloadWorldEvent:
This event is called after the world has been unloaded.
* getUnloadedWorldName() - Returns the name of the unloaded world.
* getUnloader() - Returns the player that is about that unloaded the world (Can be null)