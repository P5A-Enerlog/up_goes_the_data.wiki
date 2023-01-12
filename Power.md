The system is handling 3 different voltages:
- 12 V
- 5 V
- 3.3 V

The power supply is 12 V DC, it is then used to power the fan and the pyranometer. We found out that our power supply was outputing 16 V instead of 12 and may have been a problem during some tests, fortunately the final system is resilient to this kind of over voltage. Indeed, a step down power supply module (LM2596) is converting the 12 V (or more) to a stable 5 V, it has to be tuned with a screwdriver. The 5 V is powering the ESP32 board and the DHT22s. The ESP32 have a 3.3 V pin that is used to power the thermocouples and connect the anemometer.