# Introduction
The API introduces a method for patching conditionally, using attributes to add the conditions for a patch to be applied.

To use the conditional patch system, all you need to do is replace `PatchAll` with `PatchAllConditionals`.

# Attributes
You can apply the following attributes to your patches to add conditions in which they should be patched. _This is only evaluated when `PatchAllConditionals` is called._

## ConditionalPatchNever
This makes the patch never be applied, useful to quickly apply to certain patches to disable them.
## ConditionalPatchMod(string mod)
This makes the patch only be applied when a mod with the specified GUID is installed.
## ConditionalPatchNoMod(string mod)
This makes the patch only be applied when a mod with the specified GUID is not installed.

# Creating Your Own Conditions
To make your own conditional patch, you need to create a class that inherits from `ConditionalPatch` and override the `ShouldPatch` function.

Here is an example from [Attributes.cs](https://github.com/benjaminpants/MTM101BMDE/blob/aadfa92013193c9fc09600bb3c9a39c6c1fe17d6/MTM101BMDE/Attributes.cs#L68)!