# Bekannte Probleme & offene Punkte

Aus Code und Historie abgeleitet (Stand 17.12.2026). Erledigte Punkte mit Datum durchstreichen statt löschen, damit der Verlauf sichtbar bleibt.

| # | Bereich | Problem / offener Punkt | Seit | Status |
|---|---|---|---|---|
| P-01 | Antrieb | Der UWB-Commit [`b2aa7bc`](https://github.com/Crazybaloonguy/Shoprover/commit/b2aa7bc) (14.12.) hat den Submodul-Zeiger von `hoverboard_ros2_control` von `25b0478` auf `11a170a` zurückgesetzt. Damit fehlt die Änderung „Adjust publish rate and add joint state broadcaster“. Wahrscheinlich versehentlich (Submodul lokal nicht aktualisiert vor dem Commit). Prüfen und ggf. `git submodule update --remote` + Commit. | 14.12.2026 | offen |
| P-02 | Antrieb | ~~Commit [`335c009`](https://github.com/Crazybaloonguy/Shoprover/commit/335c009) „removed timeout hoverboard“: unklar, welcher Timeout entfernt wurde und ob CF4 noch erfüllt ist.~~ **Geklärt 17.12.2026:** Entfernt wurde nur das automatische Abschalten nach 8 min Inaktivität (`INACTIVITY_TIMEOUT 0`). Der UART-Timeout (`SERIAL_TIMEOUT` ≈ 0,8 s) ist weiter aktiv, CF4 auf Firmware-Ebene also erfüllt. Gleichzeitig wurde `VLT_MODE` → `SPD_MODE` umgestellt. Der Submodul-Zeiger (→ `d1f69df`) wurde vermutlich nebenbei mitcommittet. | 07.12.2026 | ✅ geklärt |
| P-03 | UWB | Antennen-Delays (`TX_ANT_DLY`/`RX_ANT_DLY`) nicht kalibriert; ausgeglichen über `anchor_offsets`. Kalibrierung bei ca. 3 m noch ausstehend. | – | offen |
| P-04 | UWB | Mit nur 3 Ankern ist NLOS an den vorderen Ankern kaum erkennbar; ein 4. Anker würde helfen (4 Module sind vorhanden). | – | Idee |
| P-05 | UWB | Tag-Höhe fest 1,70 m angenommen; trägt die Person den Tag anders, entsteht ein Abstandsfehler. | – | bekannt |
| P-06 | Sensorik | ~~6 Ultraschallsensoren (tote Winkel hinter den Rädern) noch nicht integriert.~~ **17.12.2026:** Es werden keine Ultraschallsensoren verbaut (Entscheidung [E-09](Entscheidungen)). Tote Winkel bleiben; die Recovery leert die Costmap im 3-m-Quadrat um den Rover deshalb nicht. | – | ✅ verworfen |
| P-07 | Code | `controller_node` und `motor_node` sind Prototypen und werden in `start.sh` nicht gestartet. Aufräumen oder als Prototyp kennzeichnen. | – | offen |
| P-08 | Repo | `__pycache__/*.pyc` von `uwb_package` sind eingecheckt (trotz `.gitignore`). | 11.11.2026 | offen |
| P-09 | Doku | README und `docs/SystemArchitektur.md` beschreiben noch den Pi Pico als Motorsteuerung; umgesetzt ist ros2_control direkt vom Pi. | – | offen |
| P-10 | Nav2 | Controller noch nicht festgelegt (RPP vs. MPPI, SmacPlanner2D vs. Lattice). | 15.12.2026 | in Arbeit |
| P-11 | Doku | ~~`docs/Build.md` ist auf dem Stand vom 15.11.2026 und an mehreren Stellen veraltet.~~ **Erledigt 17.12.2026** mit [`f1c1c77`](https://github.com/Crazybaloonguy/Shoprover/commit/f1c1c77). | 17.12.2026 | ✅ erledigt |
| P-12 | Nav2 | Der Nav2-Footprint (1,02 m × 0,62 m) ist 4 cm schmaler als der gemessene Rahmen (1,00 m × 0,66 m). Wegen des Paddings von 0,10 m je Seite bleibt Abstand, die Werte sollten trotzdem angeglichen werden: `footprint` auf `[[0.50, 0.33], [0.50, -0.33], [-0.50, -0.33], [-0.50, 0.33]]` in allen `config/nav2_*.yaml`. Danach `goal_offset` in `uwb.launch.py` prüfen (rechnet mit halber Breite 0,31 m). | 17.12.2026 | offen |
| P-13 | Doku | `docs/PartList.md` und `docs/ShoppingList.md` im Repo führen noch die 6 Ultraschallsensoren bzw. den alten Stand. | 17.12.2026 | offen |

Neues Problem gefunden? Zeile mit nächster Nummer anhängen; wenn es aus einem Test stammt, das Testprotokoll im [Logbuch](Logbuch) verlinken.
