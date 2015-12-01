Hardware:
 - an Attiny85 + quite large I2C EEPROM (AT24C1024?),
 - a 3.3V LDO,
 - a LED (or two) and a button for the UI.

Software:
 - V-USB for a USB stack,
 - a "factory supplied" encryption key in an ATTiny's EEPROM (locked),
 - whole content of an external EEPROM encrypted using the key (possibly with the NOEKEON algorithm?),
 - 