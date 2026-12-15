The directory cache speeds up browsing and searches by keeping directory listings in RAM. It stores names, entry types, sizes, timestamps and hidden flags. File contents stay on disk. HFS rebuilds the cache at startup.

## Configuration

Starting with [HFS 3.5.0-beta3](https://github.com/rejetto/hfs/releases/tag/v3.5.0-beta3), you can choose which folders to cache.

In **Admin → Shared files**, select a folder and choose **Directory cache**. Use **Home folder** to set the default for the whole tree. A virtual folder can set the default for its children even if it has no disk source. Save the changes to apply them.

For most local folders, choose **Enabled and watching**. Add periodic rescans only if the watcher may miss changes. For example, a NAS might not notify HFS when another computer adds a file over SMB. Each rescan reads the directory tree again. Choose an interval based on how long you can wait for a missed change to appear.

| Setting | `directory_cache` in YAML | Behavior |
| --- | --- | --- |
| Inherit | Omit the key | Use the parent setting, shown in parentheses. Available below Home folder. |
| Disabled | `false` | Disable caching for this subtree. This is the default on Home folder. |
| Enabled | `true` | Scan at startup and use notifications from existing watchers. No additional watchers or scheduled rescans. |
| Enabled and watching | `watch` | Scan at startup and watch for changes without scheduled rescans. |
| Watch + rescan every hour | `1` | Watch for changes and rescan every hour. |
| Watch + rescan every 4 hours | `4` | Watch for changes and rescan every 4 hours. |
| Watch + rescan every 24 hours | `24` | Watch for changes and rescan every 24 hours. |
| Watch + rescan every week | `168` | Watch for changes and rescan every 168 hours. |

All enabled modes scan at startup. Enabling the cache while HFS is running starts the initial scan immediately.

### Example

HFS watches `/data`, skips `/data/temp` and watches `/mnt/network` with an extra scan every four hours.

```yaml
vfs:
  directory_cache: watch
  children:
    - source: /data
      children:
        - source: /data/temp
          directory_cache: false
    - source: /mnt/network
      directory_cache: 4
```

To override a subfolder discovered on disk, add it explicitly under its parent in **Shared files**. A deeper folder can enable caching again. Multiple shares of the same disk path share one snapshot. If any share requests watching, HFS watches the path. The shortest requested periodic interval applies.

## Status and manual refresh

Click **Updating** or **Ready** to see the number of cached entries and directories under the selected folder.

- **Updating** means a scan is running or queued. For long lists, HFS shows the first and last ten pending paths and updates them every second. **Show more** loads the full list.
- **Ready** means the update queue is empty. A network share may still have changes that the watcher missed.
- **Refresh now** is available when the cache is ready. It refreshes the cached sources under the selected folder without changing their schedules. On **Home folder** it refreshes the entire cache.

### Warnings

If a warning triangle appears next to the status, click the status to see warnings grouped by cause. The preview shows up to 20 paths in total. Missing paths appear last, in a collapsed group. **Show more** reveals the remaining paths.

- **Access denied** — Check whether the account running HFS can read the affected paths.
- **Cannot watch for changes** — Changes made by other programs may go undetected. If watching is unreliable, choose a periodic rescan.
- **Path not found** — Expand this group to check for missing files, folders or disconnected drives.

After fixing the problem, use **Refresh now** to retry. Warnings disappear automatically when the operation succeeds.

## Refresh and filesystem watchers

**Enabled** updates listings when you make changes through HFS. If a recursive watcher on a parent folder reports a change in this folder, HFS updates the listing too. The parent's scheduled rescans skip this folder. Use **Refresh now** to pick up any changes HFS missed.

With **Enabled and watching** or any **Watch + rescan** option, HFS requests a recursive watcher for the folder so it can detect external changes even when no parent folder is watched.

During a refresh, HFS continues using the previous listings and replaces each one when its new contents have been read completely. A failed read does not erase the previous snapshot. HFS uses direct filesystem access for that directory until a scan succeeds. Direct filesystem access is also used for directories that have not been cached yet.

With **Enabled and watching**, Admin shows **Periodic rescans are recommended** when HFS recognizes a network filesystem. HFS checks local drive and mount information when you select this mode or change the configured paths. It does not probe the network share or enable rescans automatically.

Detection can miss symlinks, unusual mounts and changes to mounts while HFS is running. Even if you see no recommendation, test whether changes made from another computer appear in HFS. If they do not, choose a periodic rescan. A rescan can only refresh a share while it is reachable.

## VFS and permissions

HFS applies permissions, masks, virtual names and user-specific visibility to each request. These rules belong to the virtual file system (VFS) and are evaluated even when HFS reads a listing from the cache.

Downloads, ZIP creation and other file operations access the filesystem. The cache can briefly lag behind external changes, so an entry shown in a listing may have changed or disappeared before it is opened.

## Memory and performance example

Large shared trees require memory for their entries and operating-system resources for recursive watching.

With **Enabled and watching** on a local SSD, caching one million files increased HFS's resident memory by **546 MiB**. A recursive filename search took **1.71 seconds** with the directory cache and **2.45 seconds** when bypassing it. The initial scan took **31 seconds**.

| Files | Extra resident memory | Extra JS heap | Initial scan | Search bypassing cache | Search using cache |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 100,000 | 134 MiB | 45 MiB | 10.0 s | 0.38 s | 0.24 s |
| 500,000 | 321 MiB | 217 MiB | 12.9 s | 1.07 s | 0.83 s |
| 1,000,000 | 546 MiB | 437 MiB | 31.0 s | 2.45 s | 1.71 s |

Use the resident memory column (RSS) for capacity planning. It includes the JavaScript heap, so don't add the two columns. The cache retained about 460 bytes of heap per entry in the larger tests. File sizes matter less than the number of entries, the length of their names and the directory structure.

<details>
<summary>How we measured</summary>

Each value is the median of three fresh HFS 3.5.0-beta3 processes on an Apple M1 Max with 32 GB of RAM, macOS 27.2.1 and Node.js 24.23.0. Each subfolder contained 1,000 empty files with 15-character names. We measured the increase from the same process with caching disabled, after garbage collection at both points. These are steady-state memory measurements. Peak usage during a scan can be higher.

After the scan, we searched for one filename present in every subfolder using `get_file_list`, once with `cache: "no"` and once with the default settings. We alternated which search ran first and checked that both returned identical paths. The OS filesystem cache was warm in both cases. Timings varied, and one of the nine searches was slower with the HFS cache. Network shares, other operating systems and other search patterns can give different results.

</details>
