# Bill of Materials

Stand: Konzeptphase, Bestellliste fuer den ersten Aufbau (v1). Preise sind
**Schaetzungen** in EUR (Einzelhandel, ohne Versand), Toleranz ca. +/- 25 %.

Gliederung nach den beiden Hauptmodulen (ADR-0004). Alles, was am Brain haengt
(Sensorbox, Waage, NFC, Versorgung, Buskabel), zaehlt zum Brain-Modul.

Annahme: Ein 3D-Drucker und Grundwerkzeug (Loetstation, Bohrmaschine) sind vorhanden.

## Modul Display

Entscheidung: Seeed reTerminal E1001 statt TRMNL-DIY-Kit. Gehaeuse, drei Tasten,
ESP32-S3 (8 MB PSRAM) und 2000-mAh-Akku sind integriert; das spart Konstruktion.

UART zum Brain ueber den 8-poligen Erweiterungsstecker J2 (laut Seeed-Wiki):

| J2-Pin | Signal |
|---|---|
| 1 | 3V3 (geschaltet, fuer externe Geraete) |
| 2 | GND |
| 3 | GPIO46 (Strapping-Pin) |
| 4 | GPIO2 |
| 5 | GPIO17, UART1 TX -> Brain RX |
| 6 | GPIO18, UART1 RX <- Brain TX |
| 7 | GPIO20, I2C SCL (intern belegt: SHT40, RTC) |
| 8 | GPIO19, I2C SDA |

Vor dem Loeten gegen den Schaltplan pruefen (Pinzaehlung, Steckertyp und Raster).
Betriebstemperatur laut Hersteller 0-40 °C, keine IP-Angabe: Wetterschutz noetig.

| Pos | Komponente | Vorschlag / Spezifikation | Menge | Stueck ca. | Summe ca. | Status |
|---|---|---|---|---|---|---|
| D1 | Display-Knoten | Seeed reTerminal E1001 (7,5" E-Paper s/w 800x480, ESP32-S3, 3 Tasten, Akku) | 1 | 75 | 75 | gesetzt |
| D2 | Wetterschutz | Haube/Rahmen aus 3D-Druck PETG mit Polycarbonat-Scheibe, Abtropfkante | 1 | 12 | 12 | zu konstruieren |
| D3 | USB-C-Kabel | gewinkelt, ca. 1 m, Powerbank -> E1001 | 1 | 8 | 8 | zu beschaffen |
| D4 | UART-Anschluss | Kabel mit Buchse passend zu J2 auf GX12 4-polig (TX, RX, GND, Reserve), Paar | 1 | 6 | 6 | Steckertyp J2 pruefen |
| D5 | Halterung | Befestigung am Bollerwagen/Zapfturm, Edelstahlschrauben, Rohrschellen | 1 | 12 | 12 | offen |
| | **Summe Display** | | | | **ca. 113** | |

## Modul Brain

### Steuerung

| Pos | Komponente | Vorschlag / Spezifikation | Menge | Stueck ca. | Summe ca. | Status |
|---|---|---|---|---|---|---|
| B1 | Brain-Board | ESP32-S3-DevKitC-1U-N8R8 (U.FL fuer externe Antenne), 1x Reserve | 2 | 15 | 30 | Modell offen, Vorschlag |
| B2 | WLAN-Antenne | 2,4 GHz, SMA, mit U.FL-auf-SMA-Pigtail | 1 | 8 | 8 | Vorschlag |
| B3 | Gehaeuse Brain | ABS IP65, ca. 150 x 110 x 70 mm | 1 | 12 | 12 | zu beschaffen |
| B4 | Traegerplatine | Lochraster, Stiftleisten, Schraubklemmen | 1 | 8 | 8 | - |

### Sensorbox

| Pos | Komponente | Vorschlag / Spezifikation | Menge | Stueck ca. | Summe ca. | Status |
|---|---|---|---|---|---|---|
| B5 | Waege-ADC | NAU7802-Breakout (SparkFun Qwiic Scale oder Adafruit 4538) | 3 | 12 | 36 | gesetzt |
| B6 | I2C-Multiplexer | TCA9548A-Breakout (alternativ PCA9546A) | 1 | 7 | 7 | gesetzt |
| B7 | Gehaeuse Sensorbox | ABS IP65, ca. 100 x 70 x 50 mm | 1 | 8 | 8 | zu beschaffen |
| B8 | Kabelverschraubungen | M12, 3x Zelle + 1x Bus + 1x Reserve | 5 | 1 | 5 | - |
| B9 | Druckausgleichselement | M12, gegen Kondensat | 1 | 4 | 4 | - |

### Waagenmechanik

| Pos | Komponente | Vorschlag / Spezifikation | Menge | Stueck ca. | Summe ca. | Status |
|---|---|---|---|---|---|---|
| B10 | Waegezelle | Edelstahl-Doppelbolzen, Zug/Druck, 30 kg; Datenblatt mit sicherer Ueberlast und Bruchlast verlangen | 3 | 30 | 90 | gesetzt |
| B11 | Druckstueck | Kugelscheibe + Kegelpfanne (DIN 6319), Edelstahl, passend zum Zellengewinde | 3 Satz | 4 | 12 | zu konstruieren |
| B12 | Fuehrungsbolzen | Edelstahl-Rundstab/Passschraube, z. B. Ø 10 mm | 3 | 4 | 12 | zu konstruieren |
| B13 | Gleitlager | Polymer-Flanschbuchse (z. B. igus iglidur) fuer Ø 10 mm, mit radialem Spiel | 3 | 3 | 9 | zu konstruieren |
| B14 | Grundplatte | Alu 5 mm oder Siebdruckplatte 18 mm, zugeschnitten | 1 | 25 | 25 | offen |
| B15 | Filament | PETG 1 kg (Sockel, Halter, Display-Wetterschutz) | 1 | 22 | 22 | - |
| B16 | Metalleinleger | Edelstahl-Auflageplatten, Gewindeeinsaetze M5/M6 | 1 Set | 12 | 12 | - |
| B17 | Verbindungselemente | Schrauben, Muttern, Scheiben Edelstahl, Sortiment | 1 | 12 | 12 | - |

### NFC

| Pos | Komponente | Vorschlag / Spezifikation | Menge | Stueck ca. | Summe ca. | Status |
|---|---|---|---|---|---|---|
| B18 | NFC-Leser | PN532-Modul V3, I2C-Modus | 1 | 10 | 10 | gesetzt |
| B19 | NFC-Tags | NTAG215 Schluesselanhaenger, je Teilnehmer + Reserve; personalisiert ca. 2 EUR/Stk | 20 | 1 | 20 | Menge nach Abstimmung |

### Versorgung und Verkabelung

| Pos | Komponente | Vorschlag / Spezifikation | Menge | Stueck ca. | Summe ca. | Status |
|---|---|---|---|---|---|---|
| B20 | Powerbank | >= 20.000 mAh, USB-C PD, 2 Ausgaenge, Always-On/Low-Current-Modus (vor Kauf pruefen, ADR-0008) | 1 | 40 | 40 | zu beschaffen |
| B21 | Buskabel | LiYCY 4 x 0,25 mm², geschirmt (I2C Sensorbox, I2C NFC, UART Display) | 10 m | 1,2 | 12 | - |
| B22 | Steckverbinder | GX12 4-polig, Paar (Sensorbox, NFC, UART Brain-Seite) | 3 Paar | 4 | 12 | Vorschlag |
| B23 | USB-C-Kabel | kurz, Powerbank -> Brain | 1 | 6 | 6 | - |
| B24 | Qwiic-/JST-SH-Kabel | Set, Verdrahtung in der Sensorbox | 1 | 8 | 8 | - |
| B25 | Kleinmaterial | Schrumpfschlauch, Aderendhuelsen, Kabelbinder, Klett | 1 | 10 | 10 | - |

| Untergruppe | Summe ca. |
|---|---|
| Steuerung | 58 |
| Sensorbox | 60 |
| Waagenmechanik | 194 |
| NFC | 30 |
| Versorgung und Verkabelung | 88 |
| **Summe Brain** | **ca. 430** |

## Gesamt

| Modul | Summe ca. |
|---|---|
| Display | 113 |
| Brain | 430 |
| **Gesamt** | **ca. 550 (realistisch 450-650 inkl. Versand)** |

## Optional, nicht in der Summe

| Komponente | Vorschlag | ca. EUR | Zweck |
|---|---|---|---|
| IMU | BNO085 oder guenstiger MPU6050 an I2C 1 | 5-25 | Neigung/Erschuetterung, spaeter |
| GNSS | u-blox NEO-M9N an UART | 25 | Position, spaeter |
| Referenzgewicht | 10 kg Kalibriergewicht (alternativ abgewogener Wasserkanister) | 0-35 | Kalibrierung nahe Betriebslast |
| Ueberlastanschlaege | Gewindestifte + Kontermuttern je Zelle | 5 | nur falls Datenblatt < 150 % sichere Ueberlast |

## Bestellpakete (Vorschlag)

| Paket | Positionen | Bezug, z. B. |
|---|---|---|
| Display | D1 | Seeed Studio |
| Elektronik | B1, B2, B5, B6, B18, B24 | Berrybase, Eckstein, Reichelt, Mouser |
| Waegezellen | B10 | Haendler mit Datenblatt (Amazon/AliExpress nur mit Datenblatt) |
| Gleitlager | B13 | igus Shop |
| Gehaeuse, Kabel, Steckverbinder | D4, B3, B7-B9, B21, B22 | Reichelt, Conrad, Amazon |
| Mechanik, Kleinmaterial | B11, B12, B14, B16, B17 | Baumarkt, Schrauben-Shop |
| NFC-Tags | B19 | nach Teilnehmerzahl |

Reihenfolge: zuerst Elektronik und Waegezellen fuer den Bench-Test (ADR-0012,
`hardware/validation/`), Mechanik erst nach Datenblatt der Zellen final bestellen.

Fuer jedes Teil Datenblatt, Bezugsquelle, Revision, Betriebsspannung ergaenzen.
Waegezellen: sichere Ueberlast und Bruchlast aus Datenblatt uebernehmen.
