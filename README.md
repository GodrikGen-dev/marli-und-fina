# Marli & Fina räumen auf

Ein gemütliches Aufräumspiel fürs Handy, auf Deutsch, ohne Werbung, ohne Käufe und ohne Tracking. Zwei Katzen helfen dabei, mehr oder weniger.

Aktuelle Version: **8.0.1** (interne Nummer 36), siehe [CHANGELOG](CHANGELOG.md)

![Der Balkon, einer von zehn Räumen](docs/bilder/balkon.webp)

## Worum es geht

Im Zimmer liegt ein Haufen Dinge. Drei Körbe zeigen, was sie haben möchten. Man tippt die passenden Dinge an, weckt schlafende Katzen, öffnet Kisten und Schubladen und parkt Unpassendes auf der Ablage. Jedes neue Level bringt ein weiteres Einrichtungsstück.

- Endlos viele Levels, jedes automatisch auf Lösbarkeit geprüft
- 10 Räume mit zusammen 100 Einrichtungsstücken
- Ein Kleiderschrank mit acht Accessoires für Marli und Fina
- Eine Spielzeugkiste zum Spielen zwischendurch, ganz ohne Ziel
- 102 Dinge und ein Sammelalbum mit 54 Fundstücken und Sonderlevels
- Eine Urlaubsreise in drei Etappen mit zwei eigenen Orten und zehn Urlaubsdingen
- Eigene Musik, die im Level mitwächst, mit Lautstärkeregler
- 19 Möbel und Flächen in je zwei weiteren Farben, bezahlt mit erspielten Sternen
- Läuft vollständig ohne Internet

## Selbst ausprobieren

1. Auf GitHub **Code > Download ZIP** wählen und entpacken.
2. `spiel/index.html` in einem aktuellen Browser öffnen.

Eine Installation, ein Server oder ein Bauschritt ist nicht nötig. Der Spielstand liegt nur im eigenen Browser.

## Was in diesem Repository liegt

| Pfad | Inhalt |
| --- | --- |
| `spiel/index.html` | das komplette Spiel: Oberfläche, Regeln, Klänge und Schrift in einer Datei |
| `spiel/paket_*.html` | Bilder der Räume, gebündelt je Raum und Farbstück |
| `spiel/paket_musik_*.html` | die Musik, je Ebene eine Datei |
| `spiel/*.webp` | Katzen, Dinge und Fundstücke |
| `spiel/update.txt`, `spiel/update.sig` | signierte Dateiliste für die Updates der Android-App |
| `docs/` | technische Dokumentation |

> **Bitte im Ordner `spiel` nichts von Hand ändern.** Die App vergleicht jede Datei mit der signierten Liste und lehnt das Update sonst ab.

Die Quelltexte der 3D-Modelle, der Android-App und der Bau-Skripte sind nicht öffentlich. Die Dokumentation beschreibt trotzdem, wie alles zusammenhängt.

## Dokumentation

| Dokument | Beantwortet |
| --- | --- |
| [Architektur](docs/architektur.md) | Aus welchen Teilen besteht das Spiel, und warum so? |
| [Spielregeln und Levels](docs/spielregeln.md) | Wie entstehen Levels, und wie wird die Schwierigkeit gesteuert? |
| [Spielstand und Codes](docs/spielstand.md) | Was wird gespeichert, und wie funktioniert der Handywechsel? |
| [Updates und Sicherheit](docs/updates.md) | Wie kommen neue Versionen in die App, und was schützt davor, dass falsche ankommen? |
| [Grafik](docs/grafik.md) | Wie entstehen Räume, Katzen und Dinge? |
| [Entwicklung](docs/entwicklung.md) | Wie wird getestet, veröffentlicht und erweitert? |

## Lizenz

Alle Rechte vorbehalten. Anschauen und privates Spielen sind erlaubt, Weiterverwenden und Weitergeben nicht. Einzelheiten stehen in [LICENSE](LICENSE), Fremdbestandteile in [docs/fremdbestandteile.md](docs/fremdbestandteile.md).
