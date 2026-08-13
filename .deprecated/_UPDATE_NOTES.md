# Wiki consistency update

Files in this folder are the pages that should replace the matching pages in the current `trovis-modbus-hass` Wiki.

The update deliberately keeps the existing wording and structure wherever possible. Main consistency fixes:

- remove the obsolete separate Home Assistant `modbus_connection` provider model,
- describe the current TROVIS-owned `modbus-connection` lifecycle,
- keep device/entity details in `Devices-and-entities`, not duplicated in Architecture,
- keep controller semantics in `trovis-modbus`,
- align Network / Remote Serial / Direct Serial wording with the current config flow,
- fix stale links and the `ugreen` copy/paste error,
- document that `hasscheck.sh` does not run pytest,
- keep the architecture useful as a migration example for other Modbus integrations.

Only pages that need a consistency update are included. Existing WIP pages such as `Connecting-your-TROVIS`, `Changing-settings-safely`, `Understanding-your-TROVIS` and the screenshot page are intentionally left untouched. Historical release notes are also left untouched.
