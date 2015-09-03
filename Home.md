Welcome to the Hashem wiki!

# Hardware

* Laser-cut (acrylic or wood) casing: http://audreyt.org/tmp/hashem-lasercut.zip
** Please adjust the size to fit your hand
* Arduino Micro
* 22 linear key switches http://www.keyboardco.com/product/matias-quiet-linear-key-switch-module.asp
* Some keycaps (To be filled by @obra)

# Wiring

* Solder each switch's one pin into a circle (ground), and connect the other pin to Arduino Micro.
* See https://github.com/obra/Hashem/blob/master/KeyboardConfig.h for available pins.
** Any kind of wiring is fine — simply adjust KeyboardConfig.h to fit

# Software

* Open `Hashem.ino` and flash it https://github.com/keyboardio/KeyboardioFirmware/wiki/Flashing-the-firmware
** Press Reset key at the Arduino Micro for a few seconds, release it, then flash.
* Install Plover from http://openstenoproject.org/.
** Voilà, an English steno machine!

# Chinese-Specific Software

* TBD