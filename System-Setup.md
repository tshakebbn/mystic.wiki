# System Setup
## Secure Shell (SSH)
### Generating SSH Keys
To simplify access to other machines via SSH, private/public keys can be used. To generate a private/public key combination, execute the following command:

`ssh-keygen -t rsa -b 4096 -C "user@hostname"`