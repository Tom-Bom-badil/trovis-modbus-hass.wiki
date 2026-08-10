# Architecture and responsibility boundaries

The implementation deliberately separates the Home Assistant presentation,
controller-specific data model, and physical Modbus transport.

## Data path

```text
Home Assistant entities and devices
                │
                ▼
trovis-modbus-hass
  config flow, coordinator, translations,
  device registry, entity platforms
                │
                ▼
trovis-modbus
  controller models, hydronic systems and roles,
  sensors, metadata, validation, read/write logic
                │
                ▼
Home Assistant modbus_connection integration
                │
                ▼
modbus-connection and selected backend
                │
                ▼
physical TROVIS controller or gateway
```

The integration selects an existing `modbus_connection` config entry and obtains
a shared `ModbusUnit`. It does not create, open, close, or reconnect the physical
transport itself.

## `trovis-modbus-hass`

This integration owns:

- the TROVIS Home Assistant config flow,
- selection of the provider config entry and Modbus unit ID,
- controller probing during setup and reconfiguration,
- Home Assistant devices and linked sub-devices,
- entity platforms and translations,
- mapping neutral library metadata to Home Assistant entities,
- coordinator polling,
- entity availability,
- config-entry reload and reconfiguration behavior,
- stable entity-ID prefixes.

It does not own:

- controller register or coil definitions,
- raw-value conversion and scaling rules,
- controller-specific write validation,
- TCP or serial connection creation,
- Modbus framers,
- the provider's reconnect logic,
- low-level network or serial transport.

## `trovis-modbus`

The backend-neutral device library owns:

- supported controller and OEM model profiles,
- hydronic system definitions,
- technical Rk roles and optional subsystems,
- physical sensor and input definitions,
- register and coil definitions,
- manufacturer-reference to PDU-address conversion,
- readable ranges and grouped-read planning,
- data types, units, scaling, invalid values, and metadata,
- enum options and numeric limits,
- read and write semantics,
- write-access handling and TROVIS-specific preconditions.

It does not own:

- Home Assistant config entries,
- Home Assistant devices or entity registry entries,
- translations or Home Assistant presentation,
- physical transport creation,
- connection lifecycle.

## Home Assistant `modbus_connection`

The provider integration owns:

- provider config entries,
- network and serial settings,
- physical connection creation and lifecycle,
- backend selection,
- transport-level reconnect behavior,
- shared Modbus units for consumer integrations.

The same provider entry can be shared by several consumer integrations or by
multiple TROVIS controllers with different unit IDs where the physical topology
permits it.

## `modbus-connection` and transport backends

The `modbus-connection` library provides the backend-neutral connection API used
by consumer integrations. The selected backend supplies the actual network or
serial implementation.

Transport-specific behavior belongs below the TROVIS integration. This prevents
controller entities and hydronic logic from depending directly on a particular
TCP, RTU, serial-URL, or future Home Assistant provider implementation.

## Config-entry boundaries

The provider config entry stores physical connection information. The TROVIS
config entry stores only its reference to that provider plus controller-specific
information.

```text
modbus_connection config entry
├── host / port or serial URL
├── baud rate / parity / stop bits
├── backend and framing
└── physical connection lifecycle

TROVIS config entry
├── provider config-entry ID
├── Modbus unit ID
├── display name
├── stable entity-ID prefix
├── TROVIS write-access code
└── detected controller and sensor configuration
```

## Future provider changes

The TROVIS device and entity model is intentionally independent of the current
provider implementation. A future migration to another shared Home Assistant
Modbus API should therefore mainly affect the provider adapter, config flow,
manifest dependency, and stored connection reference rather than the
controller-specific device model.
