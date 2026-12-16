# syretaMultiUpdate

Ruft die Adressen aller Server mit einer Methode unsichtbar auf – z.B. Übersetzungen oder Anwendungsvariablen neu laden oder eine Komponente neu laden. Früher „MultiLoad“ in syretaBrowser.

## Was syretaMultiUpdate kann

- **Methode wählen** (aus der Serverliste), bei `reloadComponent` mit Suche nach der Komponente, oder einen eigenen Parameter
- **Zielgruppen anhaken** (Test, Live, APIs …) – die Liste zeigt sofort, welche Adressen aufgerufen werden
- **Starten**: bis zu sechs Aufrufe gleichzeitig, je Server Status und Dauer, oben die Zusammenfassung
- Doppelklick auf eine Zeile ruft nur diesen Server auf, laufende Aufrufe lassen sich abbrechen
- Adressen beim Partner gehen über die **VPN**, wenn sie in syretaBrowser oder syretaYog verbunden ist
- Die Auswahl bleibt gemerkt

## Voraussetzungen

- Windows 10/11 (x64), Zugriff auf die Serverliste des sqlRunner
- Für Adressen hinter der VPN: VPN-Miniserver, verbunden in syretaBrowser oder syretaYog
