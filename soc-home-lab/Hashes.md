# ISO Hashes

| File | Source URL | SHA-256 | Where the expected hash came from | Date verified |
|---|---|---|---|---|
| `ubuntu-22.04.5-live-server-amd64.iso` | [Official Ubuntu 22.04.5 releases page](https://releases.ubuntu.com/22.04.5/) | `9BC6028870AEF3F74F4E16B900008179E78B130E6B0B9A140635434A46AA98B0` | [Official SHA256SUMS](https://releases.ubuntu.com/22.04.5/SHA256SUMS) on the same releases page | 2026-12-17 (matched) |
| `<EXACT WINDOWS FILENAME>` | [Microsoft Evaluation Center](https://www.microsoft.com/en-us/evalcenter/download-windows-server-2022) | `3E4FA6D8507B554856FC9CA6079CC402DF11A8B79344871669F0251535255325` | None published on the download page. Own hash recorded. | 2026-12-17 (hash recorded, not authenticated) |

## Verification notes

- Hashes were calculated on the Windows host with `Get-FileHash` (SHA-256).
- Ubuntu: my hash was compared with the line for the same filename in the official SHA256SUMS, and they matched.
- Windows Server: the download page lists no hash, so I only have a fingerprint of my own copy. It shows the file hasn't changed since I recorded it. It does not prove the file is authentic. It was downloaded over HTTPS from the official Microsoft domain.
- ISO files are not committed to this repo.

## Command used

```powershell
Get-FileHash "D:\Lab\ISOs\*.iso" -Algorithm SHA256 | Select Hash,Path
```

## Sources

1. Ubuntu 22.04.5 releases: https://releases.ubuntu.com/22.04.5/
2. Ubuntu SHA256SUMS: https://releases.ubuntu.com/22.04.5/SHA256SUMS
3. Microsoft Windows Server 2022 Evaluation Center: https://www.microsoft.com/en-us/evalcenter/download-windows-server-2022
