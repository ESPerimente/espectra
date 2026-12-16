<p align="center">
  <img src="docs/media/ESPectra-logo-wide.png" alt="ESPectra" width="720">
</p>

<p align="center">
  <b>Das TV-Bild live auf deinen WLED-Streifen.</b><br>
  Für Fire TV Stick, Android TV und Android-Handys. Ein Projekt von <b>ESPerimente</b>.
</p>

<p align="center">
  <a href="../../releases/latest"><b>⬇ Neueste Version herunterladen</b></a> ·
  <a href="https://buymeacoffee.com/esperimente">☕ Spendier mir einen Kaffee</a>
</p>

---

<p align="center">
  <a href="docs/media/ESPectra-1.4-TikTok-Demo.mp4"><img src="docs/media/ESPectra-1.4-TikTok-Cover.jpg" alt="Demo-Video ansehen" width="300"></a><br>
  <sub>Antippen für das Demo-Video</sub>
</p>

## Was ESPectra kann

- **Live-Ambilight:** ESPectra nimmt das laufende Bild auf und färbt jede LED passend zum Bildrand ein.
- **Beliebig viele Streifen:** Rahmen hinter dem TV, Lightbars links und rechts, Regal über dem TV, Lowboard, hinter dem Sofa oder an der Decke. Jede Position nimmt ihre Farbe aus dem passenden Bildbereich.
- **Live-Raumansicht:** deine TV-Wand vom Sofa aus gesehen, jeder Streifen an seinem Platz und in seinen Live-Farben.
- **Jeder Streifen einzeln:** an/aus, Testmuster und Bearbeiten direkt in der Liste.
- **Einrichtungsassistent:** findet WLED im Netzwerk und ermittelt LED 1 und die Laufrichtung per Lichttest.
- **Mehr als Ambilight:** feste Farbe, Effekte (Kamin, Regenbogen, Polarlicht …), die eigenen WLED-Effekte und ein Musikmodus.
- **Zeitplan:** mit dem TV an und aus, nachts aus, abends gedimmt.
- **Feinschliff:** schwarze Balken (Kinoformat), Glättung, Sättigung, Weißabgleich, Gamma, Verzögerungsausgleich, Helligkeit je Wand.
- **Handy-Fernbedienung & Home Assistant** (optional) und **Sichern per QR-Code**.
- **Für die Fernbedienung gebaut**, läuft auch auf dem Fire TV Stick der 2. Generation.

## Installation

**Fire TV Stick**
1. *Einstellungen → Mein Fire TV → Entwickleroptionen → Apps unbekannter Herkunft* für die App **Downloader** erlauben.
2. In Downloader den Link zur APK aus den [Releases](../../releases/latest) eingeben und installieren.

**Android**
Die APK aus den [Releases](../../releases/latest) herunterladen und öffnen.

## Einrichtung

1. In WLED unter *Config → Sync Interfaces* „Receive UDP realtime“ aktivieren (Port 21324, Standard).
2. ESPectra startet beim ersten Mal den **Einrichtungsassistenten**: WLED suchen, Position wählen, LED-Anzahl prüfen, dann LED 1 und die Laufrichtung per Lichttest bestimmen.
3. Weitere Streifen über **+ Streifen hinzufügen**. In der Liste hat jeder Streifen seinen eigenen Schalter, **Test** und **✎ Bearbeiten**.
4. Die Ambilight-Kachel einschalten und die Frage zur Bildschirmaufnahme mit „Jetzt starten“ bestätigen.

## Gut zu wissen

- **Kopiergeschützte Videos** (Netflix, Prime Video, Disney+ …) gibt Android bei der Bildschirmaufnahme schwarz aus. Das gilt für jede App dieser Art. YouTube, Kodi, Live-TV, Spiele und Menüs funktionieren.
- Die Bildschirmaufnahme muss nach jedem Neustart des Geräts einmal bestätigt werden. Das gibt Android so vor.
- Nach dem Ausschalten bleiben die WLED-Lampen aus.
- Neue Versionen meldet ESPectra selbst, mit QR-Code zur Release-Seite. Installiert wird immer von dir.
- Voraussetzung: Android 5.1 oder neuer, WLED 0.11 oder neuer im selben Netzwerk.

## Unterstützen

ESPectra ist kostenlos. Wenn dir die App gefällt, freue ich mich über einen Kaffee:

<a href="https://buymeacoffee.com/esperimente"><img src="docs/media/ESPectra-donate-qr.png" alt="QR-Code Buy Me a Coffee" width="160"></a>

## Lizenz

© 2026 ESPerimente. Alle Rechte vorbehalten. Kostenlose Nutzung und Weitergabe der unveränderten APK sind erlaubt. Ändern, Zurückentwickeln und Verkauf sind nicht erlaubt. Details stehen in der [LICENSE](LICENSE). Enthaltene Fremdsoftware: [THIRD-PARTY-NOTICES](THIRD-PARTY-NOTICES.md).

WLED, Fire TV und Android sind Marken ihrer jeweiligen Inhaber. ESPectra steht mit ihnen in keiner Verbindung.
