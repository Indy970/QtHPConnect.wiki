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

File read:
Start  cmd ?? Length        CRC     ??   ??

00     F7  01 00 00 00 00   00 00   00   00 00

Subsequent chunks

Chunk Number   data
      01       ....

Recv Screen


Recs Ready

## File Formats

### Program
* File name length - byte 0
* File name in ASCII - byte 1-len
* Program in ASCII byte len - end

### Applications

### List

### Matrix

### Notes

### Real Vars

### Complex Vars

### HP Settings

### CAS Settings

