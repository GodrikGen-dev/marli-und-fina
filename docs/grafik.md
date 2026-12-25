# Grafik

Alles sieht aus wie matte Knetfiguren in warmem Licht und ist vorgerendert. Zur Laufzeit legt das Spiel nur fertige Bilder übereinander.

## So entstehen die Bilder

1. Räume, Katzen und Dinge werden in JavaScript aus einfachen Körpern zusammengesetzt: Kugeln, Quadern mit runden Kanten, Drehkörpern und Ringen.
2. three.js rendert sie in einem Browser ohne Fenster. Für weiche Schatten werden viele Durchgänge mit leicht versetztem Licht gemittelt.
3. Eine Nachbearbeitung legt die Lichtstimmung fest: Glühen, Belichtung, Sättigung und Farbton je Raum.
4. Gespeichert wird als WebP.

## Dateien in `spiel`

Die Buchstaben der Räume stehen in [Spielregeln und Levels](spielregeln.md#räume).

| Muster | Inhalt | Größe |
| --- | --- | --- |
| `L0`–`L10`, `L20`, `R10`–`R20` | Wohnzimmer und Kaminecke je Einrichtungsstufe | 900 × 1350 |
| `K`, `G`, `B`, `S`, `D` mit `0`–`10` | übrige Räume je Einrichtungsstufe | 900 × 1350 |
| `K10_k2` | Farbvariante: Raum und Stufe, Möbelstück, Farbe 1 oder 2. Transparent, liegt über dem Raumbild | 900 × 1350 |
| `lade0`, `tor0`, `aufB0` | geöffnete Schublade, Tür oder Truhe, liegt über dem Raumbild | 900 × 1350 |
| `things`, `stube`, `kueche`, `garten`, `balkon`, `schlaf`, `bad` | Dinge, eine Spalte je Sorte, drei Haltungen untereinander | 170 × 170 je Feld |
| `fund`, `fund2` | Fundstücke, 6 je Zeile | 240 × 240 je Feld |
| `marli_posen`, `fina_posen` | Katzen beim Schauen, Fressen, Spielen und Liegen | 260 × 260 je Feld |

Kürzel der Farbvarianten: `s` Sofa, `t` Teppich, `w` Tapete, `k` Kühlschrank mit Hocker, `f` Küchenfronten, `p` Picknickdecke, `h` Gartenhäuschen.

## Regeln für neue Grafik

- **Matt, kein Plastikglanz.** Keine harten Spiegelungen.
- **Auf einen Blick erkennbar.** Ein Ding muss bei etwa 40 Pixeln und in allen drei Haltungen zu erkennen sein.
- **Verwechslungsgefahr vermeiden.** Nichts im Raum darf wie ein Ding zum Einsammeln aussehen, nichts auf dem Teppich darf darin verschwinden.
- **Jeder Raum hat seine eigene Tageszeit.**
- **Reihenfolge nie ändern.** Die Spalte im Bild gehört zur Position in der Liste. Neue Dinge kommen in ein neues Bild.
- **Nur Eigenes.** Keine Figuren, Marken oder Vorlagen anderer.
