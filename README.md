# GoDigital Scan and Print

Mit dieser App scannst und druckst du direkt vom Windows-PC aus. Du brauchst keine Herstellersoftware, kein Konto und kein Internet. Die App läuft ohne Cloud und ohne KI.

![Die App im Modus Dokument](docs/app.png)

## Was du brauchst

- Einen Windows-10- oder Windows-11-PC.
- Einen Drucker im WLAN oder per Netzwerkkabel, der AirPrint kann (und zum Scannen AirScan bzw. eSCL). Das können die meisten neueren Geräte von HP, Canon, Epson und Brother. Entwickelt und geprüft ist die App mit dem HP OfficeJet Pro 8120e.
- PC und Drucker müssen im selben Netz sein, also am selben Router hängen.

## Installieren

1. Unter [Releases](../../releases/latest) die Datei `GoDigital-Scan-and-Print-Setup-….exe` herunterladen.
2. Die Datei doppelt anklicken. Windows zeigt eventuell „Der Computer wurde durch Windows geschützt“. Das kommt, weil die App neu und nicht signiert ist. Auf „Weitere Informationen“ und dann „Trotzdem ausführen“ klicken.
3. Den Schritten folgen. Administratorrechte sind nicht nötig.

Danach findest du die App im Startmenü und, wenn du das Häkchen gesetzt hast, auf dem Desktop.

## Erster Start

Die App sucht den Drucker beim Start selbst. Unten links zeigt eine kleine Ampel den Zustand:

- Grün: verbunden und bereit.
- Gelb: die App sucht gerade, oder der Drucker meldet einen Hinweis (z. B. wenig Tinte).
- Rot: kein Drucker erreichbar oder eine Störung am Gerät.

Darunter steht die IP-Adresse des Druckers. Ist kein Drucker verbunden, steht dort die Adresse deines PCs. Die ersten drei Zahlengruppen von PC und Drucker sollten gleich sein (z. B. 192.168.1.…), sonst sind beide in verschiedenen Netzen.

## Scannen

1. Blatt aufs Glas legen oder Blätter in den Einzug stecken.
2. Modus wählen:
   - „Allgemein“ für Fotos und alles andere. Die Datei heißt nach Datum und Uhrzeit.
   - „Dokument“ für Briefe, Rechnungen und Bescheide. Ist die Texterkennung eingeschaltet, liest die App Datum, Absender und Art des Schreibens und schlägt einen Dateinamen vor, z. B. `2026-12-03_Stadtwerke_Rechnung.pdf`. Mit Enter übernehmen oder vorher ändern.
3. Auf „Scannen“ klicken. Liegen Blätter im Einzug, nimmt die App den Einzug, sonst das Glas. Vom Glas kannst du mehrere Seiten nacheinander in eine PDF scannen.

Die Scans landen in `Dokumente\GoDigital Scans`. Den Ordner kannst du unter „Einstellungen“ ändern.

## Drucken

1. Links auf „Drucken“ gehen und „Datei wählen“ anklicken. Du kannst eine Datei auch auf das Desktop-Symbol der App ziehen.
2. Kopien, Farbe und ein- oder beidseitig einstellen, dann „Drucken“.

Druckbar sind PDF und Bilder. Word- oder Excel-Dateien vorher als PDF speichern.

## Wenn die Ampel rot bleibt

- Ist der Drucker eingeschaltet und im WLAN? Am Drucker-Display unter „Netzwerk“ oder „WLAN“ nachsehen.
- Ist ein VPN eingeschaltet? Viele VPN-Programme sperren den Zugriff aufs Heimnetz. VPN kurz ausschalten oder dort „Zugriff aufs lokale Netz erlauben“ aktivieren.
- Auf den runden Pfeil neben dem Druckernamen klicken, dann sucht die App neu.
- Unter „Einstellungen“ auf „Drucker suchen“ klicken und das Gerät aus der Liste wählen.
- Oder die IP-Adresse des Druckers von Hand eintragen. Sie steht im Druckermenü unter „Netzwerk“. Am besten im Router für den Drucker eine feste IP-Adresse vergeben.

Die App versucht es ohne Verbindung jede Minute von selbst erneut.

## Entfernen

Windows-Einstellungen, „Apps“, „GoDigital Scan and Print“, „Deinstallieren“. Deine Scans bleiben dabei erhalten.
