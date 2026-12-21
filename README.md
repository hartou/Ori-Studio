# Ori Studio

Ori Studio is a vector design editor for Windows with a built-in AI design
assistant, based on [Inkscape](https://inkscape.org/). This is its public home
for installer downloads, user-facing documentation, bug reports, and suggestions.

- [Website](https://oristud.io)
- [Documentation index](docs/README.md)
- [Examples in English and French](examples/README.md)
- [Long-form FAQ](faq/README.md)
- [Report a bug, missing tool, documentation gap, or suggestion](https://github.com/hartou/Ori-Studio/issues/new/choose)
- [Reporting guide and privacy checklist](CONTRIBUTING.md)

## Download

Current tester release:
[v0.5.0-beta.2](https://github.com/hartou/Ori-Studio/releases/tag/v0.5.0-beta.2)
([release notes](CHANGELOG.md)), in the last beta series before Ori Studio 0.6.0.

Open [Releases](https://github.com/hartou/Ori-Studio/releases) and download
`OriStudio-<version>-x64.msi`. Each release lists the installer's SHA-256.

Requirements: Windows 10 or 11, 64-bit.

## Install

1. From beta.12 the installer is signed by **Ireti Technologies, Inc.** Check
   the SHA-256 below before opening it. If SmartScreen warns, choose
   **More info** and confirm that publisher before running it.
2. Double-click the `.msi`. No administrator rights are needed; Ori Studio
   installs for your user account only.
3. Start **Ori Studio** from the Desktop or the Start menu.

Check the download before installing (PowerShell):

```powershell
Get-FileHash .\OriStudio-<version>-x64.msi -Algorithm SHA256
```

The result must match the SHA-256 listed on the release.

## Update and uninstall

- Save your work and close Ori Studio and connected agent apps before
  upgrading in place. If the installer reports that Studio's Python runtime
  is in use, close those apps and run the `.msi` again.
- Ori Studio checks GitHub OCI channels (with public Releases fallback) for
  update notices. Installation remains manual. For external agents, open **Help >
  Enable MCP** (the **Enable MCP** tab of the setup window) and review the
  [release notes](CHANGELOG.md) before granting access.
- Uninstall from **Settings > Apps > Installed apps > Ori Studio**. Your
  settings and saved subscription key stay on your computer, so a later
  reinstall picks them up.

## Help

Start with the [documentation index](docs/README.md). For a public report, search
[existing issues](https://github.com/hartou/Ori-Studio/issues) before choosing a
template. Do not post credentials, private artwork, or unreviewed session logs.

Questions or private support: [use the contact form](https://oristud.io/contact).

## GPL-covered source

The release assets include GPL-covered corresponding-source archives for
the matching builds; check each release's notes. Editable Python sidecar
sources are included in the MSI. GitHub's automatic repository source
downloads contain these public documents, not the complete editor source.
