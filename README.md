# Telldus 433 MHz in Home Assistant

Replace a Telldus hub with an **ESP32 and a 433.92 MHz radio module** running ESPHome. Capture the on/off codes from your own remotes, control lights and outlets as Home Assistant switches, and receive Telldus FT007TH temperature and humidity sensors.

Two hardware options are documented. Both send and receive the same 433 MHz signals, so captured codes work on either one.

| | Option A: CC1101 | Option B: SX1278 (Ra-02) |
| --- | --- | --- |
| Configuration | [cc1101.yaml](cc1101.yaml) | [sx1278.yaml](sx1278.yaml) |
| Controller | ESP32-S3 | ESP32 DevKit V1 (classic ESP32) |
| Radio | CC1101, for example Ebyte E07-M1101D-SMA | Ai-Thinker Ra-02 (SX1278) on an 8-pin adapter board |
| RX and TX data pins | Separate (GDO2 for RX, GDO0 for TX) | Shared (DIO2 for both) |
| Soldering | None | One wire to the DIO2 pad on the Ra-02 |
| Antenna connector | SMA (module dependent) | IPEX / u.FL |
| Status entities | Valid RX packets, time since last reception per sensor, and TX statistics per switch | RF status, valid RX frames, time since last reception per sensor, and TX statistics per switch |
| Strengths | Simple wiring, widely used for 433 MHz projects | Shielded, factory-tuned module with good receiver selectivity |

