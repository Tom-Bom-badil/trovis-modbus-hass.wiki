<br/>

Installing the integration itself only takes a few minutes. The only thing you
need beforehand is a working Modbus connection between Home Assistant and your
TROVIS controller.

<br/>

## 📝 Before you begin

Please make sure that:

- your controller is listed under [Supported controllers](Supported-controllers),
- the Modbus interface of your TROVIS is available and enabled,
- you know the controller's **Modbus unit ID**. The factory TROVIS Modbus unit ID is **255**. Change it to **246**.

You will also need to know which connection type your setup uses:

<table>
<tr>
<th>🌐 Modbus TCP</th>
<th>🛜 Remote Serial</th>
<th>🔌 Direct Serial</th>
</tr>
<tr>
<td valign="top" width="33%">

During installation, you will need:

- a ser2net adapter with enabled **TCP Server** function,
- the IP address or hostname,
- the TCP port.

Example connection settings:

- IP: 192.168.178.35
- Port: 502

The adapter must be set to act as a TCP server. It's local serial communication remains **Modbus RTU**, and it translates to Modbus TCP on the network end. Baud rate, data bits, parity, stop bits are set in the adapter (always 9.600 or 19200 8N1).

</td>
<td valign="top" width="33%">

During installation, you will need:

- a regular ser2net adapter or an ESP with ESPHome installed,
- the IP address or hostname,
- the TCP port.

Example connection settings:

- socket://192.168.178.35:502
- esphome://192.168.178.35

The entire Modbus communication fully remains **Modbus RTU**; the serial connection is transported remotely through the net by using a socket or serialx proxy. Baud rate, data bits, parity, stop bits are set in the adapter (always 9.600 or 19200 8N1).

</td>
<td valign="top" width="33%">

During installation, you will need:

- a serial cable (directly attached),
- the name of the local interface
- baud rate, parity, stop bits, data bits (8N1).

Example connection settings:

- /dev/tty0, 9600 8 N 1
- /dev/USB-AMA-1, 19200 8 N 1

This applies when the TROVIS is connected directly to the Home Assistant host, for example through a USB-to-serial adapter on a Raspi.  Baud rate, data bits, parity, stop bits are set on the host (always 9.600 or 19200 8N1).

</td>
</tr>
</table>

<br/><br/>

## 🛠️ Step 1: Install the integration

The recommended way to install and update the integration is through HACS.

<table width="100%">
<tr>
<th>💯 One-click setup</th>
<th>🧑‍💻 Add it manually</th>
</tr>
<tr>

<td width="50%" valign="top">
If you already use HACS, the easiest way is to open the custom repository
directly with this button:

<br/>[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=Tom-Bom-badil&repository=trovis-modbus-hass&category=integration)

1. Open the repository using the button above.
2. Add it to HACS if requested.
3. Download the latest release of **SAMSON TROVIS 557x**.
4. Restart Home Assistant.

</td>
<td width="50%" valign="top">

If the button does not work, add the repository manually in HACS:

1. Open **HACS**.
2. Open **Custom repositories**.
3. Enter: `https://github.com/Tom-Bom-badil/trovis-modbus-hass`
4. Select **Integration** as the repository type.
5. Add the repository.
6. Download the latest release.
7. Restart Home Assistant.

</td>
</tr>
</table>

<details>

<summary> <small> Click here to show / hide how to install the integration without HACS </small> </summary>

### Manual installation without HACS

HACS is strongly recommended because it also takes care of future updates. If you prefer a manual installation:

1. Download the
   [latest release](https://github.com/Tom-Bom-badil/trovis-modbus-hass/releases/latest).

2. Copy the folder `custom_components/trovis557x` into your Home Assistant configuration so that the resulting path is `/config/custom_components/trovis557x`.

3. Restart Home Assistant.

</details>

<br/><br/>

## 🛠️ Step 2: Add your TROVIS controller to Home Assistant

After Home Assistant has restarted, add the integration using one of the two methods below. This opens the setup flow for **SAMSON TROVIS 557x**, which will ask you how Home Assistant is connected to the controller: Modbus TCP, Remote Serial or direct Serial:

<table width="100%">
<tr>
<th>💯 One-click setup</th>
<th>🧑‍💻 Add it manually</th>
</tr>
<tr>
<td width="50%" valign="top">

Use this button to open the TROVIS integration directly in Home Assistant:

[![Open your Home Assistant instance and start setting up a new integration.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=trovis557x)

</td>
<td width="50%" valign="top">
If the button does not work, add the repository directly in Home Assistant:

1. Open **Settings → Devices & services**.
2. Click **Add integration**.
3. Search for **SAMSON TROVIS 557x**.
4. Select the integration.

</td>
</tr>
</table>

<br/><br/>

## 🔎 Step 3: Controller detection (done automatically)

If the connection succeeds, the integration automatically probes the controller.

It detects:

- the TROVIS controller model,
- the configured hydronic system,
- the available control circuits,
- and the available physical sensor inputs.

You do **not** need to select your TROVIS model or system configuration manually.

<br/><br/>

## 🔎 Step 4: Final settings

After the controller has been detected, you will be asked for three final settings:

<table>
<tr>
<th>🏷️ Unique name</th>
<th>🔤 Entity ID prefix</th>
<th>🔐 Access code</th>
</tr>
<tr>
<td valign="top" width="33%">

The name used for the controller in Home Assistant.

For example:

`Trovis 5578`

If you use more than one TROVIS controller, give each one a different name.

</td>
<td valign="top" width="33%">

The prefix used for the entities created for this controller. A suitable prefix is automatically suggested; it should be unique for this controller, too.

For example: `t5578`, which results in entity IDs such as `sensor.t5578_sensor_af1`.

> [!IMPORTANT]
> It is best to choose the final entity ID prefix during this initial setup.
> Changing it later would also change the entity IDs used in dashboards,
> automations and scripts.

</td>
<td valign="top" width="33%">

The TROVIS access code is used when Home Assistant is allowed to write settings
back to the controller.

You can find the applicable code in the controller manual; the factory default is '1732'.

> [!NOTE]
> The integration is safe to use for monitoring without enabling write access.
> Writing to the controller requires the separate **Write access** switch in
> Home Assistant to be enabled explicitly.

</td>
</tr>
</table>

Click **Submit** to finish the setup.

<br/><br/>

## ✅ Step 5: Done!

After setup, your TROVIS appears under: **Settings → Devices & services → SAMSON TROVIS 557x**

Depending on the controller and its configured hydronic system, Home Assistant
will create several linked subdevices, for example:

- the TROVIS controller itself,
- **Measurements** for detected physical sensors,
- **Rk1**, **Rk2** and **Rk3** for the heating control circuits that are actually used,
- **Rk4 – Domestic hot water** if the system includes DHW,
- **Solar** if a solar circuit is configured.

Not every TROVIS installation will show all of these devices. The integration
only creates the parts that are relevant to the detected controller and system.

➡️ [Learn what the devices and entities mean](Your-TROVIS-in-Home-Assistant)

<br/><br/>

## ➕ Adding another TROVIS

You can add multiple controllers to the same Home Assistant installation.

Simply start **Add integration → SAMSON TROVIS 557x** again and repeat the setup.

Use a unique name and entity ID prefix for each controller.

<br/><br/>

## 🔄 Updating the integration

When installed through HACS, new releases appear as normal HACS updates.

After updating, restart Home Assistant if HACS asks you to do so.

Manual installations must be updated manually by replacing the integration
files with those from the latest release.

<br/><br/>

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

---

## ❤️ Thank you & have fun with your TROVIS! ❤️

---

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

