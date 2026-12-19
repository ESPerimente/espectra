# Changelog

## 2.1.0
- Neues Design: eigene Schriften (Inter, JetBrains Mono), eigene Vektor-Icons statt Emoji, Neon-Fokus statt weißer Rahmen, ruhigere Flächen.
- Lichtsaum am Bildschirmrand in den echten LED-Farben; Licht läuft beim Ein- und Ausschalten einmal um den TV (App und Streifen).
- Raumansicht mit Wandlicht, Bodenreflexion, Vignette und Livebild auf dem TV.
- Einstellungen mit Seitenleiste im Fire-TV-Stil.
- Untertitel- und Senderlogo-Filter.
- Adaptive Glättung: Schnitte sofort, ruhige Bilder weich.
- Kalibrierung mit Testbild (TV und Streifen zeigen dieselbe Farbe).
- Warm am Abend: Farbtemperatur sinkt automatisch nach Uhrzeit.
- Lichtsignale für Home Assistant und Handy (/api/signal), auch wenn ESPectra aus ist.
- Verbindungs-Check je Streifen (Antwortzeit, Verluste, WLAN, WLED-Version, LED-Anzahl) und Live-Bildraten.
- Ruhemodus: bei schwarzem oder stehendem Bild sanftes Farbspiel statt dunkler LEDs.
- Einstellbare Erfassungsqualität (Normal/Hoch/Sehr hoch) und gemessene Höchst-Bildrate des Geräts.

## 2.0.0
- Live-Raumansicht der TV-Wand mit Live-Farben (ersetzt Raumplan und TV-Kachel).
- Streifen-Liste mit eigenem Schalter, Test und Bearbeiten je Streifen.
- Einrichtungsassistent mit WLED-Suche und Lichttest für LED 1 und Laufrichtung.
- Neue Vorschau im Streifen-Editor (Nahansicht TV, LED 1, Richtung, Lauflicht).
- Lichtquellen: Bild, feste Farbe, Effekte, WLED-eigene Effekte je Streifen.
- Musikmodus (Geräteton), Zeitplan (TV, Nacht, Abenddimmung, Autostart).
- Feinjustierung: Weißabgleich, Gamma, Verzögerung, Helligkeit je Wand.
- Handy-Fernbedienung / Home-Assistant-Schnittstelle (optional), Sichern & Übertragen per QR.
- Glas-Hintergrund, animierter Start, Akzentfarben; Update-Hinweis mit QR-Code.
- Fix: WLED-Lampen bleiben nach dem Ausschalten aus.

## 1.4.0
- Neue Startseite: große Ambilight-Kachel mit Helligkeitsregler, Kacheln je Streifen mit Live-Farbverlauf, Schalter und Menü (Test, Entfernen).
- Weichere Formen in der ganzen App.

## 1.3.0
- Knopf „Spendier mir einen Kaffee“ mit QR-Code für Geräte ohne Browser.

## 1.2.0
- Neuer Name ESPectra, eigenes Logo, App-Icon und Fire-TV-Banner.

## 1.1.x
- Position im Raum je Streifen: hinter dem TV, links/rechts neben dem TV, über/unter dem TV, hinter dem Sofa links/rechts/mittig, Raum/Decke.
- Raumansicht von oben mit Live-Farben; TV-Vorschau mit LED 1, Laufrichtung und Testmuster.
- Neues Design für die Fernbedienung; Streifen lassen sich entfernen.
- Fix: Absturz im Hochformat auf Handys.

## 1.0.0
- Erste Version: Bildschirmaufnahme, mehrere WLED-Streifen per UDP (DNRGB), Erkennung schwarzer Balken, Glättung, WLED-Suche im Netzwerk.
