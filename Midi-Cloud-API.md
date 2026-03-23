This midi player is broken up into 2 parts, `midiPlayerClient`, and `midiPlayerCloud`. `midiPlayerClient` is the built in UI, compression, uploading, etc. `midiPlayerCloud` contains the midi parsing (loading) and playing, along with the .. extensive sample library (1.4mb 🥴). This section explains how to make your own `midiPlayerClient` for if you want to use the `midiPlayerCloud` for your own project! If you simply wish to use the midi player, please read the [[main wiki page here](https://github.com/ChloeSpacedOut/figura-midi-player/wiki)](https://github.com/ChloeSpacedOut/figura-midi-player/wiki).
# Loading the Cloud Avatar
Figura doesn't have a built in way for loading avatars with avatars. The easiest way is to render a player head on a world part with a script. I'll save you the hassle and just give you a script you can copy paste, but its not hard to make yourself.
```lua
local midiPlayerCloudID = "c0cfded1-a213-47d5-8054-94437f4fb906"
local avatarID = {}
avatarID[1],avatarID[2],avatarID[3],avatarID[4] = client.uuidToIntArray(midiPlayerCloudID)
local midiPlayerHeadItem = world.newItem([=[minecraft:player_head{display:{Name:'{"text":"midiHead"}'},SkullOwner:{Id:[I;]=]..avatarID[1]..","..avatarID[2]..","..avatarID[3]..","..avatarID[4]..[=[]}}]=])
local worldPart = models:newPart("midiPlayerHead","WORLD")
local midiPlayerHeadTask = models.midiPlayerHead:newItem("midiPlayerHead")
midiPlayerHeadTask:setItem(midiPlayerHeadItem)
    :setScale(0)
```
# Creating your Midi Instance
`midiPlayerCloud` provides isolated instances, to help prevent collisions with multiple `midiPlayerClient`s. To create your own, you must first access `midiPlayerCloud`'s avatar variables. You can do so with:
```lua
local midiAPI = world.avatarVars()["c0cfded1-a213-47d5-8054-94437f4fb906"]
```
You may not want to run this in init, as the midi player cloud avatar will not immediately load. Instead, create a tick function and check if `midiAPI` and `midiAPI.newInstance` exist.

With this done, you can now run `newInstance()` to create a new midi instance. This function has 3 fields, an `instanceID`, `target` and `avatar`. `instanceID` is a unique string ID your instance should use, and the `target` is where your music will play. Target can either be an entity, block task, or simple vec3 coordinate. If you choose an entity, the midi player instance will always play music at its position.

Finally, `avatar` is an instance of your avatar api. Simply type "avatar". This exists so midi player cloud can securely check your set permission level, and is immediately discarded after this. If either your permission level is not set to MAX, or midi player cloud is not set to MAX on the current client, midi player cloud will refuse to provide an instance and return nil. Make sure to add a check for this scenario.

An example of this function:
```lua
local instance = midiAPI.newInstance(player:getName(),player)
if not instance then
	log("instance was not created, aborting code!")
	return
end
```
# Killing your Midi Instance
It is very important that your midi instance have a kill condition, otherwise songs may continue to play when isn't expected (e.g. after you disconnect from a world, after you break a skull playing a song, etc). By default, the only condition that will kill a midi instance is attempting to create another instance with the same ID, but you can set up your own conditions with `setShouldKillInstance()`. `setShouldKillInstance()` has 1 field, a function which will be run every frame. The returned value of the function should be a boolean which will determine if the instance will be killed. An instance will be killed if this function returns true. An example of this function:
```lua
instance:setShouldKillInstance(function()
	-- your code here
	return bool
end)
```
alternatively, you can create the function directly:
```lua
instance.shouldKillInstance = function()
	-- your code here
	return bool
end
```
Here's an example function of checking if the host entity is still connected to the server, and killing the instance if they disconnect:
```lua
instance:setShouldKillInstance(function()
	local avatarOwnerName = avatar:getEntityName()
	local isHostOffline = true
	for _,playerName in pairs(client.getTabList().players) do
		if playerName == avatarOwnerName) then
			isHostOffline = false
		end
	end
	return isHostOffline
end)
```
# Creating a Song
You can simply create a song with `newSong()`. `newSong()` has 2 fields, `name` and `midiData`. `name` is just the name of the song. This should be unique, as it is also the ID. `midiData` is of course the raw midi data of the song as a string. This data can be from any source (data folder, pinged, player head data, stored inside avatar, etc) so there's no specific tutorial on how to get this data. An example of this function:
```lua
local song = instance:newSong("Balatro - Balatro Theme",midiData)
```
`newSong()` will return the created song, but all songs will also be stored in `instance.songs`, so storing songs is optional.
# Loading and Playing a Song
Once a song is created, it must be loaded (parsed). You can do so with `load()`. Will load your song asynchronously, so it will take some time. This is to help prevent game freezes when loading larger midi files. You can modify the speed with an optional `speed` field in the `load()` function. For example:
```lua
-- loads song at 5x speed
song:load(5)
```
You can access how much a song has loaded with `song.loadProgress`, if a song is currently loading with `song.isLoading` and if a song has finished loading with `song.loaded`.

Songs can then be played with the `play()` function. If you try to play a song that has not loaded yet, it will load first at default speed, then play. It's not recommended to rely on this though. You can of course pause songs with `pause()`, and stop with `stop()`. 
For more advanced functions and uses, please read the documentation.