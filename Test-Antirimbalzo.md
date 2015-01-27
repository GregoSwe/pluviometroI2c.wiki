I pluviometri sono soggetti spesso ad un problema meccanico definito "rimbalzo". Questa problematica  viene causata da una eccessiva oscillazione della bascula, la quale oscillando velocemente tende a rimbalzare, creando un segnale falso positivo.

Questo problema può essere risolto in due modi:
- **Livello Hardwere:** con il miglioramento della struttura stessa del Pluviometro, ad esempio tramite tappini in gomma che attutiscono la basculata;
- **Livello Software:** ignorando input ricevuti dal pluviometro se ricevuti con intervalli troppo brevi.

Nel seguente progetto si è deciso di applicare sia una soluzione Hardware, lungi dal mio lavoro, sia una soluzione Software.

Per effettuare questo test è stata spostata manualmente la bascula il più velocemente possibile. Come si può notare dall'immagine, nessuna delle basculate supera i 0.5 secondi di intervallo fra l'una e l'altra, in quanto il tempo per l'antirimbalzo è stato impostato a 0.5 secondi

![Immagine test antirimbalzo](https://raw.githubusercontent.com/GregoSwe/pluviometroI2c/master/test_rimbalzo.png)

E' stato poi effettuato un secondo test, privo di rimbalzo, per verificare quanto possa essere breve l'intervallo fra un rimbalzo simulato a mano e l'altro

![Secondo test, senza Software antirimbalzo](https://github.com/GregoSwe/pluviometroI2c/blob/master/secondo_test_rimbalzo.png)

Ed infine un ultimo test per verificare l'entità del rimbalzo effettuando delle basculate non a mano

![Test rimbalzo non manuale](https://raw.githubusercontent.com/GregoSwe/pluviometroI2c/master/terzo_test_rimbalzo.png)