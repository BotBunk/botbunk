# Security

Please do not open a public issue for a security problem. Use **Report a vulnerability** on this repository's
[security page](../../security), which only the maintainer can read.

## How a download is checked

- Every release has a file `latest.json`. It names the version, the size and the SHA-256 of each server package, and it is
  signed with Ed25519.
- The app checks the signature before it uses a package. For updates, the server checks it again by itself.
- The server never looks for updates on its own. The app brings them over your SSH connection.
