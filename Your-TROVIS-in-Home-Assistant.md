# Your TROVIS in Home Assistant

After setup, the integration turns the controller's detected hydronic structure into a set of linked Home Assistant devices. You do not have to build the structure manually or maintain Modbus YAML yourself.

What you see depends on the controller model, system code, configured functions and detected sensors.

> [!NOTE]
> The first two screenshots below show the older YAML-based dashboard that inspired this integration. The remaining screenshots show the actual Home Assistant device/entity structure created by the current integration.

---

## 🖥️ Where we are heading with dashboards

The previous YAML-based setup has been running in daily use for years and shows the kind of overview that can be built once the integration provides the underlying entities natively.

<img width="100%" alt="Example TROVIS dashboard overview" src="https://github.com/user-attachments/assets/f4bc8706-b80a-4e1a-98a8-01bef336944a" />

<br/>

<img width="100%" alt="Example TROVIS heating dashboard" src="https://github.com/user-attachments/assets/acbd7785-1c87-4038-bed4-abb73aeccbeb" />

A copy/paste example dashboard can be added later without changing the integration architecture itself.

---

## 🚪 Entry point to the integration

After installation, open:

**Settings → Devices & services → SAMSON TROVIS 557x**

<img width="398" height="172" alt="SAMSON TROVIS integration entry" src="https://github.com/user-attachments/assets/a5465f3b-ce5b-449e-85ba-dca48d6281e3" />

Multiple TROVIS controllers can be configured independently in the same Home Assistant installation.

---

## 🗂️ Main screen with your TROVIS devices

Home Assistant groups the configured TROVIS controllers under the integration. The cards can be folded and unfolded like other Home Assistant integrations.

<img width="100%" alt="TROVIS devices folded" src="https://github.com/user-attachments/assets/b23fc1a8-712e-4f1c-aa67-92bb81863fb3" />

<br/>

<img width="100%" alt="TROVIS devices expanded" src="https://github.com/user-attachments/assets/d3d2322f-13f0-43ce-b20b-d1ac5449c7b6" />

---

## 🧩 One TROVIS, several linked devices

A physical controller is represented by one main device plus the functional parts that are actually used by its hydronic configuration.

<img width="100%" alt="TROVIS linked sub-devices" src="https://github.com/user-attachments/assets/073bc410-2d9e-43c9-a7d7-48972e4191ce" />

A typical installation can contain:

| Device | What it represents |
| --- | --- |
| **Controller** | controller-wide information, date/time and Write access |
| **Measurements** | detected physical sensor and input values |
| **Rk1 - Rk3** | the technical control-circuit slots actually used by the hydronic system |
| **Rk4 - Domestic hot water** | the DHW function, when present |
| **Solar** | a supported solar circuit, when present |

Rk devices are role-aware: for example Rk1 can be a heating circuit, pre-control circuit or buffer-tank circuit depending on the selected system code.

➡️ [[Understanding-your-TROVIS]]

---

## 🎛️ Controller settings

The controller device contains the values that apply to the TROVIS as a whole rather than to one individual circuit.

With normal monitoring mode, write access remains disabled:

<img width="100%" alt="TROVIS controller basic view" src="https://github.com/user-attachments/assets/88065862-b4b1-42c8-9390-3e8163daefac" />

<br/>

When you deliberately enable the **Write access** switch, supported writable entities can be changed:

<img width="100%" alt="TROVIS controller with write mode enabled" src="https://github.com/user-attachments/assets/d256cabf-a297-4605-99d8-c181a6fedeba" />

➡️ [[Changing-settings-safely]]

---

## 🌡️ Measurements

Physical sensors and inputs stay together under **Measurements**.

<img width="100%" alt="TROVIS physical sensors and inputs" src="https://github.com/user-attachments/assets/6ec3c99f-6e01-4dc3-9fd5-1a847555d826" />

This includes values such as outdoor, flow, return, room and storage temperatures as well as supported analog or pulse inputs.

Keeping the physical measurements separate from the hydronic Rk devices gives them a stable identity even when the controller configuration changes their functional role.

---

## ♨️ Rk1 ... Rk3

Used control-circuit slots get their own linked devices.

<img width="100%" alt="TROVIS Rk heating circuit entities" src="https://github.com/user-attachments/assets/ff35c4cf-a550-4549-8d0f-e769d7b93cda" />

For a normal heating circuit, Home Assistant can expose values such as:

- current flow-temperature setpoint,
- valve output,
- operating mode,
- heating-curve or fixed-setpoint parameters,
- minimum/maximum flow limits,
- pump and status information,
- heating-curve calculation attributes,
- a `climate` convenience entity where it fits the active control mode.

A pre-control or buffer-tank Rk deliberately gets a different entity set because heating-specific controls would be misleading there.

---

## 🚿 Rk4 - Domestic hot water

When the hydronic system includes domestic hot water, Rk4 is shown as its own linked device.

<img width="100%" alt="TROVIS domestic hot water entities" src="https://github.com/user-attachments/assets/f0248e9a-270e-4919-b7da-b1ed0f366718" />

Supported systems can also receive a `water_heater` convenience entity in addition to the normal TROVIS entities.

If the configured system has no domestic-hot-water circuit, Rk4 is simply not created.

---

## 🛢️ Buffer tank and ☀️ Solar

These devices appear only when the detected hydronic system contains the corresponding function.

- A **buffer-tank circuit** is represented through Rk1 with the additional buffer-specific entities that apply to that controller/system combination.
- A **Solar** circuit is represented as a separate linked device.

You should therefore expect different device trees on different TROVIS installations - even when the controller model itself is the same.

---

## 🔎 Why is an entity missing?

The integration uses the detected controller model and configuration to decide what is meaningful and safe to expose.

An entity may be absent because:

- the controller model does not support it,
- the selected hydronic system does not use it,
- the corresponding Rk slot has another role,
- the required function is disabled,
- the physical input was not detected,
- the active heating mode uses another parameter set.

That filtering is intentional and prevents Home Assistant from reading unsupported areas or presenting controls that do not apply to your installation.

➡️ [[Devices-and-entities]]

---

## ➕ Build your own dashboard

All normal Home Assistant tools can be used with the entities created by the integration:

- dashboards,
- history graphs,
- automations,
- templates,
- statistics where supported.

The integration itself stays focused on providing clean devices and entities; dashboard design remains normal Home Assistant configuration.
