# The adelaide.edu.au VPN
The University now enforces two-factor authentication in order to connect to the VPN. There are various guides to connecting available from [[https://www.adelaide.edu.au/technology/yourservices/network/remoteaccess/]].

# Connecting from a Linux workstation

## Setup
* Install [openconnect](http://www.infradead.org/openconnect/) on your workstation. This is a VPN client compatible with the Cisco VPN used by the university. Your Linux distribution probably has a pre-built package for this, so check your package manager before attempting manual installation.
* Enrol a device (e.g. your phone) for two-factor authentication, from the university's website.
* Install the `Duo` app (e.g. on your phone).

## Connecting
Use the `openconnect` client on your workstation to connect to `vpn.adelaide.edu.au`. You can specify your university id as the user with the `-u` parameter. You will be prompted for a password twice. The first password is your university password. The second is the two-factor authentication code, which can be obtained by requesting a code from the `Duo` app.

<pre>
$ <b>sudo openconnect -u <i>a1158147</i> vpn.adelaide.edu.au</b>
POST https://vpn.adelaide.edu.au/
Connected to 129.127.45.49:443
SSL negotiation with vpn.adelaide.edu.au
Connected to HTTPS on vpn.adelaide.edu.au
XML POST enabled
Please enter your username and password.
Password: <b>Your university password</b>
Password: <b>Your Two-factor authentication code, from Duo</b>
POST https://vpn.adelaide.edu.au/
Got CONNECT response: HTTP/1.1 200 OK
CSTP connected. DPD 30, Keepalive 20
Connected as 129.127.2.216, using SSL
Established DTLS connection (using GnuTLS). Ciphersuite (DTLS0.9)-(RSA)-(AES-256-CBC)-(SHA1).
Failed to read from SSL socket: The transmitted packet is too large (EMSGSIZE).
Failed to recv DPD request (1406)
</pre>

The failure messages on the last lines can be safely ignored. You may now use [[SSH]] as usual to login to servers on the University network, such as ACAD1, ACAD2, or the head node of the Phoenix cluster. The VPN session can be terminated by quitting `openconnect` - I.e. via `CTRL-C`.