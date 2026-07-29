# Installation and connection setup

The TROVIS integration uses the connection provided by the separate Home
Assistant `modbus_connection` integration. Configure that connection before
adding a TROVIS controller.

No Modbus YAML configuration and no setup in Home Assistant's traditional
`modbus` integration are required.

## Prerequisites

Before starting the TROVIS config flow:

1. install `modbus_connection`,
2. create at least one enabled Network or Serial connection entry,
3. verify that the connection type matches the protocol framing used by the
   controller or gateway,
4. install `trovis-modbus-hass` and restart Home Assistant.

The Home Assistant version required by the current integration release is
declared in `hacs.json` and is checked by HACS during installation.

## Install through HACS

[![Open your Home Assistant instance and add this repository to HACS.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=Tom-Bom-badil&repository=trovis-modbus-hass&category=integration)

1. Make sure [HACS](https://www.hacs.xyz/) is installed.
2. Use the badge above to add this repository as an **Integration**.
3. In HACS, search for **SAMSON TROVIS 557x** and download it.
4. Restart Home Assistant.
5. Open **Settings → Devices & services → Add integration**.
6. Search for **SAMSON TROVIS 557x**.
7. Select an existing Modbus Connection entry and enter the controller's unit ID.

## Manual installation

1. Download the required release from the
   [GitHub releases page](https://github.com/Tom-Bom-badil/trovis-modbus-hass/releases).
2. Copy the directory:

   ```text
   custom_components/trovis557x
   ```

   to:

   ```text
   /config/custom_components/trovis557x
   ```

3. Restart Home Assistant.
4. Open **Settings → Devices & services → Add integration**.
5. Search for **SAMSON TROVIS 557x**.
6. Select an existing Modbus Connection entry and enter the controller's unit ID.

The usual default TROVIS unit ID is `246`, but the configured value on an
individual controller may be different.

## Choose the correct connection type

The correct provider setup depends on what the controller or gateway actually
transmits over the network. A TCP socket accepting a connection does not by
itself prove that Modbus TCP framing is used.

### Native Modbus TCP

Create a **Network** connection when the endpoint speaks native Modbus TCP with
an MBAP header.

Typical examples are:

- a native Modbus TCP device,
- a gateway that accepts Modbus TCP and translates it to Modbus RTU,
- a serial adapter with a Modbus TCP server or RTU-gateway mode enabled.

Example endpoint:

```text
192.168.1.50:502
```

Protocol path:

```text
Modbus TCP with MBAP
        │
        ▼
gateway translates the protocol
        │
        ▼
Modbus RTU on RS-485
```

Recommended provider type:

```text
Network
IP:PORT
```

### Transparent Modbus RTU over TCP

Create a **Serial** connection with a serial URL when the adapter only forwards
the raw serial Modbus RTU byte stream.

Example:

```text
socket://192.168.1.50:502
```

In this setup:

- TCP is only the transport tunnel,
- the payload remains Modbus RTU,
- serial parameters and RTU framing still apply,
- the connection belongs to the Serial setup path.

A `socket://` URL is not native Modbus TCP.

Protocol path:

```text
TCP socket
    │
    ▼
raw Modbus RTU bytes
    │
    ▼
RS-485 bus
```

Recommended provider type:

```text
Serial
socket://IP:PORT
```

This distinction explains why an adapter can accept a TCP connection but fail
during TROVIS probing until either the correct Serial URL is used or the
adapter's Modbus TCP translation mode is enabled.

### Local serial and other serial URLs

Depending on the installed provider and backend versions, a Serial connection
may use values such as:

```text
/dev/ttyUSB0
rfc2217://192.168.1.50:2217
esphome://192.168.1.50
```

The TROVIS serial line uses 9,600 or 19,200 baud depending on the controller and
its PA6 setting. TROVIS 5573 uses 19,200 baud. The commonly tested setup is
19,200 baud, 8 data bits, no parity, and 1 stop bit (`8N1`). Always match the
settings configured in the controller.

## Add a TROVIS controller

During the config flow:

1. select an enabled `modbus_connection` entry,
2. enter the controller's Modbus unit ID,
3. let the integration probe the controller,
4. choose a display name,
5. choose the stable entity-ID prefix or device slug,
6. enter the TROVIS write-access code.

The connection entry stores transport-specific information such as:

- host and TCP port,
- local serial device or serial URL,
- baud rate, parity, and stop bits,
- the selected backend and framing mode.

The TROVIS config entry stores controller-specific information such as:

- the selected Modbus Connection config-entry ID,
- the Modbus unit ID,
- the display name,
- the stable entity-ID prefix,
- the write-access code,
- the detected controller model,
- the detected physical sensor inputs.

Host, port, serial URL, and other transport settings are edited in the separate
`modbus_connection` integration, not in the TROVIS config entry.

## What happens during setup

Before creating the config entry, the integration:

1. obtains a shared Modbus unit from the selected provider entry,
2. probes the controller identity,
3. selects the matching `trovis-modbus` model profile,
4. reads the configured hydronic system,
5. resolves the technical Rk roles and optional subsystems,
6. detects valid or configured physical sensor inputs,
7. stores the detected configuration,
8. creates only the devices and entities that apply to that installation.

The integration does not open or close the physical connection during this
process.

## Multiple controllers

Several TROVIS controllers can use either separate provider connections or the
same shared connection with different Modbus unit IDs. Each TROVIS config entry
has its own display name, stable entity-ID prefix, access code, detected model,
and device structure.
