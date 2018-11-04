## Configure Wireless Card
### Modes
802.11 wireless cards support different modes

```
airmon-ng start/stop wlan0

ifconfig wlan0 down
iwconfig wlan0 mode monitor/managed/master/ad-hoc
ifconfig wlan0 up

ip link set wlan0 down
iw wlan0 set type monitor/managed/ibss/mesh/wds
ip link set wlan0 up
```

### Managed Mode
This is the most common configuration. This is where the wireless card acts as a client connecting to a wireless access point.

### Monitor Mode
This allows us to sniff packets. This is the same as promiscuous mode mode on a wired network.  

### Master Mode
This is when a card acts as an access point.

### Ad-Hoc or IBSS Mode
This is used in a peer-to-peer network to connect to other ad-hoc machines.