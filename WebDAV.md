WebDAV features is still not released. This page is only for future reference.

---

This page is focused on getting WebDAV working reliably with real clients (especially Windows Explorer and macOS Finder), not on protocol theory.

## Who this is for
- HFS admins configuring WebDAV access.
- Users connecting with Explorer/Finder/WebDAV clients.

## Recommended defaults (important)
For mixed access scenarios (anonymous + protected resources), keep:
- `force_webdav_login: true` (default)
- `webdav_initial_auth: WebDAVFS` (default; only relevant when `force_webdav_login` does not match)

Why:
- Some clients (notably Explorer/MiniRedir) can otherwise browse as anonymous and see the wrong list, even when account-specific content exists.
- Forcing auth avoids inconsistent directory views.

## Quick setup checklist
1. Use HTTPS if possible.
2. Keep `force_webdav_login: true` unless you have a clear reason not to.
3. Map users to a path that has the permissions they need.
4. If users must upload/replace files, ensure path permissions allow that.
5. Test with one Windows and one macOS client before rollout.

## Client-specific behavior

### Windows Explorer (MiniRedir)
- Explorer can fail with generic messages when the mapped path is not writable for the current account.
- This is often a path/permissions issue, not a server bug.

Typical symptom:
- "The folder you entered does not appear to be valid" (wizard)
- "The file cannot be accessed by the system" (write attempt)

What to check first:
1. Credentials cache on Windows.
2. `WebClient` service status.
3. Whether the mapped path is actually writable for that account.

### macOS Finder / mount_webdav
- Finder generally handles the initial auth challenge well.
- CLI (`mount_webdav`) is useful for deterministic tests:

```bash
mount_webdav -i http://SERVER/PATH/ /tmp/webdav-test
```

## Permissions guidance for WebDAV writes
To avoid confusing save behavior and duplicate-style outcomes:
- If a user can upload to a WebDAV folder, also grant delete/overwrite-related rights where appropriate.
- Keep folder-level permissions consistent with the expected workflow (create/edit/rename/delete).

Practical rule:
- Read-only path -> users should expect read-only behavior.
- Read-write path -> map users directly there for authoring workflows.

## Troubleshooting flow (Windows)
Use this order:

1. Clear existing mappings and cached credentials:

```cmd
net use * /delete /y
cmdkey /list
```

If needed, remove target credentials:

```cmd
cmdkey /delete:192.168.0.40
```

2. Ensure `WebClient` is running:

```cmd
sc query WebClient
sc stop WebClient
sc start WebClient
```

3. Compare Explorer vs CLI:

```cmd
net use * http://SERVER/ /user:USERNAME PASSWORD
net use * http://SERVER/upload-path/ /user:USERNAME PASSWORD
```

If CLI works but Explorer wizard fails, issue is usually Explorer-side behavior/state.

## `BasicAuthLevel` (Windows)
Registry path:
`HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\WebClient\Parameters\BasicAuthLevel`

Values:
- `0`: Basic disabled
- `1`: Basic allowed only on HTTPS (Microsoft default)
- `2`: Basic allowed on HTTP and HTTPS

Use `2` only if you must support plain HTTP. Prefer HTTPS.

Check:

```powershell
reg query HKLM\SYSTEM\CurrentControlSet\Services\WebClient\Parameters /v BasicAuthLevel
```

Set:

```powershell
reg add HKLM\SYSTEM\CurrentControlSet\Services\WebClient\Parameters /v BasicAuthLevel /t REG_DWORD /d 2 /f
sc stop WebClient
sc start WebClient
```

## Known interoperability notes
- Apache, copyparty, and HFS all show client-dependent behavior when mapping read-only vs write-enabled paths.
- A generic write failure on a read-only mapping is expected behavior.
- The key reliability lever for mixed anonymous/protected trees is forcing login for WebDAV clients.

## FAQ

### Should we expose two endpoints (anonymous and authenticated)?
Usually not necessary. Start with `force_webdav_login: true` and verify client behavior.

### Is `webdav_initial_auth` enough by itself?
Only in some scenarios. If Explorer must always get account-aware listing, `force_webdav_login: true` is the safer default.

### Is this an HFS-only problem?
No. Similar client quirks appear with other WebDAV servers too.

## References
- Microsoft WebDAV Redirector: <https://learn.microsoft.com/en-us/iis/publish/using-webdav/using-the-webdav-redirector>
- Microsoft WebDAV headers/behavior notes: <https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-wdvse/626ff89b-8938-4c31-b868-d9b3824a92f4>
- IIS WebDAV `MS-Author-Via`: <https://learn.microsoft.com/en-us/iis/configuration/system.webserver/webdav/authoring/>
- ownCloud WebDAV client caveats: <https://doc.owncloud.com/server/next/classic_ui/files/access_webdav.html>
- copyparty issue on auth behavior: <https://github.com/9001/copyparty/issues/615>
