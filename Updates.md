There are several methods.

If you run HFS with `npx hfs@latest`, just relaunch it.

If you run HFS with `npx hfs`, just launch it as `npx hfs@latest`.

If you run HFS by running its executable file (not as a service, and not with node/npx), choose *one* the following alternatives:

- Method A: on Admin-panel/Home, click "check for updates", and if a newer version is available, then you can just click "install"

- Method B: on Admin-panel/Home, right-click "check for updates", and then you can provide a URL to the update (an http link to a zip file)

- Method C: replace the executable file (but first you have to quit HFS)

- Method D: from the HFS console (not from the browser) enter command `update` 

- Method E: put the update zip file as `hfs-update.zip` in the HFS working directory, then you can use method A or C. This method is particularly useful if your HFS has no access to internet.

- Method F: plugin "updater". This plugin is designed to automatically install a zip when it is found in the HFS folder. I'm not sure this is still working.