# Project Information
This project toggles a single pole double throw with an Arduino Uno. Furthermore, this report details how to wire the relay for button control.
## Single Pole Double Throw Relay Module
A single pole double throw relay is an electronically controlled switch that toggles between a normally open and normally closed output.
### Datasheet
* [Relay Store Link and Technical Information](https://store-usa.arduino.cc/products/1-relay-module-5-vdc-10a-assembled?queryID=bddbe27c2756fdc2e1ba27be88c12172&selectedStore=us)
  
![image](https://github.com/IanPascoe/Relay/assets/95391563/383834c6-d5a2-4fee-9af7-59b87644c96d)

* Power supply: 5 VDC
* Number of relays: 1
* Output contacts: N.A. - Common - N.C.
* Contact range: 10 A 250 VAC - 10 A 30 VDC
* Activation voltage: 2.5 - 5 VDC
* Dimensions (mm): 34x26x19
* Price per unit: $5.00

# Installing AVR Toolchain

To compile and upload the programs to your AVR microcontroller, you'll need to set up the AVR toolchain on your system. Follow the steps below to download and install the necessary software:

1. Download AVRDUDE:

Visit the following link: [AVR-GCC Toolchain Installation Guide](https://tinusaur.com/guides/avr-gcc-toolchain/)

Follow the instructions provided to download and install AVRDUDE on your system. It's recommended to use a Windows system for ease of use.

2. Verify Installation:

Once the installation is complete, open your command prompt.
Type the following commands to check if you have installed the software correctly:

avr-gcc -v

avrdude -v

avr-objcopy -V
