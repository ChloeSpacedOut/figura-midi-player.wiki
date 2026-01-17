This midi player is broken up into 2 parts, `midiPlayerClient`, and `midiPlayerCloud`. `midiPlayerClient` is the built in UI, compression, uploading, etc. `midiPlayerCloud` contains the midi parsing (loading) and playing, along with the .. extensive sample library (1.4mb 🥴). This section explains how to make your own `midiPlayerClient` for if you want to use the `midiPlayerCloud` for your own project! If you simply wish to use the midi player, please read the [main wiki page here](https://github.com/ChloeSpacedOut/figura-midi-player/wiki).
# Loading the Cloud Avatar
Figura doesn't have a built in way for loading avatars with avatars. The easiest way is to render a player head on a world part with a script. I'll save you the hassle and just give you a script you can copy paste, but its not hard to make yourself.
```lua
local midiPlayerCloudID = "c0cfded1-a213-47d5-8054-94437f4fb906"
midiPlayer.avatarID[1],midiPlayer.avatarID[2],midiPlayer.avatarID[3],midiPlayer.avatarID[4] = client.uuidToIntArray(midiPlayerCloudID)
local midiPlayerHeadItem = world.newItem([=[minecraft:player_head{display:{Name:'{"text":"midiHead"}'},SkullOwner:{Id:[I;]=]..midiPlayer.avatarID[1]..","..midiPlayer.avatarID[2]..","..midiPlayer.avatarID[3]..","..midiPlayer.avatarID[4]..[=[]}}]=])
local worldPart = models:newPart("midiPLayerHead","WORLD")
local midiPlayerHeadTask = models.midiPLayerHead:newItem("midiPlayerHead")
midiPlayerHeadTask:setItem(midiPlayerHeadItem)
    :setScale(0)
```
# Creating your Midi Instance
`midiPlayerCloud` provides isolated instances, to help prevent collisions with multiple `midiPLayerClient`s. To create your own, you must first access `midiPlayerCloud`'s avatar variables. You can do so with:
```lua
local midiAPI = world.avatarVars()["c0cfded1-a213-47d5-8054-94437f4fb906"]
```
You may not want to run this in init, as the midi player cloud avatar will not immediately load. Instead, create a tick function and check if `midiAPI` and `midiAPI.newInstance` exist.

With this done, you can now run `newInstance()` to create a new midi instance. This function has 2 fields, an `instanceID` and `target`. `instanceID` is a unique string ID your instance should use, and the `target` is where your music will play. Target can either be an entity, block task, or simple vec3 coordinate. If you choose an entity, the midi player instance will always play music at its position. An example of this function:
```lua
local instance = midiAPI.newInstance(player:getName(),player)
```
# Updating your Midi Instance
A midi instance will not play or load songs on its own, you must run update events to control when it runs.
When `updatePlayer()` is run, the midi player will update, progressing your song. It's reccomended to put this function inside a render event., as render events provide more precision. If this function is not run at least once a second, midi player cloud will discard your instance, so updating your player is not optional. An example of this function:
```lua
function events.render()
    instance:updatePlayer()
end
```
You must also run `updateParser()` to ensure your songs will load. It's recommended to put this function inside a tick event, as they are steady, meaning songs will load at the same speed on all clients. An example of this function:
```lua
function events.tick()
    instance:updateParser()
end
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