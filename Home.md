# Current entity structure

This integration exposes TROVIS controller(s) as main device and its functional areas as linked subdevices.

The library `trovis-modbus` remains the source of truth for Modbus data points: register/coil address, type, scaling, enum mapping, invalid values and writable flags live in the component descriptors. The Home Assistant integration only decides how these existing library fields are represented as Home Assistant entities.

## Device model

Main device:

* `Trovis 557x` controller

Linked subdevices:

* `Rk1 - Heating circuit 1`
* `Rk2 - Heating circuit 2`
* `Rk3 - Heating circuit 3`
* `Rk4 - Domestic hot water`
* `Measurements`

German display names use the manufacturer notation `Rk` with a lowercase `k`, meaning `Regelkreis` (`circuit`).

Entity IDs use lowercase technical keys:

* `rk1`
* `rk2`
* `rk3` _(not available on all models)_
* `rk4dhw` _(rk4 is always the domestic hot water circuit on all models)_

To support adding mutiple controlelrs, all entity IDs of a controller are prefixed with a controller-specific unique slug defined during config_flow (here: `trovis5578`):

* `trovis5578_rk1_flow_temperature`
* `trovis5578_rk2_return_temperature`
* `trovis5578_rk3_setpoint`
* `trovis5578_rk4dhw_hotwater_setpoint_day`

Further examples:

```text
climate.<slug>_rk1
number.<slug>_rk1_room_setpoint_day
switch.<slug>_rk4dhw_intermediate_heating_operation
```

## Controller entities

Controller-level entities belong to the main controller device.

### Sensors

```text
sensor.<slug>_switch_top
sensor.<slug>_switch_middle
sensor.<slug>_switch_bottom
sensor.<slug>_error_status
sensor.<slug>_max_flow_setpoint
```

### Binary sensors

```text
binary_sensor.<slug>_general_fault
binary_sensor.<slug>_summer_active
```

### Numbers

```text
number.<slug>_year
```

### Switches

```text
switch.<slug>_delayed_outside_temp_adjustment_falling
switch.<slug>_delayed_outside_temp_adjustment_rising
switch.<slug>_automatic_daylight_saving_time
```

## Heating circuit entities: Rk1, Rk2, Rk3

Each heating circuit has the same entity structure. The placeholder `<rk>` below stands for `rk1`, `rk2` or `rk3`.

### Climate

```text
climate.<slug>_<rk>
```

### Sensor

```text
sensor.<slug>_<rk>_valve_setpoint
```

This is the calculated/commanded valve setpoint, not a measured valve position.

### Binary sensors

```text
binary_sensor.<slug>_<rk>_pump_running
binary_sensor.<slug>_<rk>_frost_protection
binary_sensor.<slug>_<rk>_standby
```

### Numbers

```text
number.<slug>_<rk>_room_setpoint_day
number.<slug>_<rk>_room_setpoint_night
number.<slug>_<rk>_slope
number.<slug>_<rk>_level
```

### Selects

```text
select.<slug>_<rk>_operation_mode
```

Supported operation-mode options:

```text
standby  -> Standby
manual   -> Manual / Hand
day      -> Sun / Sonne
night    -> Moon / Mond
```

> Note: The physical rotary-switch positions `PA` (value 0) and `Auto` (value 1) are not exposed here for the time being, because the operation-mode data points currently used by the integration are limited to values 2..5.

### Switches

```text
switch.<slug>_<rk>_optimization
switch.<slug>_<rk>_adaptation
switch.<slug>_<rk>_room_control_unit
```

## Domestic hot water entities: Rk4

Domestic hot water uses `rk4dhw` in entity IDs, but display names use `Rk4`.

### Water heater

```text
water_heater.<slug>_rk4dhw
```

### Binary sensors

```text
binary_sensor.<slug>_rk4dhw_charge_pump_running
binary_sensor.<slug>_rk4dhw_disinfection_active
binary_sensor.<slug>_rk4dhw_circulation_pump_running
```

### Numbers

```text
number.<slug>_rk4dhw_setpoint
number.<slug>_rk4dhw_hold_value
```

### Select

```text
select.<slug>_rk4dhw_operation_mode
```

### Switch

```text
switch.<slug>_rk4dhw_intermediate_heating_operation
```

## Measurement entities

Measurement entities belong to the `Measurements` subdevice. These are physical inputs and are intentionally not assigned to heating circuits automatically.

```text
sensor.<slug>_outside_temperature_1
sensor.<slug>_outside_temperature_2

sensor.<slug>_flow_temperature_1
sensor.<slug>_flow_temperature_2
sensor.<slug>_flow_temperature_3
sensor.<slug>_flow_temperature_4

sensor.<slug>_return_temperature_1
sensor.<slug>_return_temperature_2
sensor.<slug>_return_temperature_3

sensor.<slug>_room_temperature_1
sensor.<slug>_room_temperature_2
sensor.<slug>_room_temperature_3

sensor.<slug>_dhw_storage_temperature
sensor.<slug>_dhw_storage_temperature_lower
sensor.<slug>_storage_remote_temperature

sensor.<slug>_remote_adjustment_1
sensor.<slug>_remote_adjustment_2
```

> Note: The entity names will start with an abbreviation as it is used in the official maker manuals. They are derived from German terms, like e.g. 'AF1' = 'AussenFühler1' = outside temperature sensor 1.

## Write behavior

Writable Home Assistant platforms are already exposed:

* `number`
* `select`
* `switch`

All write attempts go through the generic library method:

```python
await component.async_write_datapoint(field, value)
```

The actual TROVIS write sequence is intentionally not implemented yet. Until then, writes raise `TrovisWriteNotImplementedError` in the library and are converted to `HomeAssistantError` by the Home Assistant integration.

This keeps the entity model complete while leaving the write implementation as a separate, explicit work package.
