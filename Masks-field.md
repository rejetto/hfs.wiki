The Masks field is a tricky but powerful way to describe permissions.

To use it effectively you should know the syntax used internally by the VFS. You can read it [about it here](https://github.com/rejetto/hfs/blob/main/config.md#virtual-file-system-vfs).

This field maps one or multiple file-masks to a set of properties. In this example we set permission for a single file:

```yaml
myfile.txt:
  can_see: false
  can_read: false
```

Rules on top have priority over bottom rules. Inner rules have priority over parent's rules. A mask can carry any node property (even property "masks") plus a special property maskOnly (optional) to restrict the application of the mask to only files or folders, just by specifying exactly files or folders.

## Example

hide folder2 under folder1, and all mp3 files under folder3/folder4, using this syntax

```yaml
"folder1/folder2|folder3/folder4/*.mp3": 
  can_see: false
```

## Example

set mime type for jpg and png in this folder, and prevent download of all mp3 files, even in subfolders

```yaml
"*.jpg|*.png": 
  mime: auto
"**/*.mp3":
  can_read: false
```
