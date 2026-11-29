<div align="center">

# Allium Troubleshooting FAQ

### Quick answers for setup, launch, editing, monitoring, and advanced tools

[README](../README.md) · [Install](installation.md) · [Security](security-and-privacy.md) · [Discord support](https://discord.gg/gFK9fhMUQm)

</div>

---

## Start here

Before using the FAQ:

1. Confirm the matching versioned scripts are in the same extracted folder. Setup also accepts `Allium.ps1` as its unversioned fallback.
2. Do not run either script from inside the ZIP preview.
3. Use the latest official release.
4. Run setup again and approve administrator prompts.
5. Run verification from PowerShell 7:

```powershell
pwsh -NoProfile -File .\Allium-Setup-1.0.1.ps1 -Verify
```

---

# Installation and setup FAQ

## Why can I not see “Run with PowerShell”?

On Windows 11:

1. Right-select the script.
2. Select **Show more options**.
3. Select **Run with PowerShell**.

Also confirm the filename ends in `.ps1`, not `.ps1.txt`. In File Explorer, enable **View → Show → File name extensions**.

## Why does setup open and immediately close?

- Confirm setup was extracted from the ZIP.
- Use **Run with PowerShell**, not a normal double-select.
- Run setup from PowerShell 7 to keep the error visible:

```powershell
pwsh -NoProfile -File .\Allium-Setup-1.0.1.ps1
```

- Check whether Windows Security or another security product blocked the script or a dependency.

## Why did Windows ask for administrator approval?

Setup performs system-level actions such as installing dependencies and fonts. Allium can also request elevation during launch. Approve only files obtained from the official Allium release.

## Why is PowerShell reported as missing or too old?

Allium requires PowerShell 7.4 or later. Check:

```powershell
$PSVersionTable.PSVersion
```

Run setup again and allow the PowerShell prerequisite step to finish. Open a fresh terminal afterward.

## Why is Windows App SDK reported as missing?

Run setup again and allow the Windows App SDK Runtime step to complete. Confirm the system is x64 Windows 10 build 17763 or later, or Windows 11. Restart the terminal after installation.

## Why does WinUIShell fail to load?

- Run setup again with internet access.
- Confirm access to PowerShell Gallery.
- Run setup verification.
- Open a fresh PowerShell 7 session.
- Review any warning about a version newer than the tested 0.12.x series.

Check installed versions:

```powershell
Get-InstalledPSResource -Name WinUIShell -Scope AllUsers
```

Allium does not automatically update WinUIShell after installation.

## Do I need ZstdSharp for HTTPS interception?

HTTPS/proxy functionality is disabled in v1.0.1. Do not install unofficial DLLs or certificate workarounds to enable it. Existing dependency files from an earlier version are not a reason to enable interception.

## Why do the Allium fonts look wrong?

- Run setup with administrator approval.
- Confirm font installation was not skipped.
- Close and reopen Allium.
- If needed, sign out and back in so Windows refreshes installed fonts.

---

# Launch and interface FAQ

## Why does Allium not launch?

- Confirm both scripts are together.
- Use setup’s **Launch Allium** button.
- Run setup verification.
- Confirm PowerShell 7.4 or later.
- Confirm Windows App SDK and WinUIShell checks pass.
- Open a fresh terminal after dependency changes.

Direct diagnostic launch:

```powershell
pwsh -NoProfile -File .\Allium-1.0.1.ps1
```

## What should appear after setup?

This screenshot is from an earlier release; current labels may differ.

The first Allium interface should be the launcher menu:

<p align="center">
  <a href="https://github.com/fwOnion/Allium/blob/main/docs/screenshots/launcher.png">
    <img src="https://raw.githubusercontent.com/fwOnion/Allium/main/docs/screenshots/launcher.png" alt="Allium launcher menu" width="100%">
  </a>
</p>

## Why does Allium take so long to start up?

- Allium is a large PowerShell application that builds a WinUI interface at runtime rather than launching as a precompiled executable.
- WinUIShell, the module used for the GUI, is ultimately speed bottlenecked through roundtrip IPC calls.
- During the initial splash screen, Allium is warming up/preloading the GUI.
- If every launch remains unusually slow, report the Allium version, Windows build, PowerShell version, approximate FastFlag count, and the stage at which the delay occurs.

## Why does Allium feel sluggish or delayed?
- Allium combines PowerShell with a WinUI interface. Some actions involve more work than a typical lightweight settings application.
- WinUIShell, the module used for the GUI, is ultimately speed bottlenecked through roundtrip IPC calls.
- Ensure that you keep your FFlag list as "slim" as possible. Having thousands of FFlags will slow down the GUI.
- A small delay during a large refresh can be normal. Long freezes, repeated hangs, or an interface that stops responding should be reported as a bug.

## Why does Settings take so long to open after I closed it once?
- Allium prepares parts of the editor and Settings interface in advance to reduce the first-open delay. After the Settings window is closed, Allium will need to recreate the window, navigation pages, controls, event handlers, and current status information the next time Settings is opened.
- Avoid repeatedly opening and closing Settings during a source fetch, dump, or memory scan.
- Restart Allium if Settings never finishes opening.

## Why is Roblox not detected?

- Confirm Roblox Player is installed for the current Windows user.
- Launch Roblox once, close it, and try again.
- Confirm the installation path is accessible.
- If using a bootstrapper, confirm its executable still exists.

## Why is my bootstrapper not detected?

Detection covers supported layouts for Froststrap, Fishstrap, Bubblestrap, Bloxstrap and Voidstrap. A valid saved selection is preferred; otherwise the priority is Froststrap, Fishstrap, Bubblestrap, Bloxstrap, Voidstrap, then the default Player. **Open <name>** opens the selected manager/custom executable; **Launch Roblox** resolves its Player installation.


- Confirm the bootstrapper is installed.
- Confirm its path has not changed.
- Use Allium’s custom-bootstrapper option to select the executable.
- Remove stale custom entries before adding a replacement.

---

# FastFlag editor FAQ

## Why are FastFlags not being written or having an effect?

Check the flag's exact name, supported type and value. Saving JSON and applying memory are separate operations. For live application, keep Roblox running and enable Memory Write.

Apply automatically attempts a local live scan when needed; you do not have to run the dumper first. Compatible version-matched backup offsets can supplement missing or unusable local entries. If most flags remain missing, select **Open Settings**, open **FFlag Dumper**, run **Dump now**, and retry. Invalid names remain missing.

Green flag names indicate successful memory application of the current values, including matching readback. Green numeric value text is a separate type color. Missing/failed flags are red; skipped entries are not verified successes. A verified write does not guarantee a visible effect, continued value retention or support for every flag. Some behavior may require a fresh game or process.

Review the verified, missing, failed and skipped results. If the result and observed behavior disagree, enable Debug logging, reproduce with the smallest list, and save a sanitized excerpt before running another dump. Do not delete your data folder to troubleshoot.

## How can I tell whether a FastFlag is dynamic or static?
- Roblox FastFlag names commonly use a prefix that describes both the value type and whether the value is dynamic. A leading "D" indicates the dynamic form. Therefore:
  > - FFlagDebugSkyGray is static by naming convention.
  > - DFIntDebugDynamicRenderKiloPixels is dynamic by naming convention.

- Dynamic flags are capable of updating after initialization. 

## What should I do if flags appear red?

Confirm Roblox is running and Allium has the required access. Check exact names and types, the active client version, and the Apply result. Wrong-version or conflicted external data is rejected. If local and compatible fallback resolution are insufficient, run **Settings → FFlag Dumper → Dump now** and retry.

Report a minimal reproducible case with sanitized logs if it persists. Do not try to activate HTTPS interception or install a certificate for v1.0.1.

## Why does JSON import fail?

- Confirm the content is valid JSON.
- Remove comments and trailing commas.
- Use a minimal one-flag example to isolate the invalid entry.
- Save imported files as UTF-8.

## Why do profiles not load?

- Confirm the profile exists under Allium’s local profile folder.
- Confirm the file is valid JSON.
- Avoid editing a profile while Allium is saving it.
- Test with a new minimal profile.
- Preserve the current file before restoring a backup.

## Why does the FFlag browser fail to load sources?

- Confirm internet access.
- Try again later because external sources can be independently unavailable.
- Review the source status in the browser.
- Check firewall, proxy, DNS, or security filtering.
- Clear only the relevant cache when stale results are suspected.

## Where can I find FastFlag lists and explanations?
- Start with Allium’s built-in FastFlag browser. The browser is designed to retrieve, merge, search, and cache results from multiple configured sources.
- Join the [Discord](https://discord.gg/gFK9fhMUQm) for community FastFlag configurations/lists, explanations and testing notes, Allium support, and reports of outdated configurations.

---

# Watchdog FAQ

## Why is watchdog not reapplying FastFlags?

- Confirm watchdog is enabled.
- Confirm the required monitoring options are enabled.
- Confirm the interval is supported.
- Confirm Allium remains running when required.
- Review watchdog logs.
- Test file, version, restart, and periodic monitoring separately.
- Disable watchdog during manual comparison tests.

## Why does my settings file change again after I edit it manually?

Watchdog or periodic reapplication may be writing the configured FastFlags back to disk. Disable the relevant watchdog and automatic-reapply settings before testing manual file changes.

---

# Memory mode FAQ

> [!WARNING]
> Memory mode is advanced and may stop working after Roblox updates.

## Why does address acquisition fail?

- Confirm Roblox is running.
- Confirm Allium is elevated when required.
- Refresh address acquisition.
- Review source and quorum diagnostics.
- Check for stale cached data.
- Restart Roblox and Allium before retrying.
- Use manual addresses only when authorized and understood.

## Why does memory application not change a value?

Apply first tries local resolution, then compatible backup data where allowed. Missing entries, unsupported types, validation failures and failed readback are not verified successes. Check the result and process version, then use the dumper if the warning recommends it.

## HTTPS/proxy status

HTTPS interception and proxy controls are disabled in v1.0.1. There is no supported enable/certificate workaround in this release. Earlier hosts and certificate state may remain; see [Security and privacy](security-and-privacy.md). Never share private keys or complete certificate folders.

---

# Data, settings, and uninstall FAQ

## What should I do if settings JSON is corrupt?

1. Close Allium.
2. Copy the current settings file to a private backup location.
3. Run setup verification.
4. Check for a timestamped corrupt-file backup.
5. Reconfigure only the necessary settings.
6. Do not post the complete old settings file publicly.

## Why did uninstall fail?

- Close Allium and Roblox.
- Run uninstall with administrator approval.
- Review the reported failure.
- Preserve the backup path.
- Check whether another process locks the files.
- Do not manually delete certificate material without identifying it.

```powershell
pwsh -NoProfile -File .\Allium-Setup-1.0.1.ps1 -Uninstall
```

## Where is my uninstall backup?

- Review the uninstall log for the exact path.
- Search the Allium parent folder for timestamped backup archives.
- Do not rerun cleanup repeatedly before locating the first backup.
- Confirm the backup opens before deleting remaining files.

---

# Support and reporting FAQ

## What should I include in a bug report?

- Allium version
- Windows version and build
- PowerShell version
- Affected feature
- Exact reproduction steps
- Expected and observed behavior
- Sanitized log excerpts
- Sanitized screenshots

## What must I remove before sharing diagnostics?

Remove:

- Usernames and private paths
- Tokens, cookies, and account data
- Private keys and certificate bundles
- Raw memory dumps
- Complete `data` folders
- Unrelated FastFlags and profiles

## Where should I ask for help?

- Join the [Allium Discord](https://discord.gg/gFK9fhMUQm) for ordinary support, bug discussion, and FastFlag configuration or list discussion.
- Open a [GitHub issue](https://github.com/fwOnion/Allium/issues) for a reproducible public bug.
- Use [private vulnerability reporting](https://github.com/fwOnion/Allium/security/advisories/new) for security issues.

<div align="center">

[Back to the README](../README.md)

</div>
