# Wiki-Pflege

So bleibt das Wiki aktuell und nachvollziehbar.

## Grundregeln

1. **Code-Änderungen** landen in der [Chronik](Chronik) (Monatsseite), mit Commit-Link.
2. **Alles außerhalb des Repos** kommt ins [Logbuch](Logbuch) und bekommt eine 📓-Zeile in der Monatschronik am selben Datum.
3. **Entscheidungen** mit Begründung unter [Entscheidungen](Entscheidungen), nie löschen, nur als „ersetzt“ markieren.
4. **Technik-Seiten** (Architektur, Hardware, UWB, Nav2 …) beschreiben den *aktuellen* Stand. Wenn sich etwas ändert: Seite anpassen und den Verlauf in der Tabelle *Verlauf*/*Entwicklungsgeschichte* der Seite ergänzen.
5. Ausführliche Anleitungen bleiben im Repo (`docs/`, Paket-READMEs); das Wiki fasst zusammen und verlinkt.
6. Datumsformat: `TT.MM.JJJJ` im Text, `JJJJ-MM-TT` in Seitennamen.

## Seitennamen

| Art | Schema | Beispiel |
|---|---|---|
| Monatschronik | `Chronik-JJJJ-MM` | `Chronik-2027-01` |
| Logbuch-Eintrag | `Log-JJJJ-MM-TT-Kurztitel` | `Log-2026-12-18-Fahrtest-MPPI` |
| Technik-Seite | sprechender Name mit Bindestrichen, ohne Umlaute | `Ultraschall-Sensoren` |

Neue Seiten in `_Sidebar.md` eintragen (Logbuch-Einträge nicht, die stehen in der Logbuch-Tabelle).

## Neue Commits nachtragen

**Zuletzt abgeglichen:** [`bca1d33`](https://github.com/Crazybaloonguy/Shoprover/commit/bca1d33) (15.12.2026)

1. Im Code-Repo neue Commits seit dem letzten Abgleich anzeigen:
   ```bash
   cd Shoprover
   git fetch
   git log --no-merges --date=short --reverse --pretty='%h | %ad | %an | %s' bca1d33..origin/main
   ```
   Mit Dateien: zusätzlich `--name-only`.
2. Für jeden Tag einen Abschnitt `### Wt TT.MM.JJJJ` in der Monatschronik anlegen (neuer Monat → neue Seite `Chronik-JJJJ-MM`, in Chronik-Überblick, Sidebar und Vorgängerseite verlinken).
3. Pro Commit eine Zeile: `- 💻 [`hash`](https://github.com/Crazybaloonguy/Shoprover/commit/hash) Name – was sich geändert hat (auf Deutsch, verständlich)`. Zusammengehörige Commits in eine Zeile.
4. Betroffene Technik-Seiten anpassen (z. B. neue Parameter, neue Konfiguration in `start.sh`).
5. Commit-Zahlen in [Chronik](Chronik) aktualisieren.
6. Hash und Datum unter „Zuletzt abgeglichen“ hier, auf [Home](Home) und in `_Footer.md` ersetzen.

Submodul-Änderungen (`hoverboard_ros2_control`) zusätzlich auf [Antrieb (Hoverboard)](Antrieb-Hoverboard) in der Tabelle *Verlauf des Submodul-Stands* eintragen.

## Wiki lokal bearbeiten

Das Wiki ist selbst ein Git-Repo:

```bash
git clone https://github.com/Crazybaloonguy/Shoprover.wiki.git
# Seiten bearbeiten …
git add -A
git commit -m "Chronik bis <hash>, Logbuch: <Titel>"
git push
```

So ist auch im Wiki nachvollziehbar, wer wann was eingetragen hat (Seite → *History*).
