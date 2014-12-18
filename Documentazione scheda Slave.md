# PluviometroI2C\_Slave
Questo package ha lo scopo di raggruppare tutte le componenti software dedicate alla gestione della scheda Arduino collegata al pluviometro e all'interrogazione delle componenti hardware connesse tramite I2C : 
*  Memoria  EEPROM 24LC256 da 32kb;
*  Tiny RTC.

Inoltre vengono fornite funzionalità per l'ottimizzazione dello spazio occupato in memoria dalle informazioni da salvare e un protocollo di interrogazione I2C per il trasferimento dei dati sempre attraverso protocollo I2C.

# Componenti software:
## [MemoryHandler](https://github.com/GregoSwe/pluviometroI2c/wiki/MemoryHandler)
Componente software adibita alla gestione, in lettura e scrittura, della memoria interna ed esterna all'interrogazione della RTC per il recupero della data e l'ottimizzazione dello spazio in memoria.
Inoltre gestisce la memoria per tenere traccia dei dati che sono già stati letti dalla scheda Master e quelli che devono ancora essere letti.
### Metodi
* `public:` 
 * `[[MemoryHandlerClass() | MemoryHandlerClass()-ref]];`
 * `void storeTimestamp();` 
 * `int newTimestamp();`
 * `byte* getNewTimestamp(bool _letUnread);` 
 * `byte* getNewTimestamp(int _from,int _howmany,bool _letUnread);`
 * `int memoryUsed();`
 * `byte* getMemoryUsed();`
 * `byte *getMemoryUsed(int _from,int _howMany);`
 * `void checkInterrupt();`
 * `void interrupt();`
 * `int eraseMemory();`           

- private:


### Descrizione dei metodi
**[[MemoryHandlerClass()-ref]]**
### Attributi
- private:

- public: 





- [MasterComunicationHandler](https://github.com/GregoSwe/pluviometroI2c/wiki/MasterComunicationHandler).