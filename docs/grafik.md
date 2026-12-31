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
| `paket_musik_melodie.html` | eine Ebene der Musik als MP3, siehe [Architektur](architektur.md) |

Ein Paket ist eine kleine Seite mit den Bildern als Text. Das Spiel lädt sie in einem unsichtbaren Rahmen und bekommt den Inhalt als Nachricht. Dieser Umweg ist nötig, weil eine lokal geöffnete Seite andere Dateien nicht direkt lesen darf. Geladen wird nur, was gerade zu sehen ist.

Die Namen der einzelnen Bilder stehen in den folgenden Tabellen, die Buchstaben der Räume in [Spielregeln und Levels](spielregeln.md#räume).

### Räume

| Muster | Inhalt | Größe |
| --- | --- | --- |
| `L0`–`L10`, `L20`, `R10`–`R20` | Wohnzimmer und Kaminecke je Einrichtungsstufe | 1188 × 1782 |
| `T` mit `0`–`11`, `H` mit `0`–`10` | großer Garten, aus einer gemeinsamen Szene | 1188 × 1782 |
| `K`, `G`, `B`, `S`, `D`, `C` mit `0`–`10` | übrige Räume je Einrichtungsstufe | 1188 × 1782 |
| `urlaub_Y`, `urlaub_A` | Strand und Berghütte | 1188 × 1782 |
| `K10_k2` | Farbvariante: Raum und Stufe, Möbelstück, Farbe 1 oder 2. Transparent, liegt über dem Raumbild | 1188 × 1782 |
| `lade0`, `tor0`, `aufB0`, `aufA0` | geöffnete Schublade, Tür oder Truhe, liegt über dem Raumbild | 1188 × 1782 |
| `kuehl0`–`kuehl2`, `ohnefrosch` | für zwei Geheimnisse: offener Kühlschrank je Farbe, Teichufer ohne Frosch | 1188 × 1782 |

### Bögen und Figuren

| Datei | Inhalt | Größe |
| --- | --- | --- |
| `things`, `stube`, `kueche`, `garten`, `balkon`, `schlaf`, `bad`, `teichdinge`, `spieldinge`, `urlaubdinge` | Dinge, eine Spalte je Sorte, drei Haltungen untereinander | 256 × 256 je Feld |
| `fund`, `fund2` | Fundstücke der ersten sieben Albumseiten, 6 je Zeile | 400 × 400 je Feld |
| `fundx` | geheimes Extra-Fundstück | 400 × 400 |
| `gratin` | Zutaten für das Gratin, drei Haltungen untereinander | 256 × 256 je Feld |
| `sonder` | Auflaufform in 9 Stufen, Noahs 6 Sachen, Andenken, 6 je Zeile | 400 × 400 je Feld |
| `sonder2` | Andenken für Wohnzimmer, Kaminecke, Balkon und Badezimmer, Windsack, 6 je Zeile | 400 × 400 je Feld |
| `teich`, `spiele` | Frosch, Andenken und Fundstücke am Teich, Fischgräten, Andenken und Fundstücke im Spielzimmer | 400 × 400 je Feld |
| `eichhorn`, `koffer` | Eichhörnchen-Post und Urlaubsreise | 400 × 400 je Feld |
| `feste`, `fruehling`, `girlanden` | Hütchen, Torten, Eier und Girlanden für besondere Tage | 400 × 400 je Feld, Girlanden 1080 × 216 |
| `spielzeug` | Truhe zu und offen, vier Spielzeuge | 400 × 400 je Feld |
| `papierbuch`, `kleintiere` | für drei Geheimnisse: aufklappendes Buch, Küken, Schnecken und Zieltor | 640 × 640 und 320 × 320 je Feld |
| `marli_posen`, `fina_posen` | Katzen beim Schauen, Fressen, Spielen und Liegen | 340 × 340 je Feld |
| `marli_neu`, `fina_neu` | Posen für die Szenen: betteln, rennen, klettern, Klaps | 340 × 340 je Feld |
| `marli_nap`, `fina_nap`, `marli_portrait`, `fina_portrait` | schlafend und als Porträt | 512 × 512 |
| `kleid_*` | je Accessoire ein Bogen, deckungsgleich mit den Katzenbildern | 340 × 340 je Feld |
| `noah`, `napf`, `basket`, `karton` | Noah schlafend, wach und zufrieden, Napf, Korb und Karton | 480, 256, 512 und 512 je Seite |

Kürzel der Farbvarianten: `s` Sofa, `t` Teppich, `w` Tapete, `k` Kühlschrank mit Hocker, `f` Küchenfronten, `p` Picknickdecke, `h` Gartenhäuschen, `u` Sonnenschirm, `c` Balkonschrank, `b` Bettdecke, `n` Schlafzimmer-Tapete, `y` Waschtisch, `z` Fliesen, `o` Hundehütte, `r` Gartenteppich, `m` Baumhaus mit Schaukel, `j` Steinplatz, `d` Drehstuhl, `e` Pixelteppich.

## Regeln für neue Grafik

- **Matt, kein Plastikglanz.** Keine harten Spiegelungen.
- **Auf einen Blick erkennbar.** Ein Ding muss bei etwa 40 Pixeln und in allen drei Haltungen zu erkennen sein.
- **Verwechslungsgefahr vermeiden.** Nichts im Raum darf wie ein Ding zum Einsammeln aussehen, nichts auf dem Teppich darf darin verschwinden.
- **Jeder Raum hat seine eigene Tageszeit.**
- **Reihenfolge nie ändern.** Die Spalte im Bild gehört zur Position in der Liste. Neue Dinge kommen in ein neues Bild.
- **Nur Eigenes.** Keine Figuren, Marken oder Vorlagen anderer.
