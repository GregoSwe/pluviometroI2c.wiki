Questo software è stato realizzato da Gregorini Marco (marco.grego[at]hotmail.it) uno studente universitario dell'Università degli Studi di Padova durante un periodo di stage presso ARPA Veneto.
********************************
###Documentazione:
- [Scheda Slave](https://github.com/GregoSwe/pluviometroI2c/wiki/Documentazione-scheda-Slave)
- [Libreria Master](https://github.com/GregoSwe/pluviometroI2c/wiki/Documentazione-libreria-Master)

*********************************
###Componenti utilizzate:
- Memoria EEPROM 24LC256 da 32kb;
- Tiny RTC.

![Schema connessioni ](https://raw.githubusercontent.com/GregoSwe/pluviometroI2c/master/pluvi_bb.png)
********************************
###Librerie esterne utilizzate:

- [Wire.h](http://arduino.cc/en/reference/wire) -> per la comunicazione I2C;
- [DS1307RTC.h](https://www.pjrc.com/teensy/td_libs_DS1307RTC.html) -> per l'interrogazione tramite I2C della RTC;
- [EEPROM.h](http://arduino.cc/en/Reference/EEPROM) -> per l'utilizzo della memoria interna al microprocessore.

*********************************

_Questo codice viene rilasciato con licenza GPL [GNU GENERAL PUBLIC LICENSE](http://it.wikipedia.org/wiki/GNU_General_Public_License)_