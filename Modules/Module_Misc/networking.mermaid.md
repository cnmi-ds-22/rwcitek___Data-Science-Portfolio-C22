```mermaid
flowchart LR
    subgraph HW["1. Hardware & Driver Layer"]
        NIC["Physical NIC or Virtual Device<br/>(PCIe / USB / bridge / veth)"]
        DRV["Kernel Driver & netdev<br/>(/sys/class/net, ethtool)"]
    end

    subgraph L2["2. Link Layer (Layer 2)"]
        MAC["MAC Address<br/>(e.g. 52:54:00:12:34:56)"]
        ARP["ARP / Neighbor Table<br/>(IP-to-MAC mapping via ip neigh)"]
    end

    subgraph L3["3. Network Layer (Layer 3)"]
        IP["IPv4 / IPv6 Address & Subnet<br/>(e.g. 192.168.1.50/24)"]
        RT["Routing Table & Gateway<br/>(ip route show / get)"]
    end

    subgraph L4["4. Transport Layer (Layer 4)"]
        SOCK["Socket Tuple<br/>(Protocol + Local IP + Port)"]
        PORT["Port Number<br/>(e.g. TCP :8080, UDP :53)"]
    end

    subgraph US["5. User Space"]
        PROC["Listening Process<br/>(PID, /proc/PID/fd, ss -tlpn, lsof)"]
    end

    NIC --> DRV
    DRV --> MAC
    MAC <--> ARP
    MAC --> IP
    IP --> RT
    IP --> SOCK
    PORT --> SOCK
    SOCK <--> PROC
```
