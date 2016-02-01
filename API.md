## **Getting started**  
The WorldControlManager gives you access to my handler class and some custom events.  
To use this api do the following:
* Add the jar for this plugin to your build path.
* Add WorldManagement as a dependices in your plugin.yml
* Then obtain the api/handler class like below.  

## **API Class/Handler Class:**  
`WorldControlHandler api = new WorldControlHandler();`  


## **Events**
### Poral Event:
`@EventHandler
	public void onPlayerPortal(WorldControlPortalEvent e){
		Player player = e.getPlayer();
		
		if (e.getPortalName().length() < 10){
			if (e.getFrom().getWorld().getName() != e.getTo().getWorld().getName()){
				ChatUtili.sendTranslatedMessage(player, "&cCan only use portals in the same world.");
				e.setCancelled(true);
			}
		}
	}`