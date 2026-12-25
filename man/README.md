[← WLAN](../wlan/README.md) · [All practicals](../README.md) · [WAN →](../wan/README.md)

# Build a Metropolitan Area Network (MAN) in Cisco Packet Tracer

Connect two offices in different parts of the same city and follow a packet from PC0 to PC2. The city-wide scope makes this a MAN scenario. A direct Ethernet link stands in for the metro service between sites. The provider’s internal equipment is outside the simulation.

![Left site with Router0, Switch1, PC0 and PC1 connected over a metro link to Router1, Switch0, PC3 and PC2](images/man-topology.webp)

*The diagram shows the device layout. The ports and IP addresses below are an example you can use to recreate it.*

## 1. Place and cable the devices

In **File → New → Logical**, add two **2911** routers from **Network Devices → Routers**, two **2960** switches from **Network Devices → Switches**, and four **PC-PT** computers from **End Devices**. Place Switch1 on the left and Switch0 on the right to match the image.

Open **Connections** (lightning bolt). Choose a cable, click the first device and port, then the second device and port. Fa means FastEthernet and Gi means GigabitEthernet.

| From | To | Copper cable |
|---|---|---|
| PC0 Fa0 | Switch1 Fa0/1 | Straight-through |
| PC1 Fa0 | Switch1 Fa0/2 | Straight-through |
| Switch1 Gi0/1 | Router0 Gi0/0 | Straight-through |
| Router0 Gi0/1 | Router1 Gi0/1 | Cross-over |
| Router1 Gi0/0 | Switch0 Gi0/1 | Straight-through |
| PC3 Fa0 | Switch0 Fa0/1 | Straight-through |
| PC2 Fa0 | Switch0 Fa0/2 | Straight-through |

Leave both switches at their defaults. The router links may stay red until you enable the interfaces in step 3.

## 2. Plan three subnets and configure the PCs

Each site has its own /24 LAN. The router link uses `10.0.0.0/30` (mask `255.255.255.252`). It has exactly two usable addresses, `10.0.0.1` and `10.0.0.2`. The network address is `10.0.0.0` and the broadcast address is `10.0.0.3`.

On each PC, open **Desktop → IP Configuration → Static**. Set the subnet mask to `255.255.255.0` and enter the values below. Leave DNS blank.

| PC | IPv4 address | Default gateway |
|---|---|---|
| PC0 | 192.168.10.10 | 192.168.10.1 |
| PC1 | 192.168.10.11 | 192.168.10.1 |
| PC2 | 192.168.20.10 | 192.168.20.1 |
| PC3 | 192.168.20.11 | 192.168.20.1 |

The gateway is the router interface on the PC’s own LAN. For example, PC0 sends traffic for PC2 to `192.168.10.1`. The transit address belongs to a different subnet.

## 3. Configure both routers

Open each router’s **CLI** tab. If prompted for the initial configuration dialog, answer `no` and press Enter to reach the prompt. Use the matching block on each fresh router. Plain-text copies are available for [Router0](configs/Router0.txt) and [Router1](configs/Router1.txt).

### Router0

```text
enable
configure terminal
hostname Router0
interface GigabitEthernet0/0
ip address 192.168.10.1 255.255.255.0
no shutdown
exit
interface GigabitEthernet0/1
ip address 10.0.0.1 255.255.255.252
no shutdown
exit
ip route 192.168.20.0 255.255.255.0 10.0.0.2
end
```

### Router1

```text
enable
configure terminal
hostname Router1
interface GigabitEthernet0/0
ip address 192.168.20.1 255.255.255.0
no shutdown
exit
interface GigabitEthernet0/1
ip address 10.0.0.2 255.255.255.252
no shutdown
exit
ip route 192.168.10.0 255.255.255.0 10.0.0.1
end
```

## 4. Check both directions

The command `ip route` takes a destination network, its mask and a next hop. Router0 uses Router1’s transit address to reach the right LAN. Router1 needs its own route back to the left LAN so the reply can reach PC0.

Run these commands at the privileged prompt on **both routers**.

```text
show ip interface brief
show ip route
```

Look for **up/up** on Gi0/0 and Gi0/1. The routing table should mark the two directly connected networks with `C` and the remote LAN with `S`.

| Test from | Command | What it checks |
|---|---|---|
| PC0 | `ping 192.168.10.11` | Local switching |
| PC0 | `ping 192.168.10.1` | Left gateway |
| Router0 | `ping 10.0.0.2` | Router-to-router link |
| PC2 | `ping 192.168.20.1` | Right gateway |
| PC0 | `ping 192.168.20.10` | End-to-end request and reply |
| PC2 | `ping 192.168.10.10` | Traffic initiated from the right LAN |
| PC0 | `tracert 192.168.20.10` | Router hops to PC2 |

Use **Desktop → Command Prompt** on PCs and **CLI** on routers. Repeat a ping if the first packet times out during ARP resolution.

## 5. Find a fault and save the network

- **Administratively down** — Enter the affected interface in configuration mode and run `no shutdown`.
- **Local tests pass but the router-to-router ping fails** — Check both Gi0/1 ports, the crossover cable and the /30 masks.
- **Both gateways and the metro link work but PC0 cannot reach PC2** — Compare both static routes and both PC gateways with the plan. A missing return route can cause a timeout even when the request reaches PC2.

In **Simulation** mode, filter for **ARP** and **ICMP** and ping PC2 from PC0. Use **Capture/Forward** to compare the inbound and outbound frames at Router0. The Ethernet addresses change, the IP endpoints stay the same and the IP TTL decreases by one.

On each router, run `copy running-config startup-config` and press Enter to accept the destination filename. Then choose **File → Save As** and save the project as `man.pkt`.

---

[← WLAN](../wlan/README.md) · [All practicals](../README.md) · [WAN →](../wan/README.md)
