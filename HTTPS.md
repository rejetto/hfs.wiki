# Certificate

HTTPS cannot work without a "certificate" file.
That's why, when you activate HTTPS in the Admin-panel, you get something like this:

<img width="408" alt="image" src="https://user-images.githubusercontent.com/1367199/236457186-b8e12dfd-1432-4d69-9d90-adcbcddb099d.png">

If you already have a certificate, provide the certificate file (with its companion file, the private key), otherwise HFS can produce one for you, for free, thanks to Letsencrypt. Just go to Admin-panel / Internet, you'll see the dedicated box:

<img width="465" alt="image" src="https://github.com/user-attachments/assets/8dd8fe68-aa41-406a-b44e-415458a91207" />

If you don't have a domain, you may opt for a basic certificate (self-signed), just by clicking the "make one" link, but this has the downside of showing an ugly warning to the final user. This is what the user will see:

https://user-images.githubusercontent.com/1367199/236456903-688c8b3c-0f81-479d-87ca-7e3e251a70a7.mp4

