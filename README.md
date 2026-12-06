<a href="https://sensy-one.com/products/s1-pro-multi-sense-zigbee"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/logo-dark.svg"><img alt="Sensy-One" src=".github/logo-light.svg" height="40"></picture></a>

# S1 Pro (Zigbee)

[![Firmware](https://img.shields.io/github/v/release/sensy-one/S1-Pro-Multi-Sense-Zigbee?style=for-the-badge&label=firmware&color=2EA44F)](https://github.com/sensy-one/S1-Pro-Multi-Sense-Zigbee/releases/latest) [![Home Assistant](https://img.shields.io/badge/Home%20Assistant-ZHA%20%7C%20Z2M-18BCF2?style=for-the-badge&logo=homeassistant&logoColor=white)](#get-started) [![Homey Pro](https://img.shields.io/badge/Homey%20Pro-app-7B61FF?style=for-the-badge)](https://homey.app/a/com.sensy-one/) [![Discord](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fdiscord.com%2Fapi%2Fv9%2Finvites%2FTB78Wprn66%3Fwith_counts%3Dtrue&query=%24.approximate_member_count&suffix=%20members&label=Discord&logo=discord&logoColor=white&color=5865F2&style=for-the-badge)](https://discord.com/invite/TB78Wprn66)

## Welcome

<p align="center"><img src="https://sensy-one.com/cdn/shop/files/S1Pro_orbit_case_front_view.png?width=600" alt="S1 Pro (Zigbee)" width="220"></p>

The S1 Pro (Zigbee) sees when someone is in the room, where they are, and tracks the air quality. It joins your Zigbee network directly and connects locally to Home Assistant through ZHA or Zigbee2MQTT and to Homey Pro, with no cloud account. There is no Wi-Fi to set up. For a Wi-Fi network, see the [S1 Pro (WiFi)](https://github.com/sensy-one/S1-Pro-Multi-Sense) repository.

This repository holds the firmware and the setup guide. For specifications, see the [product page](https://sensy-one.com/products/s1-pro-multi-sense-zigbee).

## Get started

### What you need

- A 5 V USB-C power supply and a USB-C cable.
- A Zigbee coordinator or router within range of where the sensor will go. The S1 Pro is a Zigbee end device and does not extend your mesh.
- One of these:
  - Home Assistant with a Zigbee coordinator, running either ZHA or Zigbee2MQTT. One coordinator works with one of the two, not both. [Step 3](#3-add-to-home-assistant) includes setting them up.
  - Homey Pro with the [SENSY-ONE app](https://homey.app/a/com.sensy-one/).

The firmware is preinstalled. You do not need to flash anything to get started.

### 1. Power on

> [!IMPORTANT]
> Do not plug in the S1 Pro yet. If your hub accepts it before the quirk or converter is installed, it joins with missing entities or as unsupported. [Step 3](#3-add-to-home-assistant) and [step 4](#4-add-to-homey-pro) tell you when to plug it in.

- A new S1 Pro starts searching for a Zigbee network as soon as it has power, and tries again every 5 seconds until a hub lets it join.
- While it searches, the LED breathes purple.

### 2. Connect to your network

The S1 Pro joins your Zigbee network when your hub lets it join.

- Once the sensor has joined, the purple breathing stops. After that the LED is off by default. You can switch it on later from your hub.

<details>
<summary>Optional: Reset a sensor that was paired before</summary>

A sensor can be joined to one Zigbee network at a time.

If your S1 Pro was paired to another Zigbee network before, wait until it has started, then hold **BOOT** for 5 seconds. The sensor leaves that network, restarts and starts searching again. The LED breathes purple. Your settings and zones are kept.

</details>

### 3. Add to Home Assistant

If your Home Assistant runs neither ZHA nor Zigbee2MQTT yet, use ZHA. It needs no MQTT broker.

**ZHA**

Install the quirk before you pair the sensor. The quirk tells ZHA which readings and controls the S1 Pro has. Without it, most of them are missing.

<details>
<summary>Optional: Set up ZHA first</summary>

If ZHA is not set up yet, set it up first.

1. In Home Assistant, go to **Settings > Devices & services**.
2. Select **Add integration** and choose **Zigbee Home Automation**.
3. Follow the prompts to select your coordinator.

For help with ZHA, see the [ZHA documentation](https://www.home-assistant.io/integrations/zha/).

</details>

Install the quirk:

1. Download [`s1_pro_multi_sense_zigbee.py`](home_assistant/custom_zha_quirks/s1_pro_multi_sense_zigbee.py) from this repository.
2. In your Home Assistant configuration folder (`/config`), create a folder named `custom_zha_quirks`. In the File editor this folder may be shown as `/homeassistant`. It is the same place.
3. Copy `s1_pro_multi_sense_zigbee.py` into `/config/custom_zha_quirks/`.
4. Open `/config/configuration.yaml` and add the quirk path. If a `zha:` section already exists, add only the `custom_quirks_path` line to it.

   ```yaml
   zha:
     custom_quirks_path: /config/custom_zha_quirks
   ```

5. Restart Home Assistant.

Pair the sensor:

1. In Home Assistant, go to **Settings > Devices & services > Zigbee Home Automation** and select **Add device**.
2. Plug in the S1 Pro, or hold **BOOT** for 5 seconds if it was already powered and paired elsewhere.
3. Wait until ZHA has finished the interview and shows the device as **S1 Pro Multi Sense (Zigbee)** by **Sensy-One**.
4. Give the sensor a name and an area. Setup is complete.

If the device appears with only a few entities, the quirk was not loaded when it paired. Check the file location and the `custom_quirks_path` line, then restart Home Assistant. Open the device page, open the menu (three dots) and select **Reconfigure**, or remove the device and pair it again.

**Zigbee2MQTT**

Install the external converter before you pair the sensor.

<details>
<summary>Optional: Set up Zigbee2MQTT first</summary>

If Zigbee2MQTT is not set up yet, set it up first.

1. Install and configure an MQTT broker, such as the Mosquitto broker add-on.
2. In Home Assistant, go to **Settings > Add-ons > Add-on Store**. Open the menu (three dots, top right), select **Repositories**, add `https://github.com/zigbee2mqtt/hassio-zigbee2mqtt` and close the dialog.
3. Install the stable **Zigbee2MQTT** add-on.
4. Select the serial port and adapter type of your coordinator, then complete the Zigbee2MQTT onboarding.
5. Turn on **Home Assistant integration** in Zigbee2MQTT.

For coordinator-specific help, see the [Zigbee2MQTT Home Assistant add-on guide](https://github.com/zigbee2mqtt/hassio-zigbee2mqtt).

</details>

Install the converter:

1. Download [`s1_pro_multi_sense_zigbee.mjs`](home_assistant/zigbee2mqtt/s1_pro_multi_sense_zigbee.mjs) from this repository.
2. Allow external converters. Zigbee2MQTT only loads them when this setting is on. Turn on **Enable external JS** in the advanced settings, or add it to the Zigbee2MQTT `configuration.yaml`:

   ```yaml
   advanced:
     enable_external_js: true
   ```

3. Create a folder named `external_converters` next to the Zigbee2MQTT `configuration.yaml`. With the Zigbee2MQTT add-on for Home Assistant, this is `/config/zigbee2mqtt/external_converters/`.
4. Copy `s1_pro_multi_sense_zigbee.mjs` into that folder. Keep the `.mjs` file extension.
5. Restart Zigbee2MQTT.
6. In the Zigbee2MQTT interface, go to **Settings > Dev console > External converters** and check that `s1_pro_multi_sense_zigbee.mjs` is listed.

Pair the sensor:

1. In Zigbee2MQTT, select **Permit join (All)**.
2. Plug in the S1 Pro, or hold **BOOT** for 5 seconds if it was already powered and paired elsewhere.
3. Wait until Zigbee2MQTT has finished the interview and shows the device as model **S1-Pro-ZB** from **Sensy-One**. It is marked as supported. In Home Assistant it appears as **S1 Pro Multi Sense** followed by six characters from its IEEE address.
4. Turn **Permit join** off again. Setup is complete.

If Zigbee2MQTT shows the device as unsupported, the converter was not loaded when it paired. Check the **Enable external JS** setting, the file extension and the Zigbee2MQTT log. Then open the device in Zigbee2MQTT and select **Interview**. For more on converters, see the [Zigbee2MQTT documentation](https://www.zigbee2mqtt.io/advanced/more/external_converters.html).

### 4. Add to Homey Pro

No quirk, converter or bridge is needed.

1. Install the [SENSY-ONE app](https://homey.app/a/com.sensy-one/) on your Homey Pro.
2. In the Homey app, go to **Devices**, select **+** and choose **SENSY-ONE**, then **S1 Pro Zigbee**.
3. Plug in the S1 Pro, or hold **BOOT** for 5 seconds if it was already powered and paired elsewhere.
4. Wait until Homey has found and added the sensor. Setup is complete.

You can now use presence and readings in Flows and Insights.

### 5. Draw your zones

The S1 Pro has three detection zones and one exclusion zone. Each detection zone reports its own presence and target count, so your desk, sofa or bed can each trigger their own automations. Use the exclusion zone for things that move on their own, such as a fan or a curtain. The sensor ignores everything inside it. The sensor works out zone presence itself, so you only draw the zones once.

In Home Assistant, use the [Zone Editor](https://github.com/sensy-one/home-assistant-addons). In the add-on store it is listed as **S1 Zone editor**. This is the same tool. The add-on needs Home Assistant OS or a Supervised install, and at least one floor in Home Assistant. Create floors under **Settings > Areas, labels & zones**.

Install the Zone Editor:

1. Open [Add the Sensy-One add-on repository to Home Assistant](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fsensy-one%2Fhome-assistant-addons) and confirm, or add it by hand:
   1. In Home Assistant, go to **Settings > Add-ons > Add-on Store**.
   2. Open the menu (three dots, top right), select **Repositories**, add `https://github.com/sensy-one/home-assistant-addons` and close the dialog.
2. Find **S1 Zone editor** in the **Sensy One Add-ons** section and select **Install**.
3. Select **Start** and turn on **Show in sidebar**.

Draw the zones:

1. Open **S1 Zone editor** from the sidebar, open the **Device** list and select your S1 Pro. **Live Targets** shows the people it detects right now.
2. Select **Zone 1**, **Zone 2**, **Zone 3** or **Exclusion Zone**.
3. Click on the map to add points, up to eight per zone. Drag a point to move it, click an edge to add a point, and right-click a point to remove it. A zone needs at least three points to work.
4. Select **Save**. The zones are written to the sensor, so they keep working after a restart and when the Zone Editor is closed.
5. Walk through the room and check the result in **Live Targets**. Your zones are active.

If left and right look swapped in the Zone Editor, turn on **Radar Flip Y Axis** on the device page in Home Assistant.

This works with ZHA and with Zigbee2MQTT.

<details>
<summary>Optional: Run the Zone Editor in Docker</summary>

If your Home Assistant runs without add-ons, for example Home Assistant Container, run the Zone Editor as a Docker container instead. Follow the Docker steps in the [Zone Editor](https://github.com/sensy-one/home-assistant-addons) repository, then open `http://<docker-host-ip>:8099` in your browser.

</details>

On Homey Pro, draw your zones in the SENSY-ONE app:

1. In the Homey app, go to **Settings > Apps > SENSY-ONE > App settings**.
2. Select your S1 Pro.
3. Draw your detection zones and the exclusion zone, then save. Your zones are active.

### Optional steps

<details>
<summary>Optional: Set up the CO₂ add-on</summary>

Only if you fitted the [S1-E1 CO₂ Add-on](https://sensy-one.com/products/s1-pro-co-add-on-1).

These steps are for Home Assistant with ZHA or Zigbee2MQTT.

1. Fit the add-on. The sensor detects it within 10 seconds.
2. In Home Assistant, go to **Settings > Devices & services > Zigbee Home Automation** and select the S1 Pro. With Zigbee2MQTT, open the device page of the S1 Pro in Home Assistant. The CO₂ entities are disabled until you turn them on, so they are hidden. Select **+N entities not shown** to list them.
3. Select **SCD40 CO2**, open its settings (cog icon), turn on **Enabled** and select **Update**.
4. Repeat for **SCD40 temperature** and **SCD40 humidity**, and if you want them, **SCD40 Calibration Reference**, **SCD40 Forced Calibration**, **SCD40 Temp Offset** and **SCD40 Factory Reset**.
5. Wait for Home Assistant to reload the entities.

To calibrate by hand:

1. Let the sensor run for at least 3 minutes in air with a known CO₂ level.
2. Enter that level in **SCD40 Calibration Reference**.
3. Select **SCD40 Forced Calibration**.

</details>

## Firmware updates

> [!WARNING]
> Keep the S1 Pro (Zigbee) powered until it has restarted on the new firmware.

New firmware is published on the [Releases page](https://github.com/sensy-one/S1-Pro-Multi-Sense-Zigbee/releases). An over-the-air update keeps your settings and Zigbee pairing. The sensor checks each image before it switches to it, and returns to the previous firmware if the new one does not start. On Homey Pro, use **Optional: Recover or update over USB** under [Other ways to update](#other-ways-to-update).

### Update in Home Assistant

**ZHA**

1. Add the Sensy-One update provider to the `zha:` section of `configuration.yaml`, next to the quirk path:

   ```yaml
   zha:
     custom_quirks_path: /config/custom_zha_quirks
     zigpy_config:
       ota:
         extra_providers:
           - type: zigpy_remote
             url: https://github.com/sensy-one/S1-Pro-Multi-Sense-Zigbee/releases/latest/download/zha-ota.json
   ```

2. Restart Home Assistant.
3. In Home Assistant, go to **Settings > Devices & services > Zigbee Home Automation** and select the S1 Pro. Under **Diagnostic**, select **ESP Firmware update**.
4. When a new version is shown, select **Install**.
5. Wait until the sensor restarts.

**Zigbee2MQTT**

1. Make sure you use the current converter [`s1_pro_multi_sense_zigbee.mjs`](home_assistant/zigbee2mqtt/s1_pro_multi_sense_zigbee.mjs) from this repository.
2. Add the Sensy-One update index to the Zigbee2MQTT `configuration.yaml`. If you already have an `ota:` section, add the line to it.

   ```yaml
   ota:
     zigbee_ota_override_index_location: https://github.com/sensy-one/S1-Pro-Multi-Sense-Zigbee/releases/latest/download/zigbee2mqtt-ota.json
   ```

   If you already use your own index for other devices, merge the entry from `zigbee2mqtt-ota.json` into it instead.

3. Restart Zigbee2MQTT.
4. In the Zigbee2MQTT interface, open the **OTA** page, check for updates for the S1 Pro and start the update. In Home Assistant, the same update also appears on the device page under **Diagnostic** as **ESP Firmware update**.
5. Wait until the sensor restarts. It restarts on the new firmware once the image is downloaded and checked.

### Other ways to update

<details>
<summary>Optional: Recover or update over USB</summary>

> [!CAUTION]
> A factory install can erase the saved settings and the Zigbee network.

Use this to install the first OTA-capable firmware on a sensor that runs v1.1.1 or older, or to recover a sensor that no longer starts. Firmware up to v1.1.1 has no Zigbee update support, so that one update has to go over USB. The installed version shows on the Home Assistant device page under **Firmware**, or in Zigbee2MQTT on the device's **About** tab under **Firmware version**.

1. Download the file ending in `.firmware.factory.bin` from the [latest release](https://github.com/sensy-one/S1-Pro-Multi-Sense-Zigbee/releases/latest).
2. Connect the S1 Pro to your computer with a USB-C data cable. Some cables only charge.
3. Open [ESPHome Web](https://web.esphome.io/) in Chrome or Edge, select **Connect** and choose the serial port of the sensor. If no serial port appears, try another USB-C data cable, or hold **BOOT** while you plug in the sensor.
4. Select **Install**, choose the `.firmware.factory.bin` file and wait until it finishes.
5. Disconnect the USB-C data cable and connect the S1 Pro to its 5 V USB-C power supply again.
6. Follow [Get started](#get-started) again from step 1 to pair the sensor and draw your zones.
7. If the sensor came from v1.1.1 or older and updates are not offered afterwards, interview it again. In ZHA, open the device page, open the menu (three dots) and select **Reconfigure**, or remove the device and pair it again. In Zigbee2MQTT, open the device and select **Interview**.

You do not need an ESPHome setup for this. ESPHome Web is only used to write the file over USB. The S1 Pro does not run ESPHome.

</details>

---

Questions or ideas? Join the community on Discord or open an [issue](../../issues).

[![Join our Discord](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fdiscord.com%2Fapi%2Fv9%2Finvites%2FTB78Wprn66%3Fwith_counts%3Dtrue&query=%24.approximate_member_count&suffix=%20members&label=Join%20our%20Discord&logo=discord&logoColor=white&color=5865F2&style=for-the-badge)](https://discord.com/invite/TB78Wprn66)

[sensy-one.com](https://sensy-one.com)
