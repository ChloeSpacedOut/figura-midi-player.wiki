# MidiPlayer
## newInstance()
`<midiPlayer>.newInstance(String ID, Entity target, AvatarApi avatar) → Returns  Instance`
`<midiPlayer>.newInstance(String ID, BlockTask target, AvatarApi avatar) → Returns  Instance`
`<midiPlayer>.newInstance(String ID, Vec3 target, AvatarApi avatar) → Returns  Instance`

Creates a new instance.
```lua
local instance = midiPlayer.newInstance("myInstance",player)
```
## listSounds()
`<midiPlayer>.listSounds() → Returns Table`

Returns a list of all custom sound names in the midi player cloud avatar.
```lua
local soundList = midiPlayer.listSounds()
```
## getSound()
`<midiPlayer>.getSound(String ID) → Returns Sound`

Returns a sound object from the midi player cloud avatar.
```lua
local sound = midiPlayer.getSound("samples.031. Distortion Guitar.Sustain.42")
```
## sessionID
`<midiPlayer>.sessionID → Returns  String`

Returns UUID of current midi player cloud session. You can check if this changes to see if the client has reloaded the midi player cloud avatar.
```lua
local sessionId = midiPlayer.sessionID
```
# Instance
## newSong()
`<instance>:newSong(String name, String midiData) → Returns Song`

Creates a new song.
```lua
instance:newSong.newInstance("mySong",midiData)
```
## setTarget()
`<instance>:setTarget(Entity target) → Returns Instance`
`<instance>:setTarget(BlockTask target) → Returns Instance`
`<instance>:setTarget(Vec3 target) → Returns Instance`

Sets the current instance target.
```lua
instance:setTarget(vec(0,0,0))
```
## getTarget()
`<instance>:getTarget() → Returns Target`

Returns the current instance target.
```lua
local target = instance:getTarget()
```
## setVolume()
`<instance>:setVolume(Number volume) → Returns Instance`

Sets the current instance volume. Range between 0 and 1, default is 1.
```lua
instance:setVolume(0.5)
```
## getVolume()
`<instance>:getVolume() → Returns Number`

Returns the current instance volume.
```lua
local volume = instance:getVolume()
```
## getPermissionLevel()
`<instance>:getPermissionLevel() → Returns String`

Returns the cloud avatar's current permission level on the client.
```lua
local permissionLevel = instance:getPermissionLevel()
```
## setOnMidiEvent()
`<instance>:setOnMidiEvent(Function onMidiEventFunction) → Returns Instance`

Sets a function what will run when a midi even is executed. Function has 4 parameters + self:
- `Instance`: the current instance. This is `self`
- `Midi Event Data`: the data contained in the played midi event
- `Active Track`: the midi track currently being used by this midi event
- `Track ID`: the ID of the track currently being used by this midi event
- `Active Song`: the song that is currently playing
```lua
instance:setOnMidiEvent(function(instance,midiEventData,activeTrack,trackID,activeSong)
    -- function here
end)
```
alternatively, you can make the function yourself:
```lua
function instance:onMidiEvent(midiEventData,activeTrack,trackID,activeSong)
    -- function here
end
```
## setShouldKillInstance()
`<instance>:setShouldKillInstance(Function shouldKillInstanceFunction) → Returns Instance`

Sets a function what will run every tick to check if the instance should be killed. Returned value determines if the instance will be killed or not.
```lua
instance:setShouldKillInstance(function()
    -- function here
    return bool
end)
```
alternatively, you can make the function yourself:
```lua
function instance:shouldKillInstance()
    -- function here
    return bool
end
```
## keepAlive()
`<instance>:keepAlive() → Returns Instance`

An optional function that by default does nothing other than set `instance.shouldKeepAlive` to true. You can use this function alongside checking for `instance.shouldKeepAlive` inside your `shouldKillInstance` to reliably kill your instance if your avatar unloads. For example
```lua
instance:keepAlive()
```

## midi
`<instance>.midi → Returns Midi`

