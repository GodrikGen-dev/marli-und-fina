# Entwicklung

Dieses Dokument beschreibt, wie am Spiel gearbeitet wird. Die genannten Quelldateien und Skripte sind nicht öffentlich, die Abläufe und Regeln gelten für alle, die daran mitarbeiten.

## Werkstatt im Überblick

| Ort | Inhalt |
| --- | --- |
| `quelle/regeln/` | Spielregeln, ohne Browser lauffähig |
| `quelle/spiel/` | Oberfläche, Texte, Klänge |
| `quelle/sonder/` | je Sonderlevel ein eigener Baustein |
| `quelle/geheim/` | je Geheimnis der Startseite ein Baustein |
| `quelle/tage/` | je besonderem Tag ein Baustein |
| `quelle/stil/` | Aussehen |
| `bilder/`, `klang/` | fertige Bilder, Schrift und Musik |
| `werkzeug/bauen.py` | fügt alles samt Schrift, Bildern und Musik zu einer Fassung zusammen |
| `werkzeug/pruefen.py` | baut und startet alle Tests |
| `werkzeug/packen.py` | schreibt und signiert die Dateiliste |
| `grafik/` | Modelle und Render-Skript für die Bilder |
| `tests/` | Regeltest und Browser-Tests |
| `version.txt`, `neu.txt` | Versionsnummern und Text für die Nachfrage |

Gebraucht werden Python 3 mit Playwright, Pillow, NumPy und OpenCV, dazu Node.js und OpenSSL.

## Versionen

- **Laufende Nummer** (`v`): steigt mit jeder Veröffentlichung um eins und wird nie wiederverwendet.
- **Name**: erste Zahl für große Erweiterungen, zweite für kleinere, zum Beispiel 5.4 → 6.0.
- **`min`**: steigt nur, wenn ein Update eine neue App-Datei voraussetzt.

## Tests

| Ebene | Was geprüft wird |
| --- | --- |
| Regeln | Jedes Level ist mit 6 Plätzen lösbar, die Belegung bleibt höchstens 4 |
| Vergleich | Unveränderte Levels sind Zeichen für Zeichen gleich geblieben |
| Codes | Tausende zufällige Spielstände werden geschrieben und wieder gelesen, alte Codes bleiben gültig |
| Oberfläche | Ganze Levels in allen Räumen werden durchgespielt, Skriptfehler und fehlende Bilder brechen den Test |
| Alte Spielstände | Ein mit der Vorversion begonnenes Level lässt sich zu Ende spielen |
| Ausfälle | Bildpaket kommt nicht an, App wird sofort wieder geschlossen, unbekannte Daten im Spielstand |
| Updater | Fälschung, beschädigte Datei, Abbruch, zu alte App, offline, Fehlstart und Rückfall |

Die Browser-Tests laufen immer an einem gewöhnlichen Tag, auch wenn gerade ein Festtag ist. Nur die Tests für besondere Tage stellen die Uhr selbst.

Für Tests stellt die Seite `window.testing` bereit, unter anderem mit dem aktuellen Spielobjekt `g` und der Funktion `hint`.

## Checkliste vor dem Veröffentlichen

- [ ] `version.txt` erhöht, `neu.txt` geschrieben, auch mit den Neuerungen übersprungener Versionen
- [ ] `werkzeug/pruefen.py` meldet alle Tests als gut, neue Bildschirme auch angesehen
- [ ] Alter Spielstand und alter Code geprüft
- [ ] Von einem Menschen auf einem echten Gerät angespielt
- [ ] Liste signiert, Signatur mit dem öffentlichen Schlüssel geprüft
- [ ] Kein Schlüssel, kein Foto, keine privaten Daten im Commit
- [ ] `CHANGELOG.md` und betroffene Seiten in `docs` angepasst
- [ ] Freigabe durch den Eigentümer
- [ ] Nach dem Hochladen: jede Datei auf GitHub mit dem Original verglichen
- [ ] Hinweistext in der App verrät keine Überraschungen, Einzelheiten stehen nur im Changelog
- [ ] Private Sicherung erneuert

## Das Spiel erweitern

### Ein neues Ding

1. Modell anlegen und in drei Haltungen in ein neues Bild rendern.
2. Kürzel in die passende Liste in `quelle/regeln/dinge.js` aufnehmen, bei neuen Listen auch in `POOL` und `ATLAS`.
3. Namen in `NAME` ergänzen, sonst fehlt er für Vorleseprogramme.
4. Fressbares in `FOOD`, Spielzeug in `TOYS` eintragen, dann reagieren die Katzen darauf.

### Ein neuer Raum

1. Raum mit Grundausstattung, 10 Stücken und zwei Verstecken modellieren und in 11 Stufen rendern.
2. In `quelle/regeln/` ergänzen: `AB`, `ENDE`, `NP`, `SPOTS`, `HOME`, `DRAWER`, `TREFF`, `POOL` und die Raumfolge in `plan`.
3. In `quelle/spiel/` ergänzen: `ROOM`, `PIECE`, Begrüßung und die Texte auf der Startseite.
4. Fundstücke in `FUND` und `FT`, bei Bedarf einen weiteren Teil im Spielstand-Code.
5. Prüfen, dass jeder Raum später auch Fundstücke bekommt. Ihre Taktung darf nicht mit der Raumfolge zusammenfallen.

### Ein Geheimnis

Ein Baustein in `GEHEIM` nennt die Stelle, das Rätsel fürs Album und die Geschichte. Höchstens eines pro Raum und nur auf der Startseite. Das Kürzel kommt hinten an `GEHEIM2`, damit alte Codes gültig bleiben.

### Ein besonderer Tag

Ein Baustein in `TAGE` nennt Datum, Schmuck, Sprüche, eine Karte und auf Wunsch eine eigene Katzenszene. In Sonderlevels bleibt alles, wie es ist. Laute oder grelle Effekte gibt es nicht.

## Vereinbarungen

- Bestehende Spielstände, Codes und der Speicherschlüssel bleiben gültig.
- Kein Level darf gekaufte Ablageplätze voraussetzen.
- Bewegung ist abschaltbar: „Ruhiger Modus“ und die Systemeinstellung für weniger Bewegung werden beachtet.
- Texte sind deutsch, kurz und freundlich. Niemand wird gedrängt oder bestraft.
- Keine Werbung, keine Käufe mit echtem Geld, kein Tracking.
