Download the latest version by going to https://github.com/elanthia-online/lich-5/releases/latest/download/Ruby4Lich5.exe

The same installer is published by the Ruby4Lich5 project at https://github.com/elanthia-online/Ruby4Lich5/releases/latest.

Make a note where you've saved Ruby4Lich5.exe. I like to keep it in my Downloads folder.

The installer isn't code-signed yet, so Windows SmartScreen may warn you about it. To check the download, compare its SHA-256 with `installer_sha256` in the `installer-provenance.json` file attached to the [latest Ruby4Lich5 release](https://github.com/elanthia-online/Ruby4Lich5/releases/latest). In PowerShell:

```powershell
Get-FileHash .\Ruby4Lich5.exe -Algorithm SHA256
```