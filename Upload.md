Uploads are disabled by default. Enable uploads by setting permissions.

# Basics

To allow uploads you need a folder that is actually on your disk, where the files will be stored.

Instructions
1. Go to Admin-panel > Shared files.
2. Add a folder, or choose an existing one.
3. Be sure it is bound to a folder on disk (the field is called *Disk source*).
4. Click "Who can upload" and decide who must be allowed to upload.

Done! From now on, users with permission (decided by you in step 4) will see an "upload" button when they access that folder.

# From command line

It is possible to upload a file without using HFS' web interface.

At the command line you can use `curl -T FILE URL/`, where FILE is the path of the file you want to upload, and URL is the destination folder in HFS. It also works this other way: `curl -F upload=@FILE URL/`. You can pass credentials with the `-u` parameter.

# API

From any programming language you can make an HTTP request.

With PUT, the URL must include the folder and filename, while the body contains exactly the content of the file.

With POST, the request must use `multipart/form-data` and the URL must include only the folder, with a final slash. The form field name is ignored. The filename is read from the `Content-Disposition` header of each multipart file part, not from a top-level request header. A raw `application/octet-stream` request must use PUT instead.

[See reference](https://hfs-3.apidog.io/api-6834193)
