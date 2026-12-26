# androxylo Scoop Bucket

[![Excavator](https://github.com/androxylo/scoop-bucket/actions/workflows/excavator.yml/badge.svg)](https://github.com/androxylo/scoop-bucket/actions/workflows/excavator.yml)
[![CI](https://github.com/androxylo/scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/androxylo/scoop-bucket/actions/workflows/ci.yml)

[Scoop](https://scoop.sh) bucket for **androxylo**'s open-source Windows audio and DSP tools.

## Usage

Add this bucket once:

```powershell
scoop bucket add androxylo https://github.com/androxylo/scoop-bucket
```

Install any package:

```powershell
scoop install androxylo/audiophile-player
scoop install androxylo/roomfir
scoop install androxylo/mqa-detector
```

Update or uninstall:

```powershell
audiophile-player stop   # quit the tray before updating audiophile-player
scoop update audiophile-player roomfir mqa-detector
scoop uninstall audiophile-player roomfir mqa-detector
```

## Packages

| Package | Version | Description | License |
| --- | --- | --- | --- |
| [audiophile-player](https://github.com/androxylo/audiophile_player) | `0.7.1` | Bit-perfect Windows FLAC player with pure `f64` `8fS` upsampling, convolution room correction, Web UI (`127.0.0.1`), and UPnP renderer | GPL-3.0-or-later |
| [roomfir](https://github.com/androxylo/roomfir) | `0.3.5` | Measurement-driven `352.8 / 384 kHz` room-correction FIR filter generator and passive loudspeaker crossover design suite (CLI + MCP) | GPL-3.0-or-later |
| [mqa-detector](https://github.com/androxylo/mqa_detector) | `0.1.4` | Read-only FLAC library auditor detecting fake hi-res, lossy origin, MQA encoding, bitstreams, dynamic range, and audio defects (CLI + MCP) | GPL-3.0-or-later |

## Notes

- **Unsigned binaries:** Release executables are not Authenticode code-signed; verify downloads via `SHA256SUMS` (and `SHA256SUMS.minisig` for `audiophile-player`). On Windows 11 with **Smart App Control** set to **On**, unsigned executables are blocked with no bypass. See each project's `README.md` / `SECURITY.md` for details.
- **`audiophile-player` updates:** Quit the tray (or run `audiophile-player stop`) before `scoop update`, because Scoop refuses to overwrite a running executable.
- **`audiophile-player` UPnP firewall rule:** Scoop does not elevate to create Windows Firewall rules. Allow inbound traffic on **Private** networks only using the exact `netsh` command shown by `audiophile-player doctor` (`audiophile-player setup --firewall=yes` arrives in the next release after `v0.7.1`).
- **MCP clients:** When registering `audiophile-player`, `roomfir`, or `mqa-detector` in GUI MCP clients, pass the full path under `~\scoop\apps\<app>\current\<app>.exe` (GUI apps may not inherit your shell `PATH`).

## Automated updates

Manifests define `checkver` and `autoupdate`, maintained automatically by Scoop's [Excavator](.github/workflows/excavator.yml) workflow.

## Trademarks

Third-party names (including MQA) are trademarks of their respective owners and are used only to describe compatibility or format detection. These projects are independent and not affiliated with or endorsed by them.

## License

Bucket manifests and scripts follow the repository [LICENSE](LICENSE). Each packaged application is licensed under `GPL-3.0-or-later`.
