# Spielregeln und Levels

Levels werden berechnet, nicht von Hand gebaut. Jedes wird vor dem Spielen von einem Testspieler gelöst, der nur die 6 Ablageplätze vom Anfang benutzt.

## Ablauf

1. Drei Körbe zeigen je eine Sorte. Ein Korb braucht 3 Dinge, ab Level 15 manche 4, ab Level 30 manche 5.
2. Ein Tipp auf ein freies Ding legt es in den passenden Korb oder, wenn keiner passt, auf die Ablage.
3. Ist ein Korb voll, kommt der nächste. Passendes von der Ablage rückt von selbst nach.
4. Das Level ist geschafft, wenn alle Körbe gefüllt sind.

Ein Ding ist frei, wenn nichts darüber liegt und weder eine schlafende Katze noch eine Kiste darauf steht. Man kann nicht verlieren: Von der Ablage lässt sich alles kostenlos zurücklegen, „Tipp“ und „Mischen“ kosten nichts.

| Zurückgelegt | Sterne |
| --- | --- |
| nie | 3 |
| 1- bis 3-mal | 2 |
| öfter | 1 |

## Räume

Jedes zum ersten Mal geschaffte Level bringt ein Einrichtungsstück. Der Raum richtet sich nach deren Zahl, nicht nach der Levelnummer.

| Stücke | Raum | Kürzel | Stimmung | Zum Öffnen |
| --- | --- | --- | --- | --- |
| 0–9 | Wohnzimmer | `L` | Abend | – |
| 10–19 | Kaminecke | `R` | Abend | – |
| 20–29 | Küche | `K` | Morgen | zwei Schubladen |
| 30–39 | Garten | `G` | Sonnenuntergang | Häuschen, Truhe |
| 40–49 | Balkon | `B` | Sommertag | Schrank, Sitztruhe |
| 50–59 | Schlafzimmer | `S` | Mondnacht | Kommode, Bettkasten |
| 60–69 | Badezimmer | `D` | heller Vormittag | Waschtisch, Wäschetruhe |
| 70–79 | Teich | `T` | Sonnenuntergang | – |
| 80–89 | Baumhaus | `H` | Sonnenuntergang | – |
| 90–99 | Spielzimmer | `C` | später Abend | Konsolenschrank, Schatzkiste |
| 100 | alle im Wechsel | auch `W` und `Z` (Teich und Baumhaus zusammen) | | |

`W` ist das breite Wohnzimmer mit beiden Hälften. Ab 41 Stücken führt jedes durch 4 teilbare Level in einen früheren Raum zurück, außer im jeweils ersten Level eines neuen Raums.

## Schwierigkeit

Die Kurve steigt flach und wird in `plan(n, deco)` festgelegt. Jedes fünfte Level ab Level 10 ist bewusst ruhiger und hat etwa 20 % weniger Körbe.

| Größe | Regel |
| --- | --- |
| Aufträge | Level 1: 4, Level 2: 7, danach 10 und alle 6 Levels einer mehr, 17 ab Level 45, 18 ab Level 60 und 19 ab Level 75. Breites Wohnzimmer: 21 bis 25 |
| Große Körbe | ab Level 15 etwa jeder vierte mit 4, ab Level 30 etwa jeder sechste mit 5. Dafür gibt es insgesamt weniger Körbe |
| Sorten | ab Level 3 neun, alle 5 Levels eine mehr, nie mehr als Körbe. Praktisch sind das höchstens 15, im breiten Wohnzimmer 20 |
| Schlafende Katzen | ab Level 2 eine, in jedem vierten Level zwei, im breiten Wohnzimmer eine mehr |
| Kartons | ab Level 4 einer. In jedem dritten Level wird ein zweiter versucht, aber weggelassen, wenn er dem ersten zu nahe käme. Räume mit Schubladen und Truhen haben höchstens einen |

### Der Testspieler

`makeLevel` erzeugt ein Level und lässt `tryBot` mit den Zügen aus `hint` spielen. Gemessen wird, wie viele Ablageplätze gleichzeitig belegt waren. Passt der Wert nicht in den Zielbereich, folgt der nächste Startwert, höchstens 160-mal. Findet sich keiner, gewinnt der beste Versuch, notfalls mit weniger Körben.

| Level | Zielbereich belegter Plätze |
| --- | --- |
| 1–2 | 0–2 |
| 3–24 | 2–3 |
| ab 25 | 3–4 |
| ruhige Levels | 1–3 |

Die Startwerte hängen nur von Levelnummer und Zahl der Stücke ab. Dasselbe Level sieht daher bei gleichem Fortschritt immer gleich aus.

## Pausen-Tipp

Nach 30, 60, 90 und 120 Minuten am Stück steht auf der Karte am Levelende ein freundlicher Hinweis, je Schwelle einmal. Gezählt wird nur sichtbare Zeit mit höchstens 3 Minuten ohne Berührung. Nach 10 Minuten Pause beginnt die Zählung neu. In den Optionen lässt er sich abschalten.

## Ablageplätze und Farben

Sterne sind die einzige Währung und nur erspielbar. Gekauftes bleibt, das Wechseln zwischen gekauften Farben ist kostenlos.

| Kauf | Bedingung | Sterne |
| --- | --- | --- |
| 7. / 8. / 9. / 10. Ablageplatz | ab Level 10 / 20 / 30 / 40 | 15 / 20 / 25 / 30 |
| Teppich, Sofa, Tapete | Stück vorhanden | 10, 12, 15 je Farbe |
| Picknickdecke, Kühlschrank mit Hocker, Gartenhäuschen, Küchenfronten | Stück vorhanden | 12, 14, 16, 18 je Farbe |
| Sonnenschirm, Balkonschrank | Stück vorhanden | 12, 14 je Farbe |
| Bettdecke, Schlafzimmer-Tapete | Stück vorhanden | 16, 18 je Farbe |
| Waschtisch, Fliesen | Stück vorhanden | 14, 18 je Farbe |
| Hundehütte, Gartenteppich | Stück vorhanden | 16, 12 je Farbe |
| Baumhaus, Steinplatz | Stück vorhanden | 18, 12 je Farbe |
| Drehstuhl, Pixelteppich | Stück vorhanden | 14, 12 je Farbe |

### Accessoires

| Am Hals | Sterne | Am Kopf | Sterne |
| --- | --- | --- | --- |
| Glöckchen | 10 | Schleife | 10 |
| Halstuch | 12 | Brille | 14 |
| Fliege | 12 | Blumenkranz | 16 |
| Strickschal | 14 | Krone | 20 |

Ein gekauftes Teil gehört beiden Katzen, An- und Ausziehen ist kostenlos. Tragen Marli und Fina an einem besonderen Tag Hütchen oder Hasenohren, pausiert das Kopfteil solange.

Alles zusammen kostet 744 Sterne, das sind mindestens 248 Levels: 636 für Ablageplätze und Farben, 108 für Accessoires.

## Sammelalbum

- Jeder Raum hat 6 Fundstücke in fester Reihenfolge. Es erscheint immer das erste, das noch fehlt. Übersehenes kommt dadurch von selbst wieder.
- Bis 39 Stücke liegt in jedem ungeraden Level ab Level 3 eines, danach in zwei von drei Levels.
- `versteck` legt es ganz nach unten, an eine Stelle, die beim normalen Aufräumen etwa zur Halbzeit frei wird. Es verdeckt nichts und macht das Level nicht schwerer.
- Am Levelende verschwindet ein übersehenes Fundstück wieder, ein kurzer Satz weist darauf hin. Kam es erst mit dem letzten Zug zum Vorschein, wird es automatisch eingesammelt.
- **Nachholen:** Ein altes Level ab Level 3 birgt sicher ein Fundstück, solange in seinem Raum etwas fehlt und in diesem Level noch keines gefunden wurde (`kannFund`). Die Übersicht markiert solche Levels.
- **Geheimes Extra:** Jonis Controller zählt nicht zu den 54. Sobald 24 Levels geschafft sind, liegt er in Wohnzimmer-Levels mit 12 % Wahrscheinlichkeit anstelle des normalen Fundstücks, auch beim Wiederholen. Danach liegt er auf der Startseite im Spielzimmer.

## Sonderlevels

