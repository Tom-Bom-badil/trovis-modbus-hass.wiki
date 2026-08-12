
This page is the developer-oriented technical reference for the **SAMSON TROVIS
557x** Home Assistant integration.

It explains how the Home Assistant integration, the `trovis-modbus` device
library, `modbus-connection`, and the selected Modbus backend fit together; how a
controller is discovered and represented; and where new functionality should be
implemented.

> [!NOTE]
> This page documents the **integration boundary and Home Assistant architecture**.
> Detailed TROVIS device-model internals are maintained in the
> [`trovis-modbus` wiki](https://github.com/Tom-Bom-badil/trovis-modbus/wiki)
> so the same controller knowledge is not documented twice.

---

## 🧭 Architecture at a glance

The important boundaries in the following dependency chart are:

- `Home Assistant` knows how devices and entities are presented and handled.
- `trovis-modbus-hass` knows how TROVIS data become HA devices and entities.
- `trovis-modbus` knows what each TROVIS register and coil means ("the data").
- `modbus-connection` knows how Modbus access is abstracted and streamlined.
- `tmodbus` knows how the actual Modbus communication is performed.

No Home Assistant entity should need to know a TROVIS register address, and no
TROVIS datapoint should need to know whether Home Assistant is talking through
native Modbus TCP, a remote serial proxy, or a directly attached serial device.

```mermaid
flowchart TD

    %%{init: {"themeCSS": ".edgeLabel, .edgeLabel p { font-size: 12px !important; line-height: 1.2 !important; background-color: transparent !important; } .labelBkg { background-color: transparent !important; } .edgeLabel rect { fill: transparent !important; opacity: 0 !important; }"}}%%

    HA["Home Assistant
    devices, entities, config entries"]

    HASS["trovis-modbus-hass
    TROVIS integration"]

    LIB["trovis-modbus
    TROVIS device library"]

    subgraph MC["modbus-connection"]

        MODEL["model framework"]

        UNIT["ModbusUnit
        backend-neutral API"]

        ADAPTER["tmodbus adapter modbus_connection.tmodbus"]

        MODEL --> UNIT
        ADAPTER --> UNIT

    end

    TM["tmodbus
    Modbus backend"]

    SERIALX["serialx
    serial transport"]

    TCPGW["Modbus TCP gateway"]

    REMOTE["Modbus serial gateway"]

    LOCAL["Local serial interface"]

    TROVIS["TROVIS controller
    (Modbus RTU)"]

    HA --> HASS

    HASS --> LIB
    LIB --> MODEL
    LIB --> UNIT

    HASS --> ADAPTER
    ADAPTER --> TM

    TM --> TCPGW
    TM --> SERIALX

    SERIALX --> REMOTE
    SERIALX --> LOCAL

    TCPGW --> TROVIS
    REMOTE --> TROVIS
    LOCAL --> TROVIS
```

---

## 🧩 Project and dependency layers

### `trovis-modbus-hass`

Repository:

https://github.com/Tom-Bom-badil/trovis-modbus-hass

This is the Home Assistant integration.

It owns:

- the Home Assistant config flow,
- connection settings stored in the TROVIS config entry,
- creation and lifetime of the runtime Modbus connection,
- controller probing during setup and reconfiguration,
- Home Assistant devices and linked subdevices,
- entity platforms,
- translations,
- the `DataUpdateCoordinator`,
- entity availability,
- the controller-specific entity-ID prefix,
- the Home Assistant **Write access** safety switch,
- mapping neutral library metadata to Home Assistant entity descriptions.

It should **not** own:

- raw TROVIS register or coil definitions,
- manufacturer-address conversion,
- value scaling,
- invalid-value handling,
- controller-specific min/max limits,
- enum values,
- hydronic topology,
- TROVIS-specific write sequences,
- low-level Modbus protocol implementation.

---

### `trovis-modbus`

Repository:

https://github.com/Tom-Bom-badil/trovis-modbus

`trovis-modbus` is the backend-neutral device library and the authoritative
source for TROVIS-specific controller knowledge.

From the integration's point of view, the important contract is simple:

- the integration provides a `modbus_connection.ModbusUnit`,
- the library probes and represents the TROVIS controller,
- the library exposes neutral datapoints, metadata, capabilities, and validated
  read/write operations,
- the integration maps that neutral model into Home Assistant.

Detailed controller profiles, hydronic topology, Rk roles, sensor/input
resolution, register/coil definitions, address conversion, read planning,
scaling, invalid values, write validation, and derived TROVIS values belong to
the **`trovis-modbus` documentation** and are intentionally not duplicated here.

Useful library references:

- [Architecture and scope](https://github.com/Tom-Bom-badil/trovis-modbus/wiki/Architecture-and-Scope)
- [Controller profiles and hydronic model](https://github.com/Tom-Bom-badil/trovis-modbus/wiki/Controller-Profiles-and-Hydronic-Model)
- [Datapoints, reading, and writing](https://github.com/Tom-Bom-badil/trovis-modbus/wiki/Datapoints,-reading,-and-writing)

---
### `modbus-connection`

Repository:

https://github.com/home-assistant-libs/modbus-connection

Documentation:

https://home-assistant-libs.github.io/modbus-connection/

`modbus-connection` provides the common Modbus abstraction used between the
device model and the backend.

Its most important concepts for this project are:

- `ModbusConnection`
- `ModbusUnit`
- backend-neutral connection parameters
- a common exception hierarchy
- `modbus_connection.model`
- typed register and coil fields
- pooled/grouped read planning
- an in-memory test backend

A physical Modbus connection can address multiple unit IDs. A `ModbusUnit`
represents one selected unit on that connection:

```python
unit = connection.for_unit(unit_id)
device = Trovis557x(unit, ...)
```

`trovis-modbus` only needs the resulting `unit`.

This is the key abstraction that keeps the TROVIS device model independent from
`tmodbus`, `pymodbus`, TCP sockets, serial devices, and future Home Assistant
connection helpers.

---

### `tmodbus`

Home Assistant currently uses the `tmodbus` backend through
`modbus-connection`.

`tmodbus` provides the actual asynchronous Modbus client implementation used at
runtime by the integration.

It supports, among other transports relevant here:

- Modbus TCP,
- Modbus RTU over TCP,
- Modbus RTU over serial.

Its asynchronous serial support uses `serialx`, which also makes remote serial
targets possible.

The TROVIS library itself does **not** import or depend on `tmodbus` directly.

---

### `serialx`

`serialx` is below the Modbus layer.

For this project it is relevant for:

- locally attached serial interfaces,
- remote serial targets,
- `socket://...`,
- `esphome://...`.

The important distinction is that these remain **serial Modbus RTU
connections**. Only the serial transport is remote.

---

## 🔀 Why `modbus-connection` is useful here

TROVIS controllers are a good example of why a separate connection abstraction
is valuable.

The project has to support different physical paths:

```text
native Modbus TCP
remote Modbus RTU over a TCP socket
remote Modbus RTU through ESPHome
local Modbus RTU
```

The controller model should not contain branches such as:

```python
if tcp:
    ...
elif socket_serial:
    ...
elif esphome:
    ...
```

Instead, all transport-specific work ends before the device model is
constructed:

```text
connection settings
        │
        ▼
concrete ModbusConnection
        │
        ▼
connection.for_unit(246)
        │
        ▼
ModbusUnit
        │
        ▼
Trovis557x
```

From that point onward, the TROVIS code sees the same interface for every
transport.

This also makes the backend replaceable:

| Consumer | Concrete backend |
| --- | --- |
| Home Assistant integration | `tmodbus` |
| `trovis-modbus` command-line query tool | normally `pymodbus` |
| Library tests | in-memory/mock `ModbusUnit` |
| Future consumers | any implementation compatible with `ModbusUnit` |

That split is deliberate. A change in the Home Assistant transport stack should
not require changes to register definitions, hydronic configurations, or entity
logic.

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

---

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

### Runtime setup sequence

Conceptually, `async_setup_entry()` does this:

```mermaid
flowchart TD
    ENTRY["TROVIS config entry"]
    PARAMS["Build Modbus connection parameters"]
    CONN["Create ModbusConnection"]
    UNIT["Select unit ID"]
    DEVICE["Create Trovis557x"]
    COORD["Create coordinator"]
    REFRESH["First controller refresh"]
    PLATFORMS["Load HA entity platforms"]

    ENTRY --> PARAMS
    PARAMS --> CONN
    CONN --> UNIT
    UNIT --> DEVICE
    DEVICE --> COORD
    COORD --> REFRESH
    REFRESH --> PLATFORMS
```

The connection object belongs to the config-entry lifetime.

When the entry is unloaded, the integration closes the connection.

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

## 🔎 Controller setup and probing

The setup flow does not ask the user to manually select the TROVIS model or
hydronic system.

Instead, the integration first establishes a temporary communication path and
uses:

```python
await Trovis557x.async_probe(unit)
```

The probe determines the controller information required to build the final
device model.

The setup path is conceptually:

```mermaid
flowchart TD
    USER["Connection data + unit ID"]
    TEMP["Temporary Modbus connection"]
    UNIT["ModbusUnit"]
    PROBE["Trovis557x.async_probe"]
    MODEL["Controller model"]
    SENSORS["Detected physical inputs"]
    FINAL["Name + entity prefix + access code"]
    ENTRY["Home Assistant config entry"]

    USER --> TEMP
    TEMP --> UNIT
    UNIT --> PROBE
    PROBE --> MODEL
    PROBE --> SENSORS
    MODEL --> FINAL
    SENSORS --> FINAL
    FINAL --> ENTRY
```

The final config entry stores enough information to reconstruct the runtime
device without forcing every entity platform to probe the controller again.

Depending on the current implementation and library version, the probe and
subsequent model construction determine or resolve:

- controller model,
- applicable model profile,
- physical sensor/input availability,
- hydronic system,
- Rk roles,
- optional subsystems,
- datapoints that are meaningful for the detected installation.

---

## 🧠 Library model boundary

The Home Assistant integration deliberately does **not** reproduce the TROVIS
controller model internally.

`trovis-modbus` is responsible for resolving the controller-side structure,
including controller profiles, hydronic system information, Rk roles, physical
sensor/input assignments, available subsystems, datapoint metadata, and the
rules required to read or write those datapoints safely.

The integration consumes that model and decides how it should appear in Home
Assistant.

For integration development, the important rule is:

> If a fact describes the TROVIS controller itself and would still be true in a
> command-line application without Home Assistant, it belongs in
> `trovis-modbus`.

The detailed model is documented in the library wiki:

- [Controller profiles and hydronic model](https://github.com/Tom-Bom-badil/trovis-modbus/wiki/Controller-Profiles-and-Hydronic-Model)
- [Datapoints, reading, and writing](https://github.com/Tom-Bom-badil/trovis-modbus/wiki/Datapoints,-reading,-and-writing)

---
## ⏱️ Polling and the coordinator

The Home Assistant integration uses one `DataUpdateCoordinator` per TROVIS
config entry.

The current integration polls the controller at a fixed interval of **60
seconds**.

The coordinator:

1. calls the shared `Trovis557x` instance,
2. lets the library perform the planned grouped reads,
3. publishes the refreshed device state to all entity platforms.

Entities do **not** poll independently.

```text
DataUpdateCoordinator
        │
        ▼
Trovis557x.async_update()
        │
        ▼
library components / grouped reads
        │
        ▼
ModbusUnit
        │
        ▼
connection
```

This keeps controller I/O serialized and predictable.

---

## 🚨 Communication errors and recovery

Transport and protocol errors are represented through the
`modbus-connection` exception hierarchy.

At the Home Assistant boundary, normal communication failures are converted to
`UpdateFailed`.

Conceptually:

```python
try:
    await device.async_update()
except ModbusError as err:
    raise UpdateFailed(...) from err
```

The result is normal Home Assistant coordinator behavior:

- the update fails,
- affected entities become unavailable,
- the config entry remains loaded,
- a later coordinator refresh tries communication again.

The integration does **not** reload the complete config entry for every
temporary Modbus failure.

This is intentional. A transient socket loss should not recreate the full
controller model, device tree, and entity platforms.

The connection is closed when the config entry is actually unloaded.

---

## ✍️ Writing values

Writable TROVIS datapoints can be represented by normal Home Assistant
platforms such as:

- `number`,
- `select`,
- `switch`,
- `date`,
- `time`,
- `climate`,
- `water_heater`.

Not every readable datapoint is writable.

### Two layers of write protection

Writes pass through two different safety layers.

```mermaid
flowchart TD
    ENTITY["Home Assistant entity write"]
    GATE["Write access switch"]
    META["trovis-modbus metadata + validation"]
    ACCESS["TROVIS write-access sequence"]
    MODBUS["Modbus write"]
    CTRL["Controller"]

    ENTITY --> GATE
    GATE --> META
    META --> ACCESS
    ACCESS --> MODBUS
    MODBUS --> CTRL
```

#### 1. Home Assistant safety gate

The controller-level **Write access** switch must be enabled before the
integration accepts write operations.

This protects users from accidental writes through dashboards, services, or
automations.

#### 2. TROVIS library validation and access handling

After the Home Assistant safety gate has allowed a write, the integration hands
the value to `trovis-modbus`.

The library is authoritative for the controller-side write semantics: whether a
datapoint is writable, its valid values, encoding, access handling, and any
controller-specific preconditions or write sequence.

The integration should therefore use the library's public write API instead of
writing raw Modbus addresses itself.

See [Datapoints, reading, and writing](https://github.com/Tom-Bom-badil/trovis-modbus/wiki/Datapoints,-reading,-and-writing)
for the detailed library write model.

The Home Assistant gate does not bypass the controller's own access rules.

---
## 🏠 Home Assistant device and entity mapping

The Home Assistant side maps the library structure to linked devices.

A typical controller can appear as:

```text
SAMSON TROVIS 557x
├── Controller
├── Measurements
├── Rk1 – role-dependent
├── Rk2 – role-dependent
├── Rk3 – role-dependent
├── Rk4 – Domestic hot water
└── Solar
```

Optional devices are created only when the detected controller and hydronic
configuration make them meaningful.

The integration currently uses these Home Assistant entity platforms:

- `binary_sensor`
- `climate`
- `date`
- `number`
- `select`
- `sensor`
- `switch`
- `time`
- `water_heater`

`climate` and `water_heater` are convenience views over the same underlying
library datapoints. They are not separate data sources.

See [[Devices-and-entities]] for the user-facing entity structure.

---

## 🪪 Entity identity and the config-entry slug

Each controller receives an entity-ID prefix/slug during initial setup.

Example:

```text
t5578
```

which can result in IDs such as:

```text
sensor.t5578_rk1_flow_temp
number.t5578_rk1_room_setpoint_day
```

The slug is intentionally treated as stable identity data.

Changing the controller display name, connection endpoint, or access code should
not silently rename the existing Home Assistant entities.

This is especially important for:

- dashboards,
- automations,
- scripts,
- statistics,
- long-term history.

---

## 🔄 Reconfiguration

Reconfiguration is more than editing a hostname.

The controller is probed again because changes to the connection, unit ID, or
controller configuration can affect the discovered device model.

A reconfiguration can therefore refresh:

- connection data,
- Modbus unit ID,
- controller display name,
- write-access code,
- detected model,
- physical sensors,
- hydronic topology and supported subsystems.

The entity-ID prefix remains stable.

### Sensor retention

Physical sensors discovered during a later probe are added to the known sensor
set.

Previously known sensors are retained rather than being immediately deleted
because one probe returned no usable value.

This avoids unnecessary entity churn caused by temporary sensor faults or
transiently invalid readings.

### When reconfiguration is required

Normal polling only refreshes the existing model.

Run **Reconfigure** after changing controller-side configuration that can affect
the static structure, for example:

- hydronic system code,
- sensor/input assignments,
- relevant function blocks,
- connection type,
- unit ID.

---

## 💾 Config-entry boundaries

The current config entry conceptually contains two categories of information.

### Connection data

Depending on transport:

```text
connection type
host / port / framing
or
serial target / serial parameters
unit ID
```

### TROVIS identity and probe data

```text
display name
stable entity-ID prefix
write-access code
detected controller model
detected physical sensors
```

The exact field names are implementation details and can evolve with config-entry
schema migrations.

The important architectural rule is:

> The config entry stores enough transport information to recreate the
> connection and enough probe information to reconstruct the same stable Home
> Assistant representation.

---

# 🕰️ How the Modbus architecture evolved

Understanding the history is useful because older issues, commits, and archived
wiki pages may describe a different connection ownership model.

## Phase 1: separate device library

The most important separation existed from the beginning of the current design:

```text
Home Assistant presentation
        │
        ▼
trovis-modbus
        │
        ▼
Modbus
```

Controller knowledge was moved into `trovis-modbus` so it could be tested and
used independently from Home Assistant.

This remains the foundation of the project.

---

## Phase 2: temporary Home Assistant `modbus_connection` provider

During development, the project used a separate Home Assistant integration named
`modbus_connection`.

That provider integration owned:

- connection config entries,
- host/port or serial settings,
- connection creation,
- connection lifetime,
- shared `ModbusUnit` objects.

The TROVIS config entry only stored a reference to the provider entry and the
TROVIS-specific unit ID and identity data.

The old architecture looked like this:

```mermaid
flowchart TD
    HA["Home Assistant entities"]
    HASS["trovis-modbus-hass"]
    PROVIDER["temporary HA modbus_connection provider"]
    MC["modbus-connection library"]
    BACKEND["backend / transport"]
    UNIT["shared ModbusUnit"]
    LIB["trovis-modbus"]
    CTRL["TROVIS"]

    HA --> HASS
    HASS --> PROVIDER
    PROVIDER --> MC
    MC --> BACKEND
    BACKEND --> CTRL
    PROVIDER --> UNIT
    UNIT --> LIB
    HASS --> LIB
```

This design had an attractive property: several consumers could share one
physical connection.

It also kept the TROVIS integration almost completely unaware of transport
details.

However, the separate provider integration was an intermediate development
step, not the final Home Assistant architecture.

---

## Phase 3: current direct-connection architecture

The temporary provider was removed.

The current TROVIS integration:

1. collects connection settings in its own config flow,
2. stores them in its own config entry,
3. constructs `modbus-connection` parameters,
4. creates the concrete connection itself,
5. selects the configured unit,
6. injects that `ModbusUnit` into `Trovis557x`,
7. closes the connection on config-entry unload.

The important part did **not** change:

```text
trovis-modbus still receives only ModbusUnit
```

So removing the temporary Home Assistant provider did not require the TROVIS
register model, hydronic model, or entity structure to become backend-specific.

---

## Config-entry migration from the provider era

The integration contains a migration path for config entries created with the
temporary provider architecture.

Conceptually, migration converts:

```text
old TROVIS entry
    └── connection_entry_id
            │
            ▼
old provider config entry
    ├── transport settings
    └── connection details
```

into:

```text
current TROVIS entry
    ├── transport settings
    ├── unit ID
    ├── name
    ├── stable slug
    ├── access code
    ├── detected model
    └── detected sensors
```

Special handling was required for the old serial `socket://HOST:PORT` model.

The legacy provider represented that as a serial URL, while newer
`modbus-connection` APIs can represent **RTU over TCP** as a first-class
connection/framing combination.

A legacy `socket://` endpoint can therefore be migrated without pretending that
its protocol suddenly became native Modbus TCP.

Unknown legacy serial URL schemes should not be guessed during automatic
migration.

---

## Phase 4: future shared Home Assistant Modbus helper

The long-term architecture can regain shared physical connections when Home
Assistant provides the planned shared Modbus connection API/helper.

The intended migration boundary is deliberately small:

```text
CURRENT

trovis-modbus-hass
    └── creates ModbusConnection
            └── ModbusUnit
                    └── trovis-modbus


FUTURE

trovis-modbus-hass
    └── asks Home Assistant for shared ModbusUnit
                    └── trovis-modbus
```

What should remain unchanged:

- controller model,
- hydronic configurations,
- register/coil definitions,
- entity model,
- Rk roles,
- sensor model,
- write validation,
- grouped-read rules.

What may change:

- connection setup adapter,
- config flow details,
- connection lifecycle ownership,
- manifest dependencies,
- stored transport data or migration helpers.

This boundary is one of the reasons `trovis-modbus` must stay backend-neutral.

---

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

## 🧪 Testing the abstraction

The project intentionally tests different layers independently.

### Library tests

Controller semantics, datapoint decoding, grouped reads, hydronic roles, and
library-side write validation are tested in `trovis-modbus`, not duplicated in
the Home Assistant test suite.

See the library's
[Development and contributions](https://github.com/Tom-Bom-badil/trovis-modbus/wiki/Development-and-Contributions)
documentation for its test workflow.

### Integration tests

`trovis-modbus-hass` tests the Home Assistant-specific layer:

- config flow,
- config-entry migration,
- device creation,
- entity gating,
- entity IDs,
- write-access gate,
- translations,
- coordinator behavior.

### Live hardware tests

Real controllers remain important for behavior that cannot be completely proven
by mocks.

The project regularly uses TROVIS 5576, 5578, and 5579 hardware for live
verification.

See [[Development-and-Testing]] for the current testing workflow.

---

## 🧰 Local development override

During local Home Assistant development, the integration can load the
`trovis-modbus` source tree directly instead of repeatedly reinstalling a wheel.

The integration contains an internal helper that looks for a gitignored local
configuration file such as:

```python
LOCAL_TROVIS_MODBUS_SRC = "/config/dev/trovis-modbus/src"
```

When enabled, that path is inserted before the installed package location.

This is useful when changing both repositories in parallel.

> [!NOTE]
> `importlib.metadata.version("trovis-modbus")` reports the installed Python
> distribution version.
>
> When a local source override is active, the imported source code may therefore
> be newer than the version string returned by package metadata.

For runtime dependency diagnostics, a temporary development log can use:

```python
from importlib.metadata import version

_LOGGER.warning(
    "TROVIS stack: trovis-modbus=%s, modbus-connection=%s, tmodbus=%s",
    version("trovis-modbus"),
    version("modbus-connection"),
    version("tmodbus"),
)
```

The normal integration should not need this at warning level permanently, but
it is useful when validating dependency upgrades.

---

## 🗺️ Where should a change be implemented?

Use this table before adding controller logic to the Home Assistant layer.

| Change | Correct project/layer |
| --- | --- |
| New TROVIS register or coil | `trovis-modbus` |
| Address conversion rule | `trovis-modbus` |
| New supported controller model | `trovis-modbus` |
| Hydronic system / Rk role | `trovis-modbus` |
| Sensor/input resolver | `trovis-modbus` |
| Numeric range, step, scale or unit | `trovis-modbus` |
| Enum values | `trovis-modbus` |
| TROVIS write precondition | `trovis-modbus` |
| Generic Modbus field type | `modbus-connection` |
| Generic read-planning behavior | `modbus-connection` |
| Generic Modbus exception model | `modbus-connection` |
| `tmodbus` protocol/backend behavior | `tmodbus` |
| Serial transport behavior | `serialx` / backend |
| HA config-flow field | `trovis-modbus-hass` |
| HA device or entity mapping | `trovis-modbus-hass` |
| Entity availability/gating from library metadata | `trovis-modbus-hass` |
| Translation | `trovis-modbus-hass` |
| Coordinator behavior | `trovis-modbus-hass` |
| HA write-access UI gate | `trovis-modbus-hass` |
| Future shared connection management | Home Assistant shared Modbus layer |

A useful rule of thumb:

> If the rule would still be true in a command-line application with no Home
> Assistant installed, it probably belongs in `trovis-modbus`.

---

## ⚠️ Common architectural mistakes

### Hard-coding registers in Home Assistant entities

Do not do this:

```python
await unit.write_register(123, value)
```

from an entity when the register is a TROVIS datapoint.

The datapoint and its write semantics belong in `trovis-modbus`.

---

### Duplicating metadata

Do not maintain a second copy of:

- min/max values,
- steps,
- scales,
- enum options,
- units,
- invalid values

inside Home Assistant entity descriptions if the library already provides them.

---

### Treating `socket://` as native Modbus TCP

A TCP socket can carry raw Modbus RTU frames.

Transport:

```text
TCP
```

does not automatically mean protocol framing:

```text
Modbus TCP
```

This distinction is why the setup separates native Modbus TCP from remote
serial/RTU transports.

---

### Creating a connection per entity

All entities belonging to one controller use the same coordinator, device, unit,
and connection.

Entity-level sockets would defeat request serialization and create unnecessary
competing clients.

---

### Rebuilding the config entry on every communication error

Temporary transport errors are normal runtime failures.

The coordinator should report the failed refresh and let the connection recover
on a later request rather than using config-entry reload as a generic reconnect
mechanism.

---

### Dynamically creating entities while polling

The runtime update path refreshes values; it does not mutate the Home Assistant
entity topology.

Changes to controller configuration that alter the static model belong in the
setup/reconfiguration path.

---

## 📚 Related developer documentation

### This integration

- [[Installation-and-setup]]
- [[Connecting-your-TROVIS]]
- [[Devices-and-entities]]
- [[Changing-settings-safely]]
- [[Development-and-Testing]]
- [[Contributions-workflow]]
- [[Troubleshooting]]

### `trovis-modbus`

Repository:

https://github.com/Tom-Bom-badil/trovis-modbus

Wiki:

https://github.com/Tom-Bom-badil/trovis-modbus/wiki

### `modbus-connection`

Repository:

https://github.com/home-assistant-libs/modbus-connection

Documentation:

https://home-assistant-libs.github.io/modbus-connection/

Particularly useful starting points for developers:

- Device modelling overview  
  https://home-assistant-libs.github.io/modbus-connection/modelling/overview/
- Query helper  
  https://home-assistant-libs.github.io/modbus-connection/patterns/query-helper/
- Home Assistant / YAML migration concepts  
  https://home-assistant-libs.github.io/modbus-connection/home-assistant/yaml-configuration/

### Backend projects

`tmodbus`:

https://github.com/wlcrs/tmodbus

`pymodbus`:

https://github.com/pymodbus-dev/pymodbus

---

## ❤️ Design goal

The project should remain easy to reason about even as the Modbus transport
architecture evolves.

The stable center is:

```text
TROVIS knowledge
        │
        ▼
trovis-modbus
        │
        ▼
ModbusUnit
```

Everything below `ModbusUnit` may evolve with the Modbus ecosystem.

Everything above it may evolve with Home Assistant.

The controller model should not need to care about either.
