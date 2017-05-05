For each channel you will need one MAX31855 IC (integrated circuit) matched to your sensor type. Most likely you will use K-type sensor so use MAX31855K ICs.
The circuit is quite simple - see the datasheet https://datasheets.maximintegrated.com/en/ds/MAX31855.pdf.
Follow the application circuit and in addition consider putting a 10nF capacitor across the sensor input (it can be recommended according to other Maxim notes.
All SO pins (data) go to one Raspberry Pi GPIO.
All SCK pins (clock) go to one Raspberry Pi GPIO.
All CS pins (chip select) go to their own Raspberry Pi GPIO. In addition since these are active low, unless you can guarantee that the pins will never go low together then add a pull-up resistor (I'm going to try something like 4.7k&Omega;)