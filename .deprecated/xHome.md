# SAMSON TROVIS 557x in Home Assistant

<img width="100%" alt="SAMSON TROVIS controllers" src="https://github.com/user-attachments/assets/2afe0be0-614a-4dbd-9fdc-4132434ffd36" />

<br/>

`trovis-modbus-hass` connects SAMSON TROVIS 557x heating and district heating
controllers to Home Assistant, including compatible OEM variants recognized by
the underlying [`trovis-modbus`](https://github.com/Tom-Bom-badil/trovis-modbus)
library.

The integration detects the controller model, configured hydronic system,
technical control-circuit roles, and available physical sensor inputs. It then
creates a matching Home Assistant device and entity structure without requiring
Modbus YAML configuration.

Home Assistant can display temperatures, pump and valve states, operating modes,
faults, setpoints, and other controller values. Supported settings can be changed
through normal Home Assistant entities after the controller-level **Write
access** switch has been enabled.

The TROVIS controller remains responsible for the actual heating control. The
integration is intended primarily for monitoring an already commissioned system
and for occasional fine adjustment; it does not replace the controller logic or
reproduce the complete TROVIS user interface.

## Documentation

| Topic | Description |
| --- | --- |
| [[Installation and connection setup|Installation-and-Connection-Setup]] | HACS and manual installation, `modbus_connection`, TCP/RTU framing, serial URLs, and config-flow setup |
| [[Device and entity structure|Device-and-Entity-Structure]] | Main device, Measurements, role-aware Rk devices, Solar, buffer tank, platforms, and entity-ID rules |
| [[Writing, reconfiguration, and runtime|Writing-Reconfiguration-and-Runtime]] | Write-access protection, metadata-driven writes, reconfiguration, polling, read planning, and recovery |
| [[Architecture and responsibilities|Architecture-and-Responsibilities]] | Boundaries between Home Assistant, this integration, `trovis-modbus`, and `modbus_connection` |
| [[Troubleshooting]] | Connection, framing, probing, missing entities, availability, and write problems |
| [[Development and testing|Development-and-Testing]] | Local HAOS/VS Code workflow, checks, tests, translations, and live verification |
| [[Contributions]] | Branch structure, pull-request workflow, and contribution checklist |
| [[Current limits and migration|Current-Limits-and-Migration]] | Deliberate scope limits and migration from earlier beta entity identities |

## The two parts of the solution

### `trovis-modbus-hass` (this repository)

This repository contains the Home Assistant integration. It is responsible for:

- the Home Assistant config flow,
- selecting an existing Modbus connection,
- creating devices and entities,
- coordinator polling and entity availability,
- presenting TROVIS data in Home Assistant,
- reconfiguration and config-entry reloads.

### `trovis-modbus`

The [`trovis-modbus`](https://github.com/Tom-Bom-badil/trovis-modbus) library is
the source of truth for the controller-specific data model, including:

- controller and hydronic profiles,
- register and coil addresses,
- address conversion and readable ranges,
- data types, scaling, units, invalid values, and metadata,
- minimum and maximum values, steps, and enum options,
- grouped-read planning,
- write validation, access handling, and TROVIS-specific write rules.

The Home Assistant integration does not duplicate these device rules. It decides
how each library datapoint is represented as a Home Assistant entity.

`trovis-modbus-hass` selects an existing `modbus_connection` config entry and a
Modbus unit ID. It does not open or close the physical transport itself.

## Supported controllers

| Controller                | Rk1-Rk3 / Heating | Rk4 / DHW | Hydronic systems | Comments                             |
| :------------------------ | :--------------: | :-----: | :--------------: | :------------------------------------|
| SAMSON TROVIS 5573        |                2 |    x    |               29 |                                      |
| SAMSON TROVIS 5573-1      |                2 |    x    |               29 |                                      |
| SAMSON TROVIS 5575        |                2 |    x    |               33 |                                      |
| SAMSON TROVIS 5576        |                2 |    x    |               52 |                                      |
| SAMSON TROVIS 5578        |                3 |    x    |               90 |                                      |
| SAMSON TROVIS 5578-E      |                3 |    x    |               95 |                                      |
| SAMSON TROVIS 5579        |                3 |    x    |               85 |                                      |
| SAUTER EQJW126F001        |                1 |         |                1 | TROVIS 5573, Rk1 and Anlage 1.0 only |
| SAUTER EQJW146F001        |                2 |    x    |               29 | TROVIS 5573                          |
| SAUTER EQJW146F002        |                2 |    x    |               29 | TROVIS 5573-1                        |
| SAUTER EQJW246F002        |                3 |    x    |               90 | TROVIS 5578                          |
| SAUTER EQJW246F003        |                3 |    x    |               95 | TROVIS 5578-E                        |
| YADOS YADO\|MATIC 01      |                2 |    x    |               33 | TROVIS 5575                          |
| YADOS YADO\|MATIC 01-0003 |                2 |    x    |               33 | TROVIS 5575                          |
| YADOS YADO\|MATIC 03      |                2 |    x    |               29 | TROVIS 5573                          |
| YADOS YADO\|MATIC 03-1003 |                2 |    x    |               29 | TROVIS 5573-1                        |
| YADOS YADO\|MATIC 08      |                3 |    x    |               90 | TROVIS 5578-1114                     |
| PEWO PCR06                |                2 |    x    |               33 | TROVIS 5575                          |

<sup>Note: The non-SAMSON models have not yet been tested. The figures are based on the currently available documentation.</sup>

Other compatible OEM controllers will likely work, based on the TROVIS model identity they provide. OEM controllers return and use the corresponding TROVIS model profile and are not maintained with separate datapoint definitions.

Compatible OEM controllers use the corresponding TROVIS model profile rather
than a separate Home Assistant entity implementation. The detailed OEM model
mapping and testing status are maintained in the
[`trovis-modbus` documentation](https://github.com/Tom-Bom-badil/trovis-modbus/wiki).

## Related projects

- [This HA integration's repository](https://github.com/Tom-Bom-badil/trovis-modbus-hass)
- [`trovis-modbus` library](https://github.com/Tom-Bom-badil/trovis-modbus)
- [`modbus-connection`](https://github.com/home-assistant-libs/modbus-connection)
