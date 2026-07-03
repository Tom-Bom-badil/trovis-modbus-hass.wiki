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


---

[Update 2026-07-03]


# Shared Modbus connections for Samson TROVIS 557x

This article describes the current connection architecture, setup process, transport variants, probing behavior, reconfiguration, recovery, and development workflow of the Samson TROVIS 557x Home Assistant integration.

## Overview

The TROVIS integration no longer creates or owns a physical Modbus connection.

Instead, the responsibilities are separated across three layers:

- `trovis-modbus-hass` maps TROVIS datapoints to Home Assistant devices and entities.
- [`trovis-modbus`](https://github.com/Tom-Bom-badil/trovis-modbus) owns the TROVIS device model, datapoints, metadata, readable ranges, validation, and write semantics.
- The Home Assistant `modbus_connection` integration owns connection configuration, transport creation, and connection lifecycle.

This means the TROVIS config entry stores only the selected Modbus Connection config-entry ID and the TROVIS-specific device settings. Host names, TCP ports, serial URLs, serial parameters, and transport framing belong to the provider integration.

No YAML Modbus configuration and no configuration in Home Assistant's traditional `modbus` integration are required.

## Current capabilities

The integration currently supports:

- UI-based setup
- multiple TROVIS controllers
- shared Modbus connections
- automatic controller-model detection
- automatic detection of connected physical sensors
- automatic selection of the two- or three-heating-circuit profile
- local serial, serial URLs, and network connections through `modbus_connection`
- model-aware and range-aware grouped reads
- a fixed 60-second polling interval
- register and coil writes
- a controller-level write-access safety switch
- config-entry reconfiguration
- German and English translations
- stable entity-ID prefixes during reconfiguration

## Supported controller profiles

| Models | Heating circuits | Internal profile |
| --- | ---: | --- |
| TROVIS 5573, 5573-1, 5575, 5576 | Rk1 and Rk2 | TROVIS 5573 |
| TROVIS 5578, 5578-E, 5579 | Rk1, Rk2, and Rk3 | TROVIS 5578 |

The domestic-hot-water circuit is represented as Rk4.

Only heating circuits supported by the detected controller model are instantiated, polled, and exposed.

## Prerequisite: Modbus Connection

Before adding a TROVIS controller, the Home Assistant `modbus_connection` integration must already be installed and at least one connection entry must exist.

The provider connection entry owns:

- the physical TCP or serial connection
- the transport lifecycle
- reconnect behavior
- the Modbus backend
- serial parameters
- the network endpoint
- the framing mode supported by the selected provider path

The TROVIS config entry stores:

- the selected `modbus_connection` config-entry ID
- the Modbus unit ID
- the TROVIS display name
- the entity-ID prefix
- the write-access code
- the detected model
- the detected physical sensors

## Choosing the correct connection type

The correct provider connection type depends on what the controller or gateway actually exposes on the wire.

### Native Modbus TCP

Use a **Network** connection when the endpoint speaks native Modbus TCP with an MBAP header.

This applies to:

- native Modbus TCP devices
- gateways that accept Modbus TCP and translate it to Modbus RTU on the serial side
- serial adapters with an enabled Modbus TCP server or RTU-gateway function

Example:

```text
192.168.1.50:502
```

A successful TCP socket connection alone does not prove that the framing is correct. If the adapter merely forwards raw RTU bytes, a Network connection will not work unless the provider explicitly supports RTU framing over TCP.

### Transparent RTU over TCP

Use a **Serial** connection with a custom serial URL when the adapter transparently forwards the Modbus RTU byte stream.

Example:

```text
socket://192.168.1.50:502
```

In this setup:

- TCP is only the transport tunnel.
- The payload remains Modbus RTU.
- Serial timing and framing semantics remain relevant.
- The connection must be configured through the serial path.

A `socket://` URL is not native Modbus TCP.

### Local serial and other serial URLs

Other possible serial connection strings include:

```text
/dev/ttyUSB0
rfc2217://192.168.1.50:2217
esphome://...
```

The exact set depends on the serial transport supported by the installed provider version.

The TROVIS serial line uses 9,600 or 19,200 baud depending on PA6. The TROVIS 5573 is fixed to 19,200 baud. The currently tested default is 19,200 baud, 8N1.

## Practical framing examples

### Transparent adapter without protocol conversion

Adapter behavior:

```text
TCP socket
    │
    ▼
raw Modbus RTU bytes
    │
    ▼
RS-485 bus
```

Recommended provider setup:

```text
Serial
socket://IP:PORT
```

### Adapter with Modbus TCP server or RTU-gateway mode

Adapter behavior:

```text
Modbus TCP with MBAP
    │
    ▼
adapter translates protocol
    │
    ▼
Modbus RTU on RS-485
```

Recommended provider setup:

```text
Network
IP:PORT
```

This distinction explains why an adapter can accept a TCP connection but still fail to communicate with a controller until its Modbus TCP translation function is enabled.

## Installing the TROVIS integration

1. Install and configure the Home Assistant `modbus_connection` integration.
2. Create the required Network or Serial connection entries.
3. Download or clone `trovis-modbus-hass`.
4. Copy `custom_components/trovis557x` to:

   ```text
   /config/custom_components/trovis557x
   ```

5. Restart Home Assistant.
6. Open:

   ```text
   Settings → Devices & services → Add integration
   ```

7. Search for:

   ```text
   Samson Trovis 557x
   ```

8. Select an existing Modbus Connection entry.
9. Enter the controller's Modbus unit ID.

The default TROVIS unit ID is `246`.

## TROVIS setup flow

The TROVIS setup flow no longer asks for:

- host
- TCP port
- serial port
- serial URL
- framer
- baud rate
- parity
- stop bits

Those settings belong to the selected provider connection.

The TROVIS setup flow asks for:

- Modbus Connection
- Modbus unit ID
- display name
- entity-ID prefix
- write-access code

## Automatic setup probe

Before creating the TROVIS config entry, the integration:

1. obtains a shared Modbus unit from the selected provider entry
2. reads the controller model
3. selects the matching register and coil profile
4. detects physical sensors with valid values
5. determines the heating circuits supported by the detected model
6. stores the detected configuration

The TROVIS integration does not open or close the physical connection during this process.

Physical sensor entities are created only for sensors detected during setup.

The reconfigure flow probes the controller again. Newly detected sensors are added to the known sensor set, while previously known entities are retained to avoid unnecessary entity removal.

## Device and entity structure

The controller is represented as the main Home Assistant device.

Linked functional subdevices are created for:

- Rk1 – Heating circuit 1
- Rk2 – Heating circuit 2
- Rk3 – Heating circuit 3, where supported
- Rk4 – Domestic hot water
- Measurements

Entity platforms currently include:

- `sensor`
- `binary_sensor`
- `number`
- `select`
- `switch`
- `climate`
- `water_heater`

## Writing values

Writable registers and coils are exposed as appropriate Home Assistant entities, including:

- numbers
- selects
- switches
- climate entities
- water-heater entities

Writing is protected by the controller-level **Write access** switch.

When write access is enabled, writes use the configured TROVIS access code.

The `trovis-modbus` library provides:

- limits
- steps
- enum options
- scaling
- write validation
- write-access handling
- TROVIS-specific write preconditions

The Home Assistant integration maps these semantics to the appropriate entity platforms.

## Reconfiguration

Open the integration menu and select **Reconfigure** to edit:

- the selected Modbus Connection entry
- the Modbus unit ID
- the display name
- the write-access code

The entity-ID prefix remains unchanged so existing entity IDs stay stable.

After validation, the integration:

1. obtains a unit from the selected provider connection
2. probes the controller again
3. detects the model again
4. detects physical sensors again
5. updates the TROVIS config entry
6. reloads the TROVIS integration

Connection host, port, serial URL, and transport parameters must be edited in the separate `modbus_connection` integration.

## Polling and read planning

The controller is polled every 60 seconds.

`trovis-modbus` plans grouped reads while respecting:

- model-specific readable ranges
- manufacturer block boundaries
- known address gaps
- unsupported controller areas
- a maximum request span of 50 registers or coils

The resulting requests are executed through the shared Modbus unit provided by `modbus_connection`.

This prevents blind polling of unsupported blocks and avoids excessively large reads that may destabilize some TROVIS controllers.

## Connection recovery

The provider integration owns the physical connection lifecycle.

If TROVIS communication fails after a previously successful poll, the TROVIS config entry is scheduled for reload. During the new setup, the integration obtains a fresh Modbus unit from the provider.

The TROVIS integration does not call transport-specific open or close methods.

## Architecture

```text
Home Assistant entities
        │
        ▼
trovis-modbus-hass
        │
        │ selects a provider config entry
        │ and obtains a ModbusUnit
        ▼
trovis-modbus
        │
        ▼
Home Assistant modbus_connection integration
        │
        ▼
modbus-connection library
        │
        ▼
tmodbus / serialx
        │
        ▼
Physical TROVIS device or gateway
```

### Responsibility boundaries

#### `trovis-modbus`

Owns:

- TROVIS datapoints
- register and coil definitions
- address conversion
- readable ranges
- grouped-read planning
- metadata
- scaling
- validation
- enum options
- write semantics
- model profiles

Does not own:

- Home Assistant entities
- Home Assistant config entries
- physical transport creation
- connection lifecycle

#### `trovis-modbus-hass`

Owns:

- Home Assistant config flow
- selection of the provider config entry
- Home Assistant devices and entities
- coordinator polling
- entity availability
- reconfiguration
- mapping TROVIS metadata to Home Assistant platforms

Does not own:

- TCP or serial connection creation
- framers
- reconnect logic of the physical provider
- low-level Modbus transport

#### Home Assistant `modbus_connection`

Owns:

- provider config entries
- connection settings
- physical connection lifecycle
- transport creation
- shared Modbus units
- provider-level connection recovery

#### `tmodbus` and `serialx`

Provide the actual network and serial transports used by the provider.

## Development in HAOS / VS Code

The local HAOS / VS Code shell is intentionally lightweight and does not provide the full Home Assistant development toolchain.

### Install the local device library

```bash
cd /config/dev/trovis-modbus
python -m pip install -e .
```

### Install local checking tools

```bash
python -m pip install --upgrade ruff pytest pytest-asyncio
```

### Run supported local checks

```bash
cd /config/dev/trovis-modbus-hass
python -m ruff format --check .
python -m ruff check .
python -m compileall custom_components tests
```

The complete Home Assistant integration test suite requires a prepared Home Assistant development environment. It is also executed by GitHub Actions.

Do not use `uv`, `uvx`, or `uv sync` in the HAOS / VS Code shell unless those tools have explicitly been installed there.

## Troubleshooting

### The TROVIS setup flow shows no connection

Confirm that at least one enabled config entry exists in the Home Assistant `modbus_connection` integration.

Restart Home Assistant after installing or replacing custom integration files.

### A Network connection can be created, but TROVIS probing fails

Check whether the endpoint actually speaks native Modbus TCP.

If the adapter only forwards raw RTU bytes, create a Serial connection using:

```text
socket://IP:PORT
```

If the adapter supports a Modbus TCP server or RTU-gateway mode, enable that function and use a Network connection.

### A Serial `socket://` connection works, but Network does not

This usually indicates a framing mismatch:

- `socket://` uses transparent RTU over TCP.
- Network expects native Modbus TCP or a translating gateway.

### The controller is detected, but some circuits are missing

Only circuits supported by the detected model profile are instantiated.

Unsupported areas are intentionally not polled.

### Writes fail

Check:

- the **Write access** switch
- the configured TROVIS access code
- the entity's valid range or option set
- the controller's current operating state
- the provider connection state

## Related documentation

- [Project wiki](https://github.com/Tom-Bom-badil/trovis-modbus-hass/wiki)
- [Entity structure](https://github.com/Tom-Bom-badil/trovis-modbus-hass/wiki)
- [Contributor and branch workflow](https://github.com/Tom-Bom-badil/trovis-modbus-hass/wiki/Contributions)
- [`trovis-modbus`](https://github.com/Tom-Bom-badil/trovis-modbus)
- [`modbus-connection`](https://github.com/home-assistant-libs/modbus-connection)
