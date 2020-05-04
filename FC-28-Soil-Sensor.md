## Overview

I originally bought two identical probes from a shop in Singapore. I wanted them to be the same  to eliminate as many variables as possible for the comparison between covered and exposed soil.

The FC-28 is really a crude way to measure the moisture level of a soil. There are a lot of variables in play such as soil-contact with the probe, mineral content of the soil and the water, etc. Anything that can impact electrical conductivity will affect the results.

So keep in mind that using the FC-28 in this way gives us a rough, indirect measure of water content in the soil. Given that, I’m hoping to simply see trends such as “more wet after a rain” and “more dry after days of no rain” and *hopefully* trends where the moisture of the covered soil differs in some way from the exposed soil. 

Each of the moisture probes is buried to the black separation line of the probe allowing the device to be exposed to the top 4cm of soil. 

### Function

The units can provide digital output (wet/dry) or analog output (a wetness range). The analog range is programmatically 0-1023, with 1023 being completely dry. The units measure electrical resistance between the two fork-prongs of the probe. When the prongs are buried in soil, the sensor measures the resistance in that soil. More water in the soil generally means less electrical resistance. Water conducts electricity, but variably, depending on its hardness, with distilled water being less conductive than a highly mineralized, say hard water. 

## Working with the data
Reading the analog value from the FC-28 is simply an [*analogRead()*](https://www.arduino.cc/reference/en/language/functions/analog-io/analogread/) of the data pin. In the example below, I pass the parameter *moisturePin* to the function to identify which probe to poll since there are two. 

```
int ValueRawMoistureSensor = analogRead(moisturePin);
```
 
I then transmit the data using a LoRa radio to a web gateway in the house. The web gateway receives the raw, analog value and using Arduino's [*map()*](https://www.arduino.cc/reference/en/language/functions/math/map/) function converts the raw analog value to a percentage based on a range I set (see below). 

When building the LoRa packet header for the moisture data, Sensor A is identified as 0x1 and Sensor B is identified as 0x2. The web gateway looks for those addresses and knows to publish to the appropriate MQTT feed for each set of data. 

### Calibrating

This isn’t really calibrating the sensor as much as it’s setting a ceiling for “full-wetness.” Remember the sensor can report a range between 0 - 1023 and that’s a measure of resistance, and water is comparatively a poor conductor. With the probe submerged in water, the sensor does not report  an analog value of “0” because there is still some resistance.

Therefore to “calibrate” a rough saturation point, I put the sensor in water and record the value it reported (380). Then using *map()* I set that as the 100% value like this:

```
int MoistureMapped = map(MoistureRaw,1023,380,0,100);
```

That converts the analog range of 1023 - 380 to the percentage range of 0 - 100%. The mapped value is then sent to [io.Adafruit.com](https://io.adafruit.com/mcwresearch/dashboards/soil-sensor-socr) using MQTT and is available for graphing and analyzing.

A better way of calibrating might be to soak the soil until it puddles around the probe and use that as the 100% saturation point...

Update April 22, 2020: I later did this form of 'calibration' and it came to the same results as a glass of water. 

<a href="https://github.com/OilSlick/soil_sensor_socr/blob/master/.github/images/calibrating.jpeg"><img src="https://github.com/OilSlick/soil_sensor_socr/blob/master/.github/images/calibrating.jpeg" width="35%"></a> <a href="https://github.com/OilSlick/soil_sensor_socr/blob/master/.github/images/calibrating1.jpeg"><img src="https://github.com/OilSlick/soil_sensor_socr/blob/master/.github/images/calibrating1.jpeg" width="35%"></a>

## Lessons learned

Two of the sensor probes I used did not survive much longer than 30 days in the moist soil of Bali during the wet season. The first sensor failure I had was after about 10 days of deployment and the point of failure was the connection posts that I had left exposed to the elements. 

<a href="https://github.com/OilSlick/soil_sensor_socr/blob/master/.github/images/probe-post.jpeg"><img src="https://github.com/OilSlick/soil_sensor_socr/blob/master/.github/images/probe-post.jpeg" width="35%"></a> <a href="https://github.com/OilSlick/soil_sensor_socr/blob/master/.github/images/probe-post1.jpeg"><img src="https://github.com/OilSlick/soil_sensor_socr/blob/master/.github/images/probe-post1.jpeg" width="35%"></a>

The second probe failure was also a corrosion/oxidation failure. I have no idea how long this degradation process was occurring and how it affected the data, which it undoubtedly did. My method of cleaning also didn't help in the long run. I first used a nylon brush, which was okay, but that revealed some crusty bits that I took a metal brush to and that was a bad idea, as the brush took off more of the very corroded and oxidized strip. 

<a href="https://github.com/OilSlick/soil_sensor_socr/blob/master/.github/images/corrosion.jpeg"><img src="https://github.com/OilSlick/soil_sensor_socr/blob/master/.github/images/corrosion.jpeg" width="35%"></a> <a href="https://github.com/OilSlick/soil_sensor_socr/blob/master/.github/images/corrosion1.jpeg"><img src="https://github.com/OilSlick/soil_sensor_socr/blob/master/.github/images/corrosion1.jpeg" width="35%"></a>

### Final corrosion pics

I dusted off the macro lens for the camera and took some pictures of the weathering that occurred on the probes. These are clearly not meant to sit in moist, slightly acidic (6.5pH) soils for long:

<a href="https://user-images.githubusercontent.com/6502823/81023327-92fb2480-8ea2-11ea-9975-c66cb0da60d1.png"><img src="https://user-images.githubusercontent.com/6502823/81023327-92fb2480-8ea2-11ea-9975-c66cb0da60d1.png" width="300"> <a href="https://user-images.githubusercontent.com/6502823/81023331-97bfd880-8ea2-11ea-9ad5-b89bbedb3c08.png"><img src="https://user-images.githubusercontent.com/6502823/81023331-97bfd880-8ea2-11ea-9ad5-b89bbedb3c08.png" width="300"></a> 

<a href="https://user-images.githubusercontent.com/6502823/81023334-98f10580-8ea2-11ea-8064-870afb90e121.png"><img src="https://user-images.githubusercontent.com/6502823/81023334-98f10580-8ea2-11ea-8064-870afb90e121.png" width="300"></a> <a href="https://user-images.githubusercontent.com/6502823/81023335-99899c00-8ea2-11ea-8847-abf1631cc987.png"><img src="https://user-images.githubusercontent.com/6502823/81023335-99899c00-8ea2-11ea-8847-abf1631cc987.png" width="300"></a> 

<a href="https://user-images.githubusercontent.com/6502823/81023336-9a223280-8ea2-11ea-9446-a1102a6769a9.png"><img src="https://user-images.githubusercontent.com/6502823/81023336-9a223280-8ea2-11ea-9446-a1102a6769a9.png" width="300"></a> <a href="https://user-images.githubusercontent.com/6502823/81023340-9abac900-8ea2-11ea-8566-4bc1a1d92674.png"><img src="https://user-images.githubusercontent.com/6502823/81023340-9abac900-8ea2-11ea-8566-4bc1a1d92674.png" width="300"></a>