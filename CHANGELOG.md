# Changelog

## v0.4.0-beta.9 - 2026-12-16

Windows x64 tester prerelease based on Inkscape 1.4.4, build `253-9f33364`.
This MSI is **unsigned**. Save your work and close Studio before upgrading.
Beta.8 was an internal test build and was not published. Earlier versions can
upgrade in place using the MSI below.

### What's new

- **Streamlined Account & automatic activation.** **Activate product key**
  verifies the key with the Ori service immediately after consent and updates
  Account automatically without requiring a manual Refresh. Raw product keys
  stay OS-encrypted outside the editor.
- **Clear account status and next actions.** Replaces ambiguous unverified
  labels with exact states: **No active plan**, **Studio MCP — Active**,
  **Studio Full — Active**, **Subscription expired — Renew**, **Invalid product
  key**, and **Unable to reach server — Retry** (with actionable Renew and
  Retry controls). MCP-only accounts hide misleading token counters, and
  purchased Ori AI credits are shown separately from subscription status.
- **Unified plan chooser & keyed credit top-ups.** **Buy a plan** offers
  Studio MCP (15-day paid starter or monthly) and Studio Full (Monthly or
  Annual) in USD or nominal EUR via hosted Stripe Checkout, with automatic
  email key delivery. **Buy more credits** opens directly when Ori AI credits
  run out (requires an existing product key; no AI subscription needed; does
  not grant MCP access).
- **Explicit MCP enablement & strict validity.** Account offers **Enable MCP**
  after a qualifying activation, then **Connect your agent** once **MCP Ready**.
  MCP access verifies subscription validity at connection and stops at expiry
  even offline; registration alone grants no artwork access.
- **Production Ori service & GitHub OCI updates.** Uses the production Ori
  service at `https://ori.ireti.cloud/api` and checks public GitHub OCI
  preview updates (`ghcr.io/hartou/ori-studio-updates:preview`) with public
  Releases fallback. Personal provider keys remain disabled in packaged builds.

### Downloads and source

Download [the installer, checksum and matching GPL source](https://github.com/hartou/Ori-Studio/releases/tag/v0.4.0-beta.9).
Check the SHA-256 of `OriStudio-0.4.0-beta.9-x64.msi` before installation:

`4343f1da61803a6384603581e91261e9e1c185b3e144955f2b811af92e44626c`

Use `OriStudio-0.4.0-beta.9-corresponding-source.zip` for the editor,
launcher and build inputs. Editable Python sources are included in the MSI.
GitHub's automatic source downloads contain the documentation repository.

## v0.4.0-beta.7 - 2026-12-16

Windows x64 tester prerelease based on Inkscape 1.4.4, build `218-9d04722`.
This MSI is **unsigned**. Save your work and close Studio before upgrading.
Beta.6 was not published. Earlier versions can upgrade using the MSI below.

### What's new

- **Help > Enable MCP Server** opens Studio Connect. Click the status beside
  Update to manage clients or disable the server for this session. **MCP Ready**
  means waiting; **MCP Connected** means an updated client completed the
  protocol handshake. Older connectors may not report their status.
- **Manage clients** offers a local Claude Desktop bundle, VS Code and
  Insiders prompts, and experimental Codex CLI registration. No client is
  registered automatically. Real-client compatibility testing is ongoing.
- Registering through Connect does not share artwork. Authorize the active
  document separately. Previews, repeated live edits and new SVG copies are
  optional. Revoke access from the same menu. Older manual registrations
  retain their own access policy. External agents may send data to their providers.
- **Update** checks public GitHub release information and opens the download
  in your browser. Automatic installation is not enabled for unsigned builds.
- The built-in AI service still requires existing tester access. Personal
  provider keys and personal-key dictation are not supported in this build.

### Downloads and source

Download [the installer, checksum and matching GPL source](https://github.com/hartou/Ori-Studio/releases/tag/v0.4.0-beta.7).
Check the SHA-256 of `OriStudio-0.4.0-beta.7-x64.msi` before installation:

`631ddf925226037cde048c1ff57134c2c46c5f65efb5a96286eda7cef2024f81`

Use `OriStudio-0.4.0-beta.7-corresponding-source.zip` for the editor,
launcher and build inputs. Editable Python sources are included in the MSI.
GitHub's automatic source downloads contain the documentation repository.
Installed upgrades and real client approvals have not been validated for this beta.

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
