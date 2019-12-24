Key data:

 * Example Si570 output clock on first card: 106.253 MHz

Performance doing ioread32 in a for-loop for BAR0 seems to be ~50 Mbit/s straight to the PCIe core

# Wireshark / tcpdump

libpcap defaults to DLT_FC2 which does not account for SOF/EOF which are included in fejkon - so you need to tell it that those are included.

Example:
```
tshark -i fc0 -y FC_2_WITH_FRAME_DELIMS
```