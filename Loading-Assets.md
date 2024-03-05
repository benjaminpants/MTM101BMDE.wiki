# Introduction
When modding BB+, unless what you are doing is very lightweight, its likely you want to important assets of some kind, such as Texture2Ds, Sprites, and Audioclips.

The API provides helpful functions for creating these classes for use in your mods, and provides a standardized file structure for most mods.

## File Structure
Assets are expected to be put in `BALDI_Data/StreamingAssets/Modded/[MOD GUID HERE]/`

Where the MOD GUID refers to one you provided to the BepInPlugin attribute.

For example, if the API itself had assets associated with it, it's path would be `BALDI_Data/StreamingAssets/Modded/mtm101.rulerp.bbplus.baldidevapi`.

Please note however, that the API will not automatically load the assets you put in that directory, with the exception of [[Language JSONs|language-jsons]].

# API Functions

All the AssetLoader functions are in the MTM101BaldAPI.AssetTools namespace, in [AssetLoader.cs](https://github.com/benjaminpants/MTM101BMDE/blob/main/MTM101BMDE/AssetManager/AssetLoader.cs) and you'd use them via the AssetLoader static class.

This section will only cover the most important functions, if you need something that isn't documented here, check the file linked above.

FromMod functions are similar to their FromFile variants, but they start at `BALDI_Data/StreamingAssets/Modded/[MOD GUID HERE]/`.

_**Most FromMod functions have a FromFile variant! So they won't be listed here!**_

***

### `string GetModPath(BaseUnityPlugin plug)`
This returns the appropriate mod path for your mod (The one in StreamingAssets/Modded).
Useful if you are writing your own asset loading functions.

### `Texture2D TextureFromMod(BaseUnityPlugin plug, params string[] paths)`
Will generate a texture from the provided **png** file, with all the appropriate settings (no mipmaps, no anti-aliasing, etc)

### `AudioClip AudioClipFromMod(BaseUnityPlugin plug, params string[] paths)`
Will create an Audioclip from the provided mp2, mp3, wav, ogg, or aiff file.

### `Sprite SpriteFromTexture2D(Texture2D tex, float pixelsPerUnit)`
Creates a sprite from the provided Texture2D with the specified pixelsPerUnit.

### `Sprite SpriteFromTexture2D(Texture2D tex, Vector2 center, float pixelsPerUnit)`
Creates a sprite from the provided Texture2D with the specified pixelsPerUnit and centerpoint, with `new Vector2(0.5f, 0.5f)` being the center of the image.

### `string MidiFromMod(string id, BaseUnityPlugin plug, params string[] paths)`
Loads a midi file(or queues it for loading) from the specified path with the specified id.

Returns a modified ID that can be passed into `Singleton<MusicManager>.Instance.PlayMidi` to be played.