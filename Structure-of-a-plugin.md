## [< Back to home](./home)

For a functioning, more complex example see:
https://github.com/RepComm/extrude-repcraft

JavaScript plugins at a minimum are made of up 3 things:
1. It's folder/directory
2. It's `package.json` definition
3. A javascript file

All plugins reside in their own folders,<br/>
all of which reside in `<spigot-home>/repcraft/js-plugins`<br/>
**NOTE**: the `js-plugins` folder won't exist until you run spigot at least once with `RepCraft` installed.

## Package.json
This is a basic json formatted file.
It is mainly for RepCraft to discover your plugin with.

The only required member is `main`, which should point to your main javascript file.
```json
{
  "main":"myPlugin.js"
}
```
## Main JavaScript file
This is where your plugin code goes!<br/>
You may opt to use `.js` as the extension,<br/>
however, you may use ES Modules if you choose `.mjs` as the extension.<br/>
Logically your code doesn't have to be any different from `.js`<br/>
however, you gain a lot of abilities from modules.

There is no boiler-plate / starting code required for your plugin to load correctly.
The simplest plugin code is something like:
```javascript
console.log("Hello World! My js plugin has loaded!");
```