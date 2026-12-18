# Telldus 433 MHz in Home Assistant

Use an **ESP32-S3 and CC1101** to capture **433.92 MHz** radio signals. Add your own on/off codes as ESPHome switches for lights and outlets in Home Assistant.

## Hardware

- Generic ESP32-S3 with USB power
- 433 MHz CC1101 module with SPI
- 433 MHz antenna and jumper wires
- Telldus transmitter or compatible remote for capturing your own codes

## Wiring

The pin numbers below follow the **Ebyte E07-M1101D-SMA** 8-pin module header. CC1101 boards can use different layouts. Match the signal labels on your board and identify pin 1 before connecting power.

| Module pin | CC1101 signal | ESP32-S3 | Function |
| --- | --- | --- | --- |
| 1 | GND | GND | Common ground |
| 2 | VCC | 3V3 | 3.3 V power supply |
| 3 | GDO0 | GPIO5 | TX pulses from ESP32-S3 to CC1101 |
| 4 | CSN / CS | GPIO6 | SPI chip select |
| 5 | SCK / SCLK | GPIO7 | SPI clock |
| 6 | MOSI / SI | GPIO8 | SPI data from ESP32-S3 to CC1101 |
| 7 | MISO / SO / GDO1 | GPIO9 | SPI data from CC1101 to ESP32-S3 |
| 8 | GDO2 | GPIO4 | RX pulses from CC1101 to ESP32-S3 |

[Ebyte module pinout and connector orientation (PDF)](https://techfun.hu/wp-content/uploads/2020/10/E07-M1101D-SMA_Usermanual_EN_v1.30.pdf#page=6)

Connect the 433 MHz antenna to the module's antenna connector. The YAML configures ASK/OOK, switches the radio to TX for each transmission, and returns it to RX afterward.

## Installation

1. Copy [cc1101-rx-tx.yaml](cc1101-rx-tx.yaml) to your ESPHome configuration directory. The configuration is based on a setup running ESPHome 2026.11.3.
2. Fill in the values below in your local `secrets.yaml`. Reuse any existing Wi-Fi entries. Generate your own API key with `openssl rand -base64 32`.
3. Install the configuration in ESPHome Device Builder. Open **Logs** for the `cc1101-rx-tx` node.

```yaml
wifi_ssid: "YOUR_WIFI_SSID"
wifi_password: "YOUR_WIFI_PASSWORD"
cc1101_api_key: "YOUR_GENERATED_BASE64_KEY"
cc1101_fallback_password: "YOUR_FALLBACK_AP_PASSWORD"
```

## Capture your own codes

1. Press **On** for one device in the Telldus app or on the remote. Wait a few seconds, then press **Off**.
2. Save the complete log sequence for both presses. A Pronto frame can span multiple lines. `Received RCSwitch Raw` helps you identify repeated codes.
3. Find the raw pulses in microseconds for each command. Positive values are active pulses. Negative values are gaps. Convert the hexadecimal Pronto values to signed pulse durations.
4. Fill in both lists in the example below, add it to your local YAML, and reinstall. Test **On** and **Off** on the physical outlet. With `optimistic: true`, Home Assistant displays the last commanded state.

```yaml
switch:
  - platform: template
    name: "433 MHz Example Outlet"
    optimistic: true

    turn_on_action:
      - remote_transmitter.transmit_raw:
          code: []  # Add your On pulses.
          repeat:
            times: 10
            wait_time: 10ms

    turn_off_action:
      - remote_transmitter.transmit_raw:
          code: []  # Add your Off pulses.
          repeat:
            times: 10
            wait_time: 10ms
```

The repeat settings are examples. Adjust them to match how your transmitter repeats its commands. Keep your raw codes, network credentials, and capture logs local.

## Temperature and humidity with Telldus FT007TH

The [FT007TH package](telldus-ft007th-4-givare.yaml) supports up to four Telldus FT007TH sensors (item 313160) on 433.92 MHz. Each slot exposes a temperature and a humidity sensor in Home Assistant. The package uses the existing `remote_receiver:` on GPIO4 and checks each packet's CRC.

1. Place the package file next to the main configuration.
2. Add the package at the top level of the main configuration. If `packages:` already exists, add the entry under it.

   ```yaml
   packages:
     telldus_ft007th: !include telldus-ft007th-4-givare.yaml
   ```

3. Install the configuration and open the ESPHome logs. Wait for a transmission from each sensor and look for the `telldus_ft007th` log tag. The log shows the ID, temperature, and humidity before you assign an ID to a slot.
4. Set `ft007th_sensor_id_1` through `ft007th_sensor_id_4` in the package file to your own sensor IDs. The value `256` leaves a slot inactive. Choose a different channel for each FT007TH using the DIP switches in the battery compartment.
5. For each sensor that needs an adjustment, set its offset using `ft007th_temperature_offset_1` through `ft007th_temperature_offset_4`. The default is `0.0` °C. If a sensor reads 0.7 °C too high, use `-0.7` for that slot. Reinstall after making changes.

## Home Assistant dashboard and automation

| File | Purpose |
| --- | --- |
| [cc1101-rx-tx.yaml](cc1101-rx-tx.yaml) | ESPHome configuration for the ESP32-S3 and CC1101 |
| [telldus-ft007th-4-givare.yaml](telldus-ft007th-4-givare.yaml) | Optional ESPHome package for four temperature and humidity sensors |
| [home-assistant/dashboards/telldus-433mhz.yaml](home-assistant/dashboards/telldus-433mhz.yaml) | Five-view Sections dashboard, including the solar schedule editor |
| [home-assistant/packages/telldus_solar_schedule.yaml](home-assistant/packages/telldus_solar_schedule.yaml) | Home Assistant package with one automation, a parallel delay script, and per-device schedule helpers |

1. Set up ESPHome and your physical switches first. Replace the `switch.example_*` IDs with your own switch IDs in both Home Assistant files. Replace the example climate and motion entity IDs in the dashboard if you use those features. Each example RF test switch is optional. Remove its cards and references if you do not have a corresponding switch.
2. Copy the package into your Home Assistant packages directory. If you already use `!include_dir_named` for packages, keep the underscore in `telldus_solar_schedule.yaml`. For an explicit include, the entry goes under `homeassistant: → packages:`.

   ```yaml
   homeassistant:
     packages:
       telldus_solar_schedule: !include packages/telldus_solar_schedule.yaml
   ```

3. Check Home Assistant's configuration and reload the YAML helpers, scripts, and automations, or restart Home Assistant. Install [Mushroom](https://github.com/piitaya/lovelace-mushroom) and paste the dashboard example into the dashboard's raw configuration editor.

### Scheduling lights and outlets

On **Overview**, tap a device's chip to include it in the schedule or pause it. On **Solar schedule**, choose a mode for each device and set any clock times shown. Changing these settings takes effect at the next matching event.

| Mode | Turns on | Turns off |
| --- | --- | --- |
| **Follow the sun** | Sunset + a random delay of 0–5 minutes | Sunrise + a new random delay of 0–5 minutes |
| **Sunset + fixed off time** | Sunset + a random delay of 0–5 minutes | Your chosen off time |
| **Fixed times** | Your chosen on time | Your chosen off time |

Each device draws its own delay for solar events. Fixed times use Home Assistant's local time. For example, set a porch light to **Sunset + fixed off time** and choose **23:00** to have it turn on around sunset and turn off at 11 p.m. Set the desired clock times before enabling a fixed-time schedule.

## Dashboard screenshots

The screenshots show a running Home Assistant installation with Swedish labels.

### Overview

Quick controls for lights and outlets, solar schedule chips, and climate readings.

![Telldus dashboard overview](docs/screenshots/telldus-overview.webp)

### Solar schedule

Choose a schedule mode for each device and edit its on and off times when using fixed times.

![Telldus solar schedule with per-device controls](docs/screenshots/telldus-solar-schedule.webp)

## Documentation

- [CC1101 in ESPHome](https://esphome.io/components/cc1101/)
- [Remote Receiver in ESPHome](https://esphome.io/components/remote_receiver/)
- [Remote Transmitter in ESPHome](https://esphome.io/components/remote_transmitter/)
