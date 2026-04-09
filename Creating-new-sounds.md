# Creating your first event
Every sound or piece of music in Spelunky 2 is an event. Events are instanceable units of sound content that you can trigger, control, and stop using game code.

## FMOD Studio Events Crash Course

An event can be simple sound or music that plays once, and does not loop. Events can also contain looping audio, complex behavior such as dynamic music, or audio that changes depending on the event instances parameter values.

FMOD Studio has two key concepts relating to events: event descriptions, and event instances.

Event descriptions are analogous to a blueprint for an event since they contain the events metadata. Event descriptions are used to create instances of the event, control the whether the events audio sample data is loaded into memory, or query information about the events parameters.

Event instances can be thought of as a copy of an event that can be played and controlled concurrently alongside copies of that event.

## Creating a simple event
1. In the Spel2-FMOD-Template is a folder called spelunky2-mods. This is a blank template project that contains all of the necessary mixer content such as Group Buses and Return Buses that allow you to route audio into Spelunky 2's mixer.
2. Open **spelunky2-mods.fspro** in FMOD Studio.
3. In FMOD Studio, select File > Save As. In the save dialogue, give the project a new name such as the name of your mod. The project will now be saved into a new folder with the name you chose, as _[name]_.fspro.
4. In the **Banks** tab of the event editor, right click and create a new bank. Name it something such as _MyMod_ or _MyMod_Music_. This is important since it is where you will assign the events that you will create next.
5. Go back to the **Events** tab of the event editor. Right click, select **New event** and give it a name.
6. The event you created is currently `#unassigned` and will not be built with your Bank. To assign it to a Bank, right click the event, select **Assign to Bank** and browse to the Bank you created earlier.
7. Now that the event has been assigned to a bank, you can create the event. Select the event you created, and in the events tab click click to add a sheet. For this simple event, choose **Add Timeline Sheet**.
8. In the Timeline sheet, right click the Master audio track and select **Add Audio Track**.
9. Drag an audio file onto the audio track, once it appears, you can select the Logic Tracks section above the asset and select **Add Loop Region**. Resize the loop region so that the audio loops correctly.
10. Select the Master track. Before the Fader, right click and select **Add Send** > To Mixer > Master_SUM > Master_BGM > BGM_submaster > BGM_front > bgm_normal.
11. Next to the Send, turn the volume on the Fader all the way down until it displays -∞ dB. This stops the event from outputting audio to the Master Bus, or Group Bus it resides in which prevents duplicate audio signals. Sends like their name suggests send a duplicate audio signal from their point in the signal chain of a track to a return track, or in this case a return bus.
12. Turn up the volume on the Send you created on the Master track to something reasonable such as -5.00 dB.

## Building the Bank
1. You're not done quite yet, you need to build the Bank in order for FMOD to be able to use it. Make sure to save the project first.
2. Select File > Build.
3. You will need to get the GUID of your event which is necessary to play it in-game. There are two methods to get the GUID of your event.
* Right click the event, select **Copy GUID**
* Select File > Export GUIDs... which will export all of the GUIDs of events in your project into a text file.

## Playing your new event in-game

TODO.

# Muting vanilla music
When adding custom music to an area, you will likely want to mute any vanilla music that might be playing. These methods are by no means exhaustive, but do include a few different methods to mute vanilla music.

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

This method will COMPLETELY mute all music and ambience. This includes normal music, dark level music, front and back layer ambience, ghost ambience,
shop music, and anger music. Additionally, you can't use `VANILLA_SOUND_CALLBACK_TYPE.STOPPED` to automatically stop music, since setting `game_manager.music.main_backgroundtrack.playing` to `false` stops the music.


## Abusing event polyphony and voice stealing to mute vanilla music
FMOD allows sound designers to specify a limit on the maximum number of instances of an event that can play at any given time. Spelunky 2's BGM_master event has voice stealing on. This means that once the number of instances playing exceeds the max instances property defined in FMOD Studio, older event instances will be forced to go virtual (i.e. mute and stops mixing) once a new instance is started.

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