## Board setup Using Wi-Fi

1. Ensure your board is powered over USB-C
2. Search and connect to the Wi-Fi that starts with `hcpbridge`
3. The captive portal should open automatically, if not open http://192.168.4.1 in a browser
4. Connect to your Wi-Fi network over the Web UI
5. Your board should now be connected to your home network over Wi-Fi.

<br>

## Add to Home Assistant

Open Home Assistant, go to Devices, here the garage door should be visible under discovered devices, just click "add".

<img width="449" height="359" alt="image" src="https://github.com/user-attachments/assets/c60d96ab-9bb7-4b95-93ee-443b26c9ec8f" />

Then confirm the box via the Submit button.

<img width="574" height="225" alt="image" src="https://github.com/user-attachments/assets/5401e61e-6b38-4789-9290-9ce16ac6023b" />

Either press skip/finish or change the device name and select an area if you like.

<img width="579" height="377" alt="image" src="https://github.com/user-attachments/assets/1452f7d9-c179-4cf0-9ef7-d1e102599557" />

<br>

## Installation

> [!IMPORTANT]
> DON'T connect the USB-C connector to your PC or a PSU while it's connected to the garage door motor with the RJ12 cable!

First connect the PCB with a RJ12 cable to the BUS port on your Hörmann garage door motor (image below, see green arrow).

![Garage Motor](https://github.com/Tysonpower/HCPBridgeMqtt_tynet/blob/main/docs/Images/antrieb-min.png)

### Series 4
Figure out how to execute a bus scan on your model, see info below or have a look in your motors user manual.

**ProMatic Serie 4**

> Use the bottom dip switch (see image above, blue arrow) and toggle it, this will start the buss can.

**SupraMatic E/P Serie 4**

> Use the Buttons to navigate to the menu 37 and execute the Bus Scan, see here: [Tor7.de - SupraMatic Bus Scan](https://www.tor7.de/news/bus-scan-beim-supramatic-serie-4-fehlercode-04-vermeiden)
  
Now execute a bus scan on your garage door motor, this should make the PCB light up (3V3) and blink rapidly (RS485 module)

If the bus scan was successful, you can connect to the Web UI and control your garage door motor, it should look like in the image below.

### Series 3

The SupraMatic e3 should power the pcb over RJ12 and all should be working now.

<br>

## Mounting

The E3 version doesen't fit into the case of the motor most of the time.
One of my customers created a 3D printable model to mount the board outside.

Download: [Tynet E3 HCP Case](https://makerworld.com/en/models/1307115-tynet-hormann-esp-hcp-emulator-case)

<br>

> [!NOTE]
> You can now use the PCB as is and don't need to do the following optional steps.

<br>

## For advanced Users

### Set up ESPHome in Home Assistant (optional)

You can follow the [official guide](https://esphome.io/guides/getting_started_hassio) to install the ESPHome add-on for Home Assistant.

The main steps are:

1. Open your Home Assistant UI
2. Go to Settings -> Apps -> Install Apps and search for ESPHome
3. Install and activate the ESPHome Device Builder add-on

> [!NOTE]
> If you can't install the Add-On - for example because you use Home Assistant on Dokcer - just leave this step out.

### Change pre-flashed config

Although the device is now ready to use, it is advisable to take control of the device in ESPHome to ensure that
you can customize the firmware or update Wi-Fi credentials in case of changes to your network infrastructure.

1. Open your Home Assistant UI
2. Go to Settings -> Apps and open the ESPHome app
3. Click on "Open Web UI"
4. You should now see the discovered device, click "take control". If you like, change the name
<img width="593" height="694" alt="image" src="https://github.com/user-attachments/assets/51555a67-ab98-4ff0-b54a-8f0bbbe4fefc" />

5. Now ESPHome will create the encription key and add it to the yaml, click install and use "on the Network" to upload the new firmware to the device.

<img width="1215" height="858" alt="image" src="https://github.com/user-attachments/assets/cfde8cac-e44b-44fb-9342-cc319dc71d84" />

> [!NOTE]
> If this process fails, you may have to create some additional secrets!
> use the secrets menu un der the 3 dot menu on the top right to define `wifi_ssid` and `wifi_password`

6. When it finished uploading, you will see the following message or the live log from the device. If this is the case, you can press close and you are done

<img width="1215" height="858" alt="image" src="https://github.com/user-attachments/assets/f465c81f-a425-4452-b1c6-1cc7c4c3f2d3" />