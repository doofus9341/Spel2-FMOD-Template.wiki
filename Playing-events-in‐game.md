# Loading and playing events in-game
This page assumes that you have already done the following:
- Created an event in FMOD studio.
- Gotten the GUID of the event that you wish to play; or optionally, exported your FMOD Studio projects `GUIDs.txt`.
- Built the bank file.
- Copied the bank file into your mods folder.

In order to play an FMOD event, you must first load the bank that contains the event. 

TODO:

## Loading the bank and sample data
``prinspect(FMOD_LOAD_BANK_FLAGS)``


### NOTE: The bank file path will differ depending on whether you are loading the bank through Overlunky (scripts/console), or a mod.
```
bank = load_bank("your_bank.bank", FMOD_LOAD_BANK_FLAGS.NONBLOCKING)

enum_get_name(FMOD_LOADING_STATE, bank:get_loading_state())

enum_get_name(FMOD_LOADING_STATE, bank:get_sample_loading_state())

bank:load_sample_data()
```

## Playing the event
```
event_description = get_event_by_id("{000000000-0000-0000-0000-000000000000}")

event_instance = event_description:create_instance()

event_instance:start()

event_instance:release()

event_instance:stop()
```