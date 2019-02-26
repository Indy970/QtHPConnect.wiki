# Welcome to the QtHPConnect wiki!

***

QtHPConnect is a linux interface to the HP Prime G2 calculator.

 ## Status
1. Basic GUI in place
2. USB comms to calculator in place
3. Reverse Engineering HP interface in progress

## Objective
 The objective of this program is to create a linux based interface to the HP Prime to enable the management of custom Programs.

# USB Interface

## Libusb 

The interface uses libusb 1.0. Communications  are synchronous for now but the aim is to move to async access.

## HP communication stack

This is being reverse engineered. At the moment the focus us on reading from the calculator.

Message format:

### File read:

Start |  CMD | ?? |    Length   |   CRC  |   ?? |   ??

00    |  F7  | 01 | 00 00 00 00 |  00 00 |  00  | 00 00

Subsequent chunks

Chunk Number   data
      01       ....

### Recv Info

Start | CMD | Items |  ??    |    | Name (UTF-16) | App Version | OS Number (UTF-8) | Serial Number (UTF-8)

00    | FA  | 01  | 00 00 00 | 6c |64 Bytes       | 12 bytes ?? | 16 Bytes          |  16 Bytes

### Recv Screen

Start | CMD |  ?? | Length       | Name     |  PNG FILE

00    | Fx  | 01  | 00 00 00 00  | 16 Bytes |  80 P N G ...... IEND

### Recv Calculator Ready

## File Formats
### Program
* File name length - byte 0
* File name in ASCII - byte 1-len
* Program in ASCII byte len - end

### Applications

* File name length - byte 0
* File name in ASCII - byte 1-len
* Unknown - hope to find an incon in the stream. Stream also contains variables

### List
* File name length - byte 0
* File name in ASCII - byte 1-len
* Long Double List?

### Matrix
* File name length - byte 0
* File name in ASCII - byte 1-len
* Long Double List?

### Notes
* File name length - byte 0
* File name in ASCII - byte 1-len
* Program in ASCII byte len - until?
* Footer - unknown

### Real Vars

### Complex Vars

### HP Settings

### CAS Settings

