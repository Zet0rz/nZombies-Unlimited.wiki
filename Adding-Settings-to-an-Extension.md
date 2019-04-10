## Intro

An Extension must have a `settings.lua` file in order to interface its Settings with the Extension Manager. See [Extension Structure](https://github.com/Zet0rz/nZombies-Unlimited/wiki/Extension-Structure) on how to set that up. Once you have your empty `settings.lua` file, you can continue with this guide.

There is a template at the bottom of this page.

# Defining Settings

Settings are defined in a table, where each key marks a Setting. The value of this key is a table that describes the behavior of the Setting. Since all Settings are networked to Clients in order to access and change them, their type must be pre-defined for networking purposes.

Start off by making your local Settings Metatable:
```lua
local settings = {
	
}
```

## Adding a Setting

A setting entry in the `settings` table has this form:
```
["SettingName"] = {
	Type = ...,
	Default = ...,
	NetWrite = ...,
	NetRead = ...,
	CustomPanel = {
		Create = ...,
		Set = ...,
		Get = ...
	},
	Save = ...,
	Load = ...,
	Parse = ...
}
```
**Each of these except _Default_ are optional!**
***

Field | Description
--- | ---
Type | _**Optional if `NetSend`, `NetRead`, and `CustomPanel` is defined. Necessary otherwise.**_<br>Defines the expected type of value for this Setting, providing default networking and panel.<br><br>Supported types are:<br>* `TYPE_STRING`: String value _(Text field)_<br>* `TYPE_NUMBER`: Numeric value _(Number field)_<br>* `TYPE_BOOL`: Boolean value _(Checkbox with label)_<br>* `TYPE_VECTOR`: Vector _(3 number fields with save button)_<br>* `TYPE_ANGLE`: Angle _(3 number fields with save button)_<br>* `TYPE_MATRIX`: 4x4 Matrix _(4x4 number fields with save button)_<br>* `TYPE_COLOR`: Color _(Color selector with save button)_<br><br>This provides defaults for `NetWrite`, `NetRead`, and `CustomPanel` and is not needed if these are overridden.<br><br>Also supports custom types added through `nzu.AddCustomExtensionSettingType`. Currently there exist `"ResourceSet"`, `"HUDComponent"`, and `"Weapon"`.
Default | _**Necessary.**_<br>Defines the Default value for when the Extension is just loaded, or it did not receive this setting on load.
NetWrite | _**Optional.**_<br>Adds custom network handling. Should be a function that takes the value as argument, and calls `net.Write*` functions. Used with `NetRead` to send custom networking.
NetRead | _**Optional.**_<br>Adds custom network handling. Should be a function that calls `net.Read*` functions and should return the interpreted result. Used with `NetWrite` to receive custom networking.
CustomPanel | _**Optional.**_<br>Adds custom panel creation to the Extension's Settings Panel for this setting. Should be a table containing:<br>* `Create`: Function that creates and returns a panel<br>* `Set`: Function that takes the panel and the received setting value, and applies it to the panel<br>* `Get`: Function that takes the panel and returns the setting value it is set to<br><br>See [Creating a Custom Panel]().
Save | _**Optional.**_<br>Allows custom saving behavior by replacing what value gets saved in the Config's `settings.txt` file. Should be a function that takes the setting value and returns the replacement.<br><br>Can be used with `Load` to optimize or specialize saving and loading.
Load | _**Optional.**_<br>Allows custom loading behavior by replacing what value gets loaded from the Config's `settings.txt` file. Should be a function that takes the `JSONToTable`-interpreted value and returns the real setting.<br><br>Can be used with `Save` to read the specialized save data back into its original value.
Parse | _**Optional.**_<br>Allows interpreting requested save values. Should be a function that takes the requested save value and returns the replacement. This is performed on the Server before the value is networked.<br><br>Can be used to ensure certain setting properties.
***

### Fill in `settings` with any amount of these Settings tables as you want for your Extension.

```lua
local settings = {
	["StartingPoints"] = {
		Type = TYPE_NUMBER,
		Default = 500,
		Parse = function(n) return math.Round(n) end
	}
}
```
## Creating a Custom Panel

[See how the default Type panels were made.](https://github.com/Zet0rz/nZombies-Unlimited/blob/master/lua/nzombies-unlimited/core/extensions/extension_panels.lua#L3)

When a Settings Panel is to be created, its `Create` function is run, passing the parent as the argument if any. This function should create and return a panel to be used for this Setting. The panel gets outfitted with a `Send` function. It should at some point call it on itself in to network its value to the server.
```lua
panel:Send()
```
This can be on text field focus loss, on value changed, or with a save button you add onto the panel. Avoid using Value Changed for panels that may update their values smoothly every frame, as this creates much unnecessary networking.

### Get and Set

The `CustomPanel` field must also contain `Get` and `Set` fields which contain functions for retrieving the panel's represented Setting value, and for applying a Setting value to itself.

Examples of a panel that contains a text field:
```lua
Get = function(panel) return panel.TextField:GetValue() end,
Set = function(panel, str) panel.TextField:SetValue(str) end
```
`Get` is called when the panel calls `Send()` and uses this value to network to the server (using `NetSend` if defined, otherwise default based on `Type`).

`Set` is called when networking is received (through `NetRead` if defined, otherwise default based on `Type`), and is meant to update the panel so that it is always up to date with the current settings.

## Making a Settings Panel

To get your settings to show up on your Extension's panel in the Config Settings tab, you need to define the function that is returned second on the Client (`PanelFunction` in the template). This function should create the panel that will be added into your Extension's panel.

You have access to the function **`SettingPanel`** only within this function. `SettingPanel` takes a single argument, the name of the setting you are getting the panel for, and returns a panel based on that setting's `Type` (or `CustomPanel` if defined). This panel is fully self-networking and will also update itself whenever someone else changes its value. Position, size, stylize, and modify this panel however you see fit onto the main panel you will return. Do this for each setting, and you have your completed Settings Panel. Feel free to add your own small things like text blocks, images, colors, or other panel types that you want on your Settings Panel.

_Templates coming later_