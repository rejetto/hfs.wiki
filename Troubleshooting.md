# Windows
## HFS is closed and I can't see any error
1. First, check if the error can be found in file `debug.log`.
2. If it doesn't, download and [unzip this file](https://github.com/user-attachments/files/15901523/hfs-pause.bat.zip) called `hfs-pause`: it will run hfs and pause just before closing, giving you the chance to read.

## EPERM errors at start running HFS from "C:\program files"
`hfs.exe` is not designed to be run from inside "program files", so best thing is to move outside of it.
This happens because for legacy reasons, hfs.exe by default stores data inside the same folder, that is not permitted by Windows under "program files".

# Linux
## Issue 1
how to solve it

# Mac
## Issue 1
how to solve it