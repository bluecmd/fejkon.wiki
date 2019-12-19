Documentation of old issues that might be interesting for other people to read about.

# 64-bit bars
If you have a 64-bit bar, requests will always seem to be 4DW. If you have a small BAR region (<16MB or something I guess), it seems just wasteful to use 64-bit BAR in that case.

# V-Series PCIe TLP alignemnt

It seemed the TLPs were constructed correctly, but Linux seemed to not having it.

```
[   38.431678] {1}[Hardware Error]: Hardware error from APEI Generic Hardware Error Source: 1
[   38.431730] {1}[Hardware Error]: event severity: recoverable
[   38.431762] {1}[Hardware Error]:  Error 0, type: recoverable
[   38.431790] {1}[Hardware Error]:   section_type: PCIe error
[   38.431818] {1}[Hardware Error]:   port_type: 4, root port
[   38.431847] {1}[Hardware Error]:   version: 3.0
[   38.431873] {1}[Hardware Error]:   command: 0x0547, status: 0x4010
[   38.431899] {1}[Hardware Error]:   device_id: 0000:b2:00.0
[   38.431930] {1}[Hardware Error]:   slot: 5
[   38.431951] {1}[Hardware Error]:   secondary_bus: 0xb3
[   38.431969] {1}[Hardware Error]:   vendor_id: 0x8086, device_id: 0x2030
[   38.431997] {1}[Hardware Error]:   class_code: 000406
[   38.432016] {1}[Hardware Error]:   bridge: secondary_status: 0x2000, control: 0x0013
[   38.432083] fejkon 0000:b3:00.0: DEBUG RESULT: ffffffff
[   38.432085] fejkon 0000:b3:00.0: ignoring card with unknown magic: ffff
[   38.432172] pcieport 0000:b2:00.0: AER: aer_status: 0x00004000, aer_mask: 0x00119000
[   38.432175] pcieport 0000:b2:00.0: AER:    [14] CmpltTO                (First)
[   38.432177] pcieport 0000:b2:00.0: AER: aer_layer=Transaction Layer, aer_agent=Requester ID
[   38.432178] pcieport 0000:b2:00.0: AER: aer_uncor_severity: 0x00062030
[   38.432203] pcieport 0000:b2:00.0: AER: Device recovery failed
```

![Figure 5-31: 256-Bit Avalon-ST tx_st_data Cycle Definition for 3-Dword Header TLP with Qword Addresses](https://user-images.githubusercontent.com/149442/71171255-9d06e880-225d-11ea-968c-55ddde68ab1a.png)

If the IP thinks we're doing aligned data things would get wrong.
Alignment seems to be an Intel V-series thing, can't seem to find it in the PCIe standard.
For Stratix 10 Intel says:
> Note: Unlike in previous devices, in Intel® Stratix® 10 data is not qword aligned. If you are porting your application from an earlier implementation, you must update your application to compensate for this change.

Tested:
* Change requester ID to 0 (try addressing root port)
* Change completer ID to 0 (try "I don't know who I am")
* Aligned seems to work, but rx_frm_addr[2] != 0 => unaligned doesn't

Final root cause: 
* Unaligned / aligned data handling was not implemented
* Avalon-ST adapter was inferred between PCIe and TLP sender, causing empty signal to be truncated to single bit
