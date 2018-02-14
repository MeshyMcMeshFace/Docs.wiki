This is a list that should cover cheap radio chips/modules that could be relevant for experimenters, but also includes chips that's might not be suitable. You also need to know what's legal for your use to pick the right radio.

_Inform your self before picking a radio._
# Parameters

## Frequency
Frequencies are expressed as a range (low - high) or multiple options (bandA / bandB), this is only a hint if a radio will cover the band you want. A couple of examples:
+ The SX1276 IC can cover a very wide range of frequencies, but has separate RF I/O (525 MHz and down / 779MHz and up). Not every SX1276 module will have both RF I/O available.
+ Some modules are are available with multiple bands but only one band per module, like many HopeRF.

Always double check that the radio you are buying actually do the frequencies you need.

## Modulations
The modulation is how the binary information is mapped in to RF.

If you intend to use a radio for an existing project check what modulations work with that project.
## LoRa rate
The data rate a radio a capable of in LoRa mode (if availible). Some LoRa modules don't support all spreading factors (SF), that affect speed and compatibility.
The ones that can do down to 0.011kbps support SF 6 - 12 while the ones that go down to 0.068 only support SF 6 - 9.

The ones with 0.011 - 37.5 kbps (SF 6 - 12) are recommended because of compatibility. The good news is that you can hardly find a module that only support SF 6 - 9 only. 

## Shift key rate
The data rate for the various shift key modulations.

## Best sensitivity
The sensitivity from the datasheet. This usually means at the slowest possible speed and with the best possible implementation like separate RX/TX antennas.

## Max Power
The maximum RF output power in dBm. Keep in mind you need to keep it below the legal limit for your use.
+ 0dBm = 1mW
+ 10dBm = 10mW
+ 20dBm = 100mW
+ 30dBm = 1000mW

## Link budget
The link budget is the budget you have to get your transmission to the receiver. It's complicated to calculate how far a signal will reach but the more link budget you have the more obstructions the signal will handle. If you run out of link budget the signal will not reach it's target. Keep in mind this is based on best case scenarios.

## Starting price on eBay
As eBay is probably the best market to buy single modules on the prices are taken from there. Of course there is a range of prices for each module and some radio ICs have different modules at different prices depending on features.

# Module list
__Double check with the datasheet that a radio can support what you want__