Both radios transmit at 10 dBm in these configurations. A good 433 MHz antenna improves range more than extra transmit power. See [Range and transmit power](#range-and-transmit-power).

## Option A: ESP32-S3 and CC1101

### Hardware

- Generic ESP32-S3 with USB power
- 433 MHz CC1101 module with SPI
- 433 MHz antenna and jumper wires
- Telldus transmitter or compatible remote for capturing your own codes

### Wiring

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

### How it works

Connect the 433 MHz antenna to the module's antenna connector. The YAML configures the CC1101 for ASK/OOK at 433.92 MHz. The CC1101 demodulates incoming signals and outputs the pulses on GDO2, where `remote_receiver` reads them. To transmit, `remote_transmitter` switches the radio to TX (`cc1101.begin_tx`), sends the pulses on GDO0, and returns the radio to RX (`cc1101.begin_rx`) afterward.

Cheap CC1101 boards are sometimes tuned for 868 MHz even when sold as 433 MHz. A module with a known 433 MHz matching network, such as the Ebyte E07-M1101D-SMA, avoids poor range.

## Option B: ESP32 and SX1278 (Ra-02)

### Hardware

- ESP32 DevKit V1 (30-pin, classic ESP32) with USB power
- Ai-Thinker **Ra-02** SX1278 module on an 8-pin adapter board (labelled "SX1278 LoRa 433MHz v4.0")
- 433 MHz antenna with IPEX / u.FL connector, or a u.FL-to-SMA pigtail for an SMA antenna
- One short wire for DIO2, a soldering iron, and a multimeter with a continuity beeper

The SX1278 is known as a LoRa chip, but it also supports plain OOK, the modulation used by Telldus, Nexa, and Proove devices. ESPHome's [SX127x component](https://esphome.io/components/sx127x/) runs it in continuous OOK mode. In that mode the chip outputs demodulated RX data on **DIO2** and expects TX data on the same pin.

### Solder a wire to DIO2

The adapter board breaks out DIO0 on its header but **not DIO2**, so you need one wire from the Ra-02 module itself.

Hold the module with the IPEX antenna connector at the top. The castellated pads on the antenna side are numbered from the top:

| Pad | Ra-02 signal |
| --- | --- |
| 1 | ANT |
| 2 | GND |
| 3 | 3.3V |
| 4 | RESET |
| 5 | DIO0 |
| 6 | DIO1 |
| **7** | **DIO2** (second pad from the bottom) |
| 8 | DIO3 |

On the adapter board each pad is soldered down with a small tinned joint. Solder the wire to joint 7, not to the header.

Verify the numbering before soldering. Set the multimeter to continuity mode and check that:

- pad 4 beeps against **RST** on the adapter header
- pad 5 beeps against **DIO0** on the adapter header

If both match, pad 7 is DIO2. Tin the wire, hold it to the existing joint, and heat briefly. Make sure it does not bridge to pad 6 or 8.

### Wiring

| Adapter header | ESP32 DevKit V1 | Function |
| --- | --- | --- |
| 3V3 | 3V3 | 3.3 V power supply. **Do not use VIN (5 V).** |
| GND | GND | Common ground |
| SCK | GPIO18 | SPI clock |
| MISO | GPIO19 | SPI data from SX1278 to ESP32 |
| MOSI | GPIO23 | SPI data from ESP32 to SX1278 |
| NSS | GPIO5 | SPI chip select |
| RST | GPIO27 | Radio reset |
| DIO0 | Not connected | Not used in continuous mode |
| DIO2 (soldered wire, pad 7) | GPIO32 | RX and TX pulses |

Use a GPIO that can output for DIO2. GPIO34–39 on the classic ESP32 are input-only and cannot transmit. Connect the antenna before powering the module.

The DevKit V1 is wide enough to cover most holes on a standard breadboard. Make sure there is a free hole next to each pin you use, or connect with female jumper wires directly on the pins.

### How RX and TX share DIO2

`remote_receiver` and `remote_transmitter` both use GPIO32 (`allow_other_uses: true`), configured as open drain with pull-up. The radio normally listens (`rx_start: true`). For each transmission the configuration:

1. puts the SX1278 in standby and drives DIO2 low,
2. switches the SX1278 to TX and sends the pulses,
3. returns to standby, releases DIO2, and switches back to RX.

Each switch waits until the radio is free before it transmits (`wait_until` on `tx_active`), so a scene or automation that switches several devices sends the commands one after another instead of on top of each other. `restore_mode: DISABLED` keeps the node from transmitting anything at boot.

### Status entities

Both configurations expose diagnostics for valid FT007TH packets and completed switch transmissions on the device page in Home Assistant. The SX1278 configuration also exposes radio and node status. The YAML uses Swedish display names for some entities.

| Entity | Shows |
| --- | --- |
| RF Status | `RX`, `TX`, or `Error` |
| TX Active | On while transmitting, held for 1 s |
| RX Activity | Pulses for each decoded signal (Nexa, rc_switch, FT007TH). Noise is ignored. |
| RX Last Code | Last decoded remote code, for example `RC 1 · 0xF54650` |
| TX Last Command | Name and state of the last switch command |
| TX Time | Duration of the last transmission in ms |
| TX Commands / RX Frames | Counters since boot. RX Frames counts all received frames, including noise, and requires the FT007TH package. |
| Valid FT007TH RX packets | Count of frames accepted by the FT007TH decoder since boot |
| Time since last reception per sensor | Seconds since the latest valid frame for each configured sensor ID |
| Completed TX / last TX time per switch | Count since boot and duration in ms for the last completed transmission. This shows what the ESP32 sent. The physical receiver does not send an acknowledgement. |
| TX Power | Configured transmit power |
| Online, WiFi Signal, Uptime, IP Address, ESPHome Version | Node health |

## Installation

1. For CC1101, copy [cc1101.yaml](cc1101.yaml) and [cc1101-ft007th-4-givare.yaml](cc1101-ft007th-4-givare.yaml). For SX1278, copy [sx1278.yaml](sx1278.yaml) and [sx1278-4-givare-sx-diagnostik.yaml](sx1278-4-givare-sx-diagnostik.yaml). Place [rf_diagnostik.yaml](rf_diagnostik.yaml) in the same ESPHome configuration directory. Both main files already include their sensor package and the shared diagnostics package.
2. Fill in the values below in your local `secrets.yaml`. Reuse any existing Wi-Fi entries. Generate your own API key with `openssl rand -base64 32`.
3. Install the configuration in ESPHome Device Builder. The first install needs USB. Open **Logs** for the node.

```yaml
wifi_ssid: "YOUR_WIFI_SSID"
wifi_password: "YOUR_WIFI_PASSWORD"

# Option A: CC1101
cc1101_api_key: "YOUR_GENERATED_BASE64_KEY"
cc1101_fallback_password: "YOUR_FALLBACK_AP_PASSWORD"

# Option B: SX1278
sx1278_api_key: "YOUR_GENERATED_BASE64_KEY"
sx1278_fallback_password: "YOUR_FALLBACK_AP_PASSWORD"
```

## Capture your own codes

1. Press **On** for one device in the Telldus app or on the remote. Wait a few seconds, then press **Off**.
2. Save the complete log sequence for both presses. On the SX1278, enable `- raw` under `dump:` while capturing. A Pronto frame can span multiple lines. `Received RCSwitch Raw` helps you identify repeated codes.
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

Start with the commented switch examples in [cc1101.yaml](cc1101.yaml) or [sx1278.yaml](sx1278.yaml). Enable the top-level `switch:` key and the examples you want to use after adding your own pulses. For per-switch TX statistics, keep the same device name in the command label and in the `devices` list in the diagnostics package, at the index for the corresponding sensors. Keep the `PÅ` and `AV` suffixes on the two command labels.

Raw codes describe the radio signal itself, as pulse and gap durations in microseconds. They do not depend on the radio chip, so codes captured with a CC1101 work unchanged on an SX1278 and the other way around.

## Range and transmit power

Most generic 433 MHz devices in Europe are limited to 10 mW (about +10 dBm) effective radiated power. Both configurations transmit at 10 dBm.

- **Antenna first.** A straight 433 MHz antenna, mounted vertically and high, improves both TX and RX more than extra power. A quarter-wave wire is about 17 cm. If your antenna has gain (dBi), lower the transmit power by the same amount.
- **Placement.** Keep the radio module a few centimetres from the ESP32's Wi-Fi antenna and away from metal enclosures.
- **Repeats.** Increase `repeat: times:` only for a device that is hard to reach. Each repeat keeps the radio busy longer.
- **SX1278 receiver sensitivity.** `rx_floor` sets the OOK threshold floor. Lower it in steps from -80 to -85 and -90 dBm. If **RX Frames** climbs quickly while nothing transmits, go back one step.
- **CC1101 receiver.** Keep `rx_attenuation` at 0 dB. A narrower `filter_bandwidth` can improve sensitivity slightly, but check that all remotes and sensors are still received.


## Temperature and humidity with Telldus FT007TH

The [FT007TH package](cc1101-ft007th-4-givare.yaml) supports up to four Telldus FT007TH sensors (item 313160) on 433.92 MHz. Each slot exposes a temperature and a humidity sensor in Home Assistant. The package uses the existing `remote_receiver:` and checks each packet's CRC.

| Hardware | Package |
| --- | --- |
| Option A: CC1101 | [cc1101-ft007th-4-givare.yaml](cc1101-ft007th-4-givare.yaml), included by default |
| Option B: SX1278 | [sx1278-4-givare-sx-diagnostik.yaml](sx1278-4-givare-sx-diagnostik.yaml), included by default |

Both main configurations already include the corresponding sensor package. Keep `on_raw:` in that package. After installing, check the `telldus_ft007th` log tag to identify each sensor by its ID and measured values.

Both packages use `ft007th_sensor_id`, `ft007th_sensor_id_135`, `ft007th_sensor_id_231`, and `ft007th_sensor_id_247`. The suffixes identify slots in YAML. Change the values to match your own sensors. A value of `256` disables the slot. Use a different DIP-switch channel on each physical sensor.

Use the temperature offset for the same slot if you need to adjust its reading. To correct a reading that is 0.7 °C too high, use `-0.7` and reinstall.


## Home Assistant dashboard and automation

| File | Purpose |
| --- | --- |
| [cc1101.yaml](cc1101.yaml) | ESPHome configuration for the ESP32-S3 and CC1101 |
| [sx1278.yaml](sx1278.yaml) | ESPHome configuration for the ESP32 and SX1278 (Ra-02) |
| [cc1101-ft007th-4-givare.yaml](cc1101-ft007th-4-givare.yaml) | FT007TH decoder included by the CC1101 configuration |
| [sx1278-4-givare-sx-diagnostik.yaml](sx1278-4-givare-sx-diagnostik.yaml) | FT007TH decoder included by the SX1278 configuration |
| [rf_diagnostik.yaml](rf_diagnostik.yaml) | Valid FT007TH packet count, time since last reception per sensor, and per-switch TX diagnostics |
| [home-assistant/dashboards/telldus-433mhz.yaml](home-assistant/dashboards/telldus-433mhz.yaml) | CC1101 Sections dashboard with RF diagnostics and the solar schedule editor |
| [home-assistant/packages/telldus_solar_schedule.yaml](home-assistant/packages/telldus_solar_schedule.yaml) | Home Assistant solar-schedule package for CC1101 |
| [home-assistant/dashboards/telldus-433mhz-sx1278.yaml](home-assistant/dashboards/telldus-433mhz-sx1278.yaml) | SX1278 dashboard with switch controls, climate readings, and RF diagnostics |
| [home-assistant/packages/telldus_solar_schedule_sx1278.yaml](home-assistant/packages/telldus_solar_schedule_sx1278.yaml) | Home Assistant solar-schedule package for SX1278 |

1. Set up ESPHome and your physical switches first. Replace the `switch.example_*` IDs with your own switch IDs in both Home Assistant files. Use the matching dashboard and schedule package for your radio. Replace `switch.example_office` (CC1101) or `switch.example_sx1278_office` (SX1278) in the RF LAB diagnostics template as well. The card uses that switch to find the ESPHome device and its diagnostic sensors. Replace the example climate and motion entity IDs if you use those features.
2. Copy one schedule package into your Home Assistant packages directory. The two examples share helper, automation, and script IDs. To switch radios, replace the contents of the package already loaded by Home Assistant with the matching version to preserve the saved modes and times. If you already use an earlier version of this example, replace the contents of the existing package. Earlier versions used `telldus_solar_*` helper IDs. The current example uses `cc1101_sol_*`, so check each device's selected mode and times after upgrading from the older IDs. If you already use `!include_dir_named` for packages, keep the underscore in `telldus_solar_schedule.yaml`. For an explicit include, the entry goes under `homeassistant: → packages:`.

   ```yaml
   homeassistant:
     packages:
       telldus_solar_schedule: !include packages/telldus_solar_schedule.yaml
       # For SX1278, use packages/telldus_solar_schedule_sx1278.yaml instead.
   ```

3. Check Home Assistant's configuration and reload the YAML helpers, scripts, and automations, or restart Home Assistant. The dashboard uses [Mushroom](https://github.com/piitaya/lovelace-mushroom), [Stack In Card](https://github.com/custom-cards/stack-in-card) for each device's schedule controls, and [Expander Card](https://github.com/Alia5/lovelace-expander-card) for the RF diagnostics. Paste the dashboard example into your existing dashboard's raw configuration editor.

### Scheduling lights and outlets

On **Översikt** (Overview), tap a device's chip to include it in the schedule or pause it. On **Solschema** (Solar schedule), each device has one card with a schedule toggle, a mode selector, and the time fields for the selected mode. Changing these settings takes effect at the next matching event.

| Mode | Turns on | Turns off |
| --- | --- | --- |
| **Följ solen** (Follow the sun) | Sunset + a random delay of 0–5 minutes | Sunrise + a new random delay of 0–5 minutes |
| **Solnedgång + egen släcktid** (Sunset + fixed off time) | Sunset + a random delay of 0–5 minutes | Your chosen off time |
| **Egna tider** (Fixed times) | Your chosen on time | Your chosen off time |

Each device draws its own delay for solar events. Fixed times use Home Assistant's local time. For example, set a porch light to **Sunset + fixed off time** and choose **23:00** to have it turn on around sunset and turn off at 11 p.m. Set the desired clock times before enabling a fixed-time schedule.

## Dashboard screenshots

The screenshots show an earlier dashboard layout with Swedish labels.

### Overview

Quick controls for lights and outlets, solar schedule chips, and climate readings.

![Telldus dashboard overview](docs/screenshots/telldus-overview.webp)

### Solar schedule

Choose a schedule mode for each device and edit its on and off times when using fixed times.

![Telldus solar schedule with per-device controls](docs/screenshots/telldus-solar-schedule.webp)

## Documentation

- [CC1101 in ESPHome](https://esphome.io/components/cc1101/)
- [SX127x in ESPHome](https://esphome.io/components/sx127x/)
- [Remote Receiver in ESPHome](https://esphome.io/components/remote_receiver/)
- [Remote Transmitter in ESPHome](https://esphome.io/components/remote_transmitter/)
