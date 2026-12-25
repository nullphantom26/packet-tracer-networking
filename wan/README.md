[← MAN](../man/README.md) · [All practicals](../README.md)

![Three sites. One WAN. Follow a ping across two serial links.](images/cover.svg)

# Build a three-site WAN in Cisco Packet Tracer

**Can a packet cross the middle office without touching its switch?** Look at the diagram and predict the path from PC0 to PC5. Then change the destination to PC2. Only one of those pings needs Switch1.

[Build the topology](#1-place-the-equipment) · [Configure the routers](#4-check-clocking-and-configure-routing) · [Test the paths](#5-verify-one-segment-at-a-time)

![Router0, Router1 and Router2 joined by two serial links. Each router serves a switch and two PCs.](images/wan-topology.webp)

*The screenshot shows the device layout. The port assignments, DCE ends and IP addresses below are a reproducible example. The red lines represent serial cables. Check interface status to determine whether a link is operational.*

## 1. Place the equipment

Start with **File → New** in the Logical workspace. Arrange three columns from left to right.

| Packet Tracer selection | Quantity | Purpose |
|---|---:|---|
| Network Devices → Routers → 2911 | 3 | Router0, Router1 and Router2 |
| Network Devices → Switches → 2960 | 3 | One 2960-24TT per office |
| End Devices → PC-PT | 6 | Two clients per office |
| Router Physical tab → HWIC-2T | 3 | Serial interfaces |
| Connections → Serial DCE | 2 | Interoffice links |
| Connections → Copper Straight-Through | 9 | Three uplinks and six PC connections |

## 2. Install the cards and connect the cables

1. In the **Physical** tab of each 2911, switch off the router. Install one **HWIC-2T** in slot 0, then switch it back on. Each card supplies two serial ports. Router1 needs both.
2. Under **Connections**, select **Serial DCE**. Click **Router1 first** for each cable. Connect Router1 **S0/0/0** to Router0 **S0/0/0**, then Router1 **S0/0/1** to Router2 **S0/0/0**.
3. Use copper straight-through cables from each router’s **Gi0/0** to its local switch’s **Gi0/1**. On each switch, connect **Fa0/1** and **Fa0/2** to the two PCs’ **FastEthernet0** ports, in ascending PC order. Leave the switches at their defaults.

## 3. Assign addresses

Each LAN uses a /24. Each serial link uses a separate /30, which has two usable host addresses. These private ranges make it easy to distinguish LAN traffic from router links.

| Link | Subnet | First endpoint | Second endpoint |
|---|---|---|---|
| Left | 10.0.0.0/30 | Router0 S0/0/0 · 10.0.0.1 | Router1 S0/0/0 · 10.0.0.2 |
| Right | 10.0.0.4/30 | Router1 S0/0/1 · 10.0.0.5 | Router2 S0/0/0 · 10.0.0.6 |

The /30 mask is `255.255.255.252`. The first link ends at broadcast address `10.0.0.3`. The next block starts at network address `10.0.0.4`, so the next usable address is `10.0.0.5`.

On each PC, choose **Desktop → IP Configuration → Static**. Set the mask to `255.255.255.0` and leave DNS blank. Use the local router’s Gi0/0 address as the gateway.

| PC | Local switch | IPv4 address | Default gateway |
|---|---|---|---|
| PC0 | Switch0 | 192.168.10.10 | 192.168.10.1 |
| PC1 | Switch0 | 192.168.10.11 | 192.168.10.1 |
| PC2 | Switch1 | 192.168.20.10 | 192.168.20.1 |
| PC3 | Switch1 | 192.168.20.11 | 192.168.20.1 |
| PC4 | Switch2 | 192.168.30.10 | 192.168.30.1 |
| PC5 | Switch2 | 192.168.30.11 | 192.168.30.1 |

## 4. Check clocking and configure routing

Open **CLI** on each router. Answer `no` if asked to enter the initial configuration dialog. Run `enable` and then `show ip interface brief` to check interface names. If your module uses another slot, substitute the displayed names throughout.

On Router1, run `show controllers serial 0/0/0` and `show controllers serial 0/0/1`. Look for **DCE** on each. The DCE end provides timing on a back-to-back serial cable. If a link is reversed, move its `clock rate 64000` command to the DCE end of that link. Leave the default HDLC encapsulation on both ends.

Router0 and Router2 each have one way out. A default route sends unknown destinations to Router1. Router1 already knows its middle LAN and both serial networks. It needs two specific routes, one for each outer LAN.

From the privileged prompt, skip the initial `enable` line. For separate command files, use [Router0](configs/Router0.txt), [Router1](configs/Router1.txt) and [Router2](configs/Router2.txt).

### Router0

```text
enable
configure terminal
hostname Router0
interface GigabitEthernet0/0
ip address 192.168.10.1 255.255.255.0
no shutdown
exit
interface Serial0/0/0
ip address 10.0.0.1 255.255.255.252
no shutdown
exit
ip route 0.0.0.0 0.0.0.0 10.0.0.2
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
interface Serial0/0/0
ip address 10.0.0.2 255.255.255.252
clock rate 64000
no shutdown
exit
interface Serial0/0/1
ip address 10.0.0.5 255.255.255.252
clock rate 64000
no shutdown
exit
ip route 192.168.10.0 255.255.255.0 10.0.0.1
ip route 192.168.30.0 255.255.255.0 10.0.0.6
end
```

### Router2

```text
enable
configure terminal
hostname Router2
interface GigabitEthernet0/0
ip address 192.168.30.1 255.255.255.0
no shutdown
exit
interface Serial0/0/0
ip address 10.0.0.6 255.255.255.252
no shutdown
exit
ip route 0.0.0.0 0.0.0.0 10.0.0.5
end
```

## 5. Verify one segment at a time

Run `show ip interface brief` and `show ip route` on each router. Check that the interfaces you used are **up/up**. Look for **S*** on the two edge routers and **S** routes to 192.168.10.0/24 and 192.168.30.0/24 on Router1.

Use **Desktop → Command Prompt** on PCs and the **CLI** on routers. Stop at the first failed check.

| From | Command | What it checks |
|---|---|---|
| PC0 | `ping 192.168.10.11` | Local switching |
| PC0 | `ping 192.168.10.1` | Left gateway |
| Router1 | `ping 10.0.0.1` | Left serial link |
| Router1 | `ping 10.0.0.6` | Right serial link |
| PC0 | `ping 192.168.20.10` | Middle office and return route |
| PC0 | `ping 192.168.30.11` | Both serial links and the far LAN |
| PC5 | `ping 192.168.10.10` | A connection initiated from the right office |
| PC0 | `tracert 192.168.30.11` | Expected path through Router0, Router1 and Router2 to PC5 |

Repeat the first ping if ARP resolution causes an initial timeout. 

### Two pings, two paths

Switch to **Simulation**, filter for **ARP** and **ICMP**, then run these commands one at a time from PC0. Use **Capture/Forward** to watch which port Router1 chooses.

```text
ping 192.168.30.11
ping 192.168.20.10
```

<details>
<summary><strong>Reveal the paths and check your prediction</strong></summary>

| Destination | Echo request path | Router1 exits through |
|---|---|---|
| PC5 | PC0 → Switch0 → Router0 → Router1 → Router2 → Switch2 → PC5 | Serial0/0/1 |
| PC2 | PC0 → Switch0 → Router0 → Router1 → Switch1 → PC2 | Gi0/0 |

PC0 resolves its gateway’s MAC address for both destinations. Router1 sends traffic for PC5 straight out its second serial interface. Only the packet for PC2 leaves Router1 through the middle office’s Ethernet port.

</details>

## 6. Troubleshoot and save

| Symptom | Check |
|---|---|
| Serial port missing | Check the module and slot with the router powered off. |
| Administratively down | Enter interface configuration and use `no shutdown`. |
| Serial interface up, protocol down | Check DCE timing, peer status and matching encapsulation. |
| Neighbors reply but remote PCs fail | Check the PCs’ gateways, the edge default routes and both Router1 static routes. |
| PC0 reaches the middle site only | Check Router1’s route via 10.0.0.6, Router2’s default via 10.0.0.5 and PC5’s gateway. |

On all three routers, run `copy running-config startup-config` and accept the destination filename. Save the topology with **File → Save As → wan.pkt**.

---

[← MAN](../man/README.md) · [All practicals](../README.md)
