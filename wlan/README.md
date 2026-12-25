[← LAN](../lan/README.md) · [All practicals](../README.md) · [MAN →](../man/README.md)

# Build a wireless LAN in Cisco Packet Tracer

Connect two laptops, a phone and a tablet to one access point. Then check two things separately. Can each device join the Wi-Fi network? Can the devices exchange IP packets?

![Access Point0 linked wirelessly to Laptop0, Laptop1, Smartphone0 and Tablet PC0](images/wlan-topology.webp)

*The dotted links show wireless associations. The SSID, security settings and addresses below are examples for recreating this topology.*

## 1. Place five devices

Open **File → New** and select **Logical**. Use the device panel at the bottom left.

| Where to look | Device | Quantity | Position |
|---|---|---:|---|
| Network Devices → Wireless Devices | AccessPoint-PT | 1 | Top center |
| End Devices | Laptop-PT | 2 | Left and lower left |
| End Devices | Smartphone-PT | 1 | Lower right |
| End Devices | TabletPC-PT | 1 | Right |

Choose the standalone **AccessPoint-PT**. It bridges wireless traffic between clients. No cables, switch or router are needed for this local exercise. There is no internet connection or DHCP server in this design.

## 2. Check the laptop adapters

Open **Laptop0 → Config**. If **Wireless0** is available, skip the hardware change. Otherwise:

1. Select **Physical** and turn the laptop off using its power button.
2. Drag the Ethernet module out of its slot and back to the module list.
3. Drag **WPC300N** into the empty slot, then turn the laptop on.
4. Confirm **Config → Wireless0** is available. Repeat the check on **Laptop1**.

The phone and tablet already have wireless interfaces.

## 3. Configure the access point

Select **Access Point0 → Config → Port 1**. Look for the interface with the SSID field if your version labels it differently.

| Setting | Value for this exercise |
|---|---|
| Port Status | On |
| SSID | `Phantom-WLAN` |
| Channel | 6 |
| Authentication | WPA2-PSK |
| Encryption | AES |
| Pass Phrase | Choose a lab-only passphrase, such as `Orbit-Lab-4729` |

Use the same passphrase on all four clients. The example is public, so keep it out of real Wi-Fi configurations.

## 4. Join the WLAN

On **each** device, open **Config → Wireless0**. Turn the port on, enter `Phantom-WLAN` exactly, choose **WPA2-PSK** and **AES**, then enter the matching passphrase.

If a laptop uses **Desktop → PC Wireless**, open **Connect**, refresh the network list, select **Phantom-WLAN** and enter the key. On the phone and tablet, use **Wireless0** for this exercise and disable the cellular interface if active.

In **Realtime** mode, allow a few seconds for the dotted links to appear. Packet Tracer can hide wireless links, so check the interface status too.

## 5. Give each client a unique address

Select **Static** under **IP Configuration** on **Config → Wireless0**. On laptops you can also use **Desktop → IP Configuration** and select **Wireless0**.

| Client | IPv4 address | Subnet mask |
|---|---|---|
| Laptop0 | 192.168.10.10 | 255.255.255.0 |
| Laptop1 | 192.168.10.11 | 255.255.255.0 |
| Smartphone0 | 192.168.10.12 | 255.255.255.0 |
| Tablet PC0 | 192.168.10.13 | 255.255.255.0 |

All four clients share the subnet `192.168.10.0/24`. Leave **Default Gateway** and **DNS Server** blank or at `0.0.0.0`. The exercise uses local IP addresses only. The access point does not act as a gateway.

## 6. Verify all three destinations

Open **Laptop0 → Desktop → Command Prompt**. Run each line separately.

```text
ipconfig
ping 192.168.10.11
ping 192.168.10.12
ping 192.168.10.13
arp -a
```

Confirm Laptop0 has `192.168.10.10`. Look for replies from the other laptop, phone and tablet, in that order. Repeat a ping if the first packet times out during address resolution. Compare the IP-to-MAC mappings in the ARP cache with the addresses above.

**Optional packet walkthrough.** Before the first ping, switch to **Simulation**, filter for **ARP** and **ICMP**, and ping the tablet. Use **Capture/Forward** to follow the ARP request and reply, then the ICMP Echo Request and Echo Reply through the access point. A cached MAC address can make the ARP exchange unnecessary.

## Troubleshooting

| Symptom | First check |
|---|---|
| Laptop has only FastEthernet0 | Power it off and install the wireless module. |
| One client cannot join | Compare the SSID, authentication, encryption and passphrase with Port 1. |
| Wi-Fi connects but the address is 169.254.x.x | Select Static. This topology has no DHCP server. |
| One destination never replies | Verify its IP, subnet mask, interface and association. Check for duplicate IPs. |
| Local pings work but websites do not | This is expected. The topology has no upstream router or internet service. |

Choose **File → Save As** and save your project as `wlan.pkt`.

---

[← LAN](../lan/README.md) · [All practicals](../README.md) · [MAN →](../man/README.md)
