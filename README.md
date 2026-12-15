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
- **Raumansicht:** Dein Wohnzimmer von oben, jeder Streifen an seinem Platz und in seinen Live-Farben.
- **TV-Vorschau beim Einrichten:** Sie zeigt, wo LED 1 sitzt und in welche Richtung der Streifen läuft, dazu ein Testmuster auf den echten LEDs.
- **Automatische Suche:** ESPectra findet WLED-Geräte im Netzwerk und liest ihre LED-Anzahl aus.
- **Feinschliff:** Erkennung schwarzer Balken (Kinoformat), Glättung, Helligkeit, Sättigung, Schwarzwert.
- **Für die Fernbedienung gebaut**, läuft auch auf dem Fire TV Stick der 2. Generation.

## Installation

**Fire TV Stick**
1. *Einstellungen → Mein Fire TV → Entwickleroptionen → Apps unbekannter Herkunft* für die App **Downloader** erlauben.
2. In Downloader den Link zur APK aus den [Releases](../../releases/latest) eingeben und installieren.

**Android**
Die APK aus den [Releases](../../releases/latest) herunterladen und öffnen.

## Einrichtung

1. In WLED unter *Config → Sync Interfaces* „Receive UDP realtime“ aktivieren (Port 21324, Standard).
2. In ESPectra **Streifen hinzufügen**, die Position im Raum wählen und **WLED suchen**.
3. Bei „Hinter dem TV“ die LEDs pro Seite eintragen und LED 1 sowie die Laufrichtung wählen, bis die Vorschau passt. **Test** zeigt oben rot, rechts grün, unten blau, links gelb und LED 1 weiß.
4. Die Ambilight-Kachel einschalten und die Frage zur Bildschirmaufnahme mit „Jetzt starten“ bestätigen.

## Gut zu wissen

- **Kopiergeschützte Videos** (Netflix, Prime Video, Disney+ …) gibt Android bei der Bildschirmaufnahme schwarz aus. Das gilt für jede App dieser Art. YouTube, Kodi, Live-TV, Spiele und Menüs funktionieren.
- Die Bildschirmaufnahme muss nach jedem Neustart des Geräts einmal bestätigt werden. Das gibt Android so vor.
- Voraussetzung: Android 5.1 oder neuer, WLED 0.11 oder neuer im selben Netzwerk.

## Unterstützen

ESPectra ist kostenlos. Wenn dir die App gefällt, freue ich mich über einen Kaffee:

<a href="https://buymeacoffee.com/esperimente"><img src="docs/media/ESPectra-donate-qr.png" alt="QR-Code Buy Me a Coffee" width="160"></a>

## Lizenz

© 2026 ESPerimente. Alle Rechte vorbehalten. Kostenlose Nutzung und Weitergabe der unveränderten APK sind erlaubt. Ändern, Zurückentwickeln und Verkauf sind nicht erlaubt. Details stehen in der [LICENSE](LICENSE).

WLED, Fire TV und Android sind Marken ihrer jeweiligen Inhaber. ESPectra steht mit ihnen in keiner Verbindung.
