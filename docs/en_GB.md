# Manual Installation Guide for **AmneziaWG** on **VPS**

A detailed guide on manually installing and running the AmneziaWG protocol on a server with configuration files set up on both the server and client sides, without any installation scripts, data transfers, or SSH keys from your VPS. Everything is compiled and set up by hand.

> [!IMPORTANT]
> This guide assumes exclusive configuration of the amneziawg protocol without the ability to switch to Xray / OpenVPN / Hysteria / SOCKS5 or any other alternatives that Amnezia offers through its client.

## Prerequisites

It is assumed that by the time you start reading this manual, you have chosen a hosting provider, paid for VPS rental, and your server is basically configured (you have a stable connection via password / SSH and there is a user with `sudo` privileges) and ready for software installation.

> [!NOTE]
> In this guide, installation will be performed on a VPS with a preinstalled and configured Debian 12 distribution. If you have a different distribution - commands may differ, it is recommended to carefully double-check them as you progress through the manual.

## Installing Required Packages

If you have a clean server, you can use this [article](https://habr.com/ru/articles/756804/) to configure your VPS for basic security.

After that, return here and install and update the packages we need:
```
sudo apt update && sudo apt upgrade -y
sudo apt install -y nano make git build-essential
```

After updating, you need to enable packet forwarding between network interfaces by making changes to the configuration file. Open the file with the command:
```
sudo nano /etc/sysctl.conf
```

Add the line `net.ipv4.ip_forward = 1` to the end of the file. Save with `Ctrl + O` and exit with `Ctrl + X`.

Apply the changes with the command:
```
sudo sysctl -p
```

AmneziaVPN uses amneziawg as its default protocol, which is a WireGuard module with traffic obfuscation. It can be installed in several ways: by building and running the Go implementation in Userspace (or in a Docker image) or by compiling a module that will run at the OS kernel level. The second method provides better performance since the module will be directly integrated into the system kernel, but the first method supports newer versions of the protocol, such as AmneziaWG 2.0, which can mimic the QUIC protocol.

> [!NOTE]
> Which installation method to choose? The answer depends on your needs. The guide will cover both options, but note that the manual will not cover obfuscation parameter configuration for protocol version 2.0. You can learn more about them in this [article](https://habr.com/ru/companies/amnezia/articles/1014636/).

## Method 1: Installing amneziawg-go

AmneziaVPN uses its own amneziawg-go protocol, which is a fork of [wireguard-go](https://github.com/WireGuard/wireguard-go) with the ability to configure additional WireGuard traffic packet encryption parameters in configuration files. Since this implementation is written in Go, we need to install Go on our server to compile the source files.

To install the appropriate Go archive, you need to know your server's CPU architecture. To determine this characteristic, use the command:
```
uname -m
```

The output should be something like: **x86_64**. If the console output differs, use Google to find the link to the current Go archive based on your CPU architecture. If the output matches, download the Go archive with the following commands:
```
sudo apt install -y wget
cd ~ && mkdir go && cd go
wget https://go.dev/dl/go1.24.4.linux-amd64.tar.gz
sudo tar -C /usr/local -xzf go1.24.4.linux-amd64.tar.gz
```

> [!TIP]
> Note that over time the protocol codebase may be updated and you might need a different version of Go than the one current at the time of writing this manual. This can be checked in the first line of the Dockerfile in the amneziawg-go [repository](https://github.com/amnezia-vpn/amneziawg-go/blob/master/Dockerfile). As of today, the current version is 1.24.4.

Now you need to define environment variables for Go:
```
sudo nano ~/.bashrc
```

Add the following lines to the end of the file:
```
export GOROOT=/usr/local/go
export GOPATH=$HOME/go
export PATH=$PATH:$GOROOT/bin:$GOPATH/bin
```

Save with `Ctrl + O` and exit with `Ctrl + X`.

Apply the changes from the configuration file with the command:
```
source ~/.bashrc
```

Check that everything works with the command:
```
go version
```

Expected output:
```
go version go1.24.4 linux/amd64
```

Now using Go, we can compile the protocol source code. Create a folder for the source code and enter it, then clone the amneziawg-go protocol source code using git:
```
cd ~ && mkdir amneziawg-go && cd amneziawg-go
git clone https://github.com/amnezia-vpn/amneziawg-go .
```

Compile the source code with the command:
```
make
```

Move the compiled binary file to the _/usr/local/bin/_ directory:
```
sudo mv amneziawg-go /usr/local/bin/
```

Grant execution permissions to the file:
```
sudo chmod +x /usr/local/bin/amneziawg-go
```

## Method 2: Installing amneziawg-linux-kernel-module

The AmneziaWG protocol can run inside the Linux kernel as an OS module written in C. This implementation is more low-level and, consequently, more performant. The module can be installed either using pre-built releases or by compiling all the source code manually. Let's consider both installation options.

### Method 2.1: Installing Pre-built Releases

Install the Amnezia kernel module by executing all commands in sequence:

> [!IMPORTANT]
> The commands used below are only relevant for the Debian distribution (it is recommended to double-check the current commands in the official repository README at the time of installation). Kernel installation commands for other distributions can be found in the official [repository](https://github.com/amnezia-vpn/amneziawg-linux-kernel-module).

```
sudo apt install -y software-properties-common python3-launchpadlib gnupg2 linux-headers-$(uname -r)

sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 57290828

echo "deb https://ppa.launchpadcontent.net/amnezia/ppa/ubuntu focal main" | sudo tee -a /etc/apt/sources.list

echo "deb-src https://ppa.launchpadcontent.net/amnezia/ppa/ubuntu focal main" | sudo tee -a /etc/apt/sources.list

sudo apt-get update

sudo apt-get install -y amneziawg
```

### Method 2.2: Manual Installation

To install the module manually, install the required packages and sources:
```
cd ~ && mkdir amneziawg-kernel && cd amneziawg-kernel
git clone https://github.com/amnezia-vpn/amneziawg-linux-kernel-module.git .
```

Update the Linux kernel and reboot the server (commands may differ if you have a different CPU architecture):
```
sudo apt update && sudo apt upgrade -y linux-image-amd64 linux-headers-amd64
sudo reboot
```

Install headers for the updated kernel:
```
sudo apt update
sudo apt install -y linux-headers-$(uname -r)
```

Create a symlink to the Linux kernel for the module sources:
```
cd ~/amneziawg-kernel/src
ln -s /path/to/kernel/source kernel
```

Compile the module:
```
make
```

Install the module:
```
sudo make install
```

### Post-Installation Actions

After installing the module manually or using pre-built releases, load the module into the system kernel:
```
sudo modprobe amneziawg
lsmod | grep amneziawg
```

To add the module to system autostart, execute:
```
echo "amneziawg" | sudo tee /etc/modules-load.d/amneziawg.conf
```

Now after the server reboots, the module will immediately load into the kernel and be available for use.

## Building the amneziawg-tools Utility Suite

After successfully installing the protocol itself, you need to install utilities for working with AmneziaWG, which contain the **awg** and **awg-quick** commands (analogous to **wg** and **wg-quick** in WireGuard):
```
cd ~ && mkdir amneziawg-tools && cd amneziawg-tools
git clone https://github.com/amnezia-vpn/amneziawg-tools.git .
```

Compile the utility suite source code with the command:
```
cd src && make
```

The expected compilation output should be as follows:
```
CC      wg.o
CC      config.o
CC      curve25519.o
CC      encoding.o
CC      genkey.o
CC      ipc.o
CC      pubkey.o
CC      set.o
CC      setconf.o
CC      show.o
CC      showconf.o
CC      terminal.o
LD      wg
```

Now install the utilities to the _/usr_ and _/etc_ directories for working with the protocol with the command:
```
sudo make install
```

Expected output:
```
'wg' -> '/usr/bin/awg'
'man/wg.8' -> '/usr/share/man/man8/awg.8'
'completion/wg.bash-completion' -> '/usr/share/bash-completion/completions/awg'
'wg-quick/linux.bash' -> '/usr/bin/awg-quick'
install: creating directory '/etc/amnezia'
install: creating directory '/etc/amnezia/amneziawg'
'man/wg-quick.8' -> '/usr/share/man/man8/awg-quick.8'
'completion/wg-quick.bash-completion' -> '/usr/share/bash-completion/completions/awg-quick'
'systemd/wg-quick.target' -> '/usr/lib/systemd/system/awg-quick.target'
'systemd/wg-quick@.service' -> '/usr/lib/systemd/system/awg-quick@.service'
```

## Configuring WireGuard Configuration

AmneziaWG uses WireGuard configuration files with additional parameters for traffic encryption.

<details>
<summary>Example WireGuard configuration template for AmneziaWG:</summary>

```ini
[Interface]
PrivateKey = <YOUR_PRIVATE_KEY>
Address = <YOUR_VPN_INTERFACE_IP>
DNS = 1.1.1.1 # Or your preferred DNS server

# AmneziaWG specific parameters (use your actual values)
Jc =
Jmin =
Jmax =
S1 =
S2 =
H1 =
H2 =
H3 =
H4 =

# PostUp: Commands executed after VPN interface (wg0) is up
PostUp = ip route add <YOUR_VPN_ENDPOINT_IP> via <YOUR_ETH0_GATEWAY_IP> dev eth0; \
         ip route del default via <YOUR_ETH0_GATEWAY_IP> dev eth0; \
         ip route add 0.0.0.0/0 dev wg0; \
         ip -6 route add ::/0 dev wg0

# PreDown: Commands executed before VPN interface (wg0) is taken down
PreDown = ip route del 0.0.0.0/0 dev wg0; \
          ip -6 route del ::/0 dev wg0; \
          ip route add default via <YOUR_ETH0_GATEWAY_IP> dev eth0; \
          ip route del <YOUR_VPN_ENDPOINT_IP> via <YOUR_ETH0_GATEWAY_IP> dev eth0

[Peer]
PublicKey = <YOUR_PEER_PUBLIC_KEY>
PresharedKey = <YOUR_PRESHARED_KEY>
AllowedIPs = 0.0.0.0/0, ::/0
Endpoint = <YOUR_VPN_ENDPOINT_IP>:<PORT>
PersistentKeepalive = 25
```

</details>
<br>

This is a standard configuration file for capturing and redirecting all traffic on the server into the tunnel. However, such a template overrides the standard network interface, which means that absolutely all packets to the server will pass through the WireGuard tunnel. If you use your VPS exclusively for Amnezia - this option may generally suit you, but it would still be better if UDP traffic from the client only passes through a specific subnet.

This way, we don't risk losing the ability to connect stably to the VPS via SSH (in case the configuration is invalid on first launch). Also, we will have the ability to receive and redirect traffic to other network interfaces (for example, to Xray running on the same server, or your own web server distributing some content).

Create a configuration file:
```
cd ~ && mkdir wg-config && cd wg-config
sudo touch wg0.conf
```

Now generate the required keys for the configuration. Amnezia replaces standard WireGuard utilities with its aliases, so the **wg** command becomes `awg`, and **wg-quick** becomes `awg-quick`.

Generate public and private keys into the corresponding files.

Server keys:
```
sudo awg genkey | tee server_privatekey | awg pubkey > server_publickey
```

Client keys:
```
sudo awg genkey | tee client_privatekey | awg pubkey > client_publickey
```

Preshared key (optional - it is an additional security measure and can be omitted in the configuration):
```
sudo awg genpsk
```

> [!NOTE]
> Key exchange follows this scheme: The server stores its private key (server_privatekey) and must know the client's public key (client_publickey). The client stores its private key (client_privatekey) and must know the server's public key (server_publickey). For additional protection, you can create an additional shared key (Preshared key) that will be shared between the server and client. When filling in server and client configurations, PrivateKey will always be the private key of the current party (for the server - the server's key, for the client - the client's key), and PublicKey will be the public key of the opposite party (for the server - the client's key, for the client - the server's key).

> [!TIP]
> <YOUR_VPN_ENDPOINT_IP> is the public IP address of the server that was provided by the VPS provider and sent to you by email (naturally, this data should not be lost by you). It can also be found with the command `sudo ip a` - the IP address will be specified in the line with your network interface (e.g., eth0). Note that on your server the network interface may differ and start with *ens*, *enp*, etc.

Edit the config on the server according to the example below (command for editing `sudo nano wg0.conf`):

```
[Interface]
Address = 10.200.200.1/24
ListenPort = <PORT>
PrivateKey = <SERVER_PRIVATE_KEY>

PostUp = iptables -I FORWARD 1 -i wg0 -j ACCEPT; iptables -I FORWARD 1 -o wg0 -j ACCEPT; iptables -t nat -I POSTROUTING 1 -s 10.200.200.0/24 -o eth0 -j MASQUERADE

PostDown = iptables -D FORWARD -i wg0 -j ACCEPT; iptables -D FORWARD -o wg0 -j ACCEPT; iptables -t nat -D POSTROUTING -s 10.200.200.0/24 -o eth0 -j MASQUERADE

S1 = 0
S2 = 0
Jc = 4
Jmin = 40
Jmax = 70
H1 = 1
H2 = 2
H3 = 3
H4 = 4

[Peer]
# Client 1
PresharedKey = <CLIENT_1_PRESHARED_KEY>
PublicKey = <CLIENT_1_PUBLIC_KEY>
AllowedIPs = 10.200.200.2/32

[Peer]
# Client 2
PresharedKey = <CLIENT_2_PRESHARED_KEY>
PublicKey = <CLIENT_2_PUBLIC_KEY>
AllowedIPs = 10.200.200.3/32
```

> [!IMPORTANT]
> Be sure to use your own PrivateKey, PublicKey, and PresharedKey keys! Using the keys provided in this guide increases the risk of their compromise. It is also desirable to replace the subnet address (10.200.200.0).

> [!IMPORTANT]
> Note that the **PostUp** and **PostDown** commands set NAT rules for the **wg0** interface. The configuration file name must match the name of the interface you bring up via `wg-quick` (for example, **wg0.conf** → interface **wg0**).

> [!NOTE]
> Each client is allocated its own IP address in the tunnel subnet specified in the server configuration, which is used on the client.

> [!TIP]
> The Jmax value should not exceed your MTU value. The **MTU** value can also be specified in the configuration (both on the server and client) as a key-value pair (MTU = 1280). If you have packet loss issues, adjust it manually or set it to 1280 if you don't want to spend much time on it. More details can be found in [this article](https://habr.com/ru/companies/amnezia/articles/807539/).

The client configuration will look as follows (corresponds to Client 1 configuration):

```
[Interface]
Address = 10.200.200.2/32
PrivateKey = <CLIENT_1_PRIVATE_KEY>
DNS = 1.1.1.1

S1 = 0
S2 = 0
Jc = 4
Jmin = 40
Jmax = 70
H1 = 1
H2 = 2
H3 = 3
H4 = 4

[Peer]
PublicKey = <CLIENT_1_PUBLIC_KEY>
PresharedKey = <CLIENT_1_PRESHARED_KEY>
Endpoint = <YOUR_VPN_ENDPOINT_IP>:<PORT>
AllowedIPs = 0.0.0.0/0
PersistentKeepalive = 25
```

## Starting AmneziaWG

Move the server config to the **/etc/amnezia/amneziawg/** directory:
```
sudo mv wg0.conf /etc/amnezia/amneziawg/
```

Start the protocol with the command:
```
sudo awg-quick up wg0
```

You can stop the process with the command:
```
sudo awg-quick down wg0
```

If during the process you encounter a warning like this:
```
/usr/bin/awg-quick: line 32: resolvconf: command not found
```

Then execute these commands to install the resolvconf package:
```
sudo apt install -y resolvconf
sudo systemctl status resolvconf
```

After starting AmneziaWG, view the IP routes table:
```
ip route show
```

Look for a line starting with 10.200.200.0/24:

If we now disconnect the AmneziaWG VPN tunnel with the command:
```
sudo awg-quick down wg0
```

Then the line with 10.200.200.0/24 should disappear, as well as the network interface, which will be removed by the **PostDown** command from **wg0.conf**.

> [!NOTE]
> If you have **ufw** or any other firewall installed, you need to open a port for UDP traffic to your server.

ufw configuration:
```
sudo ufw allow <PORT>/udp comment "amneziawg"
sudo systemctl restart ufw
sudo ufw reload
```

> [!NOTE]
> If you have **fail2ban** configured, add the subnet where Amnezia traffic is redirected (for reliability, you can also add client dedicated IPs) to the **ignoreip** rule.

To connect from a client, import the client configuration file into the Amnezia client application and test the connection. Enjoy!

## Appendix

### If you experience any issues after starting awg:

Useful **iptables** commands:

- List of network interfaces and their status: `ip link show`
- Display network interfaces: `ip addr show`
- Display routing table: `ip route show`
- Default route: `ip route show default`

---

Useful **amnezia-tools** commands (<INTERFACE_NAME> in the examples above is **wg0**):

- Status of created awg tunnels: `sudo awg show`
- Create a tunnel with configuration: `sudo awg-quick up <INTERFACE_NAME>`
- Disconnect a tunnel by interface name: `sudo awg-quick down <INTERFACE_NAME>`

---

To determine where the protocol is running: in userspace or in the OS kernel, you can check the module logs with the command `ip -d link show [CONF_FILENAME]`. If the output contains _tun type tun_ information - this means AmneziaWG is running through a tunnel in userspace, if the output shows the _amneziawg_ module - Amnezia is running from the kernel.

---

Start tracking UDP packets on a specific port (useful for understanding whether packets are reaching the server):

```
sudo tcpdump -n -i eth0 udp port [PORT] -vv
```

Try sending a test packet manually to check that the port is open for UDP traffic (Useful in conjunction with the previous packet tracking command on the server). Commands for _PowerShell_:

```powershell
$udpClient = New-Object System.Net.Sockets.UdpClient
$payload = [System.Text.Encoding]::ASCII.GetBytes("hello from client")
$udpClient.Send($payload, $payload.Length, "[YOUR_VPN_ENDPOINT_IP]", [AMNEZIA_PORT])
$udpClient.Close()
```

---

### Resources used in writing this manual

- https://habr.com/ru/articles/756804/
- https://habr.com/ru/companies/amnezia/articles/807539/
- https://habr.com/ru/companies/amnezia/articles/1014636/
- https://github.com/amnezia-vpn/amnezia-client/issues/850
- https://ruvds.com/ru/helpcenter/nastroyka-vpn-s-ispolzovaniem-wireguard/
- https://gist.github.com/lanceliao/5d2977f417f34dda0e3d63ac7e217fd6

### AmneziaVPN Service Source Code:

- [amneziawg-go protocol source code](https://github.com/amnezia-vpn/amneziawg-go)
- [amneziawg-linux-kernel-module source code](https://github.com/amnezia-vpn/amneziawg-linux-kernel-module)
- [AmneziaWG utilities](https://github.com/amnezia-vpn/amneziawg-tools)
