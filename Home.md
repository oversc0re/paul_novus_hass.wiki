# Paul protocol description

## Installer code

To play around with unit installer settings, Installer code is required to enter setup on display. 
The default installer code is: **55555**

# Frames
Paul uses serial protocol with 9600 baud rate and 9-n-1. As 9 data bits cannot be set in PC systems, a workaround is to add a parity bit which increases byte length to 9 bits (e.g. 8-m-1).

Each frame consists of 5 elements + data
| Byte:          | 0-1                 | 2          | 3            | 4-5  | 6-7           | 8-n                                |
| -------------- | ------------------- | ---------- | ------------ | ---- | ------------- | ---------------------------------- |
| Description    | destination address | command id | frame length | crc  | subcommand id | data and more subcmd ids           |
| Example (hex): | 0100                | 85         | 19           | 4274 | 4400          | 5e8100d700820050008300e60084006900 |


## Addresses
### Bus scan

At boot master scans the bus for present slave devices. It sends BROADCAST_REQUEST to all addresses (from 0x02 to 0x0C).

    24.220 DEBUG    Dst:02, cmd:80, size:005, data:b'0000010701'
    24.379 DEBUG    Dst:03, cmd:80, size:005, data:b'0000010701'
    24.538 DEBUG    Dst:04, cmd:80, size:005, data:b'0000010701'
    ...

A slave responds with the data from the request+two bytes??+device name in ASCII format.
Master acknowledges slave respond with sending an empty BROADCAST_RESPONSE


    BROADCAST_REQUEST:
    26.164 DEBUG    Dst:08, cmd:80, size:005, data:b'0000010701'
    BROADCAST_RESPONSE:
    26.197 DEBUG    Dst:01, cmd:81, size:018, data:b'0000010701190053575a3030323542323641'
    ACK:
    26.212 DEBUG    Dst:08, cmd:81, size:000, data:b''

It looks like the addresses are not the same in all systems. As there are some different addressing noted [1], in my case addresses are as follows (all addresses are prefixed with 0x01 not shown in the table below)

    0x00 - broadcast
    0x01 - master
    0x04 - TFT Display 1
    0x05 - TFT Display 2
    0x06 - TFT Display 2
    0x08 - regulation (slave)

## Timings

In the following example we have a master ad address 00, and two slaves at addresses 05 and 08

Master keeps pinging slaves, slaves should respond within 1s:

    12.650 DEBUG    Dst:05, cmd:84, size:000, data:b''
    12.666 DEBUG    Dst:00, cmd:85, size:003, data:b'900000'
    12.681 DEBUG    Dst:08, cmd:84, size:000, data:b''
    12.698 DEBUG    Dst:00, cmd:85, size:003, data:b'1a000d'

Master sends a ping to the next Slave ~15ms after the last response from previous slave
If a slave wants to send more than one frame, the frames are sent ~15ms apart

    12.424 DEBUG    Dst:08, cmd:84, size:000, data:b''
    12.440 DEBUG    Dst:00, cmd:85, size:003, data:b'1a000d'
    12.456 DEBUG    Dst:00, cmd:85, size:003, data:b'080001'
    12.473 DEBUG    Dst:00, cmd:85, size:004, data:b'55000100'

If a slave does not respond to ping, master keeps resending pings at 1s interval

    13.419 DEBUG    Dst:05, cmd:84, size:000, data:b''
    13.435 DEBUG    Dst:00, cmd:85, size:003, data:b'900000'
    13.451 DEBUG    Dst:00, cmd:85, size:004, data:b'55000100'
    13.467 DEBUG    Dst:08, cmd:84, size:000, data:b''
    13.484 DEBUG    Dst:00, cmd:85, size:003, data:b'1a000d'
    13.500 DEBUG    Dst:05, cmd:84, size:000, data:b''
    14.504 DEBUG    Dst:05, cmd:84, size:000, data:b''
    15.507 DEBUG    Dst:05, cmd:84, size:000, data:b''
    16.495 DEBUG    Dst:05, cmd:84, size:000, data:b''
    17.499 DEBUG    Dst:05, cmd:84, size:000, data:b''
    18.506 DEBUG    Dst:05, cmd:84, size:000, data:b''
    19.494 DEBUG    Dst:05, cmd:84, size:000, data:b''
    20.497 DEBUG    Dst:05, cmd:84, size:000, data:b''
    21.502 DEBUG    Dst:05, cmd:84, size:000, data:b''
    22.505 DEBUG    Dst:05, cmd:84, size:000, data:b''
    23.494 DEBUG    Dst:05, cmd:84, size:000, data:b'' 