Provides the midi API.
```lua
local midiAPI = instance.midi
```
## soundfont
`<instance>.soundfont → Returns Table`

Provides instrument soundfont data.
```lua
local soundfont = instance.soundfont
```
## isRemoved
`<instance>.isRemoved → Returns Boolean`

Returns if the midi instance has been removed.
```lua
local midiAPI = instance.isRemoved
```
## songs
`<instance>.songs → Returns Table`

Returns midi song table, which stores all songs in the instance.
```lua
local songs = instance.songs
```
## tracks
`<instance>.tracks → Returns Table`

Returns midi tracks table, which stores all track tables in the instance.
```lua
local tracks = instance.tracks
```
## channels
`<instance>.channels → Returns Table`

Returns midi channels table, which stores all channel objects in the instance.
```lua
local channels = instance.channels
```
## remove()
`<instance>:remove() → Returns nil`

Removed the current midi instance.
```lua
instance:remove()
```
# Song
## play()
`<song>:play() → Returns Song`

Plays the song. If song is not loaded, will first load song then play it.
```lua
song:play()
```
## stop()
`<song>:stop() → Returns Song`

Stops the song.
```lua
song:stop()
```
## loop()
`<song>:loop() → Returns Song`

Sets the song to looping.
```lua
song:loop()
```
## setLoop()
`<song>:setLoop(Boolean isLooping) → Returns Song`

Sets the state of if the song should loop.
```lua
song:setLoop(true)
```
## getLoop()
`<song>:getLoop() → Returns Boolean`

Gets the state of if the song should loop.
```lua
local isLooping = song:getLoop()
```
## setOnEnd()
`<song>:setOnEnd(Function onEndFunction) → Returns Song`

Sets a function what will run when a song reaches its end. Function has 1 parameter + self:
- `Song`: the song that has ended or looped. This is `self`
- `Loop State`: if the song that has reached its end just looped
```lua
song:setOnEnd(function(song,loopState)
    -- function here
end)
```
alternatively, you can make the function yourself:
```lua
function song:onEnd(loopState)
    -- function here
end
```
## setOnLoaded()
`<song>:setOnLoaded(Function onLoadedFunction) → Returns Song`

Sets a function what will run when a song finishes loading.
```lua
song:setOnLoaded(function(song)
    -- function here
end)
```
alternatively, you can make the function yourself:
```lua
function song:onLoaded()
    -- function here
end
```
## setSpeed()
`<song>:setSpeed(Number speed) → Returns Song`

Sets the speed the song will play.
```lua
song:setSpeed(0.5)
```
## getSpeed()
`<song>:getSpeed() → Returns Number`

Gets the speed the song will play.
```lua
local speed = song:getSpeed()
```
## setTime()
`<song>:setTime(Number quarterNote) → Returns Song`

Sets the time of the song in quarter notes. 
```lua
song:setTime(64)
```
## getTime()
`<song>:getTime() → Returns Number`

Sets the current time of the song in quarter notes. 
```lua
local time = song:getTime()
```
## pause()
`<song>:pause() → Returns Song`

Pauses the song.
```lua
song:pause()
```
## load()
`<song>:load(Number speed) → Returns Song`

Loads (parses) the song.
```lua
song:load(2)
```
## remove()
`<song>:remove() → Returns nil`

Removes the song.
```lua
song:remove()
```
# Note
## play()
`<note>:play(Table instance, Number pitch, Number velocity, Number channelID, Number trackID, Number systemTime, Vec3 position) → Returns Note`

Creates a new note. Must be accessed through midi api. Position is optional.
```lua
midiApi.note:play(instance,pitch,velocity,channelID,trackID,sysTime,pos)
```
## sustain()
`<note>:sustain() → Returns Note`

Switches a note to sustain mode. Is triggered automatically.
```lua
note:sustain()
```
## release()
`<note>:release(Number systemTime) → Returns Note`

Releases a note. Released notes still exist and resonate.
```lua
note:release(sysTime)
```
## stop()
`<note>:release() → Returns nil`

Removes a note and kills all sounds.
```lua
note:stop()
```