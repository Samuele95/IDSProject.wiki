Architettura web a tre livelli su REST-API:

### Server
* Data tier: Servizio di persistenza dei dati su database relazionale;
* Logic tier: Funzionalità CRUD sui dati tramite una interfaccia REST-API; validazione dei dati inseriti nel sistema (pre-condizioni), computazione dei dati in maniera indipendente dai valori e dalle informazioni fornite dall'utente tramite il lato client (post-condizioni); 

### Client
* Presentation tier: Servizio di interazione con le API fornite a livello server, in modalità "stateless" o con assenza di memorizzazione di stato tra client e server. Lo scopo è di facilitare il disaccopiamento tra i due componenti, di modo che godano di autonomia operativa.