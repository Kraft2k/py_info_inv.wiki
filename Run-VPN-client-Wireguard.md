sudo su

sudo apt install openresolv

cd /etc/wireguard/

Create wg0.conf

Show ip address
https://ifconfig.me/

Run VPN client

wg-quick up wg0


Add the Config to the iOS Device
The client config file is on the server. The easy way to copy that config to the client is via QR code. Install qrencode on the WireGuard server.

sudo apt install qrencode --assume-yes

Print the QR code in the server terminal.

qrencode --read-from=iphone_domenica_wg.conf --type=UTF8 --level=M

