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
| 1 | Wagen eines Overhead-Projektors | Stützräder | vorhanden |
| – | Holzplatten (OBI) | Aufbau | offen (Einkaufsliste) |
| – | E-Bike-Akku, Spannungsregler | Stromversorgung | geplant laut README |
| 1 | ST-Link V2 | Flashen der Hoverboard-Firmware | – |

## Maße (aus Konfiguration)

| Größe | Wert | Wo festgelegt |
|---|---|---|
| Rahmen (gemessen) | 1,00 m × 0,66 m | nachgemessen, bestätigt 17.12.2026 |
| Footprint (Nav2) | 1,02 m × 0,62 m, plus `footprint_padding` 0,10 m | `config/nav2_*.yaml` – 4 cm schmaler als der Rahmen, siehe [Bekannte Probleme](Bekannte-Probleme) P-12 |
| Radabstand | 0,63 m (nachmessen!) | `hoverboard_controllers.yaml` im Submodul |
| Radradius | 0,125 m | `hoverboard_controllers.yaml` |
| `base_link` | Radachsenmitte, ca. 9 cm über Boden | uwb_package README |

## 3D-Modelle (`3dModels/`)

Seit 17.12.2026 im Repo ([`91a423b`](https://github.com/Crazybaloonguy/Shoprover/commit/91a423b), [`94f5b41`](https://github.com/Crazybaloonguy/Shoprover/commit/94f5b41)):

| Datei | Inhalt |
|---|---|
| [`Shoprover/ShoproverRahmenOnly.f3d`](https://github.com/Crazybaloonguy/Shoprover/blob/main/3dModels/Shoprover/ShoproverRahmenOnly.f3d) | Rahmen des Rovers (Fusion 360, Quelldatei) |
| [`Shoprover/ShoproverrahmenSTL.stl`](https://github.com/Crazybaloonguy/Shoprover/blob/main/3dModels/Shoprover/ShoproverrahmenSTL.stl) | Rahmen als STL |
| [`Shoprover/ShopRoverRahmen.png`](https://github.com/Crazybaloonguy/Shoprover/blob/main/3dModels/Shoprover/ShopRoverRahmen.png) | Bild des Rahmens |
| [`UWB/UWB_Shell_Top.stl`](https://github.com/Crazybaloonguy/Shoprover/blob/main/3dModels/UWB/UWB_Shell_Top.stl), [`UWB/UWB_Shell_Bottom.stl`](https://github.com/Crazybaloonguy/Shoprover/blob/main/3dModels/UWB/UWB_Shell_Bottom.stl) | Gehäuse für die UWB-Module (Ober- und Unterteil, 3D-Druck) |
| [`UWB/UWBSensor_Reference_Size.stl`](https://github.com/Crazybaloonguy/Shoprover/blob/main/3dModels/UWB/UWBSensor_Reference_Size.stl) | Referenzmodell eines DWM3000EVB zum Einpassen |

![Rahmen des Shoprovers](https://github.com/Crazybaloonguy/Shoprover/blob/main/3dModels/Shoprover/ShopRoverRahmen.png?raw=true)

**Stand 17.12.2026:** Rahmen gebaut, UWB-Gehäuse gedruckt, beides am Rover montiert (bestätigt im [Logbuch](Logbuch)).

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
