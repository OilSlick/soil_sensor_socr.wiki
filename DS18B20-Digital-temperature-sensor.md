
## Overview
This was my first time using one of these and I was pleasantly surprised at how easy it was to deploy. Like the  [FC-28 sensors](https://github.com/OilSlick/soil_sensor_socr/wiki/FC-28-Soil-Sensor), I bought two (actually three with another project in mind) from the same vendor in Singapore.

Each of the temperature probes is buried 15cm. I used a 10mm X 250mm masonry drill bit to bore the holes. I marked 15cm on the drill bit with a sharpie to gauge hole-depth. The probes have 3.5cm of exposed surface at the tip, so in this deployment they are reporting the temperature at roughly 11.5cm to 15cm. 

### Function

These are relatively straight-forward temperature probes with ±0.5°C precision. Each one has a unique, 64-bit ID burned in at the factory, allowing multiple units to be connected to one data pin on the microcontroller. I found this aspect to work right out of the box, without a hitch. 

[Adafruit has a little more information](https://www.adafruit.com/product/381) about the units but no tutorial yet but these things are relatively straight-forward to get deployed quickly and collecting data. 

## Working with the data
I worked with the example provided by OneWire and whittled the code down until I had the parts I needed (and I still have too much). The example code shows you how to poll devices, get addresses, determine device type, and ultimately retrieve and decode the data. I created a function and pass an address variable (the last byte of the devices hard-wired address) to differentiate the two probes. Here is the meat-and-potatoes of data retrieval (again, largely a cut-and-paste from the example):

```
ds.reset();
ds.select(addr);
ds.write(0x44, 1);

for ( i = 0; i < 9; i++) {           // we need 9 bytes
    data[i] = ds.read();
  }
```

I then use those 9 bytes to build the LoRa transmission to be sent to the web gateway. 

Decoding the raw data into human-readable format is relatively easy.

Note; you only need the first two bytes from the probes for a temperature reading. I was transmitting the full nine bytes unnecessarily. 

```
int16_t raw = (data[1] << 8) | data[0];

celsius = (float)raw / 16.0;
fahrenheit = celsius * 1.8 + 32.0;
```

## Calibrating
None necessary. I did test the units in ice-water and was happy with the results. Again, these devices worked as advertised, right out of the box. 

## Lessons learned

### They just worked

These temp probes were very easy to deploy. The OneWire feature meant that I could connect both probes together with a "Y" junction and consume fewer GPIO pins on the microcontroller and that also meant fewer wires to pass through the cable gland. 

Post deployment, all that was necessary is an easy rinsing of the dirt on them and they're ready to be redeployed with a new project. 