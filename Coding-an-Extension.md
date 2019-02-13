## Intro

An Extension is written in Lua just like any Garry's Mod addon. If you cannot program for Garry's Mod, you might be better of learning that first, or committing to learning through this.

# The Roots of the Code

In an nZombies Unlimited Extension, the code stems from the two root files; `nzombies.lua` and `sandbox.lua`. These are as described in [Extension Structure](https://github.com/Zet0rz/nZombies-Unlimited/wiki/Extension-Structure) run when the Extension is loaded in nZombies Unlimited or Sandbox (Creative) respectively. Both of these files are run _shared_, meaning both `SERVER` and `CLIENT` execute these two files.

If your Extension is simple, you may choose to pack all your code into one of these two files. However you are also freely able to use `include` and `AddCSLuaFile` to include additional files. Both nZombies and Sandbox may load the same files if they wish.

### The "Realms"

While `SERVER` and `CLIENT` (and Menu) are still the only _real_ realms, in an Extension, two additional "realms" exist: Sandbox vs nZombies Unlimited, Creative Mode vs Main Gamemode. These have globals that work exactly like `SERVER` and `CLIENT`:

- `NZU_SANDBOX`
- `NZU_NZOMBIES`

These are only true in their respective gamemodes.
***
An Extension may choose to not have a `nzombies.lua` or `sandbox.lua` file at all. In this case, no code is run in that gamemode. It is also possible to not have either of the two files, though at that point the Extension is pointless.

# Writing the Code

From these files, any code can be written. You do not need to handle a disabled state, as your code will only run if the Config requests this Extension to be loaded. You may choose to provide your Extension as a library of functions, or you can create your own "private" code, or a mix of both. There is no implicit ENT or SWEP loading capability, however you can register Entities and Weapons using the Garry's Mod functions [scripted_ents.Register](http://wiki.garrysmod.com/page/scripted_ents/Register) and [weapons.Register](http://wiki.garrysmod.com/page/weapons/Register).
```lua
scripted_ents.Register(ENT, "classname")
weapons.Register(SWEP, "classname")
```

### Providing a Library

Your Extension will be accessible to all other Extensions and code as a Library, which you can choose to fill out with functions. Your `EXTENSION` table can be gotten using `nzu.Extension()`. Note that this __only works during loading!__ You will need to save a local variable of it in each file you want to access it.

```lua
local EXTENSION = nzu.Extension()

function EXTENSION.SomeTestFunction()

end
```

**Note** that a `Settings` field on `EXTENSION` should not be defined, as that is already defined by the Extension Manager. See below.

### Getting Settings

If your Extension contains a `settings.lua` file and this file defines a valid Settings Metatable, your `EXTENSION` will contain the `Settings` field. Each key is the name of the setting, and the value is its current value. Below is an example of an Extension that constantly damage all players at a certain interval:
```lua
local EXTENSION = nzu.Extension()
local settings = EXTENSION.Settings

local nextdamage = 0
hook.Add("Think", "myextension_DamagePlayers", function()
	if CurTime() > nextdamage then
		for k,v in pairs(player.GetAll()) do
			v:TakeDamage(10)
		end
		nextdamage = CurTime() + settings.Delay
	end
end)
```
Notice the `settings.Delay` which is read from `EXTENSION.Settings`. This will have the value of this Config's `Delay` setting, so long as the `settings.lua` file defines `Delay` as a setting. See [Adding Settings to an Extension](https://github.com/Zet0rz/nZombies-Unlimited/wiki/Adding-Settings-to-an-Extension) on doing that.

# Resources

Always keep your resources open while you code.

Garry's Mod Wiki | nZombies Unlimited Reference
--- | ---
http://wiki.garrysmod.com/page/Main_Page | _Not yet written._