## PluviometroI2C\_Slave
Questo package ha lo scopo di raggruppare tutte le componenti software dedicate alla gestione della scheda Arduino collegata al pluviometro e all'interrogazione delle componenti hardware connesse tramite I2C : 
*  Memoria  EEPROM 24LC256 da 32kb;
*  Tiny RTC.

Inoltre vengono fornite funzionalità per l'ottimizzazione dello spazio occupato in memoria dalle informazioni da salvare e un protocollo di interrogazione I2C per il trasferimento dei dati sempre attraverso protocollo I2C.

### Componenti software:
- [MemoryHandler](https://github.com/GregoSwe/pluviometroI2c/wiki/MemoryHandler);
- [MasterComunicationHandler](https://github.com/GregoSwe/pluviometroI2c/wiki/MasterComunicationHandler).