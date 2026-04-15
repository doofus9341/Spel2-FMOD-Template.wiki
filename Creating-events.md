Every sound or piece of music in Spelunky 2 is an event. Events are instanceable units of sound content that you can trigger, control, and stop using game code.

## FMOD Studio Events Crash Course
An event can be as simple as a sound or piece of music that plays once without looping. An event could also contain looping audio, complex behavior such as dynamic music, or audio that changes depending on the event instance's parameter values.

FMOD Studio has two key concepts relating to events: event descriptions, and event instances.

Event descriptions are analogous to a blueprint for an event. They contain the event's metadata. Event descriptions are used to create instances of the event, control the whether the event's audio sample data is loaded into memory, or query information about the event's parameters.

An event instance can be thought of as a copy of an event. Instances can be played and controlled independent of other instances.

## FMOD Studio Banks
Before you can create an event, you must create a bank. A bank is a compressed collection of events and assets. Banks are useful for resource management because they can be used to control which events and assets are loaded in memory.

For example, you could split your mod's audio assets into an SFX bank and a music bank. By doing so, you can quickly preload critical sound effects from the SFX bank into memory and play them almost immediately while waiting for the larger music bank to finish loading. 

## Creating a bank
1. In the Spel2-FMOD-Template is a folder called spelunky2-mods. This is a blank FMOD Studio project that only contains the required Group and Return buses necessary to create a new event. This allows you to route your events audio into the appropriate buses in Spelunky 2's mixer.
2. Open **spelunky2-mods.fspro** in FMOD Studio.
3. In FMOD Studio, select `File > Save As`. In the save dialogue, give the project a new name such as the name of your mod. The project will now be saved into a new folder with the name you chose, as _[name]_.fspro.
4. In the **Banks** tab of the event editor, right click and create a new bank. Name it something such as _MyMod_ or _MyMod_Music_. This is important since it is where you will assign the events that you will create next.

## Creating a simple event
1. Go back to the **Events** tab of the event editor. Right click, select **New event** and give it a name.
2. The event you created is currently `#unassigned` and will not be built with your Bank. To assign it to a Bank, right click the event, select **Assign to Bank** and browse to the Bank you created earlier.
3. Now that the event has been assigned to a bank, you can begin designing it. Select the new event you created, and in the **Events** tab click to add a sheet. For this simple event, choose **Add Timeline Sheet**.
4. In the Timeline sheet, right click the Master audio track and select **Add Audio Track**.
5. Once the audio track has appeared, drag an audio file onto it. Select the Logic Tracks section above the asset and select **Add Loop Region**. Resize the loop region so that the audio loops correctly.
6. Select the Master track. Before the Fader, right click and select `Add Send > To Mixer > Master_SUM > Master_BGM > BGM_submaster > BGM_front > bgm_normal`.
7. Next to the Send, turn the volume on the Fader all the way down until it displays -∞ dB. This stops the event from outputting audio to the Master Bus or the Group Bus it resides in. This prevents the duplication of audio signals. Sends, like the name suggests, send a duplicate audio signal from their point in the signal chain of a track to a return track, or in this case a return bus.
8. Turn up the volume on the Send you created on the Master track to something reasonable such as -5.00 dB.

## Building the Bank
1. You're not done quite yet, you need to build the Bank in order for FMOD to be able to use it. Make sure to save the project first.
2. Select `File > Build`.
3. You will need to get the GUID of your event which is necessary to play it in-game. There are two methods to get the GUID of your event.
    - Right click the event. Select **Copy GUID**.
    - Select `File > Export GUIDs...` which will export all of the GUIDs of events in your project into a text file.