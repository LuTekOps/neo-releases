# Code-Signing für NEO

Stand: Dezember 2026 · Rahmen: Einzelunternehmer in der Schweiz, Budget 0.

## Optionen

| Option | Kosten/Jahr | Für Luca (CH, Einzelperson, Closed Source)? |
|---|---|---|
| **Azure Artifact Signing** (früher Trusted Signing) | ~120 USD (9.99 USD/Monat) | ❌ Einzelpersonen nur in USA/Kanada. Organisationen aus der Schweiz sind zugelassen, brauchen aber eine eingetragene Firma. |
| **SignPath Foundation** | gratis | ❌ Nur für Open Source mit OSI-Lizenz und öffentlichem Repo. |
| **Certum Open Source Code Signing** | ~49 € netto + Hardware/SimplySign | ⚠️ Nur für Open Source. |
| **OV-Zertifikat** (Certum, SSL.com, Sectigo …) | ~100–400 CHF | ✅ möglich. Seit Juni 2023 liegt der Key zwingend auf einem HSM oder Token (oft Cloud-HSM). Die SmartScreen-Reputation baut sich erst mit der Zeit und mit Downloads auf. Seit 2026 gilt das Zertifikat höchstens 459 Tage. |
| **EV-Zertifikat** | ~300–600 CHF | ✅ möglich, bringt seit 2024 aber **keinen** sofortigen SmartScreen-Bonus mehr. |
| **Unsigniert + Hash** | 0 | ✅ der aktuelle Weg |

## Empfehlung (Budget 0)

1. **Vorerst unsigniert ausliefern.** Auf der Website und in jedem Release den SHA-256 angeben (ist erledigt).
2. **Datei kostenlos bei Microsoft einreichen:** https://www.microsoft.com/en-us/wdsi/filesubmission → Rolle «Software developer», Ziel «Incorrectly detected» bzw. SmartScreen. Das hilft gegen Fehlalarme von Defender. Eine sichere SmartScreen-Freigabe gibt es dafür aber nicht.
3. **Setup-Dateinamen pro Version stabil halten** und nicht ständig neu bauen. Reputation hängt am Datei-Hash. Ohne Signatur fängt jede neue Version bei null an.
4. **Später mit Budget:** Am meisten bringt ein günstiges **OV-Zertifikat mit Cloud-Signing** (z. B. Certum Standard Code Signing in der Cloud, SSL.com eSigner). Die Reputation hängt dann am Zertifikat und überlebt neue Versionen. Wird NEO Open Source, kommt SignPath (gratis) oder Certum Open Source infrage.

> Konten, Zahlungen, Identitätsprüfung, Zertifikate und Keys: das macht nur Luca. Keine Secrets ins Repo!

## Ablauf, sobald ein Zertifikat da ist

Mit dem Windows SDK (`signtool.exe`), Zertifikat im Store, auf Token oder Cloud-HSM per KSP/CSP:

```powershell
# 1) Signieren + RFC-3161-Timestamp (Timestamp => Signatur bleibt nach Ablauf des Zertifikats gültig)
signtool sign /fd SHA256 /tr http://timestamp.digicert.com /td SHA256 `
  /n "Luca Parise" /d "NEO" /du "https://lutekops.ch/neo/" .\Neo-Setup-1.3.0.exe

# 2) Prüfen
signtool verify /pa /v .\Neo-Setup-1.3.0.exe

# 3) Hash NACH dem Signieren berechnen (Signatur ändert den Hash!)
Get-FileHash .\Neo-Setup-1.3.0.exe -Algorithm SHA256
```

Inno Setup kann gleich beim Build signieren: Unter *Tools → Configure Sign Tools* `signtool=signtool sign /fd SHA256 /tr http://timestamp.digicert.com /td SHA256 /n $qLuca Parise$q $f` anlegen und im Script `SignTool=signtool` sowie `SignedUninstaller=yes` setzen. Die App-Exe selbst vorher ebenfalls signieren.

Der Timestamp-Server gehört zum jeweiligen CA (DigiCert, Sectigo `http://timestamp.sectigo.com`, Certum `http://time.certum.pl`).

## Release-Ablauf

1. Build → (signieren) → `Get-FileHash`
2. GitHub → `LuTekOps/neo-releases` → *Releases → Draft a new release* → Tag `vX.Y.Z`, Exe anhängen, SHA-256 in die Notes
3. Auf `lutekops.ch/neo/` Version, Grösse, SHA-256, Download-Link und Changelog anpassen
