# SAMSON TROVIS 557x in Home Assistant

<br/>

<img width="100%" alt="SAMSON TROVIS controllers" src="images/cover_pic.png" />

<br/><br/>

> [!NOTE]
> This Wiki is under construction and still growing.
> You may experience broken link targets, missing information etc.

<br/><br/>

The **SAMSON TROVIS 557x** integration connects supported heating and district-heating controllers to Home Assistant.

It automatically detects the controller model, configured heating circuits and available sensors, and creates matching Home Assistant devices and entities.

You can monitor temperatures, pumps, operating states and heating circuits and -when write access is enabled- adjust selected controller settings directly from Home Assistant.

The integration is the further development of my former SmartHomeNG Trovis plugin, that has been around since ~2017 and was working 24/7 for years in my old Home Automation system. It is also replacing the Modbus YAML configuration that I created when I was starting with HA some years ago.

## Is my controller supported?

The integration currently supports the following SAMSON controller models:<br/>
**TROVIS 5573, 5573-1, 5575, 5576, 5578, 5578-E and 5579**

Compatible OEM controllers based on these platforms include:<br/>
**SAUTER EQJW126F001, EQJW146F001, EQJW146F002, EQJW246F002 and EQJW246F003**,  
**YADOS YADO|MATIC 01, 01-0003, 03, 03-1003 and 08**, and **PEWO PCR06**.

The OEM variants use the corresponding TROVIS controller profile. They are
supported based on the currently available technical documentation.

➡️ [See supported controllers and current test status](Supported-controllers)

Note: Not every OEM variant has been tested on real hardware yet.<br/>

## What can I do with the integration?

Depending on your controller model and its hydraulic configuration and settings, Home Assistant can provide:

- temperatures and other measured values
- heating-circuit and domestic-hot-water status
- pump and operating states
- automatic detection of configured heating circuits and sensors
- heating-curve and setpoint information
- selected writable settings and operating modes
- separate devices for heating circuits, domestic hot water, solar and buffer-tank functions where applicable

## Getting started

New installation?

➡️ [Install and set up the integration](Installation-and-setup)

Not sure whether your adapter uses Modbus TCP or RTU over TCP?

➡️ [Connecting your TROVIS](Connecting-your-TROVIS)

## Understanding what Home Assistant shows

TROVIS controllers use terms such as **Rk1**-**Rk4**, **AF1** or **RueF1**. These terms are defined by the maker in the manuals, based on the abbreviations of German technical terms. To avoid confusion, and due to the fact that 99% of the known user-base are in fact German, we have decide to continue using those abbreviatetions also here in the integration.

➡️ [Understanding your TROVIS](Understanding-your-TROVIS)

## Need help?

➡️ [Troubleshooting](Troubleshooting)

➡️ [Beta testing and reporting](Beta-testing-and-reporting)
