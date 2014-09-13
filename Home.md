The weather display is basically four Adafruit 8x8 LEDs matrices connected to a Raspberry Pi Model A with a USB wifi dongle all housed in a nice wooden case with a glass front. A python program (weatherx.py) pulls a forecast from NOAA and updaes the LEDs to indicate the weather for the next four days via cute icons.

Adafruit Mini 8x8 LED Matrix w/I2C Backpack:
http://www.adafruit.com/products/871

NOAA's info on their REST API:
http://graphical.weather.gov/xml/rest.php

![weather display](https://github.com/caternuson/rpi-weather/blob/master/images/weather_display.png)
