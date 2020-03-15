# shNode.dht11 #
shModule for reading Temp / Humidity from DHT11 Sensor and outputs to shNode module format.

## Software Installation ##

This Module uses the Adafruit DHT11 Python library:

`git clone https://github.com/adafruit/Adafruit_Python_DHT.git`
`cd Adafruit_Python_DHT`
`sudo apt install build-essential python-dev`
`sudo python setup.py install`

If you are using the scripts stand-alone, you are done. If you are using with shNode, check out shModule to the shNode module directory like this:

cd /opt/shNode/modules
git clone --bare https://github.com/shamanon/shNode.dht11

## Hardware Connection ##
![Connect DHT11 to Raspberry Pi](https://www.circuitbasics.com/wp-content/uploads/2015/12/How-to-Setup-the-DHT11-on-the-Raspberry-Pi-Four-pin-DHT11-Wiring-Diagram.png)
Don't forget the resistor or your device might not work!

## Credits ##
https://www.circuitbasics.com/how-to-set-up-the-dht11-humidity-sensor-on-the-raspberry-pi/

