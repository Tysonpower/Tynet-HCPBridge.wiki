# Hörmann HCPBridge for Home Assistant

Here you can find all information about the HCP Bridge project.

<br>

## Getting started

If you bought a prebuilt PCB from tynet.eu you can follow these step by step guides to quickly set up your HCP-Bridge with your Hörmann Garage Door.  

#### What you need

* Prebuilt PCB with HCPBridge Firmware installed (installed out of the box on tynet.eu PCBs)
* USB-C power supply

#### Quickstart Guide

* HCPBridge [Quickstart ESPHome Firmware](https://github.com/Tysonpower/HCPBridgeMqtt_tynet/wiki/Quickstart:-ESPHome-based-Firmware)


#### Wan't to change or reflash the Firmware?

* [Upgrade or change Firmware](https://github.com/Tysonpower/HCPBridgeMqtt_tynet/wiki/Upgrade-Firmware)


#### Wan't to connect more Sensors?

* [Connecting Optional Sensors](https://github.com/Tysonpower/HCPBridgeMqtt_tynet/wiki/Connecting-Optional-Sensors)

<br>

## Firmware Information

* [ESPHome based (Series 3 & 4)](https://github.com/Tysonpower/HCPBridgeMqtt_tynet/wiki/ESPHome-based-Firmware)
* [Arduino based (Series 4 only)](https://github.com/Tysonpower/HCPBridgeMqtt_tynet/wiki/Arduino-based-Firmware)


<br>

## FAQ

Please look at this FAQ first if you have an issue, if this doesen't help feel free to contact us at support@tynet.eu.

How can i reset the device?
> If you use the default arduino based firmware just plugin to USB-C, after the 3V3 led is lit press the BOOT button more than 5 times in 6 seconds and release it.

Does the HCP Bridge need an external power source?
> No, it will be powered over the RJ12 port directly from you Hörmann garage door motor. USB-C Power is not needed during normal operation.

My HCP Bridge reconnects/reboots sometimes, how do i solve this?
> Most of the time this is an issue with the WIFI signal in your Garage, please check and try to improve it.

How can i relfash the firmware of my board?
> Just use our web flasher, here are detailed instructions: [Upgrade or change Firmware](https://github.com/Tysonpower/Tynet-HCPBridge/wiki/Upgrade-Firmware)

My garage door sometimes stops working (Error 04)
> This can be an issue with your wifi connection. Please check if the signal strenght is low or try the ESPHome Firmware.

What is the user to login to the webUI?
> The user is `admin`, password `tynet.eu` or the one you set.

Some sensors in ESPHome show 0 values, is this an error?
> Most Sensors are optional, it's normal that they show no useful data.
