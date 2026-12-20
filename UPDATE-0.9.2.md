# Blockwerk 0.9.2

## Verbessert

- Native Linux-/macOS-Apps ab 0.9.2 wählen im neuen Feed ihre nativen Pakete passend zur CPU. Quellinstallationen behalten den kompatiblen Quellpaket-Kanal. Ein Quellpaket wird nicht als natives Update angeboten.
- Unter Updates lässt sich mit „Offiziellen Updatekanal verwenden“ ein falsch eingestellter Kanal zurücksetzen. Eigene Welten, Profile und Einstellungen bleiben dabei erhalten.
- Ändert sich ein veröffentlichtes Paket trotz gleicher Versionsnummer, wird der vorherige Download aus der Installationsauswahl entfernt. Vor der Installation muss das neue Paket heruntergeladen und geprüft werden.
- Installation ist während einer laufenden Updateprüfung sowie bei nicht unterstützten Pakettypen gesperrt, auch wenn der Vorgang direkt aufgerufen wird.
- Der Feed-Ersteller prüft die Version und Plattform nativer Archive, bevor er sie in den Updatekanal übernimmt.

## Installation

Windows: vollständiges portables ZIP entpacken. Aus 0.9.1 ist auch der vorhandene Updater nutzbar, sobald 0.9.2 offiziell veröffentlicht ist.

Native Linux-/macOS-Pakete werden auf den passenden GitHub-Runnern gebaut und vor Veröffentlichung gestartet. Der Wechsel von der nativen Ausgabe 0.9.1 auf 0.9.2 erfolgt manuell über die Release-Seite. Native POSIX-Pakete werden weiterhin manuell installiert; Python und Qt sind darin enthalten. Quellpakete sind separat gekennzeichnet und benötigen Python.

## Prüfstand

Windows: 129 Unit-Tests ausgeführt, 128 erfolgreich, ein POSIX-Test übersprungen. Zu den neuen Regressionstests gehören native/Quellpaket-Auswahl, gespeicherte Kanalrücksetzung, Pakettypprüfung und das Verwerfen eines alten Downloads bei gleichem Versionsnamen.

Der lokale Teststand ist kein Nachweis neuer nativer Linux-/macOS-Builds. Diese werden erst nach tatsächlichem CI-Erfolg als geprüft gemeldet.

Die bestehende Microsoft-App-ID bleibt hinterlegt. Die Minecraft-API-Freigabe bleibt offen; erfolgreiche echte Minecraft-Anmeldung ist weiterhin nicht bestätigt. Keine Änderung am lokalen Modus. Vollständige Minecraft-Spiel- und Mod-Kombinationstests sind nicht Bestandteil dieser Updateprüfung.
