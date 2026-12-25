[All practicals](../README.md) · [LAN →](../lan/README.md)

# Build a Bluetooth personal area network in Packet Tracer

Pair one laptop and one tablet with the same smartphone. The goal is to recognize the difference between discovering a device, pairing with it and using it for internet access.

![Smartphone0 at the top with one dotted link to Laptop0 and another to Tablet PC0](images/pan.webp)

*Two links share one endpoint. There is no direct laptop-to-tablet link in this diagram.*

## 1. Place three devices

Open a new **Logical** workspace. Choose **End Devices** and add one **Smartphone-PT**, one **Laptop-PT** and one **TabletPC-PT**. Keep all three close together. No Ethernet cable, switch or Wi-Fi access point is required.

## 2. Make Smartphone0 discoverable

Open **Smartphone0 → Config → Bluetooth**. Switch **Port Status** to **On** and enable **Discoverable**. If your version puts Bluetooth controls under **Desktop**, use that panel.

## 3. Pair the two devices separately

1. Open **Laptop0 → Desktop → Bluetooth** and turn on the port.
2. Click **Discover**, select **Smartphone0**, then choose **Pair**. Approve the pairing request.
3. Open **Tablet PC0** and find **Bluetooth** under **Desktop** or **Config**. Turn it on, discover **Smartphone0** and pair with it.
4. If the tablet only offers a discoverable option, enable it and initiate discovery and pairing from the phone.

## 4. Verify the connections

Check the paired-device list on each client for Smartphone0. Compare the two dotted links with the diagram. If your version shows a separate connection control, check its state too. A saved pairing can remain after a radio is switched off.

| Symptom | Check |
|---|---|
| Phone is missing from discovery | Keep the devices close, enable both radios and make the phone discoverable. Scan again. |
| Only one link appears | Pair the second device independently. Verify its peer is the phone. |
| Paired but no internet | This exercise has no upstream service. Internet sharing needs an upstream connection and tethering. |

**Try it.** Turn off Bluetooth on Laptop0. Predict which link should remain active, then check the tablet. Turn the laptop radio back on and reconnect if needed.

<details>
<summary>Why can the tablet stay connected?</summary>

The tablet has its own link to the phone. Its traffic does not need the laptop. Pairing both clients with the same phone also does not establish that the phone routes packets between them.

</details>

Save the project as `pan.pkt`. For a separate tethering exercise, see [Cisco Networking Academy’s wireless technology lab](https://www.netacad.com/authoring-resources/courses/ff9e491c-49be-4734-803e-a79e6e83dab1/8f653ec5-66c7-5ac7-80be-f6a3baaf4fb0/en-US/assets/13.5.2-packet-tracer---wireless-technology-exploration---physical-mode.pdf_en-US_57b3fb5d-ab85-4983-bb58-c5e144c878f1.pdf).

---

[All practicals](../README.md) · [LAN →](../lan/README.md)
