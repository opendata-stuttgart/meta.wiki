Language: [EN](EN-Home)

| | nächste Seite |
|---|---|
||[Bezugsquellen Einzelteile](/opendata-stuttgart/meta/wiki/Bezugsquellen-Einzelteile)|

# ZIEL

Das Ziel ist es einen massentauglichen Feinstaubsensor zu bauen.
Dieser soll via WLAN seine Messwerte zu einem zentralen Server schicken, um eine bessere Datenabdeckung der Feinstaubbelastung unserer Umgebung zu erhalten.  
Homepage: https://sensor.community/ (formerly: http://luftdaten.info/)
  
# INHALT  

* [Bezugsquellen Einzelteile](/opendata-stuttgart/meta/wiki/Bezugsquellen-Einzelteile)  
* [Firmware einspielen](/opendata-stuttgart/meta/wiki/Firmware-einspielen)
* [Zusammenbau der Komponenten (Schaltung)](/opendata-stuttgart/meta/wiki/Zusammenbau-der-Komponenten-(Schaltung))  
* [Zusammenbau der Komponenten (Montage Einzelteile)](/opendata-stuttgart/meta/wiki/Zusammenbau-der-Komponenten-(Montage-Einzelteile))
* [Sensor-Konfiguration](/opendata-stuttgart/meta/wiki/Konfiguration-der-Sensoren)
* [Eintrag in der Datenbank](/opendata-stuttgart/meta/wiki/Eintrag-in-unsere-Datenbank)
* [Links (Grafiken, Sensor-Infos)](/opendata-stuttgart/meta/wiki/Links-(Grafiken,-Sensor-Infos))
* [APIs](/opendata-stuttgart/meta/wiki/APIs)
* [NodeMCU Pinouts v2, v3](/opendata-stuttgart/meta/wiki/Pinouts-NodeMCU-v2,-v3)
* [Datenblätter, Spezifikationen](/opendata-stuttgart/meta/wiki/Datenbl%C3%A4tter-Spezifikationen)
* [Studien](/opendata-stuttgart/meta/wiki/Studien)
* [ähnliche Projekte](/opendata-stuttgart/meta/wiki/%C3%A4hnliche-Projekte)
* [Korrektur Luftfeuchte](/opendata-stuttgart/meta/wiki/Luftfeuchte-Korrektur)

# Status

->  https://github.com/opendata-stuttgart/meta/issues

# Übersetzungen

* der aktuelle Stand der Übersetzungen ist hier zu finden: [Translations](Translations)

# Für einen Sensor empfohlene Bauteile

* Entwicklerboard: NodeMCU ESP8266, (WLAN, Prozessor)  
* Sensor: SDS011 Feinstaub messen, (vorherigess Modell PPD42NS)
* Verbindungskäbelchen: 8x Dupont Kabelbrücken, 20cm, Buchse/Buchse  
* Stromversorgung: Steckernetzteil mit USB 2.0 Buchse, 5V, 1A (Minimum)
* USB-Kabel: USB 2.0-Stecker auf Micro-USB Stecker z.B: flach 3m, (7m Maximum)
  * (Alternativ USB/Handy-Netzteil mit MicroUSB-Anschluss oder Akku)
* Spannungsregelung (3.3V & 5V)
* Wetterschutz: Gehäuse aus zwei Marley Silent HT Rohr-Bogen (DN 75 87°)
* Schutz vor Tierchen: Luftdurchlässiges Netz/Gitter, das die Rohrbogen abschließt
* Plastikschlauch, z.B. aus PVC, ca. 20cm, Innen-Durchmesser mindestens 6mm, möglichst nicht transparent
* Hilfreich: Kabelbinder 2-3 Stück (Länge und Breite?), Gaffatape, Heißklebepistole.

[Weitere Informationen zu Bauteilen und Bezugsquellen](https://github.com/opendata-stuttgart/meta/wiki/Bezugsquellen-Einzelteile)

## wichtige Bauteile

* Sensor: DHT22, Temperatur und Luftfeuchtigkeit messen (alternativ SHT xx)
* Sensor: BME280, Luftdruck, Temperatur, Feuchtigkeit messen --> wird bevorzugt

Zum programmieren:
*  FTDI USB-RS232-Schnittstelle (3.3V/5V Quelle aus USB + Serial)

