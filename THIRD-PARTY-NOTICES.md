<div align="center">

# Third-party notices

### Dependencies, fonts, upstream projects, and data-source provenance

[README](README.md) · [Security](SECURITY.md) · [License](LICENSE)

</div>

---

Allium's MIT license applies to Allium itself. Third-party software, fonts, services, and data remain subject to their own terms.

> [!IMPORTANT]
> Inclusion in this register is attribution and provenance tracking. It is not a claim that Allium owns, endorses, or can redistribute every referenced external resource.

## Runtime components

### WinUIShell

- **Purpose:** Provides the WinUI bridge used by the Allium interface.
- **Supported baseline:** 0.12.0 or later; versions newer than the tested 0.12.x series may produce a compatibility warning.
- **Distribution model:** Installed separately by setup through PowerShell resource tooling.
- **Upstream:** [mdgrs-mei/WinUIShell](https://github.com/mdgrs-mei/WinUIShell)
- **Package:** [WinUIShell 0.12.0 on PowerShell Gallery](https://www.powershellgallery.com/packages/WinUIShell/0.12.0)
- **License:** MIT
- **Bundled in the release ZIP:** No

### Windows App SDK Runtime 1.6

- **Purpose:** Runtime required by the WinUI application surface.
- **Distribution model:** Setup checks or installs the x64 runtime.
- **Upstream documentation:** [Windows App SDK and WinUI](https://learn.microsoft.com/windows/apps/winui/winui3/)
- **License:** Microsoft's applicable license terms
- **Bundled in the release ZIP:** No

### PowerShell 7

- **Purpose:** Runs Allium and the setup script.
- **Required version:** 7.4 or later.
- **Distribution model:** Setup checks for PowerShell and may install the configured x64 package.
- **Upstream:** [PowerShell](https://github.com/PowerShell/PowerShell)
- **License:** MIT for the open-source PowerShell project; distributed packages remain subject to their included notices
- **Bundled in the release ZIP:** No

### Microsoft.PowerShell.PSResourceGet

- **Purpose:** Installs and queries PowerShell resources such as WinUIShell.
- **Distribution model:** Installed or imported through setup.
- **Upstream documentation:** [Microsoft.PowerShell.PSResourceGet](https://learn.microsoft.com/powershell/module/microsoft.powershell.psresourceget/)
- **License:** Refer to the upstream package and repository notices
- **Bundled in the release ZIP:** No

### Legacy ZstdSharp references

Earlier releases referenced [ZstdSharp](https://github.com/oleg-st/ZstdSharp) and the MIT-licensed ZstdSharp.Port 0.8.8 package for HTTPS decompression. HTTPS/proxy runtime functionality and its dependency bootstrap are disabled in v1.0.1. No ZstdSharp binary is bundled in the release ZIP.

## Fonts

### Nunito

- **Purpose:** Allium interface typography.
- **Distribution model:** Downloaded and installed by setup unless font installation is skipped.
- **Upstream:** [googlefonts/nunito](https://github.com/googlefonts/nunito)
- **License:** SIL Open Font License 1.1
- **Bundled in the release ZIP:** No

### Sono

- **Purpose:** Monospace typography used by supported Allium surfaces.
- **Distribution model:** Downloaded and installed by setup unless font installation is skipped.
- **Upstream:** [Google Fonts Sono directory](https://github.com/google/fonts/tree/main/ofl/sono)
- **License:** SIL Open Font License 1.1
- **Bundled in the release ZIP:** No

## Referenced FastFlag and offset projects

Allium source references the following third-party projects or endpoints for discovery, attribution, FastFlag data, offset data, or related context:

| Project or source | Reference | Known role in Allium |
|---|---|---|
| 4anti Roblox FastFlag Manager | [Repository](https://github.com/4anti/Roblox-Fastflag-Manager) | Referenced FastFlag project |
| Fleasion | [Repository](https://github.com/fleasion/fleasion) | Referenced "FastFlag" project | 
| Froststrap | [Repository](https://github.com/Froststrap/Froststrap) | Referenced Roblox bootstrapper | 
| MaximumADHD Roblox FFlag Tracker | [Repository](https://github.com/MaximumADHD/Roblox-FFlag-Tracker) | FastFlag tracking data reference |
| Roblox Client Tracker | [FVariables data](https://raw.githubusercontent.com/MaximumADHD/Roblox-Client-Tracker/refs/heads/roblox/FVariables.txt) | FastFlag-variable source |
| souloveryall DataBase.json | `souloveryall/DataBase.json` | Historical reference to a removed database; not a required available source |
| souloveryall offsets.hpp | [Repository](https://github.com/souloveryall/offsets.hpp) | Offset data reference |
| offsets.imtheo.lol | [FastFlag offsets](https://offsets.imtheo.lol/fflags.hpp) | Configured version-checked backup offset source |
| getvexor.fyi | [FastFlag offsets](https://getvexor.fyi/fflags.hpp) | Configured version-checked backup offset source |
| Fishstrap | [Repository](https://github.com/fishstrap/fishstrap) | Supported bootstrapper discovery |
| Bubblestrap | [Repository](https://github.com/ItzBloxxy/Bubblestrap) | Supported bootstrapper discovery |
| Bloxstrap | [Repository](https://github.com/selvoxel/bloxstrap) | Supported bootstrapper discovery |
| Voidstrap | [Repository](https://github.com/KloBraticc/Voidstrap) | Supported bootstrapper discovery |

These references identify integrations or research/data sources; they do not imply ownership, endorsement, independence of providers, or inclusion of upstream project code. External endpoints can change or become unavailable. Local validated data takes priority over compatible external offsets.

## Icon and artwork

- The Allium icon was supplied by the project owner.
- Original artwork provenance and any upstream license should be documented when confirmed.
- Until then, do not assume the icon is available for reuse outside Allium.


<div align="center">

[Back to the README](README.md)

</div>
