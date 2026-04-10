# Loading and playing events in-game
This page assumes that you have already done the following:
- Created an event in FMOD studio.
- Gotten the GUID of the event that you wish to play; or optionally, exported your FMOD Studio projects `GUIDs.txt`.
- Built the bank file.
- Copied the bank file into your mods folder.

## Loading the bank

In order to play an FMOD event, you must first load the bank that the event was assigned to.

FMOD Banks can be loaded with the following command:

``optional<CustomBank> load_bank(string path, FMODStudio::LoadBankFlags flags)``

Where path is a relative file path string to the bank file, for example `"./my_bank.bank"`.

Flags is an enum. The enum is available in lua as FMOD_LOAD_BANK_FLAGS.

| Flag | Description |
| ------------- | ------------- |
| NORMAL | Standard behavior. The function will not return until the bank has finished loading. |
| NONBLOCKING | Loading occurs asynchronously rather than immediately. Minimal performance impact. Probably the flag you should use in most cases. |
| DECOMPRESS_SAMPLES | Force samples to decompress into memory when loaded, instead of staying compressed. Use NORMAL or NONBLOCKING instead. |
| UNENCRYPTED | Ignore the encryption key specified by Studio::System::setAdvancedSettings when loading this bank. Use NORMAL or NONBLOCKING instead. |

Example:

``bank = load_bank("file/path/to/your_bank.bank", FMOD_LOAD_BANK_FLAGS.NONBLOCKING)``

### NOTES:
- The bank file path will differ depending on whether you are loading the bank through Overlunky (scripts/console), or a mod.

- Loading banks: NORMAL or NONBLOCKING? NORMAL blocks the thread until the bank finishes loading, whereas NONBLOCKING does not. You can think of NORMAL as telling the game to drop everything its doing until the bank file is loaded. NONBLOCKING on the other hand runs in the background and doesn't impact performance as much, but may be slower than NORMAL.

- Alternatively you can view the enum table in lua with the following command: ``prinspect(FMOD_LOAD_BANK_FLAGS)``

## Loading sample data

TODO

```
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