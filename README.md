# NEO – Downloads

Dieses Repository dient nur als Download-Quelle für **NEO**, den experimentellen Windows-Agenten von [LuTekOps](https://lutekops.ch/neo/).
Der Quellcode liegt nicht hier.

**Download:** [Neueste Version](https://github.com/LuTekOps/neo-releases/releases/latest)

## ⚠️ Haftungsausschluss (Beta)

NEO ist ein **experimentelles Produkt**. Download, Installation und Nutzung erfolgen **ausschliesslich auf eigene Gefahr**.
Jede Haftung für Schäden an Hard- und Software, Datenverlust oder Folgeschäden wird abgelehnt.

Lizenz: [Freeware-Lizenz](LICENSE): kostenlos für private und interne Nutzung, keine Weitergabe und kein Verkauf, «AS IS», ohne Gewährleistung und Haftung.
Für NEO gibt es **keine** Zusage, dass er sicher, fehlerfrei oder getestet ist. Es ist eine Beta und Work in Progress.

## Datenfluss

NEO nutzt Google Gemini (eigener API-Key oder Google Antigravity), optional Edge-Stimmen (Microsoft), Telegram sowie deine Mail- und Kalenderdienste.
Daten gehen direkt an die Dienste, die du verbindest. Gedächtnis (RAG), Audit-Log und Einstellungen bleiben lokal.
LuTekOps erhält keine dieser Daten.

## Integrität prüfen

Die Exe ist derzeit **nicht code-signiert**; Windows SmartScreen kann deshalb warnen.
Prüfe vor dem Start den SHA-256-Hash (steht in den Release Notes):

```powershell
Get-FileHash .\Neo-Setup-<version>.exe -Algorithm SHA256
```
