# Connections and transports

This page covers the part of the integration that turns stored connection
settings into the backend-neutral `ModbusUnit` used by `trovis-modbus`.

If you are adapting another Home Assistant Modbus integration, this is the
important boundary: **the integration owns the physical connection, while the
device model receives only a `ModbusUnit`.**

For the overall project structure, start with [[Architecture-and-internals]].
For the user-facing connection guide, see [[Connecting-your-TROVIS]].

---

## 🔌 Connection types

The user-facing setup offers three connection families.

<table>
<tr>
<th>🌐 Modbus TCP</th>
<th>🛜 Remote Serial</th>
<th>🔌 Direct Serial</th>
</tr>
<tr>
<td valign="top" width="33%">

The network endpoint speaks **Modbus TCP**.

A typical TROVIS setup uses a serial-to-Ethernet adapter that translates between
Modbus TCP on the network side and Modbus RTU on the controller side.

Typical information:

- host/IP,
- TCP port,
- Modbus unit ID.

The network payload uses the Modbus TCP framing/MBAP model.

</td>
<td valign="top" width="33%">

The Modbus protocol remains **RTU**, but the serial connection is transported
over the network.

Typical targets include:

- `socket://...`
- `esphome://...`

Serial parameters still matter because the remote endpoint ultimately drives a
UART/serial bus.

A plain TCP socket carrying RTU frames is **not** native Modbus TCP.

</td>
<td valign="top" width="33%">

The TROVIS is connected to a local serial device visible to the Home Assistant
host.

Typical targets include:

- `/dev/ttyUSB0`
- another local TTY exposed to Home Assistant.

The protocol is Modbus RTU and baud rate, parity, stop bits, and data bits must
match the controller.

</td>
</tr>
</table>

See [[Connecting-your-TROVIS]] for the user-facing connection guide.

> [!NOTE]
> The config flow itself has two technical parameter families: **Network** uses
> `ModbusTcpParams` (with Modbus TCP or RTU-over-TCP framing), while **Serial**
> uses `ModbusSerialParams`. A Serial target can be local or remote, for example
> `socket://...` or `esphome://...`.

---

<br/><br/>
## 🔁 Connection ownership and lifecycle

### One connection per TROVIS config entry

The current integration stores the selected transport settings directly in the
TROVIS config entry.

At runtime, one TROVIS config entry creates one `ModbusConnection`, selects one
unit ID, and hands that unit to one `Trovis557x` instance.

All Home Assistant entities belonging to that config entry share the same
controller object and therefore the same Modbus unit.

Individual entities never create their own connections.

> [!NOTE]
> `modbus-connection` itself is designed so one physical connection can serve
> multiple unit IDs.
>
> The current TROVIS integration does not yet provide a cross-config-entry
> shared-connection registry. Connection sharing between different integrations
> or different TROVIS config entries is expected to become a Home Assistant
> responsibility when the shared Modbus helper/API is available.

---

### Lazy connection opening

With the current `modbus-connection` 4.x architecture, constructing the
connection object is separate from performing Modbus I/O.

This is useful because the setup code can build:

```python
connection = ModbusConnection(params)
unit = connection.for_unit(unit_id)
```

without duplicating transport-specific connect handling throughout the
integration.

The first actual Modbus request establishes the usable transport as required by
the backend.

A dropped connection is treated as a communication failure, not as a reason to
rebuild the entire Home Assistant config entry.

---

The practical runtime chain is therefore:

```text
stored connection settings
        │
        ▼
ModbusTcpParams / ModbusSerialParams
        │
        ▼
modbus_connection.tmodbus.ModbusConnection
        │
        ▼
connection.for_unit(unit_id)
        │
        ▼
ModbusUnit
        │
        ▼
Trovis557x
```

The connection is kept for the lifetime of the Home Assistant config entry and
closed when that entry is unloaded.

> [!IMPORTANT]
> A TCP transport does not automatically mean **Modbus TCP** framing.
> `socket://...` can carry Modbus RTU frames over TCP and therefore belongs to
> the remote-serial path, not to native Modbus TCP.

<br/><br/>
## 📦 Dependency strategy

The dependency layers intentionally do not all request the same packages.

### `trovis-modbus`

The library depends on the **base** `modbus-connection` abstraction and model
framework.

It does not require a specific runtime backend for normal library use.

Its optional CLI tooling can install a concrete backend separately.

### `trovis-modbus-hass`

Home Assistant needs an actual runtime backend, so the integration requests the
`tmodbus` backend in addition to `trovis-modbus`.

The exact supported version ranges are maintained in:

```text
custom_components/trovis557x/manifest.json
pyproject.toml
```

Those files are authoritative; this wiki intentionally does not pin a specific
minor release so the documentation does not become stale after every dependency
bump.

### Why `tmodbus` may also appear explicitly in the HA manifest

The integration has encountered a Home Assistant packaging edge case where the
base `modbus-connection` distribution was already installed but the dependency
introduced by the `[tmodbus]` extra was not pulled in.

The result was:

```text
ModuleNotFoundError: No module named 'tmodbus'
```

For that reason the Home Assistant manifest may contain an explicit `tmodbus`
requirement in addition to `modbus-connection[tmodbus]`.

Architecturally, the backend still belongs below `modbus-connection`; the extra
direct requirement is a packaging safeguard rather than a second transport
architecture.

---

<br/><br/>
## 🧑‍💻 What belongs here?

Connection-specific changes belong in this area of `trovis-modbus-hass`, for
example:

- Network or Serial connection parameters,
- selecting Modbus TCP versus RTU-over-TCP framing,
- local or remote serial targets,
- connection creation and cleanup,
- `tmodbus` runtime dependencies.

Generic connection abstractions, read planning or exception behavior belong in
`modbus-connection`; backend protocol behavior belongs in `tmodbus`; serial
transport behavior belongs in `serialx`.

For the full project routing table, see
[[Architecture-and-internals#%EF%B8%8F-where-should-a-change-be-implemented]].

---

## 📚 Related pages

- [[Architecture-and-internals]]
- [[Config-flow-and-reconfiguration]]
- [[Coordinator-and-runtime-updates]]
- [[Connecting-your-TROVIS]]
- [[Troubleshooting]]
