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

Ones the Extension structure is set up and `extension.json` exists, the Extension now exists to the game and players can enable it for their config in the Config Settings menu. Now it's time to add Lua code so your Extension actually does something. Add the following files to the same folder as `extension.json`

- `sandbox.lua`: This file is run when the Extension loads in Sandbox
- `nzombies.lua`: This file is run when the Extension loads in nZombies Unlimited

These are loaded **shared**. From these files, any additional Lua file can be included the very same way you would in any other Lua scenario using `include` and `AddCSLuaFile`. You can get your `EXTENSION` table using `nzu.Extension()` during loading. **This is where the gamemode will attempt to interact with your Extension.** It is not inherently required, but without it, Gamemode connections such as _Settings_ won't work (See below).

## Adding Settings

Extensions can have _settings_ which can be displayed on a _Settings Panel_ in the Config Settings tab. These settings are fully networked and can either be a set of standard types, or a custom panel with custom networking you define. **In-code you can access the values of your Settings in `EXTENSION.Settings`.**

Start by creating another Lua file in the same folder: `settings.lua`
Use this template:
```Lua
local Settings = {

}

if CLIENT then
	local PanelFunction = function()
		local p = vgui.Create("DPanel")
		p:SetBackgroundColor(Color(100,100,100))
		p:SetTall(100)

		return p
	end
	return Settings, PanelFunction
end

return Settings
```

### Creating Settings

The `Settings` table from the template contains the list of settings your Extension has. Each is indexed by a name, and the value is a table containing information about the setting. You can have as many of these as you need. Each of these settings are saved into the Config automatically, and will be set when loaded in the gamemode.

```lua
local Settings = {
	["Setting Name"] = {
		... Setting information ...
	},
}
```

Inside each of these _Setting Tables_ you can put any of the following:
* `Default`: The default value _**(Required)**_
* `Type`: The setting value type. Used to define networking and panel. Can by any of these types:
  * `TYPE_STRING`: String value _(Text field)_
  * `TYPE_NUMBER`: Numeric value _(Number field)_
  * `TYPE_BOOL`: Boolean value _(Checkbox with label)_
  * `TYPE_VECTOR`: Vector _(3 number fields with save button)_
  * `TYPE_ANGLE`: Angle _(3 number fields with save button)_
  * `TYPE_MATRIX`: 4x4 Matrix _(4x4 number fields with save button)_
  * `TYPE_COLOR`: Color _(Color selector with save button)_


* `NetSend`: Custom networking. Should use `net.Write`-functions. Works together with `NetRead`. Overrides `Type` networking.
  * `NetSend = function(value)`
* `NetRead`: Custom networking. Should use `net.Read`-functions. Works together with `NetSend`. Overrides `Type` networking.
  * `NetRead = function()`: _Returns networked value_
* `Parse`: Translates values before saving. Is called whenever the setting is set, can return a new value to save.
  * `Parse = function(value)`: _Returns new value_
* `CustomPanel`: Overrides `Type`-based panel. Allows any type of panel. Useful with `NetSend` and `NetRead` to create completely custom setting types (Like tables, lists, etc.).
```lua
CustomPanel = {
	Create = function(): Returns created panel,
	Set = function(panel, value): Sets value on panel,
	Get = function(panel): Gets value of panel
}
```

### Notice
For Custom Panels, __**make sure it calls `panel:Send()`**__ (where `panel` is the panel you return from it) when it should network. This can be on text field focus loss, on value changed, or with a save button you add onto the panel. [See how the default Type panels were made.](https://github.com/Zet0rz/nZombies-Unlimited/blob/master/lua/nzombies-unlimited/core/extensions/extension_panels.lua#L3)

Avoid using Value Changed for panels that may update their values smoothly every frame, as this creates much unnecessary networking.

## Making the Settings Panel

To get your settings to show up on your Extension's panel in the Config Settings tab, you need to define the function that is returned second on the Client (`PanelFunction` in the template). This function should create the panel that will be added into your Extension's panel.

You have access to the function **`SettingPanel`** only within this function. `SettingPanel` takes a single argument, the name of the setting you are getting the panel for, and returns a panel based on that setting's `Type` (or `CustomPanel` if defined). This panel is fully self-networking and will also update itself whenever someone else changes its value. Position, size, stylize, and modify this panel however you see fit onto the main panel you will return. Do this for each setting, and you have your completed Settings Panel. Feel free to add your own small things like text blocks, images, colors, or other panel types that you want on your Settings Panel.

_Examples coming when made_