# Introduction
There may be times where you need to extend an already existing enum. For instance, when creating a custom character or item, it needs a unique enum to make it be able to be identified by the game properly.

You could cast a random int as an enum, such as `(Character)99`. However, if another mod chose that same value, there'd be a conflict, or if mystman12 eventually reached that id, your mod would begin conflicting with the base game!

# Enum Extensions
This exact problem is why the `EnumExtensions` class was created. It handles extending already existing enums providing useful methods to do so, making sure there are no conflicts from multiple mods. 

**_It does not guarantee a specific int for any given item_, and it may even change in between boots of the game. Do not use enums to store items in a file!**

## `T ExtendEnum<T>(string extendName)`
This method extends the enum provided(as T), and returns an extended enum. This only works on enums that are ints, so if an enum is a string, this won't work.

_Make sure this is likely to be unique, as although conflicts won't throw an error, it may cause wonky behavior with `GetFromExtendedName`!_

## `string GetExtendedName<T>(int val)`
This method acts as Enum.GetName but with support for extended enums. Enum.GetName would return a name such as `256` when used with an extended enum.

## `T GetFromExtendedName<T>(string name)`
Returns the first extended enum that has the specified name.