
# v2026.08.2: Update dependencies

## 👉 Bug fixes

- Explicitly add `tmodbus` as a Home Assistant requirement.

This fixes an issue where Home Assistant/HACS would install the integration
without the `tmodbus` backend dependency. In that case the integration failed
to start with:

`ModuleNotFoundError: No module named 'tmodbus'`

Existing installations may have appeared unaffected when `tmodbus` was already
present from an earlier setup, while fresh installations or Home Assistant
upgrades could expose the problem.

No integration functionality or entity behavior has changed in this release.

<br/>

# v2026.08.1: First solo-installable release (HACS custom)

This release introduces a major change to the Modbus connection architecture and extends heating-circuit functionality.

## 👉 New features

* Add direct Modbus connection setup to the TROVIS integration.
* Add support for:

  * native Modbus TCP,
  * RTU over TCP,
  * serial Modbus RTU.
* Add automatic migration of existing TROVIS configuration entries to the new connection model.
* Add fixed-setpoint operating mode support for Rk1–Rk3.
* Add heating-circuit control mode detection for:

  * heating curve,
  * four-point characteristic,
  * fixed setpoint.
* Add four-point characteristic parameters for flow, return and outdoor temperature.
* Add calculated heating curves for day and night operation, including return-flow curves where available.
* Add additional buffer-tank support and related entities.

## 👉 Improvements

* The TROVIS integration now manages its own Modbus connection.
* A separate Home Assistant `modbus_connection` integration is no longer required.
* Existing configuration entries referencing the previous Modbus Connection integration are migrated automatically.
* Legacy `socket://host:port` serial connections are migrated to first-class RTU-over-TCP connections.
* Update to `trovis-modbus >= 2.1.0`.
* Update to `modbus-connection >= 4.2` using the `tmodbus` backend.
* Connection failures are now handled by the Modbus connection layer without reloading the complete Home Assistant config entry.
* Update setup and reconfiguration flows for the new connection architecture.
* Update English and German configuration-flow translations.
* Update documentation for the simplified installation and connection setup.

## 👉 Installation

A separate Modbus integration is no longer required.

For a new installation:

1. Install **SAMSON TROVIS 557x** through HACS.
2. Restart Home Assistant.
3. Add the integration under **Settings → Devices & services**.
4. Choose **Network** or **Serial** and enter the Modbus connection data.
5. The integration will automatically probe the controller and detect its model and available sensors.

### Existing installations

Existing configuration entries using the former `modbus_connection` integration are migrated automatically when Home Assistant starts.

The migration has been verified with:

* TROVIS 5578 using native Modbus TCP.
* TROVIS 5579 using RTU over TCP.

No manual recreation of the TROVIS configuration entry should be required.

### Dependencies

* `trovis-modbus >= 2.1.0`
* `modbus-connection[tmodbus] >= 4.2, <5`

## 👉 Note

This is an ongoing project and still considered a **beta release**. Please report unexpected migration, connection, or entity behavior through discussions.

<br/>

# v2026.07.3: Update docs

This is a pure documentation-based release:

- update readme.md
- restructure Wiki
- update Wiki pages

<br/>

# v2026.07.2: Adopt changes in trovis-modbus library 2.0.0

## 👉 List of (major) changes

- Automatically create `Rk1`-`Rk4` sub-devices according to the detected controller model and hydronic-system roles.
- Create domestic-hot-water entities only when `Rk4` is present and expose climate entities only for actual heating circuits.
- Add a dedicated Solar sub-device and buffer-tank status and controls under `Rk1`.
- Standardize physical sensor entity IDs and names using the official German TROVIS abbreviations.
- Improve automatic entity selection using detected sensors, model capabilities and hydronic configuration.

- **Breaking:** control-circuit and sensor entity IDs have changed; existing dashboards and automations may require adjustment or clean reconfiguration.

_Successfully tested with Trovis `5576` (live heating system), `5578` (test device) and `5579` (test device)._
_All devices, sub-devices / circuits and entites are available and operate as expected._

<br/>

# v2026.07.1-beta: [!BETA ONLY!] First release

This is the first public release.

The integration has successfully been tested with 2 Trovis devices running simultaneously for >24 hours.

The test was based on the trovis-modbus library 1.1.1. No errors in the log; 2x6 = 12 devices up, with a total of 466 entities.

Hk1...3 and Hk4/WW fully implemented. All sensors as well as analog control signals and remote control signals are available; installed sensors are detected on startup. The model (also detected on startup) cotrols which heating circuits are enabled.


<br/>

<br/>

<br/>



----

template - please ignore


# Changes in v2026.xx

> [!IMPORTANT]
> **❗Breaking changes ❗**<br/>
> lorem ipsum

## 👉 Bug fixes

* one
* two
* three

## 👉 New features

* one
* two
* three

## 👉 Improvements

* one
* two
* three

## 👉 Internal changes

* one
* two
* three
* bumped version to ...

## 👉 Credits

Special thanks for ideas, feature requests and testing go out to: ... .

