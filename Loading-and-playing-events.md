This page assumes that you have already done the following:
- [[Created an event in FMOD studio|Creating-events#creating-a-simple-event]]
- [[Built the bank file|Creating-events#building-the-bank]]
- Gotten the GUID of the event that you wish to play; or optionally, exported your FMOD Studio projects `GUIDs.txt`.
- Copied the bank file into your mod/scripts folder.

## Loading the bank
In order to play an FMOD event, you must first load the bank that the event was assigned to.

FMOD Banks can be loaded with the following command:

```lua
optional<CustomBank> load_bank(string path, FMODStudio::LoadBankFlags flags)
```

| Parameter | Type | Description | Example |
| --- | --- | --- | --- |
| path | string | Relative file path string to the bank file. | `"banks/Desktop/my_bank.bank"` |
| flags | FMODStudio::LoadBankFlags | An enum that is accessible through the global `FMOD_LOAD_BANK_FLAGS`. | `FMOD_LOAD_BANK_FLAGS.NORMAL` |

<br/>

`FMOD_LOAD_BANK_FLAGS` is an enum with the following enumerators

| Flag | Description |
| --- | --- |
| NORMAL | Standard behavior. The function will not return until the bank has finished loading. |
| NONBLOCKING | Loading occurs asynchronously rather than immediately. Minimal performance impact. Probably the flag you should use in most cases. |
| DECOMPRESS_SAMPLES | Force samples to decompress into memory when loaded, instead of staying compressed. Use NORMAL or NONBLOCKING instead. |
| UNENCRYPTED | Ignore the encryption key specified by Studio::System::setAdvancedSettings when loading this bank. Use NORMAL or NONBLOCKING instead. |

Example of a load bank command:

```lua
bank = load_bank("banks/Desktop/my_bank.bank", FMOD_LOAD_BANK_FLAGS.NONBLOCKING)
```

### NOTES
- The bank file path will differ depending on whether you are loading the bank through Overlunky (scripts/console), or a mod.
    - For mods, the bank path will be relative to the root directory of your mod.
    - For Overlunky scripts or the console, the bank path will be relative to its path in the Scripts folder.

- Unsure whether you should use NORMAL or NONBLOCKING to load the bank?
    - NORMAL blocks the thread until the bank finishes loading. You can think of this as telling the game to drop everything its doing until the bank file finishes loading.
    - NONBLOCKING loads the bank file asynchronously which does not block the thread. This won't be as fast as NORMAL, but has a minimal impact on performance. This means it could run in the background, potentially while loading other assets or during gameplay.

- You can view the `FMOD_LOAD_BANK_FLAGS` enum table in lua using ``prinspect(FMOD_LOAD_BANK_FLAGS)``

<br/>

## Preloading sample data
This assumes two things:
- You are not using streamed assets. If your event uses streamed assets, loading the sample data like this is not necessary.
- You wish to load all sample data contained in the bank at once. Preloading the entire bank may be undesirable depending on the quantity and size of audio assets the bank contains.
    - `CustomEventDescription:load_sample_data()` allows you to load only the sample data for the specified event instead of all event sample data in the bank. Ideally, you would do this way before starting an instance of your event.
    - `CustomEventDescription:create_instance()` will automatically load the sample data into memory from disk if it isn't loaded. The drawback of doing this is that there will likely be a noticeable delay between starting your event, and the event instance starting playback.

Before loading the sample data, check whether the bank has finished loading using `get_loading_state()`.

`get_loading_state()` returns an enum: `FMOD_LOADING_STATE`.

```lua
optional<FMODStudio::LoadingState> bank:get_loading_state()
```

<br/>

`FMOD_LOADING_STATE` is an enum with the following enumerators

| State | Description |
| --- | --- |
| UNLOADING | Currently unloading. |
| UNLOADED | Not loaded. |
| LOADING | Loading in progress. |
| LOADED | Loaded and ready to play. |
| ERROR | Failed to load. |

Example of checking whether the bank has finished loading:
```lua
-- This would be running inside a callback like `ON.POST_UPDATE`
local metadata_loading_state = bank:get_loading_state()

if metadata_loading_state == FMOD_LOADING_STATE.LOADING then
	print("Bank metadata loading...")
end

if metadata_loading_state == FMOD_LOADING_STATE.LOADED then
	print("Bank metadata loaded!")
	-- Do stuff; start loading sample data, maybe clear the callback, etc
end
```

<br/>

Once the bank has finished loading, you can start loading the sample data using `load_sample_data()` which returns a boolean.

```lua
bool bank:load_sample_data()
```

Just like the metadata loading state, you can check the loading state of sample data using `get_sample_loading_state()`.

`get_sample_loading_state()` returns an enum: `FMOD_LOADING_STATE`.

```lua
optional<FMODStudio::LoadingState> bank:get_sample_loading_state()
```

Preloading the banks sample data like this ensures that there is minimal delay between playing your event, and the event starting playback.

### NOTES
- If you want to display the loading state of a bank's metadata or sample data, you can use `enum_get_name` which returns a string.
```lua
enum_get_name(FMOD_LOADING_STATE, bank:get_loading_state())

enum_get_name(FMOD_LOADING_STATE, bank:get_sample_loading_state())
```

<br/>

## Loading the event description
Now that your bank file is loaded, FMOD will be able to load the metadata for your events. Event descriptions can be found with `get_event_by_id()` or using `create_fmod_guid_map()` and calling `FMODguidMap:get_event()`.

Usually, FMOD Studio would allow you to look up an event by a string path instead of having to provide your event's **Global Unique Identifier** (**GUID**). However looking up events by their string path requires building an updated strings bank containing the names of the new events. This is currently not possible, since we do not have access to the official Spelunky 2 FMOD Studio Project.

This leaves us with two options to load our events:
- Directly getting our event using its GUID using `get_event_by_id()`.
- Exporting and parsing the `GUIDs.txt` exported by FMOD Studio to create a mapping of event/snapshot paths to GUIDs.
    - `FMODguidMap` is a workaround for resolving FMOD Events and Snapshots without having to work directly with GUIDs.

Getting the event directly using the event's GUID is relatively simple. `guid_string` is the string representation of a GUID that is 32 digits long, separated by hyphens, and enclosed in braces; for example `"{00000000-0000-0000-0000-000000000000}"`.

```lua
optional<CustomEventDescription> get_event_by_id(string guid_string)
```

<br/>

Example of `get_event_by_id()`:
```lua
event_description = get_event_by_id("{000000000-0000-0000-0000-000000000000}")
```

<br/>
<br/>
<br/>

Using `FMODguidMap` requires a bit more setup initially, but once the map is created it allows you to lookup events without having to work with GUIDs. It takes a relative file path string to the `GUIDs.txt` exported by FMOD Studio.

```lua
optional<FMODguidMap> create_fmod_guid_map(string path)
```

<br/>

Example of `create_fmod_guid_map()`:
```lua
fmod_guid_map = create_fmod_guid_map("banks/GUIDs.txt")
```

<br/>

Once the `FMODguidMap` has been created, you can look up any Events or Snapshots using the string path of the event using `get_event()`.

```lua
optional<CustomEventDescription> get_event(string path)
```

<br/>

Examples of `get_event()`:
```lua
event_description = fmod_guid_map:get_event("event:/An_Event")

other_event_description = fmod_guid_map:get_event("event:/Music/Another_Event")
```

<br/>

## Playing the event
Now that you have a `CustomEventDescription`, you will be able to create instances of your event using `create_instance()`. You can create multiple instances of an event from the event description. Each event instance is an independent copy of your event separate from other instances of the event. These instances can have different local parameter values and be started or stopped independently of the other instances.

```lua
<CustomEventInstance> create_instance()
```

<br/>

Examples of `create_instance()`:

```lua
event_instance = event_description:create_instance()
```

<br/>

Now that you have a `CustomEventInstance`, you can control your event. By default, you event will not play until you explicitly call `start()` to start the event.

```lua
event_instance:start()
```

Unless you plan to either manually start and stop the event or play the event multiple times, it is best practice to call `release()` on the event instance. This lets FMOD know that once the event stops playing, it can clean up the system resources associated with the event. Once the event has been released and stops playing, the event's FMOD handle will no longer be valid. Attempting to interact with the event instance after it has been released will fail with `ERR_INVALID_HANDLE`.

```lua
event_instance:release()
```

To stop the event, you can call `stop()` with no argument.

```lua
event_instance:stop()
```

<br/>

The stop command has an optional argument that allows you to control the stop mode for the event instance:

```lua
bool stop(FMODStudio::StopMode mode)
```

<br/>

`FMOD_STOP_MODE` is an enum with the following enumerators

| MODE | Description |
| --- | --- |
| ALLOW_FADE_OUT | Allow the events AHDSR modulators to complete their release, and DSP effect tails to play out. |
| IMMEDIATE | Stops the event instance immediately. |

Internally, calling stop with no arguments is equivalent to `stop(FMOD_STOP_MODE.IMMEDIATE)` which will immediately stop the event.

Example of a stop command with an argument:

```lua
event_instance:stop(FMOD_STOP_MODE.ALLOW_FADE_OUT)
```

### NOTES
- If your event loops or does not stop within a finite time span, you will need to explicitly `stop()` the event instance even if you called `release()` after starting it. This is because FMOD will not free up resources while the event is still playing.
- Nearly all of the FMOD Studio usertypes including banks, event descriptions, and event instances have a function called `is_valid()` which returns a bool. `is_valid()` is used to check whether the object's associated FMOD handle is still valid, ensuring you aren't interacting with an object that has been released or unloaded.