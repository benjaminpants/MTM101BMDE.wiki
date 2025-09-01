# Introduction
You very likely will want to modify the level generator in some way by changing the properties of it's LevelObject.
The issue with this is that it can be very destructive to do so if you don't know what you are doing.

Preventing this entirely is impossible, however the API provides some functionality to make the process of modifying LevelObjects easier.

# The `GeneratorManagement` Class
The `GeneratorManagement` class is included in the `MTM101BaldAPI.Registers` namespace.

It includes a register and invoke function. One is for registering a method to be called, and the other is to invoke other mods registers.

## GenerationModType Enum
In order to improve mod compatibility, this enum determines the order at which methods will be invoked.
### Preparation
This should only be used for adding entirely new potential LevelObjects
### Base
This should be used for methods that override the majority of the generator properties, almost completely transforming the level.
### Override
This should be used for overriding only certain properties of the generator, such as changing exit counts.

### Addend
This should be used for adding onto already existing properties, such as adding characters or items. Most mods will be using this.
### Finalizer
Useful for removing things that might've been added or changed by other mods, or if for one reason or another you need the final say on something.

_**Use with caution.**_

# Methods
This section will cover the methods you'll be using.

## `void Register(BaseUnityPlugin plug, GenerationModType type, Action<string, int, SceneObject> action)`
This will register a level generator action.

The parameters for the action are as follows:
1. string - The level's name (F1, F2, F3, F4, F5, etc)
2. int - The levels' numeric ID.
3. SceneObject - The scene object for the randomly generated level.

When you make changes to a level object, you must call `.MarkAsNeverUnload()` to make sure the object doesn't unload and reset when the scene changes.
You also should also call `CustomLevelObject.MarkAsModifiedByMod(PluginInfo info)` to mark a LevelObject as modified, and check it with `CustomLevelObject.IsModifiedByMod(PluginInfo)` to check if you have modified that CustomLevelObject already. Note that these methods automatically have the current loading stage (such as Addend) passed to them.

## `void Invoke(string name, int floorNumber, SceneObject obj)`
This is used to invoke all generator register functions. Use this if you are making an entirely new SceneObject

If you wish for certain stuff to stay the same, you can always change fields back once the mods are done.

**Do not call this within a generator register, that will cause an infinite loop!**

## `SceneObject.GetCustomLevelObjects()`
A useful method that gets all of the LevelObjects for the specified SceneObject (casted already to CustomLevelObjects)