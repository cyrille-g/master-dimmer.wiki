# The master dimmer page

## Let there be light

This project is about having fun building something from scratch, with various hacked devices, as far as I can go.

Hacked devices, or unintended use:
* Seagate dockstar. A failed attempt from seagate to create personal clouds. It was initially sold for 100$. Seeing it would not work, seagate sold them for 20$ ... it turns out it has an embedded linux on it, and if you prevent it from reaching the internet onthe first boot, you can do whatever you want with it. So basically, it is a 1GBps plug computer with 4 USB connectors. It only has 128MB of memory though ... And I have 4 of them.

Long story short, i made some debian stretch installs on usb sticks to boot on them.  1 is currently used as the MQTT server, and will be upgraded with an NTP server soon.

* Sonoff touch switches, which contains an esp8265 wifi chip. The firmware is replaced with the tasmOTA fork you can find here.

* xbox 360 power supply. I had one dying on me, but kept parts in my junk electronics closet. 12V 16.5A, and 5V 1A. Perfect power supply for the led controler board AND ~15 meters of led strip.

Self built:
* led controler board, controlled by a wemos mini R2.
version 1 is the proof of concept, and it controls only 1 led strip. version "1.5" is on its way and a photoresistor will be added.
version 2 will control 4 led strips.
version 3 will control 4 led strips and the 3 power supplies( 6A, 12A, 16A), so they always operate at an efficient duty.

The software for this board is the ledstrip_mqtt_controler.ino file.

