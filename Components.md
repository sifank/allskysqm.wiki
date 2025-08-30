# Basic Components:
    • ZWO ASI 224mc camera (Most astro dealers)
    • 3.5mm f/2.8 Ultra Wide-Angle Circular Fisheye Lens for Micro Four Thirds (B&H Photo)
    • Raspberry PI V4 4GB memory (or V5, but different software proceedures)
    • Power Supply either:
        ◦ Wall plug, 5V 4A or
        ◦ PoE Hat (power over ethernet, you would need a PoE router or injector, but allows one cable – ethernet – instead of two – power and ethernet) (Adafruit)
    • Case/enclosure, if left outside then need waterproof one plus plastic dome for camera

# Optional Components:
    • USB GPS (Amazon, [Stratux GPYes 2.0 u-blox 8 USB GP](https://www.amazon.com/gp/f.html?C=3E92MSAD2LHAU&K=2EFPQ1F8T48MX&M=urn:rtn:msg:20250303230902b731aeb3ee5b4be787c53b840db0p0na&R=2ZWT0NCOWU4YW&T=C&U=%2Fdp%2FB0716BK5NT%3Fref_%3Dpe_125775000_1044873430_fed_asin_title&H=ZTVPBR4EXMR9AZEXTPG4D9J2144A&ref_=pe_125775000_1044873430_fed_asin_title)S)
    • SHT45 shielded Temp/Hum I2C sensor (AliExpress)
    • MS8607 I2c Temp/Hum/Pres – used for internal case (Adafruit)
    • TSL2591 I2C Lux sensor (Adafruit)
    • HiLetgo GY-906 MLX90614ESF Non-contact I2C IR Sensor – used for cloud temps (Amazon)
    • Wind Speed Sensor/3-Cup Anemometer (Inspeed)
    • Wind direction: reusing old Davis Instruments parts
    • Rain – two options:
        ◦ RJ11 (rainsensors.com)  detects even a single drop
        ◦ Rain bucket from old Davis Instruments parts

# Software:
    • Ubuntu 24.04 for Raspberry PI, desktop edition
    • Using Aaron Morris’s indi-allsky software (https://github.com/aaronwmorris/indi-allsky/wiki)
    • Software build procedure, integration/modifications, programs source, etc. see SifanK github wiki:
        ◦ https://github.com/sifank/allskysqm/wiki