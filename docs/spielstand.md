# Spielstand und Codes

Der Spielstand liegt nur auf dem Gerät. Es gibt kein Konto und keine Übertragung an einen Server.

## Wo gespeichert wird

| Ort | Schlüssel | Wann |
| --- | --- | --- |
| `localStorage` | `sockes-stuebchen-1` | nach jedem Zug |
| App-Einstellungen über `window.Speicher` | `stand` | gleichzeitig, nur in der App |

Beim Start gewinnt die Kopie mit dem neueren Zeitstempel `at`.

> Der Name des Schlüssels stammt vom ersten Arbeitstitel. Er darf **nicht** geändert werden, sonst sind alle Spielstände weg.

## Felder

| Feld | Bedeutung |
| --- | --- |
| `stars` | Levelnummer → 1 bis 3 Sterne. Das nächste Level ist die erste Lücke |
| `deco` | Zahl der Einrichtungsstücke, 0 bis 100 |
| `cur` | angefangenes Level oder `null` |
| `park` | angefangenes neues Level, während ein altes wiederholt wird, sonst `null` |
| `own`, `look` | gekaufte und gewählte Farben je Möbelstück |
| `slots`, `gift` | zusätzliche Ablageplätze, davon geschenkte |
| `sp` | angefangenes Sonderlevel oder `null` |
| `mem` | Andenken je Raum: 1 normal, 2 golden. `P`, `Y` und `A` sind die Aufkleber der Urlaubsreise |
| `spg` | im Album schon gesehene Sonderlevels |
| `alb`, `fn` | Fundstücke je Raum (`X`: geheimes Extra, 0 oder 1) und Level des Funds |
| `seen`, `big`, `albneu` | schon gezeigte Hinweise |
| `sound`, `voice`, `vib`, `calm`, `light`, `pause` | Einstellungen |
| `mus`, `musalt` | Lautstärke der Musik von 0 bis 10 und die vor dem Stummschalten |
| `merk` | Level, bei dem zuletzt an den Code erinnert oder er kopiert wurde |
| `tage` | eigene Tage als Monat und Tag, `g` Geburtstag, `h` Hochzeitstag. Nur auf dem Gerät, nie im Code |
| `vor` | Levels ohne neues Stück, die vor dem großen Garten gespielt wurden |
| `vor2` | dasselbe für die Zeit vor dem Spielzimmer |
| `geh` | entdeckte Geheimnisse der Startseite |
| `hs` | Highscore: meiste erfüllte Wünsche in einem Durchgang |
| `kl` | Accessoires: gekaufte Teile und was Marli und Fina tragen |
| `kiste` | 1, sobald die Spielzeugkiste einmal offen war |
| `eier` | Eiersuche an Ostern: Jahr und gefundene Eier |
| `tkarte` | in welchem Jahr die Glückwunschkarte eines Tages zuletzt kam |
| `at` | Zeitstempel der letzten Speicherung |

**Regel für Änderungen:** Felder dürfen dazukommen, müssen aber einen Vorgabewert haben. Bestehende Felder behalten Namen und Bedeutung. Fehlende Werte werden beim Laden ergänzt.

## Codes für den Handywechsel

Der Code besteht aus Vierergruppen. Verwendet werden 32 Zeichen: `23456789ABCDEFGHJKLMNPQRSTUVWXYZ`, also ohne 0, 1, I und O, die man leicht verwechselt.

| Zeichen | Inhalt | Vorhanden |
| --- | --- | --- |
| 1–8 | geschaffte Levels, Summe der Sterne, Stücke bis 30 | immer |
| 9–12 | Farben im Wohnzimmer | immer |
| 13–16 | Ablageplätze, Stücke von 31 bis 90 | immer |
| 17–20 | Farben in Küche und Garten | wenn dort etwas gekauft ist oder ein weiterer Teil folgt |
| 21–24 | Album: Wohnzimmer, Kaminecke, Küche, Garten | wenn das Album nicht leer ist oder ein weiterer Teil folgt |
| 25–28 | Album: Extra-Fundstück, Balkon, Schlafzimmer, Badezimmer | wenn dort etwas gefunden oder gekauft ist oder ein weiterer Teil folgt |
| 29–36 | Farben in Balkon, Schlafzimmer und Badezimmer, zwei Gruppen | wenn dort etwas gekauft ist oder ein weiterer Teil folgt |
| 37–40 | Andenken der ersten sieben Räume | wenn es mindestens eines gibt oder ein weiterer Teil folgt |
| 41–44 | Fundstücke und beide Andenken im großen Garten, die ersten fünf Geheimnisse | wenn es davon welche gibt oder ein weiterer Teil folgt |
| 45–48 | Spielzimmer: Stücke über 90, Fundstücke, Andenken und Highscore | wenn dort etwas geschafft ist oder ein weiterer Teil folgt |
| 49–56 | Farben in Teich, Baumhaus und Spielzimmer, zwei Gruppen | wenn dort etwas gekauft ist oder ein weiterer Teil folgt |
| 57–64 | Accessoires: gekaufte Teile und was die Katzen tragen, zwei Gruppen. In der ersten stehen auch die Aufkleber der Urlaubsreise | wenn es davon etwas gibt oder ein weiterer Teil folgt |
| 65–68 | Geheimnisse ab dem sechsten | wenn eines davon entdeckt ist |

Jeder Teil enthält 8 Prüfbits, ab dem zweiten auch über alles davor. Ältere Codes mit 8, 12, 16, 20, 24, 28, 36, 40, 44, 48, 56 oder 64 Zeichen bleiben gültig.

Neue Teile kommen immer ans Ende. Beim Verlängern auch die `maxlength` des Eingabefelds prüfen, sonst schneidet es den Code still ab.

Ab Level 20 erinnert die Startseite gelegentlich daran, den Code zu notieren, frühestens alle 25 Levels.

Beim Laden gilt:

- Ein Code mit weniger geschafften Levels als auf dem Gerät wird abgelehnt.
- Die Einkäufe dürfen nicht mehr kosten, als Sterne vorhanden sind.
- Fundstücke werden zusammengeführt, der höhere Stand je Raum gewinnt. Das gilt auch für Andenken.
- Ein angefangenes Level wird verworfen. Die Sterne werden gleichmäßig auf die Levels verteilt.

Die Prüfbits schützen vor Tippfehlern, nicht vor Schummeln. Das ist Absicht, denn es gibt nichts zu gewinnen.
