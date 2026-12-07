# NEO – Downloads

Dieses Repository dient nur als Download-Quelle für **NEO**, den experimentellen Windows-Agenten von [LuTekOps](https://lutekops.ch/neo/).
Der Quellcode liegt nicht hier.

**Download:** [Neueste Version](https://github.com/LuTekOps/neo-releases/releases/latest)

## ⚠️ Haftungsausschluss

NEO ist ein **experimentelles Produkt**. Download, Installation und Nutzung erfolgen **ausschliesslich auf eigene Gefahr**.
Jede Haftung für Schäden an Hard- und Software, Datenverlust oder Folgeschäden wird – soweit gesetzlich zulässig – abgelehnt.

## Datenfluss

NEO arbeitet mit **deinem eigenen** Google-Gemini-API-Key oder über Google Antigravity.
Deine Eingaben werden direkt an Google übermittelt und dort nach den Bedingungen von Google verarbeitet.
LuTekOps erhält keine dieser Daten.

## Integrität prüfen

Die Exe ist derzeit **nicht code-signiert**; Windows SmartScreen kann deshalb warnen.
Prüfe vor dem Start den SHA-256-Hash (steht in den Release Notes):

```powershell
Get-FileHash .\Neo-Setup-1.3.0.exe -Algorithm SHA256
```
