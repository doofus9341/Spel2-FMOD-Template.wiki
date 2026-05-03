Event parameters are variables that allow you to control your FMOD Studio Project. Parameters are a powerful tool that can be used to add complex behavior to events, or dynamically control properties of the event while the game is running.

## Controlling event parameters

You can control the parameters of a `CustomEventInstance` using variations of `set_parameter_by_name` or `set_parameter_by_id`

Example of `set_parameter_by_name()`

| Parameter | Type | Description | Example |
| --- | --- | --- | --- |
| name | string | The parameter name (case sensitive). | `"trigger"` |
| value | float | The value to set. | `1.0` |
| ignoreseekspeed | bool | Optional. Whether to ignore the parameter's seek speed and set the value immediately | `true` |


Internally, calling variants of `set_parameter_by_name()` or `set_parameter_by_id()` without an `ignoreseekspeed` argument is equivalent to calling them with an `ignoreseekspeed` argument of `false`.

### Parameter Labels

TODO.

## Parameter IDs

TODO.

## Getting parameters

