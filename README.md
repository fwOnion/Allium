<p align="center">
  <a href="https://github.com/fwOnion/Allium">
    <img src="assets/allium-banner.png" alt="Allium interface banner" width="100%">
  </a>
</p>


<div align="center">


# Allium

### A fluent Windows PowerShell 7 app for inspecting, editing, applying, and managing Roblox FastFlags.

<p align="center">
  <a href="https://github.com/fwOnion/Allium/releases/latest">
    <img alt="Latest release" src="https://img.shields.io/github/v/release/fwOnion/Allium?style=for-the-badge&amp;label=Release">
  </a>
  <a href="https://github.com/fwOnion/Allium/releases/download/v1.0.1/Allium-v1.0.1.zip">
    <img alt="Allium v1.0.1 ZIP downloads" src="https://img.shields.io/github/downloads/fwOnion/Allium/v1.0.1/Allium-v1.0.1.zip?style=for-the-badge&amp;logo=github&amp;logoColor=white&amp;label=ZIP%20Downloads&amp;color=2ea44f">
  </a>
  <a href="https://discord.gg/gFK9fhMUQm">
    <img alt="Join the Allium Discord" src="https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white">
  </a>
  <br>
  <a href="#requirements">
    <img alt="Windows platform" src="https://img.shields.io/badge/Platform-Windows-0078D4?style=for-the-badge&amp;logo=windows&amp;logoColor=white">
  </a>
  <a href="#requirements">
    <img alt="PowerShell 7.4 or later" src="https://img.shields.io/badge/PowerShell-7.4%2B-5391FE?style=for-the-badge&amp;logo=powershell&amp;logoColor=white">
  </a>
  <a href="LICENSE">
    <img alt="License" src="https://img.shields.io/github/license/fwOnion/Allium?style=for-the-badge">
  </a>
</p>

[Download the latest release](https://github.com/fwOnion/Allium/releases/latest) · [Installation guide](docs/installation.md) · [Security and privacy](docs/security-and-privacy.md) · [Troubleshooting](docs/troubleshooting.md) · [Discord support](https://discord.gg/gFK9fhMUQm)

</div>

> [!IMPORTANT]
> Download `Allium-v1.0.1.zip` from the **Assets** section of the latest release. Do not use GitHub's automatically generated **Source code** archives as the normal installer package.

Allium v1.0.1 is a mini correction update for local dumping, verified memory application, bootstrapper discovery, launch controls, Settings and persistence. It retains the FastFlag editor, browser, profiles and watchdog. HTTPS/proxy functionality is disabled in this version.


---

## At a glance

- Edit, search, import, export, organize, and apply Roblox FastFlags.
- Browse known FastFlags from multiple configured data sources.
- Save reusable profiles and merge profiles into the current collection.
- Detect supported Roblox installations and compatible bootstrappers.
- Monitor Roblox, version, and configuration changes with the watchdog.
- Apply supported values to a running Roblox process through optional memory mode.
- Use local-first address resolution with compatible online backup offsets.
- Run strategy-based FastFlag dumps with validation, merging, and persistence.
- Use the graphical launcher, editor, browser, settings, progress dialogs, tray controls, and built-in logs.

---

# Beginner installation

No terminal commands are required for the normal first-time setup.

## 1. Download Allium

1. Open the [latest Allium release](https://github.com/fwOnion/Allium/releases/latest).
2. Scroll to **Assets**.
3. Download `Allium-v1.0.1.zip`.
4. Download `SHA256SUMS.txt` and compare the ZIP's SHA-256 before extracting it.

The v1.0.1 asset links become available when the release is published.

> [!CAUTION]
> GitHub also displays **Source code (zip)** and **Source code (tar.gz)**. Those are automatic repository snapshots. Choose `Allium-v1.0.1.zip` for the normal Allium package.

## 2. Extract the ZIP

1. Open **File Explorer** and go to **Downloads**.
2. Right-select `Allium-v1.0.1.zip`.
3. Select **Extract All**.
4. Choose a folder you can write to, such as a folder inside **Documents**.
5. Open the extracted folder.

Keep these two files together in the same folder:

```text
Allium-Setup-1.0.1.ps1
Allium-1.0.1.ps1
LICENSE
```

Do not run either script from inside the ZIP preview.

## 3. Run setup with File Explorer

1. Right-select `Allium-Setup-1.0.1.ps1`.
2. Select **Run with PowerShell**.
3. Approve the Windows administrator prompt if it appears.
4. Let setup check and install the required components.
5. When setup is complete, select **Launch Allium** inside the setup window.

### Windows 11 note

If **Run with PowerShell** is not visible in the first context menu:

1. Right-select `Allium-Setup-1.0.1.ps1`.
2. Select **Show more options**.
3. Select **Run with PowerShell**.

PowerShell 7 can also provide a **Run with PowerShell 7** entry, but Microsoft documents a known Windows 11 context-menu issue where that entry may not appear. Allium setup checks for the required PowerShell version and handles the PowerShell 7 prerequisite. See [Microsoft's Run with PowerShell documentation](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_run_with_powershell?view=powershell-7.6).

## 4. Launch Allium later

You can use either method:

### Method A: Use setup as the launcher

1. Right-select `Allium-Setup-1.0.1.ps1`.
2. Select **Run with PowerShell**.
3. Let setup verify the installation.
4. Select **Launch Allium**.

### Method B: Launch Allium directly

Run the application with PowerShell 7, rather than Windows PowerShell 5.1:

```powershell
pwsh -NoProfile -File .\Allium-1.0.1.ps1
```

Alternatively, use setup's **Launch Allium** button.

> [!TIP]
> Keep the extracted Allium folder in a permanent location. Allium stores its local data beside the scripts under `data`.

---

## Requirements

- x64 Windows 10 build 17763 or later, or Windows 11
- PowerShell 7.4 or later
- Internet access during first-time setup
- Administrator approval for system-wide setup operations
- A user-writable folder for Allium and its local data

ARM64 is not declared supported for Allium v1.0.1 because the current fallback installers are x64.

### Setup-managed components

Setup checks, installs, or configures the components required by Allium, including:

- PowerShell 7.4 or later
- Windows App SDK Runtime 1.6 for x64
- Microsoft PowerShell PSResourceGet
- WinUIShell 0.12.0 or later
- Nunito and Sono fonts, unless font installation is skipped
- Allium's local data-directory structure

Allium does not automatically update WinUIShell after installation. Versions newer than the tested 0.12.x series may display a compatibility warning.

Setup may set the CurrentUser PowerShell execution policy to `Unrestricted`, install components for all users, trust PowerShell Gallery, and remove downloaded-file zone markers from supported Allium files. Review [Installation](docs/installation.md) and [Security and privacy](docs/security-and-privacy.md) before running setup.

---

# Features

The following list is derived from functionality present in the Allium source. Availability can depend on Roblox version, installed dependencies, selected settings, network access, and the data returned by configured sources.

## FastFlag editor

- Add a single FastFlag with a name and value.
- Import one or more FastFlags from JSON.
- Paste FastFlag JSON from the clipboard.
- Add FastFlags through drag and drop.
- Edit an individual flag.
- Batch-edit selected flags.
- Delete selected flags or clear the full list.
- Pin selected flags.
- Search and filter the editor list.
- Select or deselect visible items.
- Copy selected names, selected values, selected flags as JSON, or the complete collection.
- Export the current collection to a JSON file.
- Detect a FastFlag value type from its name.
- Clean empty, duplicate, or invalid entries.
- Undo and redo editor changes.
- Save flags locally.
- Write FastFlags to Roblox client settings.
- Save, apply, and launch Roblox from the editor workflow.
- Supports writing both prefixed and unprefixed FFlags.
- Display editor notifications, progress, status, and console output.
- Use context menus and keyboard shortcuts for common editor actions.

## FastFlag browser and sources

- Open a separate searchable FastFlag browser.
- Fetch lists from multiple configured FastFlag sources.
- Fetch supported sources in parallel.
- Merge and process returned results.
- Search, filter, select, and deselect browser results.
- Add selected browser results to the editor.
- Copy selected FastFlag names.
- Drag supported browser selections.
- Cache supported source results.
- Display fetch progress, loading state, status, and source results.
- Use browser keyboard shortcuts and context-menu actions.

Configured source references in the application include Roblox client tracking and community-maintained FastFlag and offset data. External sources retain their own availability and terms. See [Third-party notices](THIRD-PARTY-NOTICES.md).

## Profiles

- Save the current FastFlag collection as a profile.
- Load a saved profile.
- Load a profile by name.
- Update an existing profile.
- Delete a profile.
- Merge a profile into the current FastFlag collection.
- Browse profiles through a dedicated interface.
- Store profiles under Allium's local data folder.

## Roblox installations and bootstrappers

Supported detection includes Froststrap, Fishstrap, Bubblestrap, Bloxstrap and Voidstrap, using supported installation metadata and validated executables. A valid saved selection takes priority. Otherwise, the order is Froststrap, Fishstrap, Bubblestrap, Bloxstrap, then Voidstrap; the default Roblox Player is the final fallback.

**Open <name>** opens the selected manager or custom executable. **Launch Roblox** starts the resolved Roblox Player executable owned by the selected installation. **Save and Launch** saves the current flags, starts a fresh player and applies supported memory values to that new process when Memory Write is enabled.

Custom executable entries can be added, selected, saved, opened and removed. They are user-selected launch targets, not automatically recognized as official Roblox bootstrappers. If no valid player installation can be resolved, Allium displays a failure message.

## Watchdog and automatic reapplication

- Enable or disable watchdog monitoring.
- Monitor the FastFlag configuration file.
- Monitor Roblox version changes.
- Detect Roblox process restarts.
- Reapply FastFlags after supported restart events.
- Periodically reapply FastFlags.
- Configure the periodic reapplication interval.
- Start and stop watchdog behavior.
- Record watchdog events in Allium's logs.

## Memory application

With Roblox running and Memory Write enabled, **Apply Now** automatically scans the live flag map when no usable map is cached. A manual dump is not a prerequisite.

Valid local results take priority. Missing or unusable entries may be supplemented by compatible backup offsets. External offsets must match the active client version; conflicted entries, duplicate storage owners and unknown external types are not used for speculative writes.

Supported scalar writes validate the process/session, module and storage address, then require the expected byte count and matching readback. JSON persistence is reported separately from verified memory application.

Green flag names represent successful memory application of the current value. Missing and failed names are red; skipped entries are not marked verified. Numeric value text has a separate type color. Readback confirms stored bytes at that operation, not that every flag has a visible effect. Roblox updates, flag behavior and unsupported types can affect results.

## HTTPS/proxy status

HTTPS interception, proxy controls and related runtime operations are disabled in v1.0.1. Do not enable interception or install certificates to troubleshoot this release. Earlier hosts/certificate state is not automatically removed; see [Security and privacy](docs/security-and-privacy.md).

## FastFlag dumper

Open **Settings → FFlag Dumper** and select **Dump now** with Roblox running. The local scanner uses runtime type information and resolves writable storage rather than treating every discovered name as writable.

Allium reports validated offsets, unregistered entries, conflicts and completion status. A saved dump path is reported only after the file is persisted successfully. An in-memory result and a saved dump file are separate outcomes.

If automatic local resolution and compatible fallback cannot resolve most requested flags, the existing warning offers **Open Settings** so you can run the dumper and retry.

## Interface and productivity

- WinUI interface provided through WinUIShell.
- Main launcher window.
- FastFlag editor window.
- FastFlag browser window.
- Settings window with General, Watchdog, Memory Mode, FFlag Dumper and About pages.
- Dark visual styling and system accent resource handling.
- Custom dialogs, confirmation prompts, input prompts, teaching tips, and notifications.
- Keyboard accelerators for supported editor and browser actions.
- Context menus and flyouts.
- Progress bars, progress rings, and progress dialogs.
- System tray integration.
- Splash and launching windows.
- Built-in console log display.
- Clear and copy log actions.
- Nunito interface font and Sono monospace font support installed by setup unless skipped.

## Data safety and diagnostics

- Atomic JSON writes for supported data files.
- One-time backup creation for supported modified files.
- Backup restoration.
- Local settings and flag persistence.
- Corrupt-settings recovery through setup.
- Settings migration handling.
- Cache creation and freshness checks.
- Structured console logging.
- Diagnostic-bundle creation.
- Dependency and source-availability checks.
- Verification and uninstall modes in setup.

---

## Local data

Allium creates and uses a `data` folder beside the scripts. The folder can contain settings, flags, profiles, caches, address data, dumps, dependencies, logs and backups. Data retained from earlier versions may also contain certificate material.

Do not publish or share the complete `data` folder without reviewing it for private information.

---

## Verify downloaded files

Download the scripts or ZIP and `SHA256SUMS.txt` from the same release. In PowerShell, run:

```powershell
Get-FileHash -LiteralPath .\Allium-v1.0.1.zip -Algorithm SHA256
```

Compare the hash with the matching filename in `SHA256SUMS.txt`. For individual downloads, substitute `Allium-1.0.1.ps1` or `Allium-Setup-1.0.1.ps1`. Do not run a file whose checksum differs.

## Update from v1.0.0

Close Allium, back up wanted profiles and configuration, and extract v1.0.1 into the intended folder. Keep your existing `data` private; the release does not include or require deletion of it. Use the new versioned scripts so an old shortcut does not reopen v1.0.0. Keep `LICENSE` with the extracted files.

## Setup verification and uninstall

Advanced users can run setup modes from PowerShell 7:

```powershell
pwsh -NoProfile -File .\Allium-Setup-1.0.1.ps1 -Verify
```

```powershell
pwsh -NoProfile -File .\Allium-Setup-1.0.1.ps1 -Uninstall
```

Uninstall backs up and removes Allium's local `data` directory, removes known Allium-installed font files, and attempts to remove WinUIShell. It does not remove every system dependency or restore every system setting changed during setup. Review [the full installation guide](docs/installation.md) first.

---

## Security and responsible use

Allium works with local Roblox configuration and optional process-memory application and monitoring. HTTPS/proxy functionality is disabled in v1.0.1.

- Use Allium only on systems and accounts you are authorized to control.
- Review advanced settings before enabling them.
- Do not post certificates, private keys, cookies, account data, raw memory dumps, full settings files, or unsanitized logs in public issues.
- Report vulnerabilities privately by following [SECURITY.md](SECURITY.md).
- Read [Security and privacy](docs/security-and-privacy.md) for feature-specific considerations.

---

## Community and support

Join the [Discord Server](https://discord.gg/gFK9fhMUQm) for general support, ordinary bug reporting, and community FastFlag configurations/lists.

Security vulnerabilities should be reported privately through [GitHub private vulnerability reporting](https://github.com/fwOnion/Allium/security/advisories/new). Do not post private keys, certificate bundles, tokens, raw memory dumps, or sensitive proof-of-concept material in public channels.

---

## Troubleshooting

Start with [Troubleshooting](docs/troubleshooting.md).

When reporting a reproducible issue, include:

- Allium version
- Windows version and build
- PowerShell version
- The affected feature
- Minimal reproduction steps
- Expected and observed behavior
- Sanitized diagnostics with private data removed

Use the repository's structured bug-report form for public bugs. Security issues should not be posted publicly.

---

## Project structure

The repository retains `Allium.ps1` and `Allium-Setup.ps1` at its root for existing raw-file URLs and source-checkout layouts. Release assets use `Allium-1.0.1.ps1` and `Allium-Setup-1.0.1.ps1`.

Setup looks beside itself for `Allium-<its version>.ps1`, then `Allium.ps1`. Keep the release pair together. Repository source archives are not the normal installer download.

Documentation lives under `docs`, issue and pull-request templates under `.github`, and artwork under `assets`. Release preparation and publication are manual.

## Documentation

- [Installation](docs/installation.md)
- [Troubleshooting](docs/troubleshooting.md)
- [Security and privacy](docs/security-and-privacy.md)
- [Security policy](SECURITY.md)
- [Contributing](CONTRIBUTING.md)
- [Third-party notices](THIRD-PARTY-NOTICES.md)
- [Changelog](CHANGELOG.md)

---

## License

Allium is released under the [MIT License](LICENSE).

Third-party components, fonts, services, and data sources retain their respective terms. See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

---

<div align="center">

**[Download Allium](https://github.com/fwOnion/Allium/releases/latest)**

Built with PowerShell, WinUIShell, and the Windows App SDK.

</div>
