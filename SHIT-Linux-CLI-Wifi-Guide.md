NOTE: FOR T2 MAC USERS, YOU MUST USE [THIS SCRIPT](https://github.com/sam-sneed/shit-t2blobs/tree/main) FIRST

1. run ```ls /sys/class/net``` and find your Wi-Fi device (typically starts with "wlp" or "wlan", this is for debugging)
2. run ```nmcli r wifi on``` to turn wifi on
3. Scan for networks with ```nmcli dev wifi rescan```
4. Check for networks by running ```nmcli device wifi list```
5. Find the network you want to connect to.
6. Run the command ```nmcli device wifi connect "SSID" password "PASSWORD"```, where "SSID" is your network name and "PASSWORD" is your network password, or, if it's an open network, simply run ```nmcli device wifi connect "SSID"``` where "SSID" is your network name.