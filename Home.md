Welcome to the FastPixel wiki!

The goal of this project is to create a circuit python module that will allow any circuit python capable Micro controller to receive commands from an I2C buss and control a string of Serial RGB LEDs like the Neo pixel lights from Adafruit.

# Software Outline
* Required Modules
    * Circuit Python https://github.com/adafruit/Adafruit_CircuitPython_NeoPixel
    Documentation: https://docs.circuitpython.org/projects/neopixel/en/latest/

# RGB Driver
* NeoPixel Module from Adafruit
    * Dotstar Compatible? - There are many variants of the serial RGB LEDs and it would be nice to have a system that is hardware agnostic
* Commands - Perferably a direct translation to commands in the Neopixel library

# Board Configuration
* Play with board dependent configurations
    1. Trinket
    2. KB2040
# I2C driver
* Select able I2c port - Some controllers have multiple I2c Ports

# Config section/file
* I2C settings
* NeoPixelSettings
    * preConfig(bool) - set the Pixel pins automatically or over I2C False -> I2C configuration
    * Strings (Dict) { 0: {"pin": "Pin Name", "n": 800(Number of Pixels), "bpp": (4 if RGBW 3 if RGB), auto_write: True (False if show() required for changeing to commanded status), "pixel_order": "GRBW", "brightness": 0-1.0} }
* 

# I2C Slave on the RP2040
* Adafruit calls slave devices peripherals. use the i2cperipheral library once it is working (https://github.com/adafruit/circuitpython/issues/4536)
    * Looking into A Custom Build https://learn.adafruit.com/building-circuitpython/build-circuitpython
    * The Worked On Branch https://github.com/kstillson/circuitpython

* Seems like Circuit python may not support it until version 4.x https://github.com/adafruit/circuitpython/issues/437
* Arduino https://github.com/dgatf/I2C-slave-multi-address-RP2040/tree/master/arduino
* micro python example (Forum thread https://forum.micropython.org/viewtopic.php?t=11506)
    * Actual Snippet for Pico: http://www.crus.in/codes/espruino_pico_i2c.txt
    * Using Adafruit Register