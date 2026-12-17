# Vorlagen

Zum Kopieren für neue Seiten. Der Seitenname für Logbuch-Einträge ist immer **`Log-JJJJ-MM-TT-Kurztitel`** (siehe [Logbuch](Logbuch)).

---

## Logbuch-Eintrag (allgemein)

```markdown
# <Titel>

| | |
|---|---|
| **Datum** | TT.MM.JJJJ |
| **Typ** | 🗣️ Treffen / 🧪 Test / 🔧 Aufbau / 🛒 Beschaffung / ⚠️ Problem / 🏁 Meilenstein / 📝 Sonstiges |
| **Wer** | Namen |
| **Code-Stand** | Commit `abc1234` (falls relevant) |

## Was ist passiert?

## Ergebnis

## Offene Punkte / nächste Schritte
- [ ] …

## Links
- Fotos, Videos, Messdaten, verwandte Seiten
```

---

## Testprotokoll

```markdown
# Test: <was wurde getestet>

| | |
|---|---|
| **Datum / Ort** | TT.MM.JJJJ, Ort |
| **Wer** | Namen |
| **Code-Stand** | Commit `abc1234` |
| **Konfiguration** | z. B. `config/nav2_mppi.yaml`, `follow_mode:=hybrid`, Karte `semcon` |
| **Kritische Funktion** | CF1 / CF2 / CF3 / CF4 |

## Ziel des Tests

## Aufbau & Ablauf
1. …

## Ergebnisse
| Versuch | Erwartung | Beobachtung | OK? |
|---|---|---|---|
| 1 | | | ✅ / ❌ |

## Bewertung
Was folgt daraus? Neues Problem → [Bekannte Probleme](Bekannte-Probleme); Entscheidung → [Entscheidungen](Entscheidungen).
```

---

## Besprechung

```markdown
# Treffen: <Thema>

| | |
|---|---|
| **Datum** | TT.MM.JJJJ |
| **Teilnehmende** | Namen |

## Themen
1. …

## Beschlüsse
- …

## Aufgaben
| Aufgabe | Wer | Bis |
|---|---|---|
| | | |
```

---

## Beschaffung

```markdown
# Beschaffung: <Teil>

| | |
|---|---|
| **Datum bestellt / geliefert** | TT.MM.JJJJ / TT.MM.JJJJ |
| **Wer** | Name |
| **Teil, Menge** | |
| **Händler / Link** | |
| **Kosten** | |
| **Wofür** | |

Danach [Hardware](Hardware) und ggf. `docs/PartList.md` im Repo aktualisieren.
```

---

## Entscheidung

Direkt auf der Seite [Entscheidungen](Entscheidungen) einfügen (Zeile in die Übersicht + Abschnitt):

```markdown
### E-xx – <Titel>
- **Datum:** TT.MM.JJJJ · **Status:** vorgeschlagen / umgesetzt / ersetzt durch E-yy
- **Kontext:** Welches Problem, welche Randbedingungen?
- **Alternativen:** Was wurde noch erwogen?
- **Entscheidung:** Was wird gemacht?
- **Warum:** Begründung
- **Folgen:** Was ändert sich dadurch, was muss beachtet werden?
- **Links:** Commits, Logbuch-Einträge
```
