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

Where `Events` is JavaScript access to RepCraft/Java's 