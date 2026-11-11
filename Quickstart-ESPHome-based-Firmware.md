## Board setup Using Wi-Fi

1. Ensure your board is powered over USB-C
2. Search and connect to the Wi-Fi that starts with `hcpbridge`
3. Open http://192.168.4.1 when connected, login is `user: admin` and `pass: tynet.eu`
4. Connect to your Wi-Fi network over the Web UI
5. Your board should now be connected to your home network over Wi-Fi.

<br>

## Add to Home Assistant

Open Home Assistant, go to Devices, here the garage door should be visible under discovered devices, just click "add".

<img width="407" height="272" alt="image" src="https://github.com/user-attachments/assets/ca0a1760-f0d1-43a0-9c98-8bd2b1cf26fb" />

Then confirm the box via the Submit button.

<img width="565" height="225" alt="image" src="https://github.com/user-attachments/assets/925dfcf9-cc6a-4f1d-b92b-99f4a84f84fd" />

Either press skip or change the device name and select an area if you like.

<img width="569" height="364" alt="image" src="https://github.com/user-attachments/assets/18993f59-02bc-477e-9a92-d74ef760d779" />

> [!NOTE]
> You can now use the PCB as is and don't need to do the following optional steps.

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

## For advanced Users

### Set up ESPHome in Home Assistant (optional)

You can follow the [official guide](https://esphome.io/guides/getting_started_hassio) to install the ESPHome add-on for Home Assistant.

The main steps are:

1. Open your Home Assistant UI
2. Go to Settings -> Add-Ons -> Add-on Store and search for ESPHome
3. Install and activate the ESPHome Device Builder add-on

> [!NOTE]
> If you can't install the Add-On - for example because you use Home Assistant on Dokcer - just leave this step out.

### Change pre-flashed config

Although the device is now ready to use, it is advisable to take control of the device in ESPHome to ensure that
you can customize the firmware or update Wi-Fi credentials in case of changes to your network infrastructure.

1. Open your Home Assistant UI
2. Go to Settings -> Add-Ons and open the ESPHome addon
3. Click on "Open Web UI"
4. You should now see the discovered device, click "take control". If you like, change the name
![image](https://github.com/user-attachments/assets/04714647-a317-4312-9d11-c7755bf53faf)

> [!NOTE]
> If this process fails, you may have to create some additional secrets, such as `api_key`, `web_username`,
> `web_password` and `hcp_wifi_ap_password` (and in some cases `wifi_ssid` and `wifi_password`) under "Secrets", as they
> are defined in the imported configuration ([esphome.yaml](../esphome.yaml))

5. When it finished uploading, you will see the following log output. If this is the case, you can press close and you 
   are done
![image](https://github.com/user-attachments/assets/21efb5b9-3eea-4ca7-b932-d811f7a52831)

### Removing the sensors from the local configuration

If you are not using any of the sensors (e.g. BME280), you can remove this configuration section to produce fewer
warnings and errors.

On the ESPHome UI, click on "Edit" to add the following line to the local configuration:
`sensor: !remove`

A minimal local configuration (i.e. hcpbridge.yaml) could contain the following:
```
packages:
  tynet.hcpbridge_e4: github://Tysonpower/HCPBridgeMqtt_tynet/esphome.yaml@main

# remove sensor section from the imported configuration to avoid related errors/warnings
sensor: !remove
```

## Alternative Setup Procedure

### Set up ESPHome in Home Assistant from scratch

1. Ensure your board is connected to your PC over USB-C
2. Open ESPHome in Home Assistant
3. Click "New Device" and enter a name
<img width="409" alt="image" src="https://github.com/user-attachments/assets/c01adb14-b041-4001-88d8-c1de9aa4d283">

4. Click "ESP32-S3"
<img width="412" alt="image" src="https://github.com/user-attachments/assets/2f96c7cd-9611-45e3-ac7b-9eef8695aa58">

5. Copy and save the displayed encryption key and click "skip"
<img width="412" alt="image" src="https://github.com/user-attachments/assets/0601f882-b53e-445d-bc7c-b402f84b355b">

6. Click on the secrets button on the top right, create the following keys and enter your Wi-Fi credentials as well as the secret api key you just copied, hit save

    ```
    wifi_ssid: "myWifi"
    wifi_password: "myWifiPassword"
    api_key: "myApiSecretWeCopiedAfewMinutesAgo"
    web_username: "admin"
    web_password: "tynet.eu"
    hcp_wifi_ap_password: "tynet.eu"
    ```

7. Click "edit" on the device card
<img width="404" alt="image" src="https://github.com/user-attachments/assets/0c3b92ee-bd92-488f-8b1d-f8b9932b61c1">

8. Copy and paste the content of the `ESPHome.yaml` file from this repo into the editor, click "save"
<img width="857" alt="image" src="https://github.com/user-attachments/assets/d6283427-480f-4128-8c11-9a84b51699a7">

9. Click "install", then select "Manual download", wait for the firmware to be built, select factory format to get the .bin file
<img width="1070" alt="image" src="https://github.com/user-attachments/assets/bc316b5e-8e84-47a2-a0fb-bd4f69eaa117">

<img width="1070" alt="image" src="https://github.com/user-attachments/assets/efff77d5-2ae1-4152-be38-c851fb496f2b">

10. Then go to [web.ESPHome.io](https://web.esphome.io/), click connect and select your ESP from the device list, click "install", select the .bin file you just downloaded and click "install".
If it doesn't work, try it multiple times
<img width="1070" alt="image" src="https://github.com/user-attachments/assets/5d1d382a-e449-4071-835c-67cbf3130ed4">

11. Go back to Home Assistant, open Settings -> Devices -> ESPHome. Here, you should be able to add the device, but if not, try to power cycle the board
<img width="1056" alt="image" src="https://github.com/user-attachments/assets/4d591352-ec6e-4184-b109-da8ef8a03a5a">

Click "done" and you can now use the device
<img width="1056" alt="image" src="https://github.com/user-attachments/assets/f918b4ef-936f-4581-8b93-9a31abca524a">