Event parameters are variables that allow you to control your FMOD Studio Project. Parameters are a powerful tool that can be used to add complex behavior to events, or dynamically control properties of the event while the game is running.

## Controlling event parameters

You can control the parameters of a `CustomEventInstance` using variations of `set_parameter_by_name` or `set_parameter_by_id`

Example of `set_parameter_by_name()`

| Parameter | Type | Description | Example |
| --- | --- | --- | --- |
| name | string | The parameter name (case sensitive). | `"trigger"` |
| value | float | The value to set. | `1.0` |
| ignoreseekspeed | bool | Optional. Whether to ignore the parameter's seek speed and set the value immediately | `true` |

```lua
local My_Event_Description = get_event_by_id("{000000000-0000-0000-0000-000000000000}")
local My_Event_Instance = My_Event_Description:create_instance()

My_Event_Instance:start()

My_Event_Instance:set_parameter_by_name("trigger", 1.0, true)
```

Internally, calling variants of `set_parameter_by_name()` or `set_parameter_by_id()` without an `ignoreseekspeed` argument is equivalent to calling them with an `ignoreseekspeed` argument of `false`.

### Parameter Labels

Labeled parameters are a type of parameter that use strings or labels instead of float values. This allows you to define a list of strings in the FMOD Studio project that map to different values.

As an example, consider an event containing different vocal reactions for multiple NPCs that is controlled using a parameter named `type`.

| Parameter Value | Sound Name |
| --- | --- |
| 1.0 | NPC_1_negative |
| 2.0 | NPC_1_neutral |
| 3.0 | NPC_1_positive |
| ... | ... |
| 11.0 | NPC_4_neutral |
| 12.0 | NPC_4_positive |

Instead of having to keep track of which value maps to which reaction, you could use labeled parameters.

| Parameter Label | Sound Name |
| --- | --- |
| "Npc_1_neg" | NPC_1_negative |
| "Npc_1_neu" | NPC_1_neutral |
| "Npc_1_pos" | NPC_1_positive |
| ... | ... |
| "Npc_4_neu" | NPC_4_neutral |
| "Npc_4_pos" | NPC_4_positive |

<br/>

The labeled parameters of a `CustomEventInstance` can be be controlled using either variation of `set_parameter_by_name_with_label()` and `set_parameter_by_id_with_label()`.

Example of `set_parameter_by_name_with_label()`

| Parameter | Type | Description | Example |
| --- | --- | --- | --- |
| name | string | The parameter name (case sensitive). | `"type"` |
| label | string | The labeled value for the given name (case sensitive). | `"NPC_1_pos"` |
| ignoreseekspeed | bool | Optional. Whether to ignore the parameter's seek speed and set the value immediately | `false` |

```lua
local NPC_Vocal_Event_Description = get_event_by_id("{000000000-0000-0000-0000-000000000000}")
local NPC_Vocal_Event_Instance = NPC_Vocal_Event_Description:create_instance()

NPC_Vocal_Event_Instance:set_parameter_by_name_with_label("type", "NPC_1_pos")

NPC_Vocal_Event_Instance:start()
```

## Parameter IDs

Parameter Identifiers or IDs are 

## Getting parameters

TODO.