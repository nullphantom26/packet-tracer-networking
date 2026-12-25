[← PAN](../pan/README.md) · [All practicals](../README.md) · [WLAN →](../wlan/README.md)

# Build a four-PC LAN in Cisco Packet Tracer

Start with a blank workspace and connect four computers through one Ethernet switch. By the end, you’ll be able to send a ping between any two PCs and explain why this network works without a router.

![PC0, PC1, PC2 and PC3 each have one wired connection to a central Cisco 2960-24TT switch named Switch0.](images/lan-topology.webp)

This is a **star topology**. Each black line represents one Ethernet cable. The switch sits at the center and forwards frames between the PCs. The screenshot shows the layout. The port numbers and IPv4 addresses below are a suggested configuration you can use to build it.

## 1. Add the devices

Open Cisco Packet Tracer, choose **File → New** and work in the **Logical** workspace. Use the device panel at the bottom left.

| Item | Quantity | Where to find it |
| --- | ---: | --- |
| Cisco 2960-24TT switch | 1 | Network Devices → Switches → 2960 |
| PC-PT | 4 | End Devices → PC |
| Copper straight-through cable | 4 | Connections (lightning bolt) → Copper Straight-Through |

Place **Switch0** near the top center. Arrange **PC0**, **PC1**, **PC2** and **PC3** underneath it from left to right. Keep the switch at its default settings. All four access ports belong to the same VLAN by default.

## 2. Connect each PC to the switch

Select **Copper Straight-Through**. Click **PC0**, choose **FastEthernet0**, then click **Switch0** and choose **FastEthernet0/1**. Select the cable again for each remaining row.

| PC | PC interface | Switch0 interface |
| --- | --- | --- |
| PC0 | FastEthernet0 | FastEthernet0/1 |
| PC1 | FastEthernet0 | FastEthernet0/2 |
| PC2 | FastEthernet0 | FastEthernet0/3 |
| PC3 | FastEthernet0 | FastEthernet0/4 |

**Check the links.** The orange indicators beside Switch0 in the image can appear while ports initialize. Stay in **Realtime** mode and wait for both ends of each link to turn green. Green indicates a working link. The PCs still need IP addresses.

## 3. Assign static IPv4 addresses

Click **PC0 → Desktop → IP Configuration**. Select **Static** under IPv4. Enter `192.168.1.10` in **IPv4 Address** and `255.255.255.0` in **Subnet Mask**. Close the window and repeat for the other PCs using the table.

| PC | IPv4 address | Subnet mask |
| --- | --- | --- |
| PC0 | 192.168.1.10 | 255.255.255.0 |
| PC1 | 192.168.1.11 | 255.255.255.0 |
| PC2 | 192.168.1.12 | 255.255.255.0 |
| PC3 | 192.168.1.13 | 255.255.255.0 |

Leave **Default Gateway** and **DNS Server** blank or at their default `0.0.0.0` values.

- **Why these addresses?** The mask puts all four PCs in the same subnet, `192.168.1.0/24`. Each PC needs a unique address. The last numbers 10 through 13 make them easy to track.
- **Why no gateway?** The PCs communicate directly within this subnet. A gateway is needed to reach another network.
- **Why no DNS?** You’ll test with numeric IP addresses.
- **Does the switch need an IP?** No. It forwards Ethernet frames using MAC addresses. No switch CLI configuration is required for this exercise.

## 4. Test your LAN

Open **PC0 → Desktop → Command Prompt** and run each command separately.

```text
ipconfig
ping 192.168.1.11
ping 192.168.1.12
ping 192.168.1.13
```

First, confirm that PC0 shows `192.168.1.10` and the correct mask. Then look for replies from PC1, PC2 and PC3. If the first request times out while PC0 learns a destination’s MAC address, repeat the ping.

For a second check, open **PC3 → Desktop → Command Prompt** and run `ping 192.168.1.10` to reach PC0.

## 5. Troubleshoot and save

| What you see | What to check |
| --- | --- |
| A link stays red | Check device power, the copper straight-through cable and the selected Ethernet ports. |
| Only one PC fails to reply | Open that PC’s IP Configuration. Check its cable, address and mask against the tables. |
| All three pings fail | Check PC0’s link and IPv4 settings first. Confirm that all four PCs have unique addresses. |

Once the PCs can reach each other, choose **File → Save As** and save the topology as `lan.pkt`.

<details>
<summary>Optional · Watch ARP and ICMP in Simulation mode</summary>

On a fresh topology, switch to **Simulation** before the first ping. In **Edit Filters**, select only **ARP** and **ICMP**. Ping PC3 from PC0 and use **Capture/Forward** to advance one event at a time.

1. PC0 broadcasts an ARP request asking which device owns `192.168.1.13`. Switch0 forwards it to the other three PCs.
2. PC3 replies with its MAC address.
3. PC0 sends an ICMP Echo Request to PC3. PC3 returns an Echo Reply.

If you see only ICMP, PC0 may already have PC3’s MAC address cached. Run `arp -a` on PC0 to check.

</details>

---

[← PAN](../pan/README.md) · [All practicals](../README.md) · [WLAN →](../wlan/README.md)
