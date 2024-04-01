Welcome to the flipper-rs485modbus wiki!

This plugin includes features to work with Modbus RTU networks, now you can interact with industrial networks using the pocket-size device Flipper Zero, basic tasks like sniffing and injection are available, making easier to perform activities like analysis, error detection, and configuration of new servers to the network.

# Requirements
* Electronic Cats Flipper Addon "Modbus"
* Unleashed Firmware Installed on Flipper (Tested on unlshd-071e)
![image](https://github.com/ElectronicCats/flipper-rs485modbus/assets/156373864/040a7682-1d94-4c2a-9b79-d2c5304684cd)


# Menus description
## Main Menu
<img width="256" alt="Main1" src="https://github.com/ElectronicCats/flipper-rs485modbus/assets/156373864/30b6ccfe-8456-4de0-ac1f-4c5922c8592e">
<img width="256" alt="Main2" src="https://github.com/ElectronicCats/flipper-rs485modbus/assets/156373864/2e767849-24cd-4e28-ab94-a070dec21bf5">

Select what you wanna do by clicking one of the options on the screen
* Settings (Change general configurations)
* Sniffer (Watch data traveling trought the Bus)
* Sender (Send a packet request to any server on the network)
* Read LOG (Open and read a previous sniffing sesion stored in the SD)
* About (See general information of the plugin)

## Settings Menu
<img width="256" alt="UartSettings" src="https://github.com/ElectronicCats/flipper-rs485modbus/assets/156373864/c0b1108f-b3bb-466a-a5c4-ea36e636ed95">
<img width="256" alt="AdditionalSettings" src="https://github.com/ElectronicCats/flipper-rs485modbus/assets/156373864/fa343080-9602-4fcb-a989-acc53fc6c2d0">

* Baudrate (bits transmitted per second)
* Data size (Character size in bits)
* Stop bits (Number of bits indicating the end of the character)
* Parity (Flag indicating if the set bits number is odd or even, none also is a valid value)
* TimeOut (Maximum amount of time to wait a response packet)
* OutputFormat ("Hex" format displays hexadecimal values and "Default" in a conventional way)
* SaveLOG? (Stores all sniffed data in a LOG file, if it's enabled)

A succesfull comunication between flipper and Modbus will depend on these parameters, you must know how are they configured in the target Modbus network, wrong configurations will result in a data loss.

## Sender Menu
<img width="256" alt="SenderMenu" src="https://github.com/ElectronicCats/flipper-rs485modbus/assets/156373864/ca44eb5e-add8-4abd-9970-17772c132de6">

* Manual Sender (Build a packet manually and send it)
* Buffer Sender (A list with the most recent master sniffed requests, open any of them, modify it and send it)

## Read LOG
<img width="256" alt="OpeningLOG" src="https://github.com/ElectronicCats/flipper-rs485modbus/assets/156373864/9f7339f1-a4aa-408e-ac58-932c12651208">

Browse in your files, look for a LOG file and read it.

## About
Shows general information about this cool plugin 

# How to build a packet manually and send it
> 1. Click on Sender

![image](https://github.com/ElectronicCats/flipper-rs485modbus/assets/156373864/f8b69595-5b33-4980-8e41-46d36355e9ae) 




