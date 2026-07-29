# Device and entity structure

The integration builds its Home Assistant representation from the controller
model and hydronic metadata supplied by `trovis-modbus`. Devices and entities are
created only when they are meaningful for the detected installation.

## Device model

The physical controller is represented as the main Home Assistant device.
Functional areas are represented as linked sub-devices:

```text
SAMSON TROVIS 557x
├── Controller
├── Measurements
├── Rk1 – role-dependent name
│   └── buffer-tank extensions when Rk1 has the BUFFER_TANK role
├── Rk2 – role-dependent name
├── Rk3 – role-dependent name
├── Rk4 – DHW / domestic hot water, when present
└── Solar – solar circuit, when present
```

Examples of role-dependent sub-device names are:

```text
Rk1 – Heating circuit 1
Rk1 – Pre-control circuit
Rk1 – Buffer-tank circuit
Rk2 – Heating circuit 2
Rk3 – Heating circuit 3
Rk4 – DHW / domestic hot water
```

The Rk number always identifies the technical controller slot. Slots are not
renumbered according to their current hydronic role. For example, a controller
configuration may use Rk1 as a buffer-tank or pre-control circuit instead of a
heating circuit.

## Entity platforms

The integration provides the following Home Assistant platforms:

- `sensor`,
- `binary_sensor`,
- `number`,
- `select`,
- `switch`,
- `date`,
- `time`,
- `climate`,
- `water_heater`.

Standard Home Assistant entities are the primary representation of the TROVIS
data model. `climate` and `water_heater` are convenience views over the same
library-backed values; they are not separate sources of controller state.

The exact entities available on a controller depend on:

- the detected model,
- the selected hydronic system code number,
- the role of Rk1 through Rk4,
- active functions and parameters,
- configured sensor and input assignments,
- optional Solar or buffer-tank functions,
- datapoint availability in the relevant controller firmware.

## Entity-ID prefix

Every config entry receives a controller-specific slug during setup. It is used
as a stable prefix so several controllers can coexist without entity-ID
collisions.

Examples for the slug `t5579`:

```text
climate.t5579_rk1
sensor.t5579_sensor_af1
number.t5579_rk1_room_setpoint_day
switch.t5579_rk4_intermediate_heating_operation
```

The slug remains unchanged during reconfiguration. Changing the display name or
connection therefore does not intentionally rename existing entities.

## Main controller device

Controller-wide entities are attached to the physical controller device. They
may include, depending on model and configuration:

- controller identity, firmware, hardware, serial, and system information,
- physical switch positions and controller status,
- error and general-fault information,
- controller date and time,
- daylight-saving-time handling,
- delayed outside-temperature adaptation,
- the controller-level **Write access** switch,
- other controller-wide functions and parameters.

## Measurements sub-device

Physical input values are grouped under the linked **Measurements** device. They
are intentionally not assigned automatically to an Rk device because the same
physical input can have different hydronic meanings depending on the controller
model, terminal assignment, functions, and system code number.

Visible names and technical IDs use the sensor abbreviations from the TROVIS
documentation:

```text
sensor.t5579_sensor_af1
AF1 Outside sensor 1

sensor.t5579_sensor_vf1
VF1 Flow sensor 1

sensor.t5579_sensor_ruef1
RüF1 Return-flow sensor 1

sensor.t5579_sensor_rf1
RF1 Room sensor 1

sensor.t5579_sensor_sf1
SF1 Storage sensor 1

sensor.t5579_sensor_fg1
FG1 Remote adjuster 1

sensor.t5579_sensor_imp
IMP Pulse rate
```

German `RüF` is written as ASCII `ruef` in entity IDs. The visible name retains
the manufacturer's spelling.

Sensor identities remain independent of the Rk role that currently uses a
measured value. A physical sensor is therefore not renamed when a different
hydronic system assigns it another function.

Physical sensor entities are created from the set detected during initial setup
and later reconfiguration. Newly connected or newly configured inputs require a
reconfiguration probe before new entities can be added.

## Rk1 through Rk3

Rk1 through Rk3 are technical controller slots. An active slot can represent a
heating circuit, pre-control circuit, buffer-tank circuit, or another supported
hydronic role.

Common entities can include:

- operating mode,
- current operating state,
- pump state,
- valve setpoint,
- frost protection and standby states,
- room setpoints for day and night operation,
- heating-curve gradient and level,
- minimum and maximum flow-temperature limits,
- maximum return-flow temperature,
- fixed day and night flow setpoints,
- optimization, adaptation, and room-control-unit functions.

A `climate` entity is created only when the slot actually represents a heating
circuit. It can expose the active room setpoint, operating mode, heating
activity, and supported target-temperature writes.

A pre-control or buffer-tank circuit does not receive a misleading climate
entity merely because it occupies one of the Rk1 through Rk3 slots.

## Buffer-tank circuit

When Rk1 has the `BUFFER_TANK` role, the Rk1 sub-device receives the relevant
buffer-tank status and charging controls in addition to the shared technical Rk1
values.

Depending on controller and configuration, these can include:

- buffer-tank operating or charging status,
- minimum charging setpoint,
- charging termination setpoint,
- charging-temperature boost,
- charging-pump overrun or lag factor.

The buffer-tank extension does not create a second copy of the common Rk1
entities.

## Rk4 – domestic hot water

Rk4 represents the technical domestic-hot-water circuit. Its sub-device and
entities are created only when Rk4 is present in the detected hydronic
configuration.

Depending on model and system, Rk4 can provide:

- a `water_heater` convenience entity,
- operating mode,
- active and stored target temperatures,
- storage temperatures where available,
- charging, circulation, and disinfection states,
- charging and return-temperature limits,
- hysteresis, charging boost, lag, and selected special functions,
- supported DHW switches and parameters.

The `water_heater` entity is a Home Assistant view over the same underlying
library datapoints. Normal sensors, numbers, selects, and switches remain the
primary representation.

## Solar sub-device

A dedicated **Solar** sub-device is created only when the controller and
hydronic configuration contain a supported solar-thermal circuit.

It can include, depending on the model and configuration:

- solar-circuit operating state,
- collector or storage-related measurements,
- solar pump state,
- pump switch-on and switch-off temperature differences,
- maximum storage temperature,
- selected solar operating parameters.

Solar entities are not attached to Rk4 merely because some TROVIS hydronic
systems combine solar thermal operation with domestic hot water.

## Metadata-driven representation

Units, scaling, valid ranges, steps, enum options, invalid values, writable
state, model availability, and TROVIS-specific rules come from `trovis-modbus`.
The Home Assistant integration maps this neutral metadata to the appropriate
entity platform instead of maintaining a second controller model.