| Manufacturer | Model   | Datasheet                                                               | Frequency  | Modulations                  | LoRa rate (kbps) | Shift key rate (kbps) | OOK rate (kbps)     | Best sensitivity (dBm) | Max Power (dBm) | Link budget (dB) | Module price on eBay (USD) | Comment                                                               | 
|--------------|---------|-------------------------------------------------------------------------|------------|------------------------------|------------------|-----------------------|---------------------|------------------------|-----------------|------------------|----------------------------|-----------------------------------------------------------------------| 
| HopeRF       | HM-TRP  | [HM-TRP.pdf](http://www.hoperf.de/upload/rf_app/HM-TRP.pdf)                           | 433-915    | FSK                          | -                | 1.2 - 115.2           | -                   | -117                   | 20              | 137              | $6.45                      | Only UART                                                             | 
| HopeRF       | RFM23BP | [RFM23BP.pdf](http://www.hoperf.com/upload/rf/RFM23BP.pdf)                             | 433-915    | (G)FSK, OOK                  | -                | 0.123 - 256           | 0.123 - 256         | -120                   | 30              | 150              | $7.28                      | To high RF output for (most ?) license free applications.             | 
| HopeRF       | RFM69CW | [RFM69CW-V1.1.pdf](http://www.hoperf.com/upload/rf/RFM69CW-V1.1.pdf)                        | 315-915    | (G)FSK, (G)MSK, OOK          | -                | 1.2 - 300             | 1.2 - 25            | -120                   | 13              | 133              | $2.40                      | Only one band per module, pick the right one for your region and use. | 
| HopeRF       | RFM69HW | [RFM69HW-V1.3.pdf](http://www.hoperf.com/upload/rf/RFM69HW-V1.3.pdf)                        | 315-915    | (G)FSK, (G)MSK, OOK          | -                | 1.2 - 300             | 1.2 - 25            | -120                   | 20              | 140              | $2.25                      | Only one band per module, pick the right one for your region and use. | 
| HopeRF       | RFM69W  | [RFM69W-V1.3.pdf](http://www.hoperf.com/upload/rf/RFM69W-V1.3.pdf)                         | 315-915    | (G)FSK, (G)MSK, LoRa, OOK    | -                | 1.2 - 300             | 1.2 - 25            | -120                   | 13              | 133              | $2.21                      | Only one band per module, pick the right one for your region and use. | 
| HopeRF       | RFM95W  | [RFM95_96_97_98W.pdf](http://www.hoperf.com/upload/rf/RFM95_96_97_98W.pdf)                     | 868 / 915  | (G)FSK, (G)MSK, LoRa, OOK    | 0.011 - 37.5     | 1.2 - 300             | 1.2 - 25            | -148                   | 17              | 165              | $6.41                      |                                                                       | 
| HopeRF       | RFM96W  | See RFM95W                                                              | 433 / 470  | (G)FSK, (G)MSK, LoRa, OOK    | 0.011 - 37.5     | 1.2 - 300             | 1.2 - 25            | -148                   | 17              | 165              | $6.41                      |                                                                       | 
| HopeRF       | RFM97W  | See RFM95W                                                              | 868 / 915  | (G)FSK, (G)MSK, LoRa, OOK    | 0.068 - 37.5     | 1.2 - 300             | 1.2 - 25            | -148                   | 17              | 165              | -                          |                                                                       | 
| HopeRF       | RFM98W  | See RFM95W                                                              | 433 / 470  | (G)FSK, (G)MSK, LoRa, OOK    | 0.011 - 37.5     | 1.2 - 300             | 1.2 - 25            | -148                   | 17              | 165              | $17.76                     |                                                                       | 
| Semtech      | SX1272  | [sx1272.pdf](http://www.semtech.com/images/datasheet/sx1272.pdf)                      | 860 - 1020 | (G)FSK, (G)MSK, LoRa, OOK    | 0.011 - 37.5     | 1.2 - 153.6           | 1.2 - 19.2          | -137                   | 17              | 154              | $7.87                      |                                                                       | 
| Semtech      | SX1273  | See SX1272                                                              | 860 - 1020 | (G)FSK, (G)MSK, LoRa, OOK    | 0.068 - 37.5     | 1.2 - 153.6           | 1.2 - 19.2          | -137                   | 17              | 154              | -                          |                                                                       | 
| Semtech      | SX1276  | [sx1276_77_78_79.pdf](https://www.semtech.com/images/datasheet/sx1276_77_78_79.pdf)            | 137 - 1020 | (G)FSK, (G)MSK, LoRa, OOK    | 0.011 - 37.5     | 1.2 - 300             | 1.2 - 25            | -148                   | 17              | 165              | $8.25                      | Modules with 30dBm output available                                   | 
| Semtech      | SX1277  | See SX1276                                                              | 137 - 1020 | (G)FSK, (G)MSK, LoRa, OOK    | 0.068 - 37.5     | 1.2 - 300             | 1.2 - 25            | -148                   | 17              | 165              | -                          |                                                                       | 
| Semtech      | SX1278  | See SX1276                                                              | 137 - 525  | (G)FSK, (G)MSK, LoRa, OOK    | 0.011 - 37.5     | 1.2 - 300             | 1.2 - 25            | -148                   | 17              | 165              | $2.99                      | Modules with 30dBm output available                                   | 
| Semtech      | SX1279  | See SX1276                                                              | 137 - 960  | (G)FSK, (G)MSK, LoRa, OOK    | 0.011 - 37.5     | 1.2 - 300             | 1.2 - 25            | -148                   | 17              | 165              | -                          |                                                                       | 
| Silicon Labs | SI4432  | [Si4430-31-32.pdf](https://www.silabs.com/documents/public/data-sheets/Si4430-31-32.pdf)    | 240-930    | (G)GSK. OOK                  | -                | 0.123 - 256           | 0.123 - 256         | -121                   | 20              | 141              | $1.94                      |                                                                       | 
| Silicon Labs | SI4438  | [Si4438.pdf](https://www.silabs.com/documents/public/data-sheets/Si4438.pdf)          | 425-525    | (G)GSK. OOK                  | -                | 0.1 - 500             | 0.1 - 500           | -124                   | 20              | 144              | $3.39                      |                                                                       | 
| Silicon Labs | SI4463  | [Si4464-63-61-60.pdf](https://www.silabs.com/documents/public/data-sheets/Si4464-63-61-60.pdf) | 142-1050   | (G)FSK, 4(G)FSK, (G)MSK, OOK | -                | 0.1 - 1000            | 0.1 - 1000          | -126                   | 20              | 146              | $2.78                      | Modules with 30dBm output available                                   | 
| TI           | CC1101  | [cc1101.pdf](http://www.ti.com/lit/ds/symlink/cc1101.pdf)                             | 300-928    | (G)FSK, 4-FSK, OOK, ASK      | -                | 0.6 - 600             | 0.6 - 600           | -116                   | 12              | 128              | $2.27                      |                                                                       | 
| TI           | CC1310  | [swrs181c.pdf](http://www.ti.com/lit/ds/swrs181c/swrs181c.pdf)                          | 431 - 1054 | (G)FSK,(G)MSK, OOK           | -                | 0.625 - 100 (4000?)   | 0.625 - 100 (4000?) | -124                   | 15              | 139              | $6.20                      | Unclear on maximum data rates. ARM MCU integrated.                    | 
| TI           | CC1350  | [swrs183a.pdf](http://www.ti.com/lit/ds/swrs183a/swrs183a.pdf)                          | 315-920    | (G)FSK,(G)MSK, OOK           | -                | 0.625 - 100 (4000?)   | 0.625 - 100 (4000?) | -124                   | 15              | 139              | -                          | Has BLE.                                                              | 
| Analog Devices | ADF7021 | [ADF7021.pdf](http://www.analog.com/media/en/technical-documentation/data-sheets/ADF7021.pdf) | 80 - 650, 862 - 950 | 2,3,4(G)FSK, MSK | - | 0.05 - 32.8 | - | -130 | 13 | 143 | $48 | Used in MMDVM hotspots for amateur radio. Usually have a MCU on board. No buffer limiting package size. |