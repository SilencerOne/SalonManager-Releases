# SalonManager – Downloads & Releases

Dieses öffentliche Repository dient ausschließlich zur Bereitstellung der **fertigen Installationsdateien und Binaries** für **SalonManager Desktop** (Windows & Linux).

> Der Quellcode wird in einem privaten Repository verwaltet. Kundendaten oder Datenbanken sind hier niemals enthalten.

## Aktuelle Version herunterladen

Gehe rechts auf **[Releases](https://github.com/SilencerOne/SalonManager-Releases/releases)** und lade die passende Datei für dein System herunter:

- **Windows:** `SalonManager-Setup.exe` (Installer, benötigt kein installiertes Python)
- **Linux:** Archiv der Standalone-Version (`SalonManager-linux-x86_64.tar.gz`)

## Neues Release veröffentlichen (für Entwickler)

Nach einem lokalen Build (`.\build_windows.ps1` bzw. `./build_linux.sh`) kann eine neue Version einfach per GitHub CLI hochgeladen werden:

```powershell
gh release create v1.0.0 Output\SalonManager-Setup.exe `
  --repo SilencerOne/SalonManager-Releases `
  --title "SalonManager v1.0.0" `
  --notes "Erstveröffentlichung SalonManager Desktop"
```

## Hinweise zu deinen Daten

Deine lokale Kundenkartei wird außerhalb des Programmordners gespeichert und bleibt bei Updates oder Deinstallationen vollständig erhalten:

- **Windows:** `%LOCALAPPDATA%\SalonManager\salonmanager.db`
- **Linux:** `~/.local/share/SalonManager/salonmanager.db`