# Commands

## Comand 0x00

**Date and time**

    1: dst:0000, cmd:00, size:014, ts:199.339076, delta_t:0.000000 data:b'0100WWDDMMYY0200ssmmhh040000'
    
## Command 0x85 
****
**Subcmd 06: Set language**

    027: dst:0100, cmd:85, size:003, ts:000501.700, delta_t:13.717472 data:b'06000L'
    L = language ( 0: German, 1:English, ...)

**Subcmd 08: Set fan speed**

    002: dst:0100, cmd:85, size:003, ts:000557.800, delta_t:5.009169 data:b'08000F'
    F = fan speed
      01 - 03 : Fan speed 1 - 3
      04 : Boost ventilation
      05 : Unoccupied
      06 : Auto

**Subcmd 09: Time left to filter replacement**
There are two vairants of subcmd 09. 

    Size: 25 does not seem to have any usefull information
    dst:0100, cmd:85, size:025, ts:002354.957, delta_t:50.013336 data:b'09000020202020202020202020202020202025001655000400'
    
    Size: 32 holds time left to filter replacement
    dst:0100, cmd:85, size:032, ts:1604095183.589267, delta_t:0.000000 data:b'0900002020202020202020202020202020202500163e00mmhhdddd005500xx00'
    mm = minutes
    hh = hours
    dd = days
    xx = unknown (changing between 00 and 04 with no logical order)

**Subcmd 1A: Bypass**

    001: dst:0100, cmd:85, size:003, ts:000125.339, delta_t:0.080771 data:b'1a00XY'
    x = bypass state [0 - 1]
    y = unknown, has something to do with defrosting

**Subcmd 26: Operating hours + Temps**

    dst:0100, cmd:85, size:033, ts:000432.766, delta_t:0.000 data:b'2600MMHHDDDDYY44005e8100TTTT8200TTTT8300TTTT8400TTTT8500mmhhddddyy'
    MM - total operating hours min
    HH - total operating hours
    DDDD - total operating hours day
    YY - total operatiing hours year
    TTTT temperatures (as in subcmd 44) 
    mm - fan operating hours min
    hh - fan operating hours
    dddd - fan operating hours day
    yy - fan operatiing hours year

**Subcmd 44: Temperatures**

    dst:0100, cmd:85, size:019, ts:000084.525, delta_t:2.044 data:b'44005e8100TTTA8200TTTB8300TTTC8400TTTD'
    TTTA: T1
    TTTB: T2
    TTTC: T3
    TTTD: T4
| **Temperature**      | **Id for Device Version left** | **Id for Device Version right** |
| -------------------- | ------------------------------ | ------------------------------- |
| Outside temp         | T1                             | T2                              |
| Supply temp          | T2                             | T1                              |
| Exhaust temp         | T3                             | T4                              |
| Outgoing (room) temp | T4                             | T3                              |




# References
1. https://github.com/Schack17/PaulFocusNovus/wiki/RS485-Bus-Paul-Novus-300-(Focus-200)
2. http://www.htdialog.de/Forum/t/153632/Paul-Novus-und-der-RS485-Anschluss?PostSort=1
3. https://knx-user-forum.de/forum/supportforen/smarthome-py/31291-neues-plugin-comfoair-kwl-wohnrauml%C3%BCftung-zehnder-paul-wernig/page6

