## Project information

### Background

This was a field activity for a school project for a soil sciences class in which I gathered research about cover crops and their effects on soil. For the field activity, I built this monitoring station to compare the temperature and relative moisture levels of two areas of my lawn: one covered with a broadleaf turf grass and the other an exposed patch. 

The goal was to detect differences in temperature and/or moisture levels between the two patches of soil. Despite a few hardware failures (<a href="https://github.com/OilSlick/soil_sensor_socr/wiki/FC-28-Soil-Sensor#lessons-learned">mostly with the FC-28 probes</a>), I was able to get some meaningful data and see some good trends illustrated when the data was graphed. 

### This WiKi

This WiKi is the main location for detailed information about the overall station and relevant components. In the sidebar to the right is a table of contents linking to the major sections of the wiki. There are currently three pages in the wiki; this one for the main project and overall station and then a separate page for each of the sensor types. 

If you're not familiar with GitHub (this site/service); GitHub allows one to publish code, track changes, and manage changes from multiple people, among other things. You can see the code for the microcontroller [here](https://github.com/OilSlick/soil_sensor_socr). 

### Twitter

I've been experimenting with how I share information about the initial build, using a 'leave the garage door open' philosophy (basically letting the neighbors see my work). I have a lengthy [Twitter thread](https://twitter.com/OilSlickCoffee/status/1239698555561865216) that I've updated as I go. It forks around at places as I have side comments about specific tweets. An [unroll](https://www.theverge.com/2020/2/25/21152579/twitter-thread-easier-full-text-reading-unroll-how-to) tool might be useful. But as you browse the thread, if you see a Tweet with multiple comments, it's a fork in the thread, and I think at some point I was updating a fork instead of the main thread. Viewer be warned. 

### io.Adafruit

The data is all ultimately published to [io.Adafruit](https://io.adafruit.com/mcwresearch/dashboards/soil-sensor-socr) where I have a publicly accessible dashboard created to view and analyze the data. If you don't have an account on io.Adafruit, you'll just see the most recent, static data. It won't refresh (stream) live. 

On that dashboard I have created two graphs; one for temp and one for moisture. That makes it easy to compare moisture A to moisture B and temperature A to temperature B

## Initial Build

As I completed the initial build, I updated a [Twitter thread](https://twitter.com/OilSlickCoffee/status/1239698555561865216) and as I continue to work on the sensor I maintain that same thread. 

There are photos there and you are welcome to follow along there and even comment if you'd like. That Twitter thread kinda forks around in a couple of places as I've had "side" conversations about certain tweets, so do explore around it a bit. This is as much an experiment with Twitter and "working with the garage door open" as it is testing soil. 

### Hardware

The overall monitor is comprised of the following components:

2 X [Waterproof DS18B20 Digital temperature sensor](https://www.adafruit.com/product/381) | [(more information on my usage of the DS18B20)](https://github.com/OilSlick/soil_sensor_socr/wiki/DS18B20-Digital-temperature-sensor)

2 X [FC-28 Soil Moisture Meter](http://klinikrobot.com/product/sensor/soil-moisture-sensor/soil-moisture-hygrometer-sensor-fc-28.html) | [(more information on my usage of the FC-28)](https://github.com/OilSlick/soil_sensor_socr/wiki/FC-28-Soil-Sensor)

[Adafruit Feather M0 with LoRa Radio Module](https://www.adafruit.com/product/3179)

[6V 3.5W Solar panel](https://www.adafruit.com/product/500) (From [Voltaics](https://voltaicsystems.com/), resold by Adafruit)

[USB / DC / Solar Lithium Ion/Polymer charger - v2](https://www.adafruit.com/product/390)

NCR18650B 3400mAh 3.6V 30A Li-ion Battery

### Overall Function

The M0 counts milliseconds until the interval threshold is met and it then takes readings from the sensors one at a time and broadcasts the readings (one at a time) using the LoRa radio. There is 5s delay between each successive sensor reading+broadcast to make sure the web gateway has time to receive the transmission and pass it on to the Web. 

The loop does the following:

1. Has it been 5 minutes since the last reading?
2. If it has, read each sensor, serially and broadcast the data via LoRa.
3. Has it been 60 minutes since the last power report?
4. If it has, read the power voltage and broadcast it via LoRa. 

I already have a LoRa-to-Web gateway unit built that receives LoRa transmissions from other gadgets around the house. I added code for it to work with the soil monitor. The Web gateway is an ESP8266 unit with a LoRa radio.

The web gateway receives the LoRa broadcast and evaluates the following:

1. Is the message addressed to me?
2. Is the message from the soil monitor?
3. Is the message payload 2 or 12 bytes?
    * If the message payload is 2 bytes, it contains moisture data or battery data.
    * If the message payload is 12 bytes, it contains temperature data.
4. Decode and reformat the data into human-readable format
5. Publish the data over MQTT to [io.Adafruit](https://io.adafruit.com/mcwresearch/dashboards/soil-sensor-socr) where the data can be stored and analyzed

### LoRa radio

I am using a minimally modified version of [Sandeep Mistry's LoRa duplex protocol](https://github.com/sandeepmistry/arduino-LoRa). The 'duplex protocol' example from Sandeep simply creates a standard packet header of information that all LoRa devices in the network know and utilize. Each unit participating in the micro network expects the information to be formatted the same for every transmission. For example, each LoRa transmission payload consists of the following information in the following order (each piece of information is one byte) in the first five bytes of overall payload:

* Byte 1: Destination address (an arbitrary address you give to each LoRa radio)
* Byte 2: Local address
* Byte 3: Message count (a crude message ID for this sending device)
* Byte 4: Size of payload (meaning the size of data coming after the header)
* Byte 5: Payload begins

In LoRa terms, it's all just payload. But each microcontroller using the duplex protocol expects the first five bytes of data to be formatted as above. And because it's a radio transmission, all of the data is broadcasted and all units who can receive the radio transmission receive the full payload. But with the addressing scheme you can make conditional decisions for processing the payload received and you can do some error handling (checking payload size, etc). 

## Lessons learned

<a href="https://github.com/OilSlick/soil_sensor_socr/wiki/DS18B20-Digital-temperature-sensor#lessons-learned">DS18B20 Lessons learned</a><BR>
<a href="https://github.com/OilSlick/soil_sensor_socr/wiki/FC-28-Soil-Sensor#lessons-learned">FC-28 Lessons learned</a><BR>

### Internal moisture

After 30 days of continuous deployment (to the day), the device stopped working due to water build-up inside the box. I believe the water got into the box through the cable gland. The device sat flat on the ground and was directly exposed to the sun all day, every day. With the heat, everything would expand and contract and while I sealed most holes with hotglue (flexible), I didn't apply any directly to the hole where the cables pass into the box. 

Since the box wasn't oriented with the gland at the bottom, water could more easily enter the box. 

Solution: Orient the box with all openings facing downward if possible and use an inexpensive moisture/temp sensor (i.e., DHT11) inside the box to detect problems before internal electronics get damaged. 

<a href="https://user-images.githubusercontent.com/6502823/81399433-8fdf8d00-915d-11ea-9198-4b267e8ce708.jpeg"><img src="https://user-images.githubusercontent.com/6502823/81399433-8fdf8d00-915d-11ea-9198-4b267e8ce708.jpeg" width="300"></a> <a href="https://user-images.githubusercontent.com/6502823/81399439-97069b00-915d-11ea-9b18-269b88fff6f9.jpeg"><img src="https://user-images.githubusercontent.com/6502823/81399439-97069b00-915d-11ea-9b18-269b88fff6f9.jpeg" width="300"></a>

### Power supply

The solar panel is a great unit from Voltaic, resold by Adafruit that can supply up to 6 volts at 3.5 watts. When I did the final protoboard and wired the connection from the LiPo charging unit, I did not include a regulator to drop the power down to an acceptable value for the M0 Feather and that resulted in squirrelly, inaccurate readings from all four sensors. At first I thought the squirrelly data could have been an overheating problem, as the entire monitor sits in the direct sun all day. I did a little bandana test to keep it cool and rule out heat as the problem. 

Solution: Installed an LM4931 regulator. See [Issue #4](https://github.com/OilSlick/soil_sensor_socr/issues/4#issue-590668326)

See also: [Twitter thread beginning here](https://twitter.com/OilSlickCoffee/status/1242305300813639682?s=20)

<a href="https://github.com/OilSlick/soil_sensor_socr/blob/master/.github/images/over-voltage.png"><img src="https://github.com/OilSlick/soil_sensor_socr/blob/master/.github/images/over-voltage.png" width="35%"></a> <a href="https://github.com/OilSlick/soil_sensor_socr/blob/master/.github/images/heat.jpeg"><img src="https://github.com/OilSlick/soil_sensor_socr/blob/master/.github/images/heat.jpeg" width="35%"></a>