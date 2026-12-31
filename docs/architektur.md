# Architektur

Das Spiel ist eine einzelne HTML-Seite mit vorgerenderten Bildern. Eine kleine Android-App zeigt diese Seite an und versorgt sie mit Updates. Es gibt keinen eigenen Server.

```mermaid
flowchart TB
  subgraph privat ["Werkstatt, nicht öffentlich"]
    M[3D-Modelle] -->|rendern| B[Bilder]
    R[Spielregeln] --> H[index.html]
    O[Oberfläche] --> H
    H --> S[Liste signieren]
    B --> S
  end
  S -->|hochladen| G[("GitHub, Ordner spiel")]
  G -->|HTTPS| U
  subgraph handy ["Android-App"]
    U[Updater] -->|geprüfte Dateien| W[WebView mit dem Spiel]
    W <-->|"Brücke Speicher"| N["Spielstand, zweite Kopie"]
  end
```

## Grundsätze

| Grundsatz | Folge |
| --- | --- |
| Muss auf alten Handys flüssig laufen | Kein 3D zur Laufzeit. Räume und Dinge sind fertige Bilder. |
| Ohne Internet spielbar | Alle Inhalte liegen in der App. Das Spiel selbst darf nichts aus dem Netz laden. |
| Wenig Pflegeaufwand | Keine Frameworks und keine Laufzeit-Abhängigkeiten außer einer eingebetteten Schrift. |
| Regeln automatisch prüfbar | Spielregeln und Oberfläche sind getrennt. Die Regeln laufen auch ohne Browser. |

## Die Teile von `index.html`

Beim Bauen werden die Quelldateien in fester Reihenfolge zu einer Seite zusammengefügt. Vor jedem Teil steht sein Dateiname. Der Code ist nicht verkleinert und lässt sich direkt lesen.

**Spielregeln** (alle Teile, die mit `regeln/` beginnen). Reine Funktionen auf einem einfachen Spielobjekt `g`, ohne Zugriff auf die Seite:

| Funktion | Aufgabe |
| --- | --- |
| `plan(n, deco)` | Eckwerte für Level `n`: Raum, Zahl der Körbe, Sorten, Katzen, Kisten |
| `build(p, seed)` | erzeugt aus Plan und Startwert ein konkretes Level |
| `makeLevel(n, deco)` | probiert Startwerte, bis der Testspieler das Level gut schafft |
| `makeSonder(q, gold, deco, salz)` | baut ein Sonderlevel, siehe [Spielregeln](spielregeln.md) |
| `versteck(g, t)` | legt ein Fundstück unter den Haufen |
| `tap(g, id)` | führt einen Tipp aus und liefert die Ereignisse zum Animieren |
| `hint(g)` | bester nächster Zug, genutzt vom Tipp-Knopf und vom Testspieler |
| `toCode`, `fromCode` | Spielstand-Code schreiben und lesen |

**Oberfläche.** Zeichnet den Zustand mit normalen HTML-Elementen: `start` beginnt ein Level, `room` zeichnet die Dinge, `run` spielt Ereignisse ab, `finish` schließt ein Level ab. Weitere Seiten sind `home`, `levels`, `deko`, `album` und `options`.

**Raumbilder.** `setBild` holt ein Bild über `ladePaket` aus dem passenden Paket, siehe [Grafik](grafik.md).

**Szenen.** Kleine Abläufe mit den Katzen starten über `spielSzene(name)` und laufen Schritt für Schritt in `szenenlauf`. Es gilt immer:

- Höchstens eine Szene gleichzeitig, und alle Figuren bleiben unter den Dingen.
- Raumwechsel, ein neues Level oder Noahs Besuch brechen sie sofort ab.
- Auf der Startseite kommt etwa alle 17 bis 33 Sekunden eine, im Level alle 1 bis 2 Minuten.
- Im ruhigen Modus gibt es keine.

**Bausteine.** Jedes Sonderlevel steht in `SONDERLEVEL`, das übrige Spiel fragt nur über `haken(name)` und `merkmal(name)` nach. Geheimnisse der Startseite stehen in `GEHEIM`, `geheimnis(q)` spielt sie ab. Besondere Tage stehen in `TAGE`. `tagHeute()` nennt den heutigen, `schmuck()` stellt die passenden Sachen auf, `tagKarte()` zeigt einmal im Jahr die Glückwunschkarte.

**Klänge.** Alle Geräusche werden mit der Web Audio API berechnet, dafür gibt es keine Tondateien.

**Musik.** Drei gleich lange Ebenen (`melodie`, `klavier`, `schlag`) laufen als nahtlose Schleife gleichzeitig. `musikMischung()` legt fest, welche gerade zu hören sind: auf der Startseite alle, im Level nach und nach mehr, je weiter aufgeräumt ist. Die Dateien stecken wie die Raumbilder in Paketen (`paket_musik_*.html`).

## Koordinaten

Räume und Dinge passen zusammen, weil Spiel und Render-Skript dieselbe Kamera verwenden. `proj(x, y, z)` rechnet einen Raumpunkt in einen Bildpunkt und eine Größe um. Ein Raum ist 360 × 540 Einheiten groß, das breite Wohnzimmer 720 × 540. Die Oberfläche skaliert das auf den Bildschirm.

## Android-App

Die App besteht aus zwei Java-Klassen ohne fremde Bibliotheken: `MainActivity` zeigt die Seite in einer WebView, `Updater` lädt und prüft neue Inhalte.

| Eigenschaft | Wert |
| --- | --- |
| Android-Version | ab 7.0 (API 24), Ziel API 34 |
| Berechtigungen | Internet (nur für Updates) und Vibration |
| Netzwerk | nur HTTPS, Netzzugriff aus der WebView ist gesperrt |
| Ausrichtung | Hochformat |

Seite und App sprechen über das Objekt `window.Speicher`. Fehlt es, läuft das Spiel als normale Webseite ohne Update-Funktion.

| Aufruf der Seite | Wirkung |
| --- | --- |
| `load()`, `save(text)` | zweite Kopie des Spielstands lesen und schreiben |
| `ready()` | meldet, dass die Seite fehlerfrei gestartet ist |
| `check()` | nach Updates suchen |
| `note()` | Beschreibung des bereitliegenden Updates |
| `apply()` | bereitliegendes Update aktivieren und neu laden |

Umgekehrt ruft die App `updateState(status)` mit `bereit`, `aktuell`, `offline` oder `app` auf und `goBack()` bei der Zurück-Taste.
