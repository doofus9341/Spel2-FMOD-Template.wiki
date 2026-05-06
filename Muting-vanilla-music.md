When adding custom music to an area, you will likely want to mute any vanilla music that might be playing. This list is by no means exhaustive, but does include a few different approaches to mute vanilla music, each with their own benefits and drawbacks.

## Stopping the main_backgroundtrack to mute vanilla music
The easiest method to mute vanilla music is to stop the `main_backgroundtrack` from playing with `game_manager.music.main_backgroundtrack.playing` = `false`.
This completely mutes all music and ambience which may be undesirable for certain scenarios. Additionally the game may randomly restart the music, though the vanilla sound callback should catch most instances.
By hooking the creation of the `BGM_master` sound using `set_vanilla_sound_callback`, you won't need to create any `POST_UPDATE`
callbacks.

```lua
set_vanilla_sound_callback(VANILLA_SOUND.BGM_BGM_MASTER, VANILLA_SOUND_CALLBACK_TYPE.STARTED, function()
	game_manager.music.main_backgroundtrack.playing = false
end)
```

Note that you may want a `nil` check before setting `game_manager.music.main_backgroundtrack.playing`, since it will be nil if no music is currently playing.

This method will COMPLETELY mute all music and ambience. This includes normal music, dark level music, front and back layer ambience, ghost ambience, shop music, and anger music. Additionally, you can't rely on `VANILLA_SOUND_CALLBACK_TYPE.STOPPED` to automatically stop your custom music, since setting `game_manager.music.main_backgroundtrack.playing` to `false` the `BGM_master` vanilla sound will not exist.

<br/>

## Abusing event polyphony and voice stealing to mute vanilla music
FMOD allows sound designers to specify a limit on the maximum number of instances of an event that can play at any given time. Spelunky 2's BGM_master event has voice stealing on. This means that once the number of instances playing exceeds the max instances property defined in FMOD Studio, older event instances will be forced to go virtual (i.e. mute and stop mixing) once a new instance is started.

```lua
-- Get the event description for event:/BGM/BGM_master using its FMOD GUID
event_desc = get_event_by_id("{c8e06fe2-f2df-4f57-87a8-1fb71733c925}")
-- Create a second instance of the BGM_master
inst = event_desc:createInstance()
--[[
Starting the instance will exceed the FMOD Studio max instances property of the BGM_master,
effectively muting it since the event has voice stealing enabled.
]]
inst:start()
--[[
We need to do a little bit more to completely mute the new instance.
Shop music is on a separate parameter sheet and will still play,
since the default value of current_shop_type is 0 which is valid.
]]
inst:setParameterByName("current_shop_type", 11)
```

Unmuting vanilla music is fairly simple and can be done by stopping the new BGM_master event instance, and optionally releasing it (if you no longer need to mute vanilla music).

```lua
-- Unmuting the original BGM_master can be done by stopping and releasing our event instance
inst:release()
inst:stop()
inst = nil
```

The same event instance can simply be started again to mute any older instances. One benefit of muting vanilla music this way is that once the new event instance is stopped, the older instance will not start playing from the beginning and instead unmute.

<br/>

## Muting with parameters
This method is slightly more difficult than the other two, and relies on setting specific parameters of the `BGM_master` event to values outside of the range where music will play every frame.

Specifically:
- `VANILLA_SOUND_PARAM.CURRENT_THEME`
- `VANILLA_SOUND_PARAM.CURRENT_SHOP_TYPE`

First we need to create a callback to catch the creation of the BGM_master. This is because the game will create and destroy instances of the BGM_master during normal play. In order to keep the music muted, we need to have access to the `PlayingSound` handle for the BGM_master that is actively playing.

We need to be careful since the code inside of `set_vanilla_sound_callback()` runs on a separate thread. This means that modifying the global state or printing inside of the callback is unsafe and likely to cause a crash.

```lua
local bgm_master_psound

function set_bgm_master_psound(psound)
    bgm_master_psound = psound
end

set_vanilla_sound_callback(VANILLA_SOUND.BGM_BGM_MASTER, VANILLA_SOUND_CALLBACK_TYPE.CREATED, function(psound)
	bgm_master_psound = psound
	
	set_bgm_master_psound(bgm_master_psound)
end)
```

Now that we have a hook in place to catch the creation of the BGM_master event, we can create another callback to set the parameters we want to change on each frame.

