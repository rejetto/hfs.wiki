# Certificate

HTTPS cannot work without a "certificate" file.
That's why, when you activate HTTPS in the Admin-panel, you get something like this:

<img width="408" alt="image" src="https://user-images.githubusercontent.com/1367199/236457186-b8e12dfd-1432-4d69-9d90-adcbcddb099d.png">

The *easy* way is to let HFS automatically make a basic certificate (self-signed), just by clicking the "make one" link.
But this easy solution has the downside of showing an ugly warning to the final user. This is what the user will see:

https://user-images.githubusercontent.com/1367199/236456903-688c8b3c-0f81-479d-87ca-7e3e251a70a7.mp4

You can avoid this warning by getting a better certificate, but you need a domain, while self-signed don't have such requirement. There are several companies selling certificates, but you can get one for free at https://letsencrypt.org/ . Once you get your certificate, don't forget to set it in HFS.
[See comment on using certbot in webroot mode](https://github.com/rejetto/hfs/issues/265#issuecomment-1592595711).

A certificate comes with another file called "private key". Both files of the pair must be set in HFS.

It's very important to keep these files private, so never have them in your "shared files".