| Raum | Name | Besonderheit | Andenken normal / golden |
| --- | --- | --- | --- |
| Wohnzimmer | Finas Diebesgut | Alle 5 Züge (golden 3) sucht Fina sich ein Ding aus einem angefangenen Korb aus (`beute`). Wird sie nicht in 3 (golden 2) Zügen gestreichelt, trägt sie es zurück auf den Haufen (`klau`) | Beutekörbchen / Schatzkorb |
| Kaminecke | Schattenspiel am Kamin | Ein Korb zeigt nur den Schatten, bis das erste Ding drin ist. Golden sind die Schatten verdreht | Schattentheater / vergoldet |
| Küche | Jonis Kartoffelgratin | Der erste Korb ist die Auflaufform mit fester Reihenfolge (`rez`), daneben laufen zwei normale Körbe | Gratin / mit Goldkruste |
| Garten | Noah kommt zu Besuch | 4 oder 6 Sachen liegen versteckt wie Fundstücke. Das Level endet erst, wenn alle gefunden sind | Ball / goldener Ball |
| Balkon | Windböe | Alle 6 Züge (golden 5) mischt der Wind den Haufen so, dass möglichst viel Gesuchtes frei liegt, und weht ein Ding von der Ablage (`wind`) | Wetterkatze / golden |
| Schlafzimmer | Pssst! | Dunkel bis auf ein Licht am Finger. Aufheben geht nur im Licht | Mond / Mond mit Schlafkatze |
| Badezimmer | Schaumbad | Schaum in einem Raster aus 24 × 36 Feldern verdeckt den Haufen und lässt sich wegwischen (`wischen`). Golden wächst er alle 6 Züge nach | Schaumkatze / mit Krone |
| Teich | Froschkonzert | Auf 3 oder 5 Dingen sitzt ein Frosch. Antippen, und er quakt seinen Ton und hüpft weiter. Am Ende spielen alle zusammen | Frosch-Dirigent / golden |
| Baumhaus | Eichhörnchen-Post | Der erste Korb hängt am Seil und nimmt nur, was sich das Eichhörnchen gerade wünscht: 8 einzelne Dinge, golden 7 Paare (`rez`). Die nächsten zwei Wünsche sind zu sehen. Gibt es erst mit dem Baumhaus, freigeschaltet über die Teich-Seite | Eichhörnchen mit Nuss / mit goldener Nuss |
| Spielzimmer | Highscore | Der Automat hebt einen Korb hervor (`wunsch`). Wird genau der als nächster voll, gibt es 100 Punkte und die Pixelkatze hüpft eine Stufe höher. Golden heißt es bei jedem dritten Wunsch „Noch nicht“, dann soll zuerst ein anderer voll werden. Verpasste Wünsche kosten nichts | Pokal / golden mit Pixelkrone |

- 3 Fundstücke eines Raums öffnen die normale Variante, 6 die goldene (`offenAb`).
- Gezählt werden Züge, nie Sekunden. Es gibt keinen Zeitdruck und kein Verlieren.
- `makeSonder` baut das Level und prüft es wie alle anderen mit dem Testspieler und 6 Ablageplätzen. Jeder Start mischt neu.
- Es gibt keine Sterne, damit Farben und Ablageplätze ausgewogen bleiben.
- Ein angefangenes Sonderlevel wird getrennt vom normalen Level gespeichert.

### Urlaubsreise

Drei Sonderlevels ohne Fundstücke, die nacheinander aufgehen (`REISE`). Die Reise beginnt, sobald das Schlafzimmer fertig eingerichtet ist (60 Stücke). Eine goldene Variante gibt es nicht, wiederholen geht jederzeit.

| Etappe | Kürzel | Ort | Besonderheit | Aufkleber |
| --- | --- | --- | --- | --- |
| Koffer packen | `P` | Schlafzimmer | Offene Koffer statt Körbe. Marli liegt in einem (`kof`) und zieht um, wenn man sie antippt oder dort einpackt, nach dreimal Umziehen geht sie in die Höhle | Pfote |
| Strandtag | `Y` | Strand | Sandhaufen statt Kartons, Antippen gräbt aus | Postkarte |
| Berghütte | `A` | Berghütte | Eine bemalte Truhe lässt sich öffnen | Wimpel |

Strand und Berghütte kommen nur hier vor, ebenso die zehn Urlaubsdinge. Der Koffer mit den Aufklebern steht danach auf der Startseite im Schlafzimmer.

## Alte Levels wiederholen

- `decoVon` errechnet, wie viele Stücke es beim ersten Spielen gab. Daraus folgen Raum und Aufbau von damals. Die Kulisse ist trotzdem fertig eingerichtet.
- Nach einem Handywechsel mit abweichendem Stand ist das eine Näherung.
- Wiederholen bringt keine neuen Stücke, kann aber die Sterne verbessern.
- Ein angefangenes neues Level wird solange in `park` aufgehoben.

## Spielzeugkiste

Auf der Startseite steht ab Level 2 in jedem Raum eine Truhe. Darin liegen vier Spielzeuge zum Ziehen, Anstupsen, Antippen und Schieben. Es gibt weder Sterne noch Aufgaben, und auf Levels, Sterne und Album hat die Truhe keinen Einfluss. Zimmerwechsel, Optionen oder „Fertig gespielt“ räumen alles auf.

## Geheimnisse

Auf der Startseite lösen acht Stellen eine kleine Geschichte aus: Kühlschrank (`K`), Kamin (`R`), Fenster im Schlafzimmer (`S`), Frosch am Teich (`T`), der Knochenmeister (`C`), Bücherregal (`L`), Vogelhaus (`G`) und Zitronenbäumchen (`B`). Mehr als eines pro Raum gibt es nicht. Sie sind Bausteine `GEHEIM.X`. Das Album zeigt für unentdeckte ein Rätsel, sobald es das nötige Einrichtungsstück gibt. In Levels gibt es keine Geheimnisse.
