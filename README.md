# Telldus 433 MHz i Home Assistant

Använd en **ESP32-S3 och CC1101** för att spela in radiosignaler på **433,92 MHz**. Lägg sedan in dina egna På/Av-koder som ESPHome-brytare för lampor och vägguttag i Home Assistant.

## Hårdvara

- Generisk ESP32-S3 med USB-matning
- CC1101-modul för 433 MHz med SPI
- 433 MHz-antenn och kopplingskablar
- Telldus-sändare eller kompatibel fjärrkontroll för att spela in egna koder

## Inkoppling

Följ märkningen på CC1101-modulen. Stiftens fysiska ordning kan variera mellan kort.

| CC1101 | ESP32-S3 | Funktion |
| --- | --- | --- |
| VCC | 3V3 | Matning, 3,3 V |
| GND | GND | Gemensam jord |
| SCK / SCLK | GPIO7 | SPI-klocka |
| MOSI / SI | GPIO8 | Data från ESP32 till CC1101 |
| MISO / SO | GPIO9 | Data från CC1101 till ESP32 |
| CSN / CS | GPIO6 | SPI chip select |
| GDO2 | GPIO4 | RX, mottagna pulser till ESP32 |
| GDO0 | GPIO5 | TX, pulser från ESP32 till CC1101 |

Anslut 433 MHz-antennen till modulens antennkontakt. YAML-filen ställer in ASK/OOK och växlar radion till TX inför varje sändning och tillbaka till RX när sändningen är klar.

## Installera

1. Kopiera [cc1101-rx-tx.yaml](cc1101-rx-tx.yaml) till din ESPHome-konfigurationsmapp. Grundkonfigurationen bygger på en installation med ESPHome 2026.11.3.
2. Fyll i värdena nedan i din lokala `secrets.yaml`. Återanvänd Wi-Fi-posterna om de redan finns. Skapa en egen API-nyckel med `openssl rand -base64 32`.
3. Installera konfigurationen i ESPHome Device Builder. Öppna **Logs** för noden `cc1101-rx-tx`.

```yaml
wifi_ssid: "DITT_WIFI"
wifi_password: "DITT_WIFI_LOSENORD"
cc1101_api_key: "DIN_GENERERADE_BASE64_NYCKEL"
cc1101_fallback_password: "DITT_RESERVNATSLOSENORD"
```

## Spela in egna koder

1. Tryck **På** för en enhet i Telldus-appen eller på fjärrkontrollen. Vänta ett par sekunder och tryck **Av**.
2. Spara hela loggsekvensen för båda trycken. En Pronto-ram kan fortsätta över flera rader. `Received RCSwitch Raw` hjälper dig att känna igen återkommande koder.
3. Ta fram råpulserna i mikrosekunder för respektive kommando. Positiva värden är aktiva pulser. Negativa värden är pauser. Pronto-loggens hexvärden behöver konverteras till signerade pulslängder.
4. Fyll i båda listorna i mallen nedan, lägg in den i din lokala YAML och installera igen. Testa På/Av på det fysiska uttaget. Med `optimistic: true` visar Home Assistant det senast skickade läget.

```yaml
switch:
  - platform: template
    name: "433 MHz exempeluttag"
    optimistic: true

    turn_on_action:
      - remote_transmitter.transmit_raw:
          code: []  # Fyll i egna På-pulser.
          repeat:
            times: 10
            wait_time: 10ms

    turn_off_action:
      - remote_transmitter.transmit_raw:
          code: []  # Fyll i egna Av-pulser.
          repeat:
            times: 10
            wait_time: 10ms
```

Repetitionsvärdena är exempel. Anpassa dem efter hur din sändare upprepar kommandona. Förvara dina råkoder, nätverksuppgifter och inspelningsloggar lokalt.

## Temperatur och luftfuktighet med Telldus FT007TH

[Paketet telldus-ft007th-4-givare.yaml](telldus-ft007th-4-givare.yaml) stöder upp till fyra Telldus FT007TH (313160) på 433,92 MHz. Varje plats har en temperatursensor och en luftfuktighetssensor i Home Assistant. Paketet använder den befintliga `remote_receiver:` med GPIO4 och kontrollerar paketens CRC.

1. Lägg paketfilen bredvid huvudfilen.
2. Lägg till paketet på rotnivå i huvudfilen. Om `packages:` redan finns lägger du till raden där.

```yaml
packages:
  telldus_ft007th: !include telldus-ft007th-4-givare.yaml
```

3. Installera och öppna ESPHome-loggen. Vänta på en sändning från varje givare och leta efter loggtaggen `telldus_ft007th`. Där visas ID, temperatur och luftfuktighet även innan ID:t har konfigurerats.
4. Ange dina egna ID:n i `ft007th_sensor_id_1` till `ft007th_sensor_id_4` i paketfilen. Värdet `256` lämnar en plats inaktiv. Om du använder flera FT007TH väljer du olika kanaler med DIP-brytarna i batterifacket.
5. Vid behov anger du en temperaturkorrigering i `ft007th_temperature_offset_1` till `ft007th_temperature_offset_4`. Standard är `0.0` °C. Om givaren visar 0,7 °C för högt använder du `-0.7` för den platsen. Installera efter ändringen.

## Dokumentation

- [CC1101 i ESPHome](https://esphome.io/components/cc1101/)
- [Remote Receiver i ESPHome](https://esphome.io/components/remote_receiver/)
- [Remote Transmitter i ESPHome](https://esphome.io/components/remote_transmitter/)
