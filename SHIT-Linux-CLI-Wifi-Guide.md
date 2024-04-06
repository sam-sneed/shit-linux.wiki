NOTE: FOR T2 MAC USERS, YOU MUST USE [THIS SCRIPT](https://github.com/sam-sneed/shit-t2blobs/tree/main) FIRST


To connect to a Wi-Fi network using the `ip` command in Linux, you typically use the `ip` command in conjunction with the `iwconfig` or `iw` command, which is used to manipulate wireless devices and their configuration. Here's a general outline of the steps:

1. **Scan for available Wi-Fi networks:**

    You can use the `iwlist` command to scan for available Wi-Fi networks. This will give you a list of nearby networks along with their SSIDs (network names), signal strengths, and other information.

    ```
    sudo iwlist <interface> scan
    ```

    Replace `<interface>` with the name of your wireless interface (e.g., `wlan0`).

2. **Configure your wireless interface:**

    You can use the `ip` command to configure your wireless interface. For example, to bring up your wireless interface:

    ```
    sudo ip link set <interface> up
    ```

3. **Connect to a specific Wi-Fi network:**

    Once you have identified the network you want to connect to, you can use the `iw` command to connect to it. You will need to specify the SSID (network name) and the password (if the network is secured).

    ```
    sudo iwconfig <interface> essid "<SSID>"
    sudo iwconfig <interface> key s:<password>
    ```

    Replace `<interface>` with the name of your wireless interface, `<SSID>` with the name of the Wi-Fi network you want to connect to, and `<password>` with the network password.

4. **Obtain an IP address:**

    After connecting to the network, you can use the `dhclient` command to obtain an IP address via DHCP.

    ```
    sudo dhclient <interface>
    ```

    This command will request an IP address for your wireless interface from the DHCP server of the Wi-Fi network you are connected to.

Remember to replace `<interface>` with the name of your wireless interface, which could be something like `wlan0`, `wlp2s0`, etc.
