# Telldus 433 MHz in Home Assistant

Use an **ESP32-S3 and CC1101** to capture **433.92 MHz** radio signals. Add your own on/off codes as ESPHome switches for lights and outlets in Home Assistant.

## Hardware

- Generic ESP32-S3 with USB power
- 433 MHz CC1101 module with SPI
- 433 MHz antenna and jumper wires
- Telldus transmitter or compatible remote for capturing your own codes

## Wiring

Follow the labels on the CC1101 module. The physical pin order can vary between boards.

| CC1101 | ESP32-S3 | Function |
| --- | --- | --- |
| VCC | 3V3 | 3.3 V power supply |
| GND | GND | Common ground |
| SCK / SCLK | GPIO7 | SPI clock |
| MOSI / SI | GPIO8 | Data from ESP32 to CC1101 |
| MISO / SO | GPIO9 | Data from CC1101 to ESP32 |
| CSN / CS | GPIO6 | SPI chip select |
| GDO2 | GPIO4 | RX, received pulses to the ESP32 |
| GDO0 | GPIO5 | TX, pulses from the ESP32 to the CC1101 |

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

## Documentation

- [CC1101 in ESPHome](https://esphome.io/components/cc1101/)
- [Remote Receiver in ESPHome](https://esphome.io/components/remote_receiver/)
- [Remote Transmitter in ESPHome](https://esphome.io/components/remote_transmitter/)
