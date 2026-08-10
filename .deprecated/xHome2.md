# Samson TROVIS 557x in Home Assistant

This integration connects Samson TROVIS 557x heating controllers to Home Assistant.

In practical terms, it allows Home Assistant to:

- display temperatures, pump states, operating modes, faults, and other controller values
- represent each heating circuit and the domestic-hot-water circuit as proper Home Assistant devices and entities
- change supported setpoints, modes, switches, registers, and coils
- work with more than one TROVIS controller
- use a connection that is managed centrally by the separate `modbus_connection` integration

The TROVIS controller still performs the actual heating control. Home Assistant does not replace its internal control logic. It reads the controller state and, when explicitly allowed, writes supported settings back to it.

No YAML Modbus configuration and no setup in Home Assistant's traditional `modbus` integration are required.

---

## The three parts of the solution

The implementation is deliberately split into separate layers.

### `trovis-modbus-hass`

This repository contains the Home Assistant integration.

It is responsible for:

- the Home Assistant config flow
- selecting an existing Modbus connection
- creating devices and entities
- polling the controller
- presenting TROVIS values in Home Assistant
- handling reconfiguration and entity availability

### `trovis-modbus`

The [`trovis-modbus`](https://github.com/Tom-Bom-badil/trovis-modbus) library contains the TROVIS-specific device knowledge.

It is the source of truth for:

- register and coil addresses
- address conversion
- data types
- scaling
- invalid values
- readable ranges
- supported models
- min/max values and steps
- enum options
- write validation
- write-access handling
- TROVIS-specific write rules

The Home Assistant integration does not duplicate this information. It only decides how a library field is represented as a Home Assistant entity.

### `modbus_connection`

The Home Assistant `modbus_connection` integration owns the physical connection.

It is responsible for:

- network and serial connection settings
- opening and maintaining the transport
- reconnect behavior
- the Modbus backend
- providing a shared `ModbusUnit` to consumer integrations

The TROVIS integration selects an existing `modbus_connection` config entry and a Modbus unit ID. It does not open or close the connection itself.

---

## Current capabilities

The integration currently supports:

- UI-based setup
- multiple TROVIS controllers
- shared Modbus connections
- automatic controller-model detection
- automatic detection of connected physical sensors
- automatic selection of the two- or three-heating-circuit profile
- network, local serial, and serial-URL connections through `modbus_connection`
- model-aware and range-aware grouped reads
- a fixed 60-second polling interval
- register writes
- coil writes
- climate and water-heater entities
- a controller-level write-access safety switch
- config-entry reconfiguration
- stable entity-ID prefixes during reconfiguration
- German and English translations

## Supported controller profiles

| Models | Heating circuits | Internal profile |
| --- | ---: | --- |
| TROVIS 5573, 5573-1, 5575, 5576 | Rk1 and Rk2 | TROVIS 5573 |
| TROVIS 5578, 5578-E, 5579 | Rk1, Rk2, and Rk3 | TROVIS 5578 |

The domestic-hot-water circuit is represented as Rk4.

Only heating circuits supported by the detected controller model are instantiated, polled, and exposed.

---

# Installation and setup

## 1. Configure Modbus Connection first

Before adding a TROVIS controller, install and configure the Home Assistant `modbus_connection` integration.

At least one enabled connection entry must exist before starting the TROVIS setup flow.

The connection entry stores the transport-specific information, such as:

- host and TCP port
- local serial device
- serial URL
- baud rate
- parity
- stop bits
- transport/framing mode supported by the selected provider path

The TROVIS config entry stores only:

- the selected Modbus Connection config-entry ID
- the Modbus unit ID
- the TROVIS display name
- the entity-ID prefix
- the write-access code
- the detected controller model
- the detected physical sensors

## 2. Choose the correct connection type

The correct connection type depends on what the controller or gateway actually sends over the network.

### Native Modbus TCP

Create a **Network** connection when the endpoint speaks native Modbus TCP with an MBAP header.

This applies to:

- native Modbus TCP devices
- gateways that accept Modbus TCP and translate it to Modbus RTU
- serial adapters with a Modbus TCP server or RTU-gateway mode enabled

Example:

```text
192.168.1.50:502
```

A successful TCP socket connection alone does not prove that the protocol framing is correct.

### Transparent Modbus RTU over TCP

Create a **Serial** connection with a custom serial URL when the adapter only forwards the raw serial Modbus RTU byte stream.

Example:

```text
socket://192.168.1.50:502
```

In this setup:

- TCP is only the transport tunnel.
- The payload remains Modbus RTU.
- Serial parameters and RTU framing still apply.
- The connection belongs to the Serial setup path.

A `socket://` URL is not native Modbus TCP.

### Local serial and other serial URLs

Depending on the installed provider version, serial connections may use values such as:

```text
/dev/ttyUSB0
rfc2217://192.168.1.50:2217
esphome://...
```

The TROVIS serial line uses 9,600 or 19,200 baud depending on PA6. TROVIS 5573 is fixed to 19,200 baud. The currently tested default is 19,200 baud, 8N1.

## Practical framing examples

### Transparent adapter without protocol conversion

```text
TCP socket
    │
    ▼
raw Modbus RTU bytes
    │
    ▼
RS-485 bus
```

Recommended setup:

```text
Serial
socket://IP:PORT
```

### Adapter with Modbus TCP translation

```text
Modbus TCP with MBAP
    │
    ▼
adapter translates the protocol
    │
    ▼
Modbus RTU on RS-485
```

Recommended setup:

```text
Network
IP:PORT
```

This distinction explains why an adapter may accept a TCP connection but still fail to communicate with the controller until its Modbus TCP translation function is enabled.

## 3. Install the TROVIS integration

1. Install and configure `modbus_connection`.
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
10. Choose a display name, entity-ID prefix, and TROVIS write-access code.

The usual default TROVIS unit ID is `246`.

---

# What happens during setup

Before creating the TROVIS config entry, the integration:

1. obtains a shared Modbus unit from the selected provider entry
2. reads the controller model
3. selects the matching register and coil profile
4. detects physical sensors with valid values
5. determines the heating circuits supported by the detected model
6. stores the detected configuration

The TROVIS integration does not open or close the physical connection during this process.

Physical sensor entities are created only for sensors detected during setup.

When the reconfigure flow is opened, the controller is probed again. Newly detected sensors are added to the known sensor set, while previously known entities are retained to avoid unnecessary entity removal.

---

# Device and entity structure

## Device model

The controller is represented as the main Home Assistant device.

Linked functional subdevices are created for:

- `Rk1 - Heating circuit 1`
- `Rk2 - Heating circuit 2`
- `Rk3 - Heating circuit 3`, where supported
- `Rk4 - Domestic hot water`
- `Measurements`

German display names use the manufacturer's notation `Rk`, meaning `Regelkreis` or circuit.

The physical measurement inputs are intentionally grouped under `Measurements`. They are not automatically assigned to a heating circuit because the correct mapping depends on the configured hydraulic scheme.

## Entity-ID prefix

To support multiple controllers, every entity ID is prefixed with a controller-specific slug chosen during setup.

For a slug such as:

```text
trovis5578
```

entity IDs look like:

```text
climate.trovis5578_rk1
sensor.trovis5578_outside_temperature_1
number.trovis5578_rk1_room_setpoint_day
switch.trovis5578_rk4dhw_intermediate_heating_operation
```

The slug remains stable during reconfiguration so existing automations and dashboards keep their entity IDs.

---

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

`max_flow_setpoint` is disabled by default in the entity registry.

### Binary sensors

```text
binary_sensor.<slug>_general_fault
binary_sensor.<slug>_summer_active
```

### Number

```text
number.<slug>_year
```

### Switches

```text
switch.<slug>_write_access
switch.<slug>_delayed_outside_temp_adjustment_falling
switch.<slug>_delayed_outside_temp_adjustment_rising
switch.<slug>_automatic_daylight_saving_time
```

The `write_access` switch is the Home Assistant safety gate for all write operations.

---

## Heating circuit entities: Rk1, Rk2, Rk3

Each available heating circuit uses the same entity pattern.

The placeholder `<rk>` stands for `rk1`, `rk2`, or `rk3`.

### Climate

```text
climate.<slug>_<rk>
```

The climate entity provides:

- the active room setpoint
- operating mode
- heating activity derived from the circuit state
- target-temperature writes

Physical room sensors remain under the `Measurements` device and are not automatically assigned to climate entities.

### Sensor

```text
sensor.<slug>_<rk>_valve_setpoint
```

This is the calculated or commanded valve setpoint, not necessarily a measured physical valve position.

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

### Select

```text
select.<slug>_<rk>_operation_mode
```

The available options come from the authoritative enum metadata in `trovis-modbus`. This avoids duplicating or hard-coding controller-specific values in the Home Assistant integration.

### Switches

```text
switch.<slug>_<rk>_optimization
switch.<slug>_<rk>_adaptation
switch.<slug>_<rk>_room_control_unit
```

---

## Domestic hot water entities: Rk4

Domestic hot water uses `rk4dhw` in entity IDs, while display names use `Rk4`.

### Water heater

```text
water_heater.<slug>_rk4dhw
```

The water-heater entity provides:

- current storage temperature where available
- active target temperature
- operation mode
- target-temperature writes
- operation-mode writes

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

---

## Measurement entities

Measurement entities belong to the linked `Measurements` device.

These are physical controller inputs and are intentionally not assigned automatically to heating circuits.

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

The displayed entity names begin with the abbreviations used in the official manufacturer documentation, for example:

- `AF1` – outside sensor 1
- `VF1` – flow sensor 1
- `RüF1` – return sensor 1
- `RF1` – room sensor 1
- `SF1` – storage or hot-water sensor 1
- `FG1` – remote control 1

Entity IDs use stable English technical names.

---

# Writing values

Supported writable values are exposed through:

- `number`
- `select`
- `switch`
- `climate`
- `water_heater`

All write operations are blocked until the controller-level **Write access** switch is enabled.

When write access is enabled, the integration uses the configured TROVIS access code and calls the generic library write path:

```python
await component.async_write_datapoint(
    field,
    value,
    access_code=access_code,
)
```

The `trovis-modbus` library supplies the authoritative:

- limits
- steps
- units
- enum options
- scaling
- validation
- write-access sequence
- TROVIS-specific preconditions

This keeps the Home Assistant layer thin and prevents the same device rules from being maintained in several places.

Register and coil writes have been verified on real controllers.

---

# Reconfiguration

Open the integration menu and select **Reconfigure** to edit:

- the selected Modbus Connection entry
- the Modbus unit ID
- the display name
- the write-access code

The entity-ID prefix remains unchanged.

After validation, the integration:

1. obtains a unit from the selected provider connection
2. probes the controller again
3. detects the model again
4. detects physical sensors again
5. updates the TROVIS config entry
6. reloads the TROVIS integration

Host, port, serial URL, and transport settings are edited in the separate `modbus_connection` integration.

---

# Polling and read planning

The controller is polled every 60 seconds.

`trovis-modbus` plans grouped reads while respecting:

- model-specific readable ranges
- manufacturer block boundaries
- known address gaps
- unsupported controller areas
- a maximum request span of 50 registers or coils

The resulting requests are executed through the shared Modbus unit provided by `modbus_connection`.

This prevents blind polling of unsupported areas and avoids excessively large reads that can destabilize some TROVIS controllers.

---

# Connection recovery

The provider integration owns the physical connection lifecycle.

If TROVIS communication fails after a previously successful poll, the TROVIS config entry is scheduled for reload. During the new setup, the integration obtains a fresh Modbus unit from the provider.

The TROVIS integration does not call transport-specific open or close methods.

---

# Architecture

```text
Home Assistant entities
        │
        ▼
trovis-modbus-hass
        │
        │ selects a provider config entry
        │ and obtains a shared ModbusUnit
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

## Responsibility boundaries

### `trovis-modbus`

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

### `trovis-modbus-hass`

Owns:

- the TROVIS Home Assistant config flow
- selection of the provider config entry
- Home Assistant devices and entities
- coordinator polling
- entity availability
- reconfiguration
- mapping library metadata to Home Assistant platforms

Does not own:

- TCP or serial connection creation
- framers
- the physical provider's reconnect logic
- low-level Modbus transport

### Home Assistant `modbus_connection`

Owns:

- provider config entries
- connection settings
- physical connection lifecycle
- transport creation
- shared Modbus units
- provider-level connection recovery

### `tmodbus` and `serialx`

Provide the actual network and serial transports used by the provider.

---

# Troubleshooting

## The TROVIS setup flow shows no connection

Confirm that at least one enabled config entry exists in the Home Assistant `modbus_connection` integration.

Restart Home Assistant after installing or replacing custom integration files.

## A Network connection exists, but TROVIS probing fails

Check whether the endpoint actually speaks native Modbus TCP.

If the adapter only forwards raw RTU bytes, create a Serial connection using:

```text
socket://IP:PORT
```

If the adapter supports a Modbus TCP server or RTU-gateway mode, enable that function and use a Network connection.

## A Serial `socket://` connection works, but Network does not

This usually indicates a framing mismatch:

- `socket://` uses transparent RTU over TCP.
- Network expects native Modbus TCP or a translating gateway.

## The controller is detected, but some circuits are missing

Only circuits supported by the detected model profile are instantiated.

Unsupported areas are intentionally not polled.

## A physical sensor is missing

Physical sensor entities are created only for sensors detected during setup or a later reconfiguration.

Open the reconfigure flow to run sensor detection again.

## Writes fail

Check:

- the **Write access** switch
- the configured TROVIS access code
- the entity's valid range or option set
- the controller's current operating state
- the provider connection state

---

# Development in HAOS / VS Code

The local HAOS / VS Code shell is intentionally lightweight and does not provide the full Home Assistant development toolchain.

## Install the local device library

```bash
cd /config/dev/trovis-modbus
python -m pip install -e .
```

## Install local checking tools

```bash
python -m pip install --upgrade ruff pytest pytest-asyncio
```

## Run supported local checks

```bash
cd /config/dev/trovis-modbus-hass
python -m ruff format --check .
python -m ruff check .
python -m compileall custom_components tests
```

The complete Home Assistant integration test suite requires a prepared Home Assistant development environment and is also executed by GitHub Actions.

Do not assume that `uv`, `uvx`, or `uv sync` are available in the HAOS / VS Code shell.

---

# Related documentation

- [Project repository](https://github.com/Tom-Bom-badil/trovis-modbus-hass)
- [Contributor and branch workflow](https://github.com/Tom-Bom-badil/trovis-modbus-hass/wiki/Contributions)
- [`trovis-modbus`](https://github.com/Tom-Bom-badil/trovis-modbus)
- [`modbus-connection`](https://github.com/home-assistant-libs/modbus-connection)
