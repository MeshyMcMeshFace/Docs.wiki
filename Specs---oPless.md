# Specs

Which are liable to change as I understand the problems better.

## Hardware
* ESP32
* LoRA ISM radio
* Small display
* Minimal UI
* Possibly GPS

## Software 
Something very much like APRS.
This has the following useful features:
* Routing; implicit and explicit routing via digipeaters including TTL
* Neighbour announcement (including GPS data)
* Messages; Broadcast, Specified Recipient, Limited Group chat (Bulletin) 
* Limited bandwidth, and not very chatty

This is quite an arcane ham radio protocol. It's remarkable by being simple, efficient and running over low speed links. Usually 1200 baud, but 300, and 9600 variants exist.

Why not use this? 
* It doesn’t support mobile repeaters and has grown organically.
* The protocol is ham specific using limited addressing of six characters and an alphabet of A-Z, 0-9 and hyphen.
* MTU of 256

### Networking

#### 6lowpan (I)
Currently the thought is that 6lowpan might be a suitable protocol.
However this is based on a lower MAC layer that we would need to emulate.

6Lowpan also has to fit into a MTU of 128

It also has the ability to route dynamically via a protocol called RPL.
This is a directed acyclic graph that does not require the router to hold any of the network in memory. Just it’s parent. 

IP address assignment is unknown at the moment.

#### Alternative Custom Protocol (II)

Discovery and manual routing.

| MAGIC | PROTOCOL | SIZE | ADDRESSING | DATA TO SEND | CHECKSUM | NOTES |
|-------|----------|------|------------|------|----------|-------|
| 'M' '0' | 'A'    | uint8 | SrcId , BcastId | Public Key + id signed | CRC32 | Announce Message |
| 'M' '0' | 'W'    | uint8 | SrcId , BcastId | /no data/ | CRC32 | Want Message |
| 'M' '0' | 'H'    | uint8 | SrcId , RecipientId | Public Key + id signed | CRC32 | Have Message |
| 'M' '0' | 'S'    | uint8 | SrcId , DestId | <data-to-send> | CRC32 | SEND Message |
| 'M' '0' | 'R'    | uint8 | SrcId , RelayId | DestId <data-to-send> | CRC32 | Relay Message - Fragmented messages a problem |



### Software 

* Direct chat (private)
* Group chat (private)
* Local area broadcast (public)
* GPS sharing
* Applications over higher bandwidth connections (say a WiFi mesh)
* Bootstrap features for aforementioned Applications (WiFi mesh discovery)



