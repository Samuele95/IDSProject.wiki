Architettura web a tre livelli su REST-API:

### Server
* Data tier: Servizio di persistenza dei dati su database relazionale;
* Logic tier: Funzionalità CRUD sui dati tramite una interfaccia REST-API; validazione dei dati inseriti nel sistema (pre-condizioni), computazione dei dati in maniera indipendente dai valori e dalle informazioni fornite dall'utente tramite il lato client (post-condizioni); 

![Screenshot from 2023-12-13 15-19-01](https://github.com/Samuele95/IDSProject/assets/94041647/bc1a7727-cc3f-4855-be44-277b865323c4)

### Client
* Presentation tier: Servizio di interazione con le API fornite a livello server, in modalità "stateless" o con assenza di memorizzazione di stato tra client e server. Lo scopo è di facilitare il disaccopiamento tra i due componenti, di modo che godano di autonomia operativa.

![Screenshot from 2023-12-13 15-21-04](https://github.com/Samuele95/IDSProject/assets/94041647/d86ef6a1-e585-460e-be92-80ca819319a8)


### Diagramma delle classi completo
![proj](https://github.com/Samuele95/IDSProject/assets/94041647/80e8404b-1807-4b0b-a3b8-a826e54f3f03)

### Design patterns
Durante lo sviluppo, sono stati adottati i seguenti design patterns:
* Abstract factory: per la generazione delle dashboard;
* Decorator: per la personalizzazione degli elementi della GUI;
* Bridge: per il disaccoppiamento, nell'applicazione client, tra il servizio di accesso alla API lato server e la rappresentazione dei dati ottenuti con elementi della GUI;
* Facade: per fornire una interfaccia di accesso comune ai servizi API lato server