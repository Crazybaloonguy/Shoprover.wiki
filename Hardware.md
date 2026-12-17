# Hardware

> Quellen im Repo: [docs/PartList.md](https://github.com/Crazybaloonguy/Shoprover/blob/main/docs/PartList.md), [docs/ShoppingList.md](https://github.com/Crazybaloonguy/Shoprover/blob/main/docs/ShoppingList.md). Käufe, Lieferungen und Umbauten bitte im [Logbuch](Logbuch) (Typ *Beschaffung* / *Aufbau*) festhalten.

## Komponenten

| Menge | Komponente | Verwendung | Status |
|---:|---|---|---|
| 1 | Hoverboard (zerlegt), Mainboard STM32F103, 2 × 6,5"-Radnabenmotoren | Antrieb | vorhanden |
| 1 | Raspberry Pi 4 | Zentrale Steuerung | vorhanden |
| 1 | Raspberry Pi Pico 2 W | UWB-Tag bei der Person | vorhanden |
| 4 | Qorvo DWM3000EVB (UWB) | 3 Anker am Rover + 1 Tag | vorhanden (laut Teileliste) |
| 1 | RPLIDAR (A1) | Hinderniserkennung, Lokalisierung | vorhanden |
| 6 | Ultraschallsensoren | Bereich hinter den Rädern, den der LiDAR nicht sieht | vorhanden, **noch nicht integriert** |
| 1 | Wagen eines Overhead-Projektors | Stützräder | vorhanden |
| – | Holzplatten (OBI) | Aufbau | offen (Einkaufsliste) |
| – | E-Bike-Akku, Spannungsregler | Stromversorgung | geplant laut README |
| 1 | ST-Link V2 | Flashen der Hoverboard-Firmware | – |

## Maße (aus Konfiguration)

| Größe | Wert | Wo festgelegt |
|---|---|---|
| Footprint (Nav2) | 1,02 m × 0,62 m (±0,51 / ±0,31 m) | `config/nav2_*.yaml` |
| Radabstand | 0,63 m (nachmessen!) | `hoverboard_controllers.yaml` im Submodul |
| Radradius | 0,125 m | `hoverboard_controllers.yaml` |
| `base_link` | Radachsenmitte, ca. 9 cm über Boden | uwb_package README |

## Verkabelung (Kurzfassung)

| Verbindung | Schnittstelle | Details |
|---|---|---|
| Pi ↔ Hoverboard | UART (USART2, Kabel linke Sensorplatine), 115200 8N1, 3,3 V | Pi TX → Board RX, Pi RX → Board TX, GND gemeinsam, 12/15-V-Pin **nicht** anschließen |
| Pi ↔ 3 UWB-Anker | gemeinsamer SPI-Bus, eigenes CSn + IRQ pro Modul | CSn: GPIO8 / GPIO7 / GPIO16 · IRQ: GPIO5 / GPIO6 / GPIO13 · RSTn: GPIO25 · `dtoverlay=spi0-0cs` |
| Pico 2 W ↔ Tag-DWM3000 | SPI | CLK GP18, MISO GP16, MOSI GP19, CSn GP17, RSTn GP9 (Flexypin) / GP7 (ArduPico) |
| Pi ↔ LiDAR | USB | `/dev/rplidar` per udev-Regel |

Jumper **J1 auf „Up“** an jedem DWM3000EVB. Vollständige Pinbelegung: [uwb_package/README.md](https://github.com/Crazybaloonguy/Shoprover/blob/main/ros2_ws/src/uwb_package/README.md), [docs/Build.md](https://github.com/Crazybaloonguy/Shoprover/blob/main/docs/Build.md).

## Position der UWB-Anker (Stand 14.12.2026)

Relativ zu `base_link`, x nach vorn, y nach links:

| Anker | CSn | Position (x, y) | Lage |
|---|---|---|---|
| `0x0001` | GPIO8 | (0,52, −0,255) | vorne rechts |
| `0x0002` | GPIO7 | (0,52, 0,255) | vorne links |
| `0x0003` | GPIO16 | (−0,52, −0,18) | hinten rechts |

Wird ein Anker umgebaut: Werte in `uwb.launch.py` (`anchor_positions`) ändern, neu kalibrieren (`anchor_offsets`) und im Logbuch notieren.
