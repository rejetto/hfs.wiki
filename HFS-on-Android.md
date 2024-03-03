# HFS on Android <br>
First download and install Termux: <br>
https://github.com/termux/termux-app/releases <br><br>

Alright now in Termux install the required packages: <br>
`pkg update` <br>
`pkg install busybox termux-services nodejs git python python3` <br><br>

Now lets get the dependencies: <br>
`npm install fs-extended-attributes` <br>
`npm install fs-x-attributes` <br><br>

Install hfs: <br>
stable: <br>
`npx install hfs@latest` <br>
beta: <br>
`npx install hfs@beta` <br><br>

Run hfs: <br>
stable: <br>
`npx hfs@latest --port 8080` <br>
beta: <br>
`npx hfs@beta --port 8080` <br><br>

You need to run this: <br><br>

`cp ./.npm/_npx/YOUNEEDTOFINDTHISFOLDERNAMEYOURSELFSORRY/node_modules/fs-extended-attributes/build/Release/fs_extended_attributes.node ./.npm/_npx/SAMEPATHASBEFOREHERE/node_modules/fs-x-attributes/prebuilds/android-arm64.node` <br>
may also be called "node_modules" in your home folder instead of "./.npm/_npx/randomstring/node_modules" <br><br>

to run it in the background: <br>
`pkg install tmux` <br>
`tmux new -s hfs` <br>
now run hfs as normal <br>
to exit do ctrl + b and quickly hit d <br>
to re-enter going forward `tmux a -t hfs` <br>
to stop hfs just type quit <br>
you dont need to remove the session but if you want to anyway then `tmux kill-session -t hfs` <br><br>

optionally to get ssh access to termux: <br>
`passwd` <br>
`pkg install openssh` <br>
`sshd -p 2222` <br>
`ssh root@PHONELOCALIP -p 2222` <br><br>

This should be it the website should now be accessible in lan. <br>
Keep in mind that android wont allow port numbers less than a 1000 without root access! (do su in termux) <br>
If you have any issues contact me on discord: win_7  or post comment/issue on Github somewhere <br><br>

it is really really tricky to get working and ARM64 is required <br><br>

Contributors: <br>
W-i-n-7
