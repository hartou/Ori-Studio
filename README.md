# Ori Studio for Windows

Ori Studio is a vector design editor for Windows with a built-in AI design
assistant. This repository only hosts the installer downloads.

## Download

Open [Releases](../../releases/latest) and download
`OriStudio-<version>-x64.msi`. Each release lists the installer's SHA-256.

Requirements: Windows 10 or 11, 64-bit.

## Install

1. Double-click the `.msi`. No administrator rights are needed; Ori Studio
   installs for your user account only.
2. The installer is not code-signed yet, so Windows SmartScreen may show
   "Windows protected your PC". Choose **More info**, then **Run anyway**.
3. Start **Ori Studio** from the Desktop or the Start menu.

Optional: check the download before installing (PowerShell):

```powershell
Get-FileHash .\OriStudio-<version>-x64.msi -Algorithm SHA256
```

The result must match the SHA-256 listed on the release.

## Update and uninstall

- Installing a newer `.msi` upgrades Ori Studio in place.
- Uninstall from **Settings > Apps > Installed apps > Ori Studio**. Your
  settings and saved subscription key stay on your computer, so a later
  reinstall picks them up.

## Help

Questions: [hello@ireti.cloud](mailto:hello@ireti.cloud).
