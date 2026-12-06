# Daten von Sternzeichenrechner.de

Tabellen von [sternzeichenrechner.de/daten](https://sternzeichenrechner.de/daten) als CSV-Dateien: Geburten pro Tag in Deutschland 2014 bis 2025 aus der amtlichen Statistik, ergänzt um Mondphase, Feiertage und Sonnenzeichen, dazu astronomische Tabellen und ein Abgleich der Rechnung mit der Swiss Ephemeris.

Astrologische Begriffe wie Sonnenzeichen, Aszendent oder Schattenphase bezeichnen hier Kalender- und Rechenkonventionen. Die Dateien enthalten keine Aussage über eine Wirkung der Gestirne.

Alle Dateien: UTF-8 ohne BOM, Komma als Trennzeichen, Punkt als Dezimalzeichen, eine Kopfzeile. Die Dateien sind byte-gleich mit den Downloads auf der Website (Stand 3. Dezember 2026, SHA-256 unten).

Lizenz: Die Tageszahlen der Geburten sind Material des Statistischen Bundesamts und stehen nicht unter CC BY 4.0. Alles Übrige steht unter CC BY 4.0. Einzelheiten unter „Quellen und Lizenz“ und in [LICENSE](LICENSE).

## Geburten in Deutschland 2014 bis 2025

| Datei | Inhalt | Zeilen |
|---|---|---|
| [vollmond-geburten.csv](vollmond-geburten.csv) | Ein Kalendertag pro Zeile: Geburten laut Destatis, Mondalter, Mondphase, Vollmond und Neumond, Feiertag, Erwartungswert und Verhältnis. | 4.383 |
| [sternzeichen-verteilung-deutschland.csv](sternzeichen-verteilung-deutschland.csv) | Geburten 2014 bis 2025 nach Sonnenzeichen: Tage, Geburten, Anteil, Geburten pro Tag. | 12 |
| [sternzeichen-verteilung-deutschland-tage.csv](sternzeichen-verteilung-deutschland-tage.csv) | Ein Kalendertag pro Zeile mit Geburten und dem Anteil jedes Sonnenzeichens am Tag. | 4.383 |
| [geburtstage-deutschland.csv](geburtstage-deutschland.csv) | Ein Kalendertag (TT.MM.) pro Zeile: Mittel, Minimum und Maximum der Geburten über die Jahre, Rang, bereinigter Wert. | 366 |

Quelle der Tageszahlen ist Tabelle 12612-20 „Lebendgeborene nach Tagen, 2014 - 2025“ im Statistischen Bericht „Geburten“ 2025 des Statistischen Bundesamts: 4.383 Tage, zusammen 8.926.946 Lebendgeborene. Alle Tageswerte stimmen mit dem Blatt csv-12612-20 der Arbeitsmappe überein (geprüft am 3. Dezember 2026).

Hinweise zu den Quelldaten: Tabelle 12612-20 nennt für 2016 nachrichtlich 792.141 Lebendgeborene einschließlich der Fälle mit unbestimmtem Geschlecht; die Tageswerte 2016 ergeben 792.131. Ab dem Berichtsjahr 2025 verändert Destatis die Tabellenwerte zur Geheimhaltung geringfügig (Cell-Key-Methode, laut Blatt „Informationen_zur_Statistik“ der Arbeitsmappe und Fußnote 2 zu Tabelle 12612-20); die Tageswerte 2025 ergeben 654.238 statt der Jahressumme 654.241.

Ergebnis zum Vollmond: An den 146 Vollmondtagen ohne Feiertag lag das mittlere Verhältnis aus tatsächlichen und erwarteten Geburten 0,3 % über dem der übrigen 4.090 ausgewerteten Tage, 95-%-Konfidenzintervall minus 0,3 % bis plus 0,9 % (Normalapproximation mit den Standardfehlern beider Mittelwerte). Der Abstand ist von Zufall nicht zu unterscheiden. Rechenweg: [Geburten bei Vollmond](https://sternzeichenrechner.de/daten/vollmond-geburten).

### vollmond-geburten.csv
- `datum`: Kalendertag im Format JJJJ-MM-TT, lückenlos vom 2014-01-01 bis 2025-12-31.
- `wochentag`: Wochentag auf Deutsch (Montag bis Sonntag).
- `lebendgeborene`: Lebendgeborene an diesem Tag laut Destatis, Tabelle 12612-20, unverändert übernommen.
- `vollmond`: 1, wenn ein Vollmond nach deutscher Zeit (MEZ oder MESZ) in diesen Kalendertag fällt, sonst 0.
- `vollmond_zeit_berlin`: Zeitpunkt des Vollmonds in deutscher Zeit mit Angabe MEZ oder MESZ, leer an Tagen ohne Vollmond.
- `neumond`: 1, wenn ein Neumond nach deutscher Zeit in diesen Kalendertag fällt, sonst 0.
- `mondalter_tage`: Winkelabstand Mond minus Sonne zur Mitte des Kalendertags nach deutscher Zeit, in der Regel 12:00 Uhr MEZ bzw. MESZ (keine wahre oder mittlere Ortszeit), umgerechnet in Tage eines mittleren synodischen Monats von 29,530589 Tagen; 0 = Neumond, rund 14,77 = Vollmond.
- `mondphase`: Einer von acht gleich langen Abschnitten des Mondumlaufs (jeweils 3,69 Tage), Abschnitt Vollmond zentriert auf 14,77 Tage.
- `erwartet_gleicher_wochentag`: Erwartungswert: Median der Geburten an denselben Wochentagen 1, 2 und 3 Wochen davor und danach, ohne Feiertage als Vergleichstage; leer, wenn weniger als vier Vergleichstage vorliegen (19 Tage).
- `verhaeltnis`: lebendgeborene geteilt durch erwartet_gleicher_wochentag, vier Nachkommastellen.
- `feiertag`: Name des Feiertags, sonst leer. Erfasst sind die neun bundesweiten Feiertage, Heiligabend, Silvester und der Reformationstag 2017, zusammen 133 Tage.

### sternzeichen-verteilung-deutschland-tage.csv
- `datum`: Kalendertag im Format JJJJ-MM-TT.
- `wochentag`: Wochentag auf Deutsch.
- `lebendgeborene`: Lebendgeborene laut Destatis, Tabelle 12612-20, unverändert.
- `anteil_widder ... anteil_fische`: Zwölf Spalten: Anteil des Kalendertags nach deutscher Zeit, an dem die Sonne im jeweiligen Zeichen stand, vier Nachkommastellen. Pro Zeile ergeben sie 1; an 144 Tagen mit Zeichenwechsel teilen sich zwei Zeichen den Tag.

### sternzeichen-verteilung-deutschland.csv
- `sternzeichen`: Sonnenzeichen (tropischer Tierkreis), Kalenderkonvention.
- `tage_2014_2025`: Summe der Tagesanteile, an denen die Sonne 2014 bis 2025 in diesem Zeichen stand.
- `lebendgeborene`: Geburten in diesem Zeichen, an Tagen mit Zeichenwechsel anteilig nach Stunden, gerundet.
- `anteil_prozent`: Anteil an allen 8.926.946 Geburten in Prozent.
- `geburten_pro_tag`: lebendgeborene geteilt durch tage_2014_2025.
- `abweichung_vom_tagesmittel_prozent`: Abweichung von geburten_pro_tag vom Mittel aller Tage (2.036,7) in Prozent.

Die Werte sind aus den ungerundeten Tagesanteilen berechnet; wer sie aus den vierstelligen Anteilen der Tagesdatei nachrechnet, kann pro Zeichen um eine Geburt abweichen. Wegen der Rundung pro Zeichen ergibt die Spalte lebendgeborene 8.926.945, eine Geburt weniger als die Summe der Tageswerte. Erläuterung: [Verteilung der Sonnenzeichen in Deutschland](https://sternzeichenrechner.de/daten/sternzeichen-verteilung-deutschland).

### geburtstage-deutschland.csv
- `monat, tag, datum`: Kalendertag als Monat, Tag und Text TT.MM. (366 Zeilen einschließlich 29.02.).
- `sternzeichen`: Sonnenzeichen des Datums als Kalenderangabe; an den 22 Daten, an denen die Sonne in einzelnen Jahren das Zeichen wechselte, beide Zeichen, z. B. „Steinbock oder Wassermann“.
- `jahre`: Anzahl der Jahre mit diesem Datum (12, beim 29.02. 3).
- `geburten_mittel, geburten_min, geburten_max`: Mittel, kleinster und größter Jahreswert der Geburten an diesem Datum. geburten_min und geburten_max sind unveränderte Destatis-Tageswerte.
- `abweichung_vom_tagesmittel_prozent`: geburten_mittel im Vergleich zum Mittel aller Tage (2.036,7) in Prozent.
- `rang`: Rang nach geburten_mittel, 1 = häufigster Geburtstag; 29.02. ohne Rang.
- `jahre_mit_erwartungswert`: Jahre, in denen für dieses Datum ein Erwartungswert vorliegt.
- `abweichung_bereinigt_prozent`: Mittel der Verhältnisse aus Geburten und Erwartungswert über die Jahre, minus 1, in Prozent; Feiertage eingeschlossen.
- `rang_bereinigt`: Rang nach abweichung_bereinigt_prozent.
- `jahre_als_feiertag`: Jahre, in denen das Datum ein erfasster Feiertag war.

Erläuterung: [Geburtstage in Deutschland](https://sternzeichenrechner.de/daten/geburtstage-deutschland).

## Astronomische Tabellen

| Datei | Inhalt | Zeilen |
|---|---|---|
| [aszendent-dauer.csv](aszendent-dauer.csv) | Aufgangsdauer jedes Tierkreiszeichens in Minuten für 23 Städte in Deutschland, Österreich und der Schweiz. | 23 |
| [sonnenfinsternis-2027.csv](sonnenfinsternis-2027.csv) | Partielle Sonnenfinsternis am 2. August 2027 in 60 Städten: Zeiten, Bedeckung, Sonnenhöhe. | 60 |
| [merkur-ruecklaeufig-2020-2030.csv](merkur-ruecklaeufig-2020-2030.csv) | Stationen des Merkur 2020 bis 2030 mit Schattenphasen, UTC und deutsche Zeit. | 35 |
| [mars-ruecklaeufig-2020-2030.csv](mars-ruecklaeufig-2020-2030.csv) | Stationen des Mars 2020 bis 2030 mit Schattenphasen, UTC und deutsche Zeit. | 5 |
| [validierung-3000.csv](validierung-3000.csv) | 3.000 Testfälle (Datum, Uhrzeit, Ort), pro Punkt die Länge nach der Rechnung von Sternzeichenrechner.de und nach der Swiss Ephemeris und die Abweichung in Bogensekunden. | 43.488 |

Positionen von Sonne, Mond und Planeten: Astronomy Engine 2.1.19 (MIT-Lizenz). Zeitumrechnung: IANA-Zeitzonendatenbank 2026f mit historischem Teil, für die westlichen Besatzungszonen im Sommer 1945 ohne die in Berlin geltende doppelte Sommerzeit. Koordinaten der Städte in aszendent-dauer.csv und sonnenfinsternis-2027.csv: GeoNames (CC BY 4.0).

### aszendent-dauer.csv
- `Stadt, Land`: 23 Städte in Deutschland (16), Österreich (4) und der Schweiz (3), von Norden nach Süden.
- `Breite (Grad Nord), Länge (Grad Ost)`: Koordinaten aus GeoNames.
- `Widder (Minuten) ... Fische (Minuten)`: Zeit in Minuten, die der jeweilige Abschnitt der Ekliptik braucht, um über den Osthorizont zu steigen; Mittel aus vier Stichtagen 2027, Weltzeit-Minuten. Die zwölf Werte einer Zeile ergeben rund 1.436 Minuten (ein Sterntag).

Erläuterung: [Aufgangsdauer der Tierkreiszeichen](https://sternzeichenrechner.de/daten/aszendent-dauer).

### sonnenfinsternis-2027.csv
- `stadt, land, breite, laenge`: 60 Städte (41 in Deutschland, 8 in Österreich, 11 in der Schweiz), Koordinaten aus GeoNames.
- `beginn_mesz, maximum_mesz, ende_mesz`: Beginn, Maximum und Ende der partiellen Finsternis am 2. August 2027 in MESZ, auf die Minute abgeschnitten (nicht gerundet).
- `beginn_utc, maximum_utc, ende_utc`: Dieselben Zeitpunkte in UTC auf die Sekunde.
- `bedeckung_prozent`: Anteil der Sonnenfläche, den der Mond im Maximum bedeckt.
- `sonnenhoehe_maximum_grad`: Höhe der Sonne über dem Horizont im Maximum in Grad.

### merkur-ruecklaeufig-2020-2030.csv und mars-ruecklaeufig-2020-2030.csv
- `planet`: Merkur bzw. Mars.
- `ruecklaeufig_ab_utc, direkt_ab_utc`: Zeitpunkt der beiden Stationen in UTC: ab hier nimmt die geozentrische ekliptikale Länge ab bzw. wieder zu.
- `station_r_grad, station_d_grad, station_r_zeichen, station_d_zeichen`: Ekliptikale Länge (0 bis 360 Grad, tropisch) an den Stationen und das zugehörige Tierkreiszeichen.
- `vorschatten_ab_utc, nachschatten_bis_utc`: Schattenphasen, eine astrologische Konvention: Vorschatten ab dem Zeitpunkt, an dem der Planet erstmals die Länge der späteren Direktstation erreicht; Nachschatten bis zur Rückkehr auf die Länge der Rückläufigkeitsstation.
- `*_deutsche_zeit`: Dieselben vier Zeitpunkte in deutscher Zeit mit Angabe MEZ oder MESZ.

### validierung-3000.csv
- `id`: Testfall c000 bis c2999.
- `datum, uhrzeit`: Zufällig gezogenes Geburtsdatum 1930 bis 2020 und Ortszeit; leere Uhrzeit (724 Fälle) heißt ohne Geburtszeit, gerechnet mit 12 Uhr Ortszeit, ohne Aszendent und Himmelsmitte.
- `ort, land, breite, laenge, zeitzone, utc_versatz`: Testort, Ländercode, Koordinaten (von Hand eingetragen), IANA-Zeitzone und verwendeter Versatz zu UTC.
- `punkt`: sun, moon, mercury bis pluto, meanNode, trueNode, meanLilith, asc, mc.
- `position_sternzeichenrechner_grad`: Ekliptikale Länge nach der Rechnung von Sternzeichenrechner.de (Astronomy Engine 2.1.19), Grad.
- `position_swiss_ephemeris_grad`: Ekliptikale Länge nach Swiss Ephemeris 2.10.03 mit Ephemeridendateien, Grad.
- `abweichung_bogensekunden`: position_sternzeichenrechner_grad minus position_swiss_ephemeris_grad, in Bogensekunden.

43.488 Zeilen: 13 Punkte für jeden der 3.000 Testfälle, dazu die Himmelsmitte für 2.276 und den Aszendenten für 2.212 Testfälle mit Geburtszeit (ohne die 64 Testfälle an drei Orten nördlich von etwa 66,6 Grad Breite: Longyearbyen 31, Murmansk 17, Tromsø 16). Die Werte der Swiss Ephemeris wurden lokal mit pyswisseph zum Vergleich berechnet. Auf der Website läuft die Swiss Ephemeris nicht. Erläuterung: [Validierung der Berechnungen](https://sternzeichenrechner.de/daten/validierung).

## Quellen und Lizenz

Eigene Berechnungen von Sternzeichenrechner.de stehen unter [Creative Commons Namensnennung 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.de). Kopieren, Verändern und gewerbliche Nutzung sind erlaubt, wenn Sternzeichenrechner.de als Urheber genannt, die Lizenz mit Link angegeben und auf Änderungen hingewiesen wird. Wo Koordinaten aus GeoNames enthalten sind, gehört GeoNames (geonames.org, CC BY 4.0) in die Quellenangabe.

Tageszahlen der Lebendgeborenen, das heißt die Spalte lebendgeborene in vollmond-geburten.csv und sternzeichen-verteilung-deutschland-tage.csv, die Spalten geburten_min und geburten_max in geburtstage-deutschland.csv sowie die daraus gebildeten Werte, soweit sie die Tageszahlen wiedergeben: © Statistisches Bundesamt (Destatis), 2026. Diese Werte stehen nicht unter CC BY 4.0. Statistischer Bericht „Geburten“ 2025, Tabelle 12612-20 „Lebendgeborene nach Tagen, 2014 - 2025“. Vervielfältigung und Verbreitung, auch auszugsweise, mit Quellenangabe gestattet. Quelle: [Statistischer Bericht „Geburten“ 2025](https://www.destatis.de/DE/Themen/Gesellschaft-Umwelt/Bevoelkerung/Geburten/Publikationen/Downloads-Geburten/statistischer-bericht-geburten-5126104257005.html), archiviert am 3. Dezember 2026: [Seite](https://web.archive.org/web/20261203105342/https://www.destatis.de/DE/Themen/Gesellschaft-Umwelt/Bevoelkerung/Geburten/Publikationen/Downloads-Geburten/statistischer-bericht-geburten-5126104257005.html), [Arbeitsmappe](https://web.archive.org/web/20261203105358/https://www.destatis.de/DE/Themen/Gesellschaft-Umwelt/Bevoelkerung/Geburten/Publikationen/Downloads-Geburten/statistischer-bericht-geburten-5126104257005.xlsx?__blob=publicationFile&v=3).

Vorschlag für die Quellenangabe: „Statistisches Bundesamt (Destatis), Statistischer Bericht Geburten 2025, Tabelle 12612-20; Berechnungen: Sternzeichenrechner.de (CC BY 4.0)“

## Weitere Fundorte

Die vier Geburten-Dateien liegen byte-gleich auch auf Zenodo mit der DOI [10.5281/zenodo.24781070](https://doi.org/10.5281/zenodo.24781070) und auf [Kaggle](https://www.kaggle.com/datasets/sternzeichenrechner/daily-births-in-germany-2014-2025-destatis). Die DOI gilt nur für diese vier Dateien, nicht für die astronomischen Tabellen und die Validierung.

## Prüfsummen (SHA-256)

```
5808afc444561d6c698e85e56107d661c5bc77c4aacddd3f0d86f52654f6604d  vollmond-geburten.csv
8f61b34c7b95ede177579eca6eed27a851b333f95e55d45c31e86a7f4d1b2dbe  sternzeichen-verteilung-deutschland.csv
1c1beea5ea2e984b8aa078fc50306807771beb88c17ef1426528318290f898aa  sternzeichen-verteilung-deutschland-tage.csv
ab46e76be54fcd4b5396edce5d4ce99830d0f3319018bb2b26d668f017a6aa37  geburtstage-deutschland.csv
05f468e2a4a0b5c7e167457eb069a505a87fe7b0779ab0935711349bc2505172  aszendent-dauer.csv
1bc9c0e31f245a20645d065b062d339c3a8b30c8abe25c09e0c06f3c528a2d60  sonnenfinsternis-2027.csv
1055fbf68a9e1b02f8c91f9ffec3c1921541a7eb735e8e1e8d67b00b6a11fefe  merkur-ruecklaeufig-2020-2030.csv
0c5c1faa1c31a2ded7b378c3f71dba10d04380104be4cde42a5e4fb464a38852  mars-ruecklaeufig-2020-2030.csv
5d6cb748b7e62ca010e892d4e2e07fe7bdd2da154efdfc69b0c1fea416c9826a  validierung-3000.csv
```

## English

CSV tables from [sternzeichenrechner.de/daten](https://sternzeichenrechner.de/daten). The main dataset lists daily live births in Germany from January 1, 2014, to December 31, 2025 (4,383 days, 8,926,946 births), unchanged from Destatis table 12612-20, with moon phase, nationwide public holidays plus Christmas Eve and New Year's Eve, an expected value per day and the share of each day under each sun sign, used as a calendar convention. On the 146 full-moon days that were not holidays, the mean ratio of actual to expected births was 0.3% higher than on the other 4,090 analyzed days (95% confidence interval minus 0.3% to plus 0.9%), which is not statistically significant. The repository also holds astronomical tables (rising times of the zodiac signs in 23 cities, the partial solar eclipse of August 2, 2027, in 60 cities, Mercury and Mars stations 2020 to 2030) and a comparison of 3,000 test cases against the Swiss Ephemeris. Column names are German. Daily birth counts © Statistisches Bundesamt (Destatis), 2026, reproduction and distribution permitted with source attribution; this covers the column lebendgeborene, the columns geburten_min and geburten_max in geburtstage-deutschland.csv, and any derived value insofar as it reproduces a daily count. Everything else: CC BY 4.0, Sternzeichenrechner.de (credit Sternzeichenrechner.de, link the license https://creativecommons.org/licenses/by/4.0/ and indicate changes). The four birth files are also on Zenodo (DOI [10.5281/zenodo.24781070](https://doi.org/10.5281/zenodo.24781070)) and [Kaggle](https://www.kaggle.com/datasets/sternzeichenrechner/daily-births-in-germany-2014-2025-destatis).

Kontakt: support@sternzeichenrechner.de
