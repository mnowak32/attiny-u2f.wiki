Hardware:
 - an Attiny85 + quite large I2C EEPROM (AT24C1024?),
 - a 3.3V LDO,
 - a LED (or two) and a button for the UI.

Software:
 - V-USB (<https://www.obdev.at/products/vusb/index.html>) for an USB stack,
 - micro-ecc (<https://github.com/kmackay/micro-ecc>) or nano-ecc (<https://github.com/iSECPartners/nano-ecc>) for a key-pair generation and signing (secp256r1),
 - also, check the avr-crypto-lib (<http://git.cryptolib.org/avr-crypto-lib.git>),
 - The Entropy library (<https://sites.google.com/site/astudyofentropy/project-definition/timer-jitter-entropy-sources/entropy-library>) for a RNG,
 - a "factory supplied" encryption key in an ATTiny's EEPROM (locked),
 - whole content of an external EEPROM encrypted using the key (possibly with the NOEKEON algorithm?),
 - 

Doubts:
 - Will all the software fit in a tiny's 8k of flash???
 - Is 512 bytes of RAM enough for all subsystems?
 - Does adding an EEPROM encryption give any real advantage?
