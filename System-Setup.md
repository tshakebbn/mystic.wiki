# System Setup
## Secure Shell (SSH)
### Generating SSH Keys
To simplify access to other machines via SSH, private/public keys can be used. To generate a private/public key combination, execute the following command:

`ssh-keygen -t rsa -b 4096 -C "user@hostname"`

### SSH Config
To simplify further, an SSH config can be utilized. Create a file named _config_ is _.ssh_ directory with the following contents:

Host *

  ServerAliveInterval 240

  ForwardX11Timeout 8h

Host mystic

  HostName mystic.home

  User pi

## SSL
### Generating Self-Signed SSL Certificate
TLS/SSL works by using a combination of a public certificate and a private key. The SSL key is kept secret on the server. It is used to encrypt content sent to clients. The SSL certificate is publicly shared with anyone requesting the content. It can be used to decrypt the content signed by the associated SSL key. Now, we can create a self-signed key and certificate pair with OpenSSL in a single command by typing:

`openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout ./server.key -out ./server.crt`