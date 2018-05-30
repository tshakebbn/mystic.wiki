# System Setup
## Secure Shell (SSH)
### Generating SSH Keys
To simplify access to other machines via SSH, private/public keys can be used. To generate a private/public key combination, execute the following command:

`ssh-keygen -t rsa -b 4096 -C "user@hostname"`

### SSH Config
To simplify further, an SSH config can be utilized. Create a file named _config_ is _.ssh_ directory with the following contents:

Host mystic

  HostName mystic.home

  User pi