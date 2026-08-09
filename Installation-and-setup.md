
Installing the integration itself only takes a few minutes. The only thing you
need beforehand is a working Modbus connection between Home Assistant and your
TROVIS controller.

> [!TIP]
> Not sure whether your controller or adapter uses **Modbus TCP**, **RTU over
> TCP** or a **serial Modbus RTU** connection?
>
> Have a look at [Connecting your TROVIS](Connecting-your-TROVIS) first.

## 📝 Before you begin

Please make sure that:

- your controller is listed under [Supported controllers](Supported-controllers),
- the Modbus interface of your TROVIS is available and enabled,
- Home Assistant can reach the controller or its Modbus adapter,
- you know which connection type your setup uses,
- you know the controller's **Modbus unit ID**.

The factory TROVIS Modbus unit ID is **255**. You will need to change this to something **below 247** (our standard is **246), as 255 is a broadcasting address.

For a network connection you will additionally need:

- the IP address or hostname,
- the TCP port,
- and whether the adapter uses **Modbus TCP** or **RTU over TCP**.

For a direct serial connection you will need:

- the serial device,
- baud rate,
- parity,
- stop bits,
- and data bits.

> [!NOTE]
> You do **not** need to setup Home Assistant's Modbus integration, Modbus YAML
> configuration, or any other separate integration. The TROVIS integration
> manages the Modbus connection itself by using HA's `modbus-connection` library.

---

## 🛠️ Step 1: Install the integration

### Recommended: Install with HACS

If you already use [HACS](https://hacs.xyz/), click the button below:

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=Tom-Bom-badil&repository=trovis-modbus-hass&category=integration)

The integration is currently provided as a **custom HACS repository**.

1. Open the repository in HACS using the button above.
2. Add the repository if HACS asks you to do so.
3. Download the latest release of **SAMSON TROVIS 557x**.
4. Restart Home Assistant.

### Adding the repository manually to HACS

If the button above does not work:

1. Open **HACS** in Home Assistant.
2. Open the menu for **Custom repositories**.
3. Add:

   ```text
   https://github.com/Tom-Bom-badil/trovis-modbus-hass
   ```

4. Select **Integration** as the repository type.
5. Open the new **SAMSON TROVIS 557x** repository in HACS.
6. Download the latest release.
7. Restart Home Assistant.

> [!NOTE]
> The exact wording of the HACS menus may differ slightly depending on your
> HACS version.

### Manual installation

HACS is strongly recommended because it also takes care of future updates.

If you prefer a manual installation:

1. Download the
   [latest release](https://github.com/Tom-Bom-badil/trovis-modbus-hass/releases/latest).
2. Copy the folder

   ```text
   custom_components/trovis557x
   ```

   into your Home Assistant configuration so that the resulting path is:

   ```text
   /config/custom_components/trovis557x
   ```

3. Restart Home Assistant.

---

## 🛠️ Step 2: Add your TROVIS controller

After Home Assistant has restarted, click:

[![Open your Home Assistant instance and start setting up a new integration.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=trovis557x)

Or add it manually:

1. Open **Settings → Devices & services**.
2. Click **Add integration**.
3. Search for **SAMSON TROVIS 557x**.
4. Select the integration.

The setup starts by asking how Home Assistant is connected to the controller:

- **Network (Modbus TCP / RTU over TCP)**
- **Serial (Modbus RTU)**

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

## 🔎 Step 4: Automatic controller detection

If the connection succeeds, the integration automatically probes the
controller.

It detects:

- the TROVIS controller model,
- the configured hydronic system,
- the available control circuits,
- and the available physical sensor inputs.

You do **not** need to select your TROVIS model or system configuration
manually.

After the controller has been detected, you will be asked for three final
settings:

### Unique name

The name used for the controller in Home Assistant.

For example:

```text
Trovis 5578
```

If you use more than one TROVIS controller, give each one a different name.

### Entity ID prefix

The prefix used for the entities created by this controller.

For example:

```text
trovis_5578
```

which results in entity IDs such as:

```text
sensor.trovis_5578_sensor_af1
```

The integration suggests a suitable prefix automatically.

> [!IMPORTANT]
> It is best to choose the final entity ID prefix during the initial setup.
> Changing it later would also change the entity IDs used in dashboards,
> automations and scripts.

### Access code

The TROVIS access code is used when Home Assistant is allowed to write settings
back to the controller.

You can find the applicable code in the controller documentation.

> [!NOTE]
> The integration is safe to use for monitoring without enabling write access.
> Writing to the controller requires the separate **Write access** switch in
> Home Assistant to be enabled explicitly.

Click **Submit** to finish the setup.

---

## ✅ Step 5: Done!

After setup, your TROVIS appears under:

**Settings → Devices & services → SAMSON TROVIS 557x**

Depending on the controller and its configured hydronic system, Home Assistant
will create several linked devices, for example:

- the TROVIS controller itself,
- **Measurements** for detected physical sensors,
- **Rk1**, **Rk2** and **Rk3** for the control circuits that are actually used,
- **Rk4 - Domestic hot water** if the system includes DHW,
- **Solar** if a solar circuit is configured.

Not every TROVIS installation will show all of these devices. The integration
only creates the parts that are relevant to the detected controller and system.

➡️ [Learn what the devices and entities mean](Your-TROVIS-in-Home-Assistant)

---

## ➕ Adding another TROVIS

You can add multiple controllers to the same Home Assistant installation.

Simply start **Add integration → SAMSON TROVIS 557x** again and repeat the
setup.

Use a unique name and entity ID prefix for each controller.

---

## 🔄 Updating the integration

When installed through HACS, new releases appear as normal HACS updates.

After updating, restart Home Assistant if HACS asks you to do so.

Manual installations must be updated manually by replacing the integration
files with those from the latest release.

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

---

## ❤️ Thank you & have fun with your TROVIS! ❤️
