## [< Back to home](./home)
### RepCraft class
RepCraft is implemented as a spigot api `JavaPlugin`<br/>

### Graalvm usage
Graalvm is a platform where many languages (polyglot) can run in the same environment.<br/>
RepCraft uses this to have JavaScript interop with Java<br/>

Graalvm runs a JVM (Java Virtual Machine) that takes place of Oracle's<br/>
Which the minecraft spigot server needs to launch inside of<br/>
This allows RepCraft to access the polyglot api and run JavaScript

### JavaScript plugin loading
Under the hood, RepCraft simply looks in `<spigot>/repcraft/js-plugins`<br/>
for sub-directories that have a `package.json` file in them.<br/>

RepCraft uses [Gson](https://github.com/google/gson) for parsing JSON,<br/>
this was chosen because spigot loads gson already.

When it finds `package.json` it attempts to read `main` property<br/>
which it tries to treat as a JavaScript file path run in graalvm.
As per graalvm docs, sources that end in `.mjs` are treated as ES Modules.

### [JSEvents class](https://github.com/RepComm/RepCraft/blob/master/src/main/java/com/roguecircuitry/repcraft/JSEvents.java)
A more advanced implementation of spigot Listener class.<br/>
It registers itself as a handler of every event type,<br/>
and provides a JavaScript exposed API for listening in JS.

### JS Command
This one is pretty simple<br/>
it is a regular minecraft command processor that<br/>
joins the command text into a single string<br/>
and feeds it into graalvm for evaluation<br/>

Permissions are not yet implemented.
