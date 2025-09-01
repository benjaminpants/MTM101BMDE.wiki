Please refer to the level generator page to see what changes you must make in that regard, as the API no longer stops SceneObjects from sharing LevelObjects.

# Metadata
NPCs with the "Character.Null" enum no longer have metadata, due to multiple entirely different NPCs sharing those enums. Make sure your mods account for NPCs not having metadata.

# Loading
RegisterOnAssetsLoaded with the post bool parameter has been deprecated.

RegisterOnLoadingScreenStart has been deprecated, use RegisterOnAssetsLoaded with the parameter of LoadingEventOrder.Start