# SwitchBot Plug Mini for ESPHome Changelog
**English** | [日本語](docs/CHANGELOG-ja.md)

## 1.3.0
- Add IDs to configuration entries by @patienttruth ([**#7**](https://github.com/taikun114/SwitchBot-Plug-Mini-for-ESPHome/pull/7))
  - When using the configuration as a package, you can now customize entries with [`!extend`](https://esphome.io/components/packages/#extend) or exclude them with [`!remove`](https://esphome.io/components/packages/#remove).
- Fix the deprecation warning for `esp32_improv` by @patienttruth ([**#8**](https://github.com/taikun114/SwitchBot-Plug-Mini-for-ESPHome/issues/8))
  - The configuration now uses `improv_ble`, introduced in ESPHome 2026.10. The feature works as before, and **the minimum ESPHome version is now 2026.10.0**. If you use an earlier version of ESPHome, remove `min_version` from your configuration file and change `improv_ble` to `esp32_improv`.

## 1.2.1
- Fix deprecation warning regarding `state` in `white_led` lambda by @mjoshd ([**#6**](https://github.com/taikun114/SwitchBot-Plug-Mini-for-ESPHome/pull/6))

## 1.2.0
- Change the `Off` (or `オフ`) option name for `LED Brightness` to `LED Off` (or `LEDオフ`)
  - **This is a breaking change.**\
    If you have automations detecting or toggling `Off` (or `オフ`), you will need to update them to `LED Off` (or `LEDオフ`) when updating the firmware.
  - This change may resolve an issue ([**#4**](https://github.com/taikun114/SwitchBot-Plug-Mini-for-ESPHome/issues/4)) where validation failed when taking control in ESPHome after initial installation.

## 1.1.1
- Removes specification of ESP32 framework version and platform version from HomeKit firmware

This version contains no functional changes and is a maintenance build to confirm compatibility with the latest ESPHome version (2025.10.2).\
Users already using SwitchBot Plug Mini with ESPHome do not need to update.

## 1.1.0
- Add `Total Monthly Energy` sensor
  - This sensor resets at 0 am on the first day of every month.

## 1.0.1
- Reduced `accuracy_decimals` (Number of decimal points) for `Power` sensor to `1`
- Increased `update_interval` for power monitoring sensor to `5s`
  - This improves the accuracy for `Power` sensor.
- Increased `update_interval` for `Apparent Power` sensor to `20s`
- Increased `update_interval` for `Power Factor` sensor to `20s`

## 1.0.0
- First release
