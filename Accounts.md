## Links with authentication

You can include credentials in a link. Your options are:
- use standard URL with the form http://USERNAME:PASSWORD@yourIpOrDomain/someFolder/

  This is a good option if you want to use command-line tools like curl or wget.
  Modern browsers don't send credentials at first; they require the server to respond with "basic" authentication, but HFS is opting to provide its own [safer authentication](https://en.wikipedia.org/wiki/Secure_Remote_Password_protocol) (unless you are using a legacy browser), and the consequence is that credentials included in the URL are never received by the server.

- use this form http://yourIpOrDomain/someFolder/?login=USERNAME:PASSWORD

  This is not standard, but it works and can be a good alternative if you have the problem described above.

## Disabled accounts
What happens when you disable an account?

- if a user is disabled, it cannot log in
- if *all* the groups of a user are disabled, then it cannot log in (even if the user itself is not disabled)
- a user won't inherit permissions from a group if this group is disabled
