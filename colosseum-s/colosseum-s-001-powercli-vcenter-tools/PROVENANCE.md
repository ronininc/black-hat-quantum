# PowerCLI / vCenter tools

- Ronin name: **Ronin Herd Shepherd**
- Registry slot: `colosseum-s-001`
- Wing: `colosseum-s`
- Upstream: none — no upstream repo
- Upstream HEAD: —
- License: Proprietary (VMware/Broadcom EULA) — vendor distribution, housed for internal use only
- Housed: 2026-12-02 (Black Hat Quantum palace, ronininc/black-hat-quantum)

Disposition: Obtain-pending — owner order 2026-12-02: the vendor's publicly distributed code is wanted in this room (housed for internal use), but the distribution cannot move through the Git Data API lane. The note names the exact artifact and its official location; this room holds the registry record until the artifact is obtained via that channel.

Note: PowerCLI / vCenter tools (VMware by Broadcom) — obtain-and-house per owner order 2026-12-02. Official channel: the PowerShell Gallery. The distribution is the VMware.PowerCLI 13.3.0.24145083 meta-package (48 KB) plus its 82 dependency module packages at 13.3.0.24145081 / SDK 2099 builds (VMware.VimAutomation.Core, VMware.Vim 8.3.0, VMware.VimAutomation.Storage, VMware.ImageBuilder, VMware.Sdk.*, VMware.PowerCLI.Sdk.*, etc.) — 155.0 MB of .nupkg total, each at https://www.powershellgallery.com/api/v2/package/<ModuleName>/<Version>. It cannot move through the Git Data API lane: the largest package (VMware.ImageBuilder, 44.4 MB, 2,205 files inside) was rejected as a single blob upload (HTTP 422), and the extracted set runs to many thousands of files. TO OBTAIN: Save-Module VMware.PowerCLI (or download the .nupkg set from the gallery URLs above) and house the vendor packages here for internal use.

Snapshot method: upstream HEAD tree via the Git Data API, files byte-identical; full commit history remains at the upstream URL above. Attribution and license files are preserved as-is in this room.
