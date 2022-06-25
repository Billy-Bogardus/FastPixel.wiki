# Neo Pixel I2C Commands

# Default Init

# Init String ( Optional )
* Init String
    * Pin Name
    * Number of Strings
    * bpp (Bits per Pixel) 1-4
    * brightness 0.1 - 1.0
    * pixel_Order = "RGB", or "RGBW", or "GRB", or "GRBW"

# String On

# String Off

# Set String Colors
* Fill String: Files String with a single Color
    * Hex Commands Write 0x01 (String#) (OxFF R) (OxFF G) (OxFF B) (OxFF W)
* Set to Array: Fills string wiht array of colors loop untill the end of the lights is hit
    * Hex Commands Write 0x02 (String#) (OxFF R) (OxFF G) (OxFF B) (OxFF W)
* Direct Write - Write Colors directly to LEDs

# Animation
* Pixel Scroll
    * Direction
    * Speed
* Blink speed 10s - 0.01s
* Brightness 
    * Change Speed 10s - 0.01s 
    * Max and Min Brightness
* Scrool String to string
    * Speed
    * Direction
