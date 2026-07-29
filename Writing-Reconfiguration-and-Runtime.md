# Writing, reconfiguration, and runtime behavior

## Writing values

Supported writable datapoints are exposed through normal Home Assistant entity
platforms, including:

- `number`,
- `select`,
- `switch`,
- `date`,
- `time`,
- `climate`,
- `water_heater`.

Not every readable datapoint is writable. Entity availability and writable state
come from the model and metadata supplied by `trovis-modbus`.

## Write-access safety gate

All controller writes are blocked until the controller-level **Write access**
switch is enabled in Home Assistant.

This switch is the Home Assistant safety gate. Enabling it does not bypass the
controller's own write-access sequence, access code, operating-state
requirements, ranges, or model-specific restrictions.

When write access is enabled, the integration passes the requested value and the
configured TROVIS access code to the generic library write path:

```python
await component.async_write_datapoint(
    field,
    value,
    access_code=access_code,
)
```

The `trovis-modbus` library remains authoritative for:

- minimum and maximum values,
- increments and steps,
- units and scaling,
- enum options,
- conversion to and from raw register values,
- model and configuration availability,
- write validation,
- write-access handling,
- controller-specific preconditions and special write rules.

This keeps the Home Assistant layer thin and prevents the same device rules from
being maintained in several places.

Register and coil writes have been verified on real TROVIS controllers.

## Reconfiguration

Open the integration menu and select **Reconfigure** to change controller-level
settings such as:

- the selected Modbus Connection entry,
- the Modbus unit ID,
- the display name,
- the write-access code.

The entity-ID prefix or device slug remains unchanged.

After validation, the integration:

1. obtains a unit from the selected provider connection,
2. probes the controller again,
3. detects the model and hydronic system again,
4. resolves the active technical Rk roles and optional subsystems again,
5. detects physical sensor inputs again,
6. updates the TROVIS config entry,
7. reloads the integration.

Newly detected physical sensor inputs are added to the stored sensor set.
Previously known sensors are retained to avoid unnecessary entity removal when a
value is temporarily invalid or unavailable during a later probe.

Transport-specific values such as host, TCP port, serial URL, baud rate, parity,
and stop bits are changed in the separate `modbus_connection` integration.

## Polling interval

The controller is polled every 60 seconds. This interval is fixed by the
integration rather than configured per entity.

## Grouped reads

`trovis-modbus` plans grouped register and coil reads while respecting:

- model-specific readable ranges,
- manufacturer block boundaries,
- known address gaps,
- unsupported controller areas,
- the active device and subsystem structure,
- a maximum request span of 50 registers or coils.

The resulting requests are executed through the shared Modbus unit provided by
`modbus_connection`.

This avoids blind polling of unsupported address ranges and excessively large
requests that can destabilize or confuse some TROVIS controllers and gateways.

## Coordinator and entity availability

Home Assistant's data-update coordinator performs the regular refresh and shares
the result with all entity platforms. Entities become unavailable when their
coordinator data cannot be refreshed successfully.

A single shared controller component is used for reading and writing. Individual
entities do not create independent Modbus connections or poll the controller on
their own.

## Connection recovery

The provider integration owns the physical connection lifecycle and reconnect
behavior.

If TROVIS communication fails after a previously successful poll, the TROVIS
config entry is scheduled for reload. During the new setup, the integration
obtains a fresh shared Modbus unit from the provider.

`trovis-modbus-hass` does not call backend-specific open or close methods and does
not attempt to maintain a second physical connection state alongside the
provider.

## Multiple writes and controller state

Home Assistant service calls and entity changes are validated individually.
Successful communication does not guarantee that every requested value is
currently accepted by the controller. A write may still be rejected because:

- the **Write access** switch is disabled,
- the access code is wrong,
- the datapoint is not writable for the detected model or configuration,
- the requested value is outside its valid range,
- the controller's current operating state blocks the operation,
- a TROVIS-specific precondition is not met,
- the provider connection is unavailable.
