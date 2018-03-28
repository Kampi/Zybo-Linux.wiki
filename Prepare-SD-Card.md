Follow these instructions to create an SD-Card for your zybo linux.

1. Insert the SD-Card and get the label (i. e. sdb)
2. Get the SD-Card size 
`fdisk -l /dev/sdb`
``` 
Platte /dev/sdb: 4004 MByte, 4004511744 Byte
124 Köpfe, 62 Sektoren/Spur, 1017 Zylinder, zusammen 7821312 Sektoren
Einheiten = Sektoren von 1 × 512 = 512 Bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Festplattenidentifikation: 0x7ee8f25a
```
3. Calculate the new cylinder size  
`cylinders = <size> / 8225280`  
4. Start the `fdisk` tool  
`fdisk /dev/sdb`