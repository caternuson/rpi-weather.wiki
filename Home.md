The weather display is basically four Adafruit 8x8 LEDs matrices using I2C connected to a Raspberry Pi Model A with a USB wifi dongle all housed in a nice wooden case with a glass front. A python program (**weatherx.py**) pulls a forecast from NOAA and updates the LEDs to indicate the weather for the next four days via cute icons. The python script is launched daily (early AM) via cron.

crontab entry:
```
0 4,6,8 * * * sudo -E PYTHONPATH=$PYTHONPATH python /home/pi/python/rpi-weather/weatherx.py
```

Adafruit Mini 8x8 LED Matrix w/I2C Backpack:
http://www.adafruit.com/products/871

NOAA's info on their REST API:
http://graphical.weather.gov/xml/rest.php

![weather display](https://github.com/caternuson/rpi-weather/blob/master/images/weather_display.png)
