# Raspberry Pi 5 – Static IP, DNS and DHCP Server Configuration

This guide explains how to configure a Raspberry Pi 5 as a static IP device and set up a DHCP and DNS server using `dnsmasq`.

It also includes SSH, VNC, screen blanking and network configuration settings.

## 1. Initial Raspberry Pi Configuration

Open the Raspberry Pi configuration tool:

```bash
sudo raspi-config
```

Configure the following settings:

### 1.1 Disable Screen Blanking

Navigate to:

`2 Display Options → D2 Screen Blanking`

Select **No** to prevent the screen from turning off automatically.

### 1.2 Enable SSH

Navigate to:

`3 Interface Options → I1 SSH`

Select **Yes**.

SSH allows remote terminal access from another computer.

### 1.3 Enable VNC

Navigate to:

`3 Interface Options → I3 VNC`

Select **Yes**.

VNC allows remote access to the Raspberry Pi desktop through a VNC client.

Select Finish after completing the configuration.

## 2. Update the System

Update the package lists and upgrade installed packages:

```bash
sudo apt update && sudo apt dist-upgrade -y
```

Reboot if necessary:

```bash
sudo reboot
```

## 3. Install dnsmasq

Install dnsmasq, which provides DHCP and DNS server functionality:

```bash
sudo apt install dnsmasq -y
```

## 4. Configure a Static IP Address on eth0

First, identify the available network connections:

```bash
nmcli connection show
```

On current Raspberry Pi OS versions, NetworkManager is generally used to manage network interfaces.

For this example, the Ethernet interface (`eth0`) will use the following static IP address:

- IP Address: `192.168.0.10`
- Subnet Mask: `255.255.255.0`
- CIDR: `/24`

Find the Ethernet connection name using:

```bash
nmcli connection show
```

Configure the connection (replace `Wired connection 1` with your actual connection name):

```bash
sudo nmcli connection modify "Wired connection 1" \
ipv4.method manual \
ipv4.addresses 192.168.0.10/24 \
ipv4.gateway "" \
ipv4.dns ""
```

Activate the connection:

```bash
sudo nmcli connection up "Wired connection 1"
```

**Note:** This example assumes that `eth0` is a dedicated network for connected clients and does not need to provide the default internet gateway. If `eth0` is connected to your main router, configure the correct gateway and DNS instead.

## 5. Configure Wi-Fi (wlan0)

The Wi-Fi interface (`wlan0`) can be used to connect the Raspberry Pi to the internet.

There are two possible configurations:

- **DHCP (Automatic IP):** The router assigns an IP address automatically.
- **Static IP:** A fixed IP address is assigned to the Wi-Fi interface.

A DHCP reservation on the router is generally recommended if you want the Raspberry Pi to keep the same Wi-Fi IP address.

If you want to configure a static IP directly, first identify the Wi-Fi connection name:

```bash
nmcli connection show
```

Example static Wi-Fi configuration:

```bash
sudo nmcli connection modify "YOUR_WIFI_CONNECTION" \
ipv4.method manual \
ipv4.addresses 192.168.1.20/24 \
ipv4.gateway 192.168.1.1 \
ipv4.dns "192.168.1.1 1.1.1.1"
```

Activate the connection:

```bash
sudo nmcli connection up "YOUR_WIFI_CONNECTION"
```

**Important:** The example uses a separate subnet for Wi-Fi (`192.168.1.0/24`) and Ethernet (`192.168.0.0/24`). Adapt these addresses to your actual network topology. Do not assign conflicting IP addresses or configure two competing default gateways.

## 6. Check the Current IP Addresses

To view the network interfaces and their assigned IP addresses:

```bash
ip a
```

To display IPv4 addresses only:

```bash
ip -4 addr
```

## 7. Backup the Existing dnsmasq Configuration

If an existing configuration file is present, create a backup:

```bash
sudo mv /etc/dnsmasq.conf /etc/dnsmasq.conf.orig
```

If the file does not exist, continue to the next step.

## 8. Configure dnsmasq

Open the dnsmasq configuration file:

```bash
sudo nano /etc/dnsmasq.conf
```

Add the following configuration:

```ini
interface=eth0
bind-dynamic

dhcp-range=192.168.0.11,192.168.0.254,255.255.255.0,24h

dhcp-option=option:dns-server,192.168.0.10

address=/#/192.168.0.10

dhcp-leasefile=/var/lib/misc/dnsmasq.leases
```

### Configuration Explanation

| Parameter | Description |
|---|---|
| `interface=eth0` | Runs dnsmasq on the Ethernet interface. |
| `bind-dynamic` | Binds dnsmasq to the specified interface dynamically. |
| `dhcp-range` | Defines the IP address range distributed to clients. |
| `dhcp-option` | Specifies the Raspberry Pi as the DNS server for clients. |
| `address=/#/192.168.0.10` | Redirects all DNS domain queries to the Raspberry Pi IP address. |
| `dhcp-leasefile` | Stores DHCP lease information. |

**Important:** The `address=/#/192.168.0.10` setting redirects all DNS queries to the Raspberry Pi. This is useful for captive portal or local DNS redirection scenarios, but it is not a normal DNS configuration for unrestricted internet browsing.

## 9. Test the dnsmasq Configuration

Before starting the service, check the configuration for errors:

```bash
sudo dnsmasq --test
```

If the configuration is correct, dnsmasq should report:

```text
dnsmasq: syntax check OK.
```

## 10. Enable and Start dnsmasq

Enable dnsmasq to start automatically at boot:

```bash
sudo systemctl enable dnsmasq
```

Start the service:

```bash
sudo systemctl start dnsmasq
```

Check the service status:

```bash
sudo systemctl status dnsmasq
```

## 11. Restart dnsmasq

After making configuration changes, restart the service:

```bash
sudo systemctl restart dnsmasq
```

Check the service again:

```bash
sudo systemctl status dnsmasq
```

Note: DHCP clients connected to the Ethernet network may temporarily lose their network connection while dnsmasq restarts.
