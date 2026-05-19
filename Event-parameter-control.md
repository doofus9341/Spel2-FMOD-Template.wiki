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

## Parameter Labels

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

Parameter Identifiers or IDs are another method used to access the parameters of an event. The key difference is that parameter identifiers are used in place of a parameter name string to set or get the parameter. This is useful for parameters you need to update the value of at a high frequency.

When you set a parameter by name, FMOD Studio must do an internal name-to-ID lookup to convert the parameter name into an ID. Using a parameter ID may be preferable for performance since using parameter IDs skips the internal name-to-id conversion step.

## Getting Parameter IDs

There are two primary methods for getting an FMOD Parameter ID.

Using `get_parameter_description_by_name()` or `get_parameter_description_by_index()` which both return a `ParameterDescription` that contains the `ParameterId`.

```lua
optional<ParameterDescription> get_parameter_description_by_name(string name)

optional<ParameterDescription> get_parameter_description_by_index(int index)
```

If using `get_parameter_description_by_index()` you can use, `get_parameter_description_count()` which will return the number of parameters in the event.

```lua
optional<int> get_parameter_description_count()
```

Together `get_parameter_description_count()` and `get_parameter_description_by_index()` can be used to enumerate an events parameters.

Using `get_parameter_id_by_name()` which internally gets the event parameter's `ParameterDescription`, but only returns the `ParameterId`.

```lua
optional<ParameterDescription> get_parameter_id_by_name(string name)
```

### NOTES
 - For `get_parameter_description_by_index()`, the order of parameters retrieved by index may not match what is shown in FMOD Studio. 

## Setting Parameter IDs

Parameter IDs can be set using any variation of `set_parameter_by_id()` or `set_parameter_by_id_with_label()`

Example of `set_parameter_by_id()`

| Parameter | Type | Description | Example |
| --- | --- | --- | --- |
| name | ParameterId | The parameter identifier. | param_id_variable |
| value | float | The value to set. | `1.0` |
| ignoreseekspeed | bool | Optional. Whether to ignore the parameter's seek speed and set the value immediately | `false` |

```lua
local My_Event_Description = get_event_by_id("{000000000-0000-0000-0000-000000000000}")
local ghost_parameter_description = My_Event_Description:get_parameter_description_by_name("ghost")
local ghost_parameter_id = ghost_parameter_description.id
-- Alternatively, you could call 'My_Event_Description:get_parameter_id_by_name("ghost")'

My_Event_Instance:start()

My_Event_Instance:set_parameter_by_id(ghost_parameter_id, 1.0)
```

## Getting Parameter Values

In addition to setting parameters, it is also possible to get their value.

```lua
optional<float> get_parameter_by_name(string name)

optional<float> get_parameter_by_id(ParameterId id)
```

Example:

```lua
local My_Event_Description = get_event_by_id("{000000000-0000-0000-0000-000000000000}")
local My_Event_Instance = My_Event_Description:create_instance()

My_Event_Instance:start()

local parameter_value = My_Event_Instance:get_parameter_by_name("trigger")
```