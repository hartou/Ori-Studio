# Changelog

## v0.4.0-beta.5 - 2026-12-09

Windows x64 tester prerelease, based on Inkscape 1.4.4.
Build: `167-71ffd4e`. Upgrades earlier 0.4.0 betas in place.

### What's new

- **Faster startup.** Desktop and Start menu shortcuts now use a native
  launcher. The editor and local agent start together; the editor remains
  usable if the agent cannot start. The agent panel opens automatically
  and connects when its service is ready.
- **Quicker agent readiness and cleaner shutdown.** Precompiled Python
  modules reduce startup work. Closing the editor shuts down its agent and
  cleans up the native launcher's MCP discovery record.
- **Safer MCP saving.** Agents can suggest a document name and save the live
  SVG through the editor. Saving a new document avoids filename collisions;
  saving an existing file requires explicit overwrite permission. Large
  photo documents can use native saving rather than the smaller SVG-copy
  export path.
- **Installable skill recipes.** Only installed recipes are offered to the
  built-in agent and MCP. Porcelain and ceramic-glaze recipes are optional;
  a graphical skill manager is not included in this beta.
- **Ori Studio branding.** Updated About artwork and icons, company footer
  and website link. Inkscape attribution, Authors and License tabs remain.
- **Packaging and path fixes.** Includes the previously missing skill-install
  module and fixes PowerShell fallback argument quoting for paths with spaces.
  The faulty, unpublished beta.4 is skipped.

### Measured startup

In the recorded isolated Windows test, the median of five warm launches
showed the editor window in **1.65 seconds**, versus **2.96 seconds** before
the startup work and **1.59 seconds** for plain Inkscape. The agent panel
connected in **2.65 seconds**, versus **4.00 seconds** before.
These are local measurements, not guaranteed times on other PCs.

### Important beta notes

- The installer and native launcher are **not code-signed**. Windows may
  display a SmartScreen warning.
- Built-in AI still uses the configured **tester-only service** and requires
  the arranged tester access. This release does not launch public checkout,
  general subscription activation or a public AI service.
- Consent and opt-in flags in `agent-config.json` must be JSON `true`,
  not the string `"true"`.
- Helper windows started by the local agent close when the editor closes.
- The PowerShell fallback remains available; prefer the installed shortcuts.
- Isolated native startup/save acceptance passed during build validation.
  Installed-shortcut acceptance was not rerun for this publication.

### Downloads and source

Get the MSI, checksum and matching GPL corresponding-source archive from
[this release](https://github.com/hartou/Ori-Studio/releases/tag/v0.4.0-beta.5).
The MSI installs for your account without administrator rights.

Installer SHA-256:
`287d0859e509c12daaa57e49c82ad94eb970cb96f7316ca65a8df7c2200e34b0`

The source archive includes pinned upstream editor/submodule sources,
native adapter and launcher sources, branding, build/installer inputs and
an MSYS2 source index. Editable Python sidecar and Platform module sources
are included in the MSI. GitHub's automatic repository source downloads
contain this documentation repository, not the complete editor source.
