# Fake MAC Layer
We probably don't need a MAC address to send 6LowPan data.

At least that's what Arduino-IPv6Stack's XBeeMACLayer code implies.

So here's a cut down simple header.

## Fake IEEE_802.15.4 MAC Layer
| Offset | Data      | Description |
|--------|-----------|-------------|
| 0x00   | (2 bytes) | Mesh Header Magic Number |
|        | 0x4d 0x63 | 'M' 'c' - MeshyMcMeshFace Broadcast |
|        | 0xFA 0xCE | 0xFACE - 16 bit Address (Faces are small) |
|        | 0xB0 0xA7 | 0xB0A7 - 64 bit Address (Boats are big) |
| **Broadcast** | | (No need for destination, implicitly 0xFFFF) | 
| 0x02   | 16 bytes | src address |
| 0x04   | n bytes | start of data |
| **Short Addr** |      | 2 byte addresses
| 0x02   | 16 bytes | src address |
| 0x04   | 16 bytes | dst address |
| 0x06   | n bytes | start of data |
| **Long Addr** | | 8 byte addresses |
| 0x02 | 8 bytes | src address |
| 0x0A | 8 bytes | dst address |
| 0x12 | n bytes | start of data |
