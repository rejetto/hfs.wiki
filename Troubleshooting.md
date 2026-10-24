# General

## I often get logged out and have to log in again
It's likely that your IP is changing. By default, HFS invalidates your session when the IP changes, to prevent some type of attacks. It's not a necessary thing and you can decide to disable it. There's no option in the Admin-panel for now, you'll have to edit your `config.yaml` and add this line 
```yaml
allow_session_ip_change: true
``` 

## HFS is closed and I can't see any error
1. First, check if the error can be found in file `debug.log`.
2. If it doesn't, download and [unzip this file](https://github.com/user-attachments/files/15901523/hfs-pause.bat.zip) (Windows-only) called `hfs-pause`; it will run HFS and pause just before closing, giving you the chance to read.

## EPERM errors at start running HFS from "C:\program files"
`hfs.exe` is not designed to be run from inside "program files", so best thing is to move outside of it.
This happens because, for legacy reasons, hfs.exe by default stores data inside the same folder, which Windows does not permit under "Program Files".

## No public IP address / Double NAT

Some internet providers don't give you a public address. Without it, HFS cannot serve over the internet. If you need one, your options are:
- Ask your internet provider if they sell "public IP" as an extra service
- Use a relay service. This means that your traffic will be relayed through another server, so you will be subject to its limitations. Here are some of these services
  - [ngrok](https://ngrok.com)
  - [telebit](https://telebit.cloud)

## Error "Failed to download geo-ip db"

When geo-ip feature is enabled, HFS tries to download (every month) `https://download.ip2location.com/lite/IP2LOCATION-LITE-DB1.IPV6.BIN.ZIP` ;
it then unzip it, and renames the bin file to `geo_ip.bin`. You can do this operation manually if necessary.

## macOS SMB Unicode filenames not working

When HFS runs on macOS and accesses an SMB share, some files with accented or Japanese characters may appear in directory listings but fail to open with `ENOENT` (file not found), even though they open directly on the server.

This can be caused by different Unicode representations of the same visible filename. Normalizing the filename to NFC on the server can resolve this without changing its visible text or the file contents. Simply adding and removing a character does not reliably normalize the name.

On the Windows computer hosting the files, open PowerShell in the affected folder and run:

```powershell
Get-ChildItem -File | Where-Object { -not $_.Name.IsNormalized() } | ForEach-Object { Rename-Item -LiteralPath $_.FullName -NewName ($_.Name.Normalize()) }
```

This normalizes file names in the current folder only; it does not include subfolders or hidden files.