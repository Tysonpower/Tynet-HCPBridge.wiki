# How to Connect Sensors to a Prebuilt PCB

The prebuilt PCBs sold by tynet.eu have four expansion ports ready to be extended with temperature sensors and more.
Adding a sensor is NOT plug & play currently, but still simple to get up and running.

Thanks to ESPHome you can add sensors easily in the Software by changing the Yaml and reflashing the firmware over the Home Assistant ESPHome app.

## The expansion ports

| Name        | Pin 1 | Pin 2 | Pin 3 | Pin 4 |
| ----------- | ------|-------|-------|-------|
| EXP_1       | 3V3 | GND | IO_5 | IO_6       |
| EXP_2       | GND | IO_7 | IO_8 | 3V3       |
| ONEWIRE_1   | GND | IO_4 | 3V3  |           |
| ONEWIRE_2   | GND | IO_40 | 3V3 |           |

> [!NOTE]
> EXP_1 is used for the ATH20 sensor on board via I2C

Here you can also see the pin layout on the PCB

<img width="500" alt="image" src="https://github.com/user-attachments/assets/4f9ac6bd-3cd0-4445-95a1-44ab6226eac0" />

## Connecting temperature sensors

### DHT22

The DHT sensor uses a onewire connecting, so you can use one of the onewire expansion ports for it.

Here is an example yaml for ESPHome:

```
- platform: dht
    id: sensor_dht
    pin: GPIO04
    temperature:
      name: "DHT Temperature"
      id: sensor_dht_temperature
    humidity:
      name: "DHT Humidity"
      id: sensor_dht_humidity
    update_interval: 30s
```

<img width="500" alt="image" src="https://github.com/user-attachments/assets/8ba069d1-cb9e-4e52-839a-c9a1463e2662" />

### BME280

The BME280 Sensor is very popular and the EXP_1 port is optimized for it so most variants you can get are pin compatible.

Please make sure you get a real BME280 and NOT a cheaper BMP sensor - i used a 5V version, but the 3V3 will also work.

It can be just connected to the port as is, otherwise you need to connect the pins like the following:

| EXP_1 Pin | BME280 Pin |
|-----------|------------|
| 3V3 | 3V3 |
| GND | GND |
| IO_5 | SCL |
| IO_6 | SDA |

Here is an example yaml for ESPHome:
```
- platform: bme280_i2c
    id: sensor_bme280
    temperature:
      name: "BME280 Temperature"
      id: sensor_bme280_temperature
    pressure:
      name: "BME280 Pressure"
      id: sensor_bme280_pressure
    humidity:
      name: "BME280 Humidity"
      id: sensor_bme280_humidity
    address: 0x76 # can be 0x77 as well
    update_interval: 30s
```

<img width="544" height="444" alt="image" src="https://github.com/user-attachments/assets/2633af70-1594-4dde-9d11-cee08fd1deba" />