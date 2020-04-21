## [< Back to home](./home)
Events are how you interact with the minecraft server's<br/>
constant changing of information.

Events allow you to listen to, modify, and even cancel<br/>
actions that normally happen across the server<br/>

As of latest release, the only implementation of events is
```javascript
Events.on (
  Class type ,
  function listener ( Event e )
)
```

Where `Events` is JavaScript access to RepCraft's [JSEvent.java](/RepComm/RepCraft/blob/master/src/main/java/com/roguecircuitry/repcraft/JSEvents.java) instance

A demo listener that should work in a blank plugin:
```javascript
//Alias to bukkit's chat event class
const chatEvent = org.bukkit.event.player.AsyncPlayerChatEvent;

//Listen to events of that type
Events.on ( chatEvent , function (evt)=>{
  //Happens every time a player chats on the server
  //evt will be of type https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/player/AsyncPlayerChatEvent.html
  
  //Get the message/text they sent and log it to the server console
  console.log ( evt.getMessage() );
});
```

To find more event types, take a look at the spigot docs:
https://hub.spigotmc.org/javadocs/spigot/overview-summary.html
Search for `event` to find current implementations

A compiled list of events as of time of writing:
- [Block Events](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/block/package-summary.html)
- [Enchant Event](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/enchantment/package-summary.html)
- [Entity Events](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/entity/package-summary.html)
- [Inventory Events](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/inventory/package-summary.html)
- [Player Events](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/player/package-summary.html)
- [Vehicle Events](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/vehicle/package-summary.html)
- [Weather Events](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/weather/package-summary.html)
- [World Events](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/world/package-summary.html)