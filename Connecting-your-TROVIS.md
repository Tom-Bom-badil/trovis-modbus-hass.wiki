# Connecting your TROVIS

A TROVIS controller communicates over **Modbus RTU** on its serial interface. Home Assistant can reach that interface in several ways, and the integration supports the three connection styles most commonly used with TROVIS installations.

You do not need Home Assistant's Modbus YAML integration and you do not need a separate `modbus_connection` integration. The SAMSON TROVIS 557x integration manages the connection itself.

> [!TIP]
> If your controller is already connected and working, you can skip this page and continue with [[Installation-and-setup]].

---

## 🧭 Which connection type do I have?

<table>
<tr>
<th>🌐 Modbus TCP</th>
<th>🛜 Remote Serial</th>
<th>🔌 Direct Serial</th>
</tr>
<tr>
<td valign="top" width="33%">

Use this when a gateway converts between **Modbus TCP** on the network and **Modbus RTU** on the TROVIS side.

Typical signs:

- the adapter is configured as a Modbus TCP gateway,
- Home Assistant connects to an IP address and TCP port,
- the gateway performs the Modbus TCP ↔ RTU conversion.

In the TROVIS setup flow, choose **Network** and use Modbus TCP framing.

</td>
<td valign="top" width="33%">

Use this when the serial Modbus RTU connection is simply transported over the network.

Typical examples:

- `socket://192.168.178.35:502`
- `esphome://192.168.178.35`

The Modbus protocol remains **RTU**. Only the serial connection is remote.

In the TROVIS setup flow, choose **Serial** and enter the remote serial target.

</td>
<td valign="top" width="33%">

Use this when the TROVIS is connected directly to the Home Assistant host through a local serial interface or USB-to-serial adapter.

Typical examples:

- `/dev/ttyUSB0`
- `/dev/ttyAMA0`
- `/dev/serial/by-id/...`

In the TROVIS setup flow, choose **Serial** and enter the local device path.

</td>
</tr>
</table>

> [!IMPORTANT]
> A TCP socket is not automatically Modbus TCP. Many serial-to-Ethernet adapters simply forward Modbus RTU bytes through a TCP connection. If the adapter does not explicitly translate Modbus TCP to RTU, use **Remote Serial** or RTU-over-TCP instead of native Modbus TCP.

---

## 🔢 Modbus unit ID

The factory TROVIS Modbus unit ID is **255**.

For this integration, the examples and test systems use **246**. Set the TROVIS and the integration to the same unit ID before setup.

If you deliberately use another valid address, that is fine too - the important part is that both sides match.

---

## ⚙️ Serial settings

The serial settings in Home Assistant, the adapter and the TROVIS must match.

Typical TROVIS installations use:

- **9600** or **19200 baud**,
- **8 data bits**,
- **no parity**,
- **1 stop bit**.

In short: usually **8N1**.

Check the actual communication settings on your controller instead of assuming the defaults. A perfectly reachable network adapter will still fail to communicate if the serial settings behind it do not match the TROVIS.

---

## 🌐 Modbus TCP gateway

This is the most straightforward network setup when the adapter really speaks Modbus TCP.

The communication path looks like this:

```text
Home Assistant
      │
      │ Modbus TCP
      ▼
Modbus TCP ↔ RTU gateway
      │
      │ Modbus RTU
      ▼
TROVIS
```

You will need:

- the gateway IP address or hostname,
- the TCP port - usually `502`,
- the TROVIS unit ID.

The serial baud rate and framing are configured on the gateway side so that they match the TROVIS.

### How do I know whether my adapter really translates Modbus TCP?

Look for a setting such as **Modbus TCP gateway**, **Modbus TCP ↔ RTU**, **Modbus protocol conversion** or similar.

A plain **TCP server**, **serial server** or **transparent mode** usually means that the adapter is only forwarding serial bytes. In that case, use the remote-serial path instead.

---

## 🛜 Remote Serial

Remote Serial is useful when a small network device provides access to the TROVIS serial interface without converting the protocol itself.

The path looks like this:

```text
Home Assistant
      │
      │ remote serial transport
      ▼
Serial bridge / ESPHome
      │
      │ Modbus RTU
      ▼
TROVIS
```

### `socket://`

Use a socket target when a serial-to-Ethernet adapter exposes the TROVIS serial interface as a raw TCP socket.

Example:

```text
socket://192.168.178.35:502
```

The adapter must use the same serial settings as the TROVIS.

### `esphome://`

Use an ESPHome target when the TROVIS serial interface is attached to an ESPHome device that exposes its serial transport through the supported remote-serial connection.

Example:

```text
esphome://192.168.178.35
```

This can be a very convenient solution when an ESP is already installed close to the heating controller.

---

## 🔌 Direct Serial

A direct serial connection avoids a network gateway completely.

The path is simply:

```text
Home Assistant host
      │
      │ local serial interface
      ▼
TROVIS
```

You will need:

- the local serial device path,
- baud rate,
- parity,
- stop bits,
- data bits,
- the TROVIS unit ID.

Where possible, prefer a stable `/dev/serial/by-id/...` path over a short device name such as `/dev/ttyUSB0`, because the latter can change after reconnecting USB devices.

---

## 🧪 Quick connection checklist

Before adding the integration, check these points:

- [ ] Modbus is enabled on the TROVIS.
- [ ] The TROVIS unit ID is known and matches the value you will enter in Home Assistant.
- [ ] The adapter or serial interface is wired correctly.
- [ ] Serial speed and 8N1 settings match the controller.
- [ ] For network setups, the host and TCP port are reachable from Home Assistant.
- [ ] You know whether the adapter performs real Modbus TCP conversion or only transports serial data.

Then continue with:

➡️ [[Installation-and-setup]]

---

## 🆘 Still not sure which adapter mode you have?

A large collection of real TROVIS connection examples has grown over the years in the old project discussions:

➡️ [Collection of working TROVIS connections](https://github.com/Tom-Bom-badil/samson_trovis_557x/discussions/6)

If your adapter behaves differently, open a discussion and include:

- TROVIS model,
- adapter model,
- adapter mode/configuration,
- connection type you tried,
- unit ID,
- serial settings,
- relevant Home Assistant log messages.

➡️ [Open a discussion](https://github.com/Tom-Bom-badil/trovis-modbus-hass/discussions)
