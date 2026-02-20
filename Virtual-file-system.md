# Very basic configuration

All files and folders that are served by HFS are configured in *Admin > Shared files*.

<img width="557" alt="image" src="https://github.com/rejetto/hfs/assets/1367199/68d4a4ae-a17a-4dbe-aa51-b23bf342d118">

Initially, you only have the *home* element, and it's empty.

In the most simple configuration, you can configure the home/root to be linked to a real folder on your disk. All its content will then available. To do that we use the *Load content from disk*, and pick the folder we want. That's what it looks like before we set it:

<img width="333" alt="image" src="https://github.com/rejetto/hfs/assets/1367199/d4651444-485c-4434-863a-2dd88f904db9">

# Basics

The Virtual File System (VFS) can do much more than the simple use-case above. The name "virtual" implies that it can show things differently from what is actually on the disk. Whatever the administrator configures in the VFS is virtual, and this means no change is reflected on the disk.

The VFS is then made accesible in the user front-end, that you can see in this picture:

<img width="883" alt="image" src="https://github.com/rejetto/hfs/assets/1367199/7b8701c2-d5ad-42ae-b9e9-fe0ef6379380">

By default, no change is possible in the front-end, unless you give permissions explicitly.
But if permissions are given, then the rule of thumb is that changes done in the front-end are done on disk. If you upload a file, that will be phisically placed in that folder, and a deleted folder is actually gone.

Summing up, a huge difference between operations in the Admin panel and the front-end is that the first will change the VFS, while the latter changes the disk content.

# Order (Priority)

The "order" field controls an entry's position in the list. *Higher numbers appear at the top*, lower numbers at the bottom. You can also use negative numbers for the bottom.

Example: if you set order: 2 for one entry and order: 1 for another, the one with 2 will appear first.

Think of it as "priority" rather than position.

It is effective only in the frontend, not in APIs.