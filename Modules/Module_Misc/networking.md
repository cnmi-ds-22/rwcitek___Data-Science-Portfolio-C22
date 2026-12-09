# Linux Networking Quick-Start Reference

This guide covers 20 practical commands organized around hardware devices, MAC addresses, IP addresses, ports, and processes listening on sockets.

## Setup

On Ubuntu, be sure these packages are installed.

```bash
apt-get update
apt-get install -y pciutils usbutils ethtool netcat-openbsd
```

## 1. Hardware Devices & Drivers

### 1. List network interfaces via `ip`
Shows a compact view of interfaces (`lo`, `eth0`, `enp...`, `wlan0`), link state (`UP`/`DOWN`), and flags.

```bash
ip -br link
```

### 2. Inspect PCI network hardware without extra tools
Shows physical PCIe NIC model, vendor/device IDs, kernel driver in use, and loaded kernel module.

```bash
lspci -nnk | grep -A 3 -iE 'network|ethernet|wireless'
```

### 3. Inspect USB network adapters
Shows attached USB devices, including USB-to-Ethernet or USB Wi-Fi adapters.

```bash
lsusb
```

### 4. Check interface driver and firmware info
Shows driver name, driver version, firmware version, and bus info for interface `eth0` (replace `eth0` with your interface name).

```bash
ethtool -i eth0
```

### 5. Query `/sys/` directly for physical vs. virtual interfaces
Shows the underlying `/sys/devices/` hardware path for physical NICs versus `virtual` for loopback, bridges, or veth pairs.

```bash
for d in /sys/class/net/*; do echo "$(basename "$d"): $(readlink -f "$d/device" 2>/dev/null || echo virtual)"; done
```

---

## 2. MAC Addresses

### 6. Show MAC (link-layer) addresses for all interfaces
Shows interface name, state, and Layer 2 MAC address (`link/ether` or `link/loopback`).

```bash
ip -br link show
```

### 7. Read a single interface's MAC address from `/sys/`
Shows the hardware MAC address string directly from sysfs.

```bash
cat /sys/class/net/eth0/address
```

### 8. View the ARP / neighbor table (IP-to-MAC mappings)
Shows nearby IPv4/IPv6 addresses on the local segment, their resolved MAC addresses, and reachability states (`REACHABLE`, `STALE`, `DELAY`).

```bash
ip neigh show
```

### 9. Check permanent vs. active MAC address
Shows the burned-in permanent MAC address on the NIC even if a temporary or spoofed MAC is active.

```bash
ethtool -P eth0
```

---

## 3. IP Addresses & Routing

### 10. Show IPv4 and IPv6 addresses per interface
Shows interface names, states, and assigned CIDR addresses (such as `192.168.1.50/24` or `10.0.0.5/8`).

```bash
ip -br addr show
```

### 11. Inspect detailed address attributes (scope, lifetime, broadcast)
Shows full IPv4/IPv6 configuration for `eth0`, including dynamic/static flags and preferred/valid lifetimes.

```bash
ip addr show dev eth0
```

### 12. Show the routing table and default gateway
Shows destination subnets, default gateway (`default via ...`), outgoing interface (`dev ...`), and preferred source IP (`src ...`).

```bash
ip route show
```

### 13. Check which interface and source IP Linux picks for a target
Shows the exact route, gateway, source address, and outgoing device Linux would use to reach `1.1.1.1`.

```bash
ip route get 1.1.1.1
```

### 14. List local IP addresses only (handy for scripts)
Shows a space-separated list of non-loopback IP addresses assigned to the host.

```bash
hostname -I
```

---

## 4. Ports & Socket State

### 15. List all listening TCP and UDP ports
Shows listening (`LISTEN`) TCP sockets (`-t`) and UDP sockets (`-u`), numeric port numbers (`-n`), and owning processes (`-p`).

```bash
ss -tulnp
```

### 16. List only listening TCP sockets
Shows TCP listeners with local bind address (`0.0.0.0:22`, `127.0.0.1:8000`, `[::]:80`) and process details.

```bash
ss -tlpn
```

### 17. Inspect established connections and ports
Shows active TCP connections, local/remote `IP:port` pairs, and associated processes.

```bash
ss -tp state established
```

### 18. Test whether a remote host and TCP port are reachable
Tests whether a TCP connection succeeds or fails/times out on port `443` without sending application data.

```bash
nc -zv -w 3 example.com 443
```

---

## 5. Processes Listening on Sockets

### 19. Find which process is listening on a specific port (e.g., port `8080`)
Shows the exact listening socket, local address, PID, and process name bound to port `8080`.

```bash
ss -tlpn 'sport = :8080'
```

### 20. Inspect open network sockets and file descriptors by PID or command
Shows processes holding network sockets (`-i`), displaying numeric port numbers (`-P`), numeric hosts (`-n`), protocol, `IP:port` endpoints, and PIDs.

```bash
lsof -i -P -n
```

