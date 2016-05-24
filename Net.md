# Net

## Sharing Encrypted IP Address
**Incomplete** See: `scripts/net/net-public`

## Virtual Interface
Adding the following to your `/etc/network/interfaces` file
```bash
# The following will create virtual network '0' on interface 'eth0'
auto eth0:0
iface eth0:0 inet static
address 10.0.0.100
netmask 255.0.0.0
```

Restart the network manager
```bash
sudo service network-manager restart
```

You may need to start the new network manually
```bash
sudo ifup eth0:0
```