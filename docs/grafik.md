# Grafik

Alles sieht aus wie matte Knetfiguren in warmem Licht und ist vorgerendert. Zur Laufzeit legt das Spiel nur fertige Bilder übereinander.

## So entstehen die Bilder

1. Räume, Katzen und Dinge werden in JavaScript aus einfachen Körpern zusammengesetzt: Kugeln, Quadern mit runden Kanten, Drehkörpern und Ringen.
2. three.js rendert sie in einem Browser ohne Fenster. Für weiche Schatten werden viele Durchgänge mit leicht versetztem Licht gemittelt.
3. Eine Nachbearbeitung legt die Lichtstimmung fest: Glühen, Belichtung, Sättigung und Farbton je Raum.
4. Gespeichert wird als WebP.

## Bilder in `spiel`

Raumbilder liegen gebündelt in Paketen, Dinge und Katzen als einzelne WebP-Dateien.

| Paket | Inhalt |
| --- | --- |
| `paket_K.html` | alle Stufen eines Raums samt geöffneter Verstecke |
| `paket_K_k.html` | alle Stufen eines Möbelstücks in den zusätzlichen Farben |

Ein Paket ist eine kleine Seite mit den Bildern als Text. Das Spiel lädt sie in einem unsichtbaren Rahmen und bekommt den Inhalt als Nachricht. Dieser Umweg ist nötig, weil eine lokal geöffnete Seite andere Dateien nicht direkt lesen darf. Geladen wird nur, was gerade zu sehen ist.

Die Namen der einzelnen Bilder:

Die Buchstaben der Räume stehen in [Spielregeln und Levels](spielregeln.md#räume).

| Muster | Inhalt | Größe |
| --- | --- | --- |
| `L0`–`L10`, `L20`, `R10`–`R20` | Wohnzimmer und Kaminecke je Einrichtungsstufe | 1188 × 1782 |
| `T` mit `0`–`11`, `H` mit `0`–`10` | großer Garten, aus einer gemeinsamen Szene | 1188 × 1782 |
| `K`, `G`, `B`, `S`, `D` mit `0`–`10` | übrige Räume je Einrichtungsstufe | 1188 × 1782 |
| `K10_k2` | Farbvariante: Raum und Stufe, Möbelstück, Farbe 1 oder 2. Transparent, liegt über dem Raumbild | 1188 × 1782 |
| `lade0`, `tor0`, `aufB0` | geöffnete Schublade, Tür oder Truhe, liegt über dem Raumbild | 1188 × 1782 |
| `things`, `stube`, `kueche`, `garten`, `balkon`, `schlaf`, `bad` | Dinge, eine Spalte je Sorte, drei Haltungen untereinander | 256 × 256 je Feld |
| `fund`, `fund2` | Fundstücke, 6 je Zeile | 400 × 400 je Feld |
| `fundx` | geheimes Extra-Fundstück | 400 × 400 |
| `gratin` | Zutaten für das Gratin, drei Haltungen untereinander | 256 × 256 je Feld |
| `sonder` | Auflaufform in 9 Stufen, Noahs 6 Sachen, Andenken, 6 je Zeile | 400 × 400 je Feld |
| `sonder2` | Andenken für Wohnzimmer, Kaminecke, Balkon und Badezimmer, Windsack, 6 je Zeile | 400 × 400 je Feld |
| `marli_posen`, `fina_posen` | Katzen beim Schauen, Fressen, Spielen und Liegen | 340 × 340 je Feld |
| `marli_neu`, `fina_neu` | Posen für die Szenen: betteln, rennen, klettern, Klaps | 340 × 340 je Feld |

Kürzel der Farbvarianten: `s` Sofa, `t` Teppich, `w` Tapete, `k` Kühlschrank mit Hocker, `f` Küchenfronten, `p` Picknickdecke, `h` Gartenhäuschen, `u` Sonnenschirm, `c` Balkonschrank, `b` Bettdecke, `n` Schlafzimmer-Tapete, `y` Waschtisch, `z` Fliesen.

## Regeln für neue Grafik

- **Matt, kein Plastikglanz.** Keine harten Spiegelungen.
- **Auf einen Blick erkennbar.** Ein Ding muss bei etwa 40 Pixeln und in allen drei Haltungen zu erkennen sein.
- **Verwechslungsgefahr vermeiden.** Nichts im Raum darf wie ein Ding zum Einsammeln aussehen, nichts auf dem Teppich darf darin verschwinden.
- **Jeder Raum hat seine eigene Tageszeit.**
- **Reihenfolge nie ändern.** Die Spalte im Bild gehört zur Position in der Liste. Neue Dinge kommen in ein neues Bild.
- **Nur Eigenes.** Keine Figuren, Marken oder Vorlagen anderer.
