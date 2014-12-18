# PluviometroI2C\_Slave
Questo package ha lo scopo di raggruppare tutte le componenti software dedicate alla gestione della scheda Arduino collegata al pluviometro e all'interrogazione delle componenti hardware connesse tramite I2C : 
*  Memoria  EEPROM 24LC256 da 32kb;
*  Tiny RTC.

Inoltre vengono fornite funzionalità per l'ottimizzazione dello spazio occupato in memoria dalle informazioni da salvare e un protocollo di interrogazione I2C per il trasferimento dei dati sempre attraverso protocollo I2C.

# Componenti software:
## [MemoryHandler](https://github.com/GregoSwe/pluviometroI2c/wiki/MemoryHandler)
Componente software adibita alla gestione, in lettura e scrittura, della memoria interna ed esterna all'interrogazione della RTC per il recupero della data e l'ottimizzazione dello spazio in memoria.
Inoltre gestisce la memoria per tenere traccia dei dati che sono già stati letti dalla scheda Master e quelli che devono ancora essere letti.
## Attributi
**Pubblici:**

`                                      `

**Privati:**

    private:
        [[int MEMORYADD]|https://github.com/GregoSwe/pluviometroI2c/wiki/Documentazione-scheda-Slave#int-MEMORYADD];      
        int RTCADD;           
        int unsigned MAXMEMORY;        
        int MAXSTACK;   
        int unsigned currentPosition;      
        int unsigned lastTimestampPosition;
        int unsigned timestampCount;  timestamp
        bool interrupted;     
        
###Descrizione degli attributi

* **[int MEMORYADD](https://github.com/GregoSwe/pluviometroI2c/wiki/Documentazione-scheda-Slave#int-MEMORYADD)** -> intero rappresentante l'indirizzo fisico nel bus della memoria EEPROM esterna;
* **int RTCADD**      --> intero rappresentante l'indirizzo fisico nel bus della tiny RTC;
* **int unsigned MAXMEMOR** -> intero rappresentante il numero di byte della memoria (32768 per la memoria utilizzata);


## Metodi
**Pubblici:**    

    public: 
        MemoryHandlerClass();
        void storeTimestamp();
        int newTimestamp();
        byte* getNewTimestamp(bool _letUnread);
        byte* getNewTimestamp(int _from,int _howmany,bool _letUnread);
        int memoryUsed();
        byte* getMemoryUsed();
        byte *getMemoryUsed(int _from,int _howMany);
        void checkInterrupt();
        void interrupt();
        int eraseMemory();    

**Privati:**  
 
    private:
        void ask_time(int * _params);
        void setCounters();
        void compressInformation(byte * _compressedValue, int * _array);
        void writeEEPROM(unsigned int,byte);
        byte readEEPROM(unsigned int);
        byte * getMemory(int _from,int _to); 
        int incrementCounters();
        byte decToBcd(byte _val); 
        byte bcdToDec(byte _val);
        int getInfo(int _position, int _type);
        int getInfo(byte*_byteArray, int _type);
        void updateCounter(int, int, int);      



### Descrizione dei metodi
**MemoryHandlerClass()**






- [MasterComunicationHandler](https://github.com/GregoSwe/pluviometroI2c/wiki/MasterComunicationHandler).