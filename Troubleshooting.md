
## The TROVIS setup flow shows no connection

Confirm that:

- `modbus_connection` is installed,
- at least one provider config entry exists,
- the provider entry is enabled,
- Home Assistant has been restarted after installing or replacing custom
  integration files.

The TROVIS flow can only select connections exposed by the provider integration.

## A Network connection exists, but controller probing fails

Check whether the endpoint actually speaks native Modbus TCP with an MBAP header.

When the adapter only forwards raw RTU bytes, create a Serial connection using:

```text
socket://IP:PORT
```

When the adapter supports a Modbus TCP server or RTU-gateway mode, enable that
function and use a Network connection.

A successful TCP socket connection alone does not prove that the Modbus framing
is correct.

## A Serial `socket://` connection works, but Network does not

This normally indicates a framing mismatch:

- `socket://` uses transparent Modbus RTU over TCP,
- Network expects native Modbus TCP or a gateway that translates it.

Use the provider type that matches the payload, not merely the physical network
transport.

## The controller does not answer

Check:

- controller power and wiring,
- RS-485 polarity and termination,
- the configured unit ID,
- baud rate, parity, and stop bits,
- whether another bus master is interfering,
- whether the gateway uses the expected protocol mode,
- firewall and TCP port settings for network connections.

The usual TROVIS unit ID is `246`, but an individual controller can be configured
differently.

## The controller is detected as the wrong model

Verify the model identity reported by the controller and update both
`trovis-modbus-hass` and its required `trovis-modbus` version together. OEM
controllers are mapped through the corresponding TROVIS model identity and
profile.

Include the detected identification registers and controller model in a bug
report. Do not override the model manually unless a development build explicitly
provides such a diagnostic option.

## Some Rk devices or entities are missing

Only technical slots and hydronic roles supported by the detected model and
system code number are instantiated.

Examples:

- Rk3 is not available on two-slot controller models,
- Rk4 is created only when the hydronic system contains domestic hot water,
- a `climate` entity is created only for an actual heating-circuit role,
- Solar is created only for a supported solar configuration,
- buffer-tank extensions are added only when Rk1 has the buffer-tank role.

Unsupported areas are intentionally not polled.

## A physical sensor is missing

Physical sensor entities are created from the sensor set detected during setup
or a later reconfiguration.

Check the controller's sensor and input configuration, then open the TROVIS
integration menu and run **Reconfigure** to probe the controller again. Newly
detected sensors are added while previously known sensor entities are retained.

An electrically connected sensor can still be absent when its input role is not
configured or its value is invalid during probing.

## A sensor appears under Measurements instead of an Rk device

This is intentional. Physical inputs remain under the **Measurements**
sub-device because their hydronic meaning depends on the model, system code,
terminal assignment, functions, and parameters. The same sensor identity must
remain stable when an Rk role changes.

## Writes fail

Check:

- the controller-level **Write access** switch,
- the configured TROVIS access code,
- whether the entity is writable for the detected model and configuration,
- the entity's valid range, step, or option set,
- the controller's current operating state,
- TROVIS-specific write preconditions,
- the provider connection state.

Review the Home Assistant log for errors from `custom_components.trovis557x`,
`trovis_modbus`, `modbus_connection`, and the selected transport backend.

## Values update, but a climate or water-heater entity looks incomplete

`climate` and `water_heater` are convenience views. They expose only the values
that can be mapped meaningfully for the detected controller role. The complete
set of available TROVIS datapoints remains available through the normal sensor,
number, select, switch, date, and time entities.

## Entities become unavailable after a connection error

The provider owns the physical connection lifecycle. After a communication
failure following a successful poll, the TROVIS config entry schedules a reload
and obtains a fresh shared unit from the provider.

Check the provider entry first. Repeated reloads usually indicate an unresolved
transport, framing, gateway, wiring, or controller-availability problem.

## Entity IDs changed after an older beta update

Earlier beta versions used `hk1` through `hk3`, `ww`, and different physical
sensor IDs. The current structure uses `rk1` through `rk4` and sensor
abbreviations. See [[Current limits and migration|Current-Limits-and-Migration]].

## Useful information for a bug report

Include:

- Home Assistant version,
- `trovis-modbus-hass` version,
- `trovis-modbus` version,
- `modbus_connection` and backend versions,
- controller or OEM model and firmware,
- system code number,
- connection type and framing,
- unit ID and serial parameters,
- relevant log excerpts,
- whether reading, writing, or only one entity is affected.

Remove passwords, access codes, public addresses, and other secrets before
posting logs.




-----



<!-- Stuff / parking place

> [!TIP]
> Not sure whether your controller or adapter uses **Modbus TCP**, **RTU over
> TCP** or a **serial Modbus RTU** connection?
>
> Have a look at [Connecting your TROVIS](Connecting-your-TROVIS) first.

<br/><br/>

 -->

---


## 🌐 Step 3a: Network connection

Choose **Network** when the controller is reached through an Ethernet or
Wi-Fi connection.

Enter:

| Setting | Description |
| --- | --- |
| **Host** | IP address or hostname of the controller or Modbus adapter |
| **Port** | TCP port; usually `502` |
| **Protocol framing** | `Modbus TCP` or `RTU over TCP` |
| **Modbus unit ID** | TROVIS station address; usually `246` |

### Which protocol framing should I choose?

Use **Modbus TCP** if the controller or gateway provides a real Modbus TCP
server.

Use **RTU over TCP** if the network adapter transparently forwards the serial
Modbus RTU communication over a TCP connection.

Both variants use an IP address and TCP port, so choosing the wrong one is a
common source of connection problems.

➡️ [More about Modbus TCP, RTU over TCP and adapters](Connecting-your-TROVIS)

Click **Submit**.

Home Assistant will now try to communicate with the controller.

---

## 🔌 Step 3b: Serial connection

Choose **Serial** when the TROVIS is directly connected to Home Assistant
through a serial interface, for example a USB-to-serial adapter.

Enter:

| Setting | Description |
| --- | --- |
| **Serial device** | The serial interface connected to the TROVIS |
| **Baud rate** | Baud rate configured in the controller |
| **Parity** | Parity configured in the controller |
| **Stop bits** | Number of stop bits |
| **Data bits** | Number of data bits |
| **Modbus unit ID** | TROVIS station address; usually `246` |

The serial parameters must match the settings of the controller.

Click **Submit**.

Home Assistant will now try to communicate with the controller.

---


## 🛠️ Quick troubleshooting

| Problem | What to check |
| --- | --- |
| Integration does not appear after installation | Restart Home Assistant and verify that the integration was installed correctly |
| `Failed to communicate with the controller` | Host/device, port, unit ID and controller availability |
| Network connection opens but controller is not detected | Check whether you selected **Modbus TCP** or **RTU over TCP** correctly |
| Serial connection fails | Check serial device, baud rate, parity, stop bits and data bits |
| Controller is detected but expected devices or entities are missing | Check the configured TROVIS system; only applicable functions are exposed |
| Writing does not work | Check the access code and whether **Write access** is enabled |

For more help:

➡️ [Troubleshooting](Troubleshooting)

➡️ [Connecting your TROVIS](Connecting-your-TROVIS)

If you still cannot get the controller connected, please
[open a discussion](https://github.com/Tom-Bom-badil/trovis-modbus-hass/discussions)
and include your TROVIS model, connection type and relevant Home Assistant log
messages.