## Hardware

The overall sensor is comprised of the following components:

2 X [Waterproof DS18B20 Digital temperature sensor](https://www.adafruit.com/product/381)

2 X [FC-28 Soil Moisture Meter](http://klinikrobot.com/product/sensor/soil-moisture-sensor/soil-moisture-hygrometer-sensor-fc-28.html)

[Adafruit Feather M0 Radio with LoRa Radio Module](https://learn.adafruit.com/adafruit-feather-m0-radio-with-lora-radio-module/overview)

[6V 3.5W Solar panel - 3.5 Watt](https://www.adafruit.com/product/500)

[USB / DC / Solar Lithium Ion/Polymer charger - v2](https://www.adafruit.com/product/390)

NCR18650B 3400mAh 3.6V 30A Li-ion Battery

## Overall Function

The M0 counts milliseconds until the interval threshold is meant and it then takes readings and broadcasts the readings using the LoRa radio. I already have a web gateway unit built that receives LoRa transmissions from other gadgets around the house. It is an ESP8266 unit with a LoRa radio.

The web gateway receives the broadcast and evaluates the following:

1. Is the message addressed to me?
2. Is the message payload 1 or 12 bytes?
    * If the message payload is 1 byte, it contains moisture data.
    * If the message payload is 12 bytes, it contains temperature data.
3. Publish the data over MQTT to [io.Adafruit](https://io.adafruit.com/mcwresearch/dashboards/soil-sensor-socr) where the data can be stored and analyzed