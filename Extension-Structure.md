## What are Extensions?

Extensions are, very simply put, **a library or module** that the gamemode can manage, and provide a Settings interface to the Config Creator.

The code of an Extension is only run if the Config requests it, and the Config can interface with it through its **Settings** - this means Config Creators will have full control over the behavior of the Extension on a per-Config basis. Because an Extension's code only runs when the Config wants it, and because the Server is reloaded on every Config load, *the Extension need not be optimized to handle a disabled state*. Its code will simply not run in the first place at all.

The Extension System is built such that Extensions are very easy to package into an addon separate from the gamemode.

## Setting up an Extension

If you want the Extension to be an addon, create a folder for it in your Addons directory: `garrysmod/garrysmod/addons`

Create the following structure:
```
lua/nzombies-unlimited/extensions
└── [YOUR EXTENSION ID]/
    ├── extension.json
    ├── nzombies.lua
    ├── sandbox.lua
    └── settings.lua
```
Replace [YOUR EXTENSION ID] with a unique ID. It is important that it will **not conflict with other Extensions!**

Some of these files are optional. Below is a description along with a template for each of the 4 base files.
***

#### extension.json _(Mandatory)_

This provides metadata for your Extension and makes it visible to the gamemode before load. Fill it out with the appropriate information using this template:
```
{
  "Name": "Display Name of Extension",
  "Description": "Short description detailing what your Extension does. It should be brief.",
  "Author": "Your name(s) here"
}
```
The information set here is used by the Extension Settings panel to display information about the Extension before it is loaded.

##### Prerequisites

Should your Extension require a set of other Extensions to be loaded first, you can append the `Prerequisites` array to the JSON string. It should contain the IDs (folder names) of each required Extension. Below is a template using Prerequisites:
```
{
  "Name": "Display Name of Extension",
  "Description": "Short description detailing what your Extension does. I should be brief.",
  "Author": "Your name(s) here",
  "Prerequisites": [
    "ID",
    "ID2"
  ]
}
```
Fill in `Prerequisites` similar to how it currently has `ID` and `ID2`. _Remember to put a comma after every entry except the last one._

Attempts at loading this Extension when the prerequisites are not loaded will result in it not loading.
***

#### nzombies.lua _(Optional)_

This file is ran when the Extension loads in the nZombies Unlimited gamemode. It is run by both `SERVER` and `CLIENT`. Any additional file can be included from here, just like any other Lua environment.

See [Coding an Extension](https://github.com/Zet0rz/nZombies-Unlimited/wiki/Coding-an-Extension).
***

#### sandbox.lua _(Optional)_

This file is ran when the Extension loads in Sandbox (Creative). It is also run by both `SERVER` and `CLIENT`.

See [Coding an Extension](https://github.com/Zet0rz/nZombies-Unlimited/wiki/Coding-an-Extension).
***

#### settings.lua _(Optional)_

This is a special Lua file. It should create a _Settings Metatable_ defining how and what settings can be interfaced by the Config. When this exists, your Extension table will contain the field `Settings` which is a table containing the keys and values of each setting entry defined in the Settings Metatable.

See [Adding Settings to an Extension](https://github.com/Zet0rz/nZombies-Unlimited/wiki/Adding-Settings-to-an-Extension).

On `CLIENT`, this file is also responsible for building up the _Settings Panel_. The Settings Panel is a panel containing the controls for each Setting. They are automatically networked, but you need to position them on a panel. See [Making a Settings Panel](https://github.com/Zet0rz/nZombies-Unlimited/wiki/Adding-Settings-to-an-Extension#making-a-settings-panel).