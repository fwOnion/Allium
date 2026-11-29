<p align="center">
  <img src="assets/allium-banner.png" alt="Allium" width="100%">
</p>

# Allium

Allium is a Windows PowerShell 7 app for editing and applying Roblox FastFlags. It includes a searchable FFlag Browser, profiles, a local dumper, optional memory application and watchdog reapplication.

[Download v1.0.1](https://github.com/fwOnion/Allium/releases/tag/v1.0.1) · [Installation](docs/installation.md) · [Troubleshooting](docs/troubleshooting.md) · [Discord](https://discord.gg/gFK9fhMUQm)

## v1.0.1

This mini correction update repairs FastFlag address acquisition and verified memory application, bootstrapper and custom-entry selection, Settings opening, launch feedback, setup option forwarding and save-error reporting. See the [changelog](CHANGELOG.md) for details.

HTTPS/proxy functionality is disabled in v1.0.1. Earlier hosts or certificate changes are not automatically removed.

## Requirements

- x64 Windows 10 build 17763 or later, or Windows 11.
- PowerShell 7.4 or later for Allium. Setup can start from Windows PowerShell 5.1.
- Windows App SDK Runtime 1.6 for x64 and WinUIShell 0.12.0 or later.
- Internet access for first-time setup, administrator approval for system-wide changes, and a writable Allium folder.

Setup checks the dependencies and can install Nunito and Sono fonts. Allium does not automatically update WinUIShell; versions newer than the tested 0.12.x series may show a compatibility warning. ARM64 is not a declared supported target.

Setup may change the CurrentUser execution policy to `Unrestricted`, trust PowerShell Gallery and install shared components. Read [installation](docs/installation.md) and [security and privacy](docs/security-and-privacy.md) before running it.

## Install or update

1. Download [Allium-v1.0.1.zip](https://github.com/fwOnion/Allium/releases/download/v1.0.1/Allium-v1.0.1.zip) and the separate [SHA256SUMS.txt](https://github.com/fwOnion/Allium/releases/download/v1.0.1/SHA256SUMS.txt).
2. Verify the ZIP before extracting it:

   ```powershell
   Get-FileHash -LiteralPath .\Allium-v1.0.1.zip -Algorithm SHA256
   ```

   Compare the result with its entry in SHA256SUMS.txt. Do not run a mismatched download.

3. Extract into a writable folder. Keep Allium-1.0.1.ps1, Allium-Setup-1.0.1.ps1 and LICENSE together.
4. Right-click Allium-Setup-1.0.1.ps1 and select **Run with PowerShell**. On Windows 11, select **Show more options** first if needed.
5. Let setup finish, then select **Launch Allium**.

Use the release ZIP rather than GitHub's automatic Source code archives. Do not run scripts from the ZIP preview.

For updates, close Allium and back up wanted profiles and configuration first. Keep your existing `data` folder private; deleting it is not required. Update shortcuts to the new script names.

To launch directly from PowerShell 7:
```powershell
pwsh -NoProfile -File .\Allium-1.0.1.ps1
```

## Using Allium

Choose **Configure FFlags** to open the editor. Add flags individually or import JSON, then edit, search, export or save them. Use **FFlag Browser** to find names and **Profiles** to reuse collections.

**Save** stores the editor list locally. **Apply Now** applies it through the configured client-settings and memory options. Saving JSON alone does not establish live-memory application.

With Roblox running and Memory Write enabled, Apply automatically scans the live flag map when needed. Valid local results take priority. Compatible, validated backup offsets may supplement missing or unusable local entries; external data must match the active client version.

Supported memory writes validate the target and address, require the expected byte count and check readback. Green flag names indicate successful memory application of the current value. Missing and failed names are red; skipped entries are not verified successes. Numeric value text has a separate type color. A verified write does not guarantee that a flag has a visible effect.

If most requested flags cannot be resolved, use **Open Settings → FFlag Dumper → Dump now** with Roblox running, then retry. The dumper reports validated offsets and saves a dump only when persistence succeeds.

Watchdog can reapply flags after supported file, version or process events, or at a configured interval. Disable it when comparing manual changes.

## Roblox launch selection

Detection supports Froststrap, Fishstrap, Bubblestrap, Bloxstrap and Voidstrap. A valid saved selection takes priority. Otherwise, that is the detection order, with the default Roblox Player as the final fallback.

- **Open &lt;name&gt;** opens the selected bootstrapper manager or custom executable.
- **Launch Roblox** starts the Player resolved for the selected installation.
- **Save and Launch** saves the flags, starts a fresh Player and applies supported memory values to that process when Memory Write is enabled.

Custom executables can be added, selected, persisted, opened and removed. Adding one does not classify it as an official Roblox bootstrapper.

## Verification and removal

The published checksum file covers the ZIP and both scripts inside it. Substitute an extracted script's filename in the hash command to check that file.

Setup verification and uninstall are available from PowerShell 7:
```powershell
pwsh -NoProfile -File .\Allium-Setup-1.0.1.ps1 -Verify
pwsh -NoProfile -File .\Allium-Setup-1.0.1.ps1 -Uninstall
```

Back up wanted data before uninstalling. Uninstall backs up and removes local data, removes known Allium-installed fonts and attempts to remove WinUIShell. It does not remove every shared dependency or restore every prior system setting. See [installation](docs/installation.md).

## Help and privacy

Allium stores settings, flags, profiles, caches, logs and dumps under `data` beside the scripts. Treat that folder as private. Do not upload complete data folders, certificates, keys, credentials or raw memory dumps.

For a reproducible bug, use [GitHub issues](https://github.com/fwOnion/Allium/issues) and include versions, exact steps, expected and actual behavior, and sanitized logs. General support is available on [Discord](https://discord.gg/gFK9fhMUQm). Report vulnerabilities privately using [SECURITY.md](SECURITY.md).

## Documentation and license

- [Installation and updates](docs/installation.md)
- [Troubleshooting](docs/troubleshooting.md)
- [Security and privacy](docs/security-and-privacy.md)
- [Contributing](CONTRIBUTING.md)
- [Third-party notices](THIRD-PARTY-NOTICES.md)

Allium is released under the [MIT License](LICENSE). Third-party components, fonts and data retain their own terms.
