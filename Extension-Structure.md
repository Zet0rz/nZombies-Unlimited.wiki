## What are Extensions?

Extensions let you create a "block of code" that the user can opt into loading and enabling for their config or not. Extensions are created such that their files will not load if the config loaded does not include this Extension. On top of that, when Configs are changed, the server is reloaded and thus unloads all Extensions. This means as a developer **you are free to create free-floating code that doesn't need to support unloading.**

## Setting up an Extension

If you haven't already made an addon folder, create your folder inside `garrysmod/garrysmod/addons`. You can name this folder whatever you like. This is now your addon folder and will load with the game. In this folder, create the structure for an nZombies Unlimited Extension. It should have the following path: `lua/nzombies-unlimited/extensions/` inside your previously created addon folder. Inside the `extensions` folder, create a new folder by any name. **This is your Extension's ID**. It is important that it will __not conflict with other Extensions__ so make it unique!

### extension.json

Inside this folder, you should create a file `extension.json`. This is what provides the metadata for your extension and makes it visible to the gamemode before load. Fill it out with the appropriate information using this template:
```
{
  "Name": "Display Name of Extension",
  "Description": "Short description detailing what your Extension does. I should be brief.",
  "Author": "Your name(s) here"
}
```
The information set here will be used to display the Extension in the Config Settings panel.

### Prerequisites

Should your Extension require a set of other Extensions to be enabled before this one will function, you can append the `Prerequisites` array to the JSON string. Here is a full template using that:
```
{
  "Name": "Display Name of Extension",
  "Description": "Short description detailing what your Extension does. I should be brief.",
  "Author": "Your name(s) here",
  "Prerequisites": [
    "Extension ID",
    "Another Extension ID"
  ]
}
```
Fill in the `Prerequisites` array with any number of IDs of other Extensions that must be loaded before this one can. _Remember to put a comma after every entry except the last one._ Attempts at loading this Extension when the prerequisites are not loaded will result in it not loading.

## The Lua Code

Ones the Extension structure is set up and `extension.json` exists, the Extension now exists to the game. You can put any `.lua` file inside the folder together with `extension.json` and this file will be run when the Extension is set to be loaded.

- Should the lua file start with `cl_`, it will only load on **CLIENT**
- Should the lua file start with `sv_`, it will only load on **SERVER**
- Should the lua file not start with either of the above, it will load on **both**