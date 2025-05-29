While HFS focuses on ease of use, we care about security:

- HTTPS support
- Passwords are never saved, and remain private even without HTTPS, thanks to [SRP](https://en.wikipedia.org/wiki/Secure_Remote_Password_protocol)
- Automated tests, including comprehensive library audits, run on every release
- No default admin password
- No known security problems

We are a small project and cannot match the same trust as Apache or the like. Nevertheless, a few security researchers have dedicated some time, and we fixed all security problems that were reported.

Some actions you can take for improved security:
- use [[HTTPS]], preferably with a proper certificate
- have a domain (ddns is also acceptable), configure it in "Internet" page, and enable "Accept requests only using domain"
- install "antidos" plugin
- ensure "antibrute" plugin is running
- disable "unprotected admin on localhost"
- work within a VPN

