
![plplatform](https://github.com/Samuele95/IDSProject/assets/94041647/3e1fdb61-5370-48bb-9f84-de6a46c7b93c)

Progetto per l'esame di "Ingegneria del Software", corso di laurea in Informatica, Università degli Studi di Camerino.

## Dettagli
L'applicazione client è fornita come applicazione Streamlit.
L'applicazione server è fornita come servizio Django.
Fortemente consigliata l'installazione tramite Docker compose. Ulteriori modalità di installazione sono indicate nel Wiki

## Business case
Sviluppo di una piattaforma ad uso delle imprese e dei clienti, volta a favorire rapporti di fidelizzazione. Questa piattaforma mira a fornire un hub comune in cui gli esercizi commerciali si presentano al pubblico e comunicano tra loro e con i clienti stessi. Gli esercizi commerciali possono riunirsi in comuni “programmi fedeltà”, canali che costituiscono un mezzo attraverso il quale un cliente può ottenere vantaggi economici e premi grazie alla fedeltà nei confronti dell'esercizio commerciale o del consorzio di imprese aderenti al programma stesso, mentre gli esercizi commerciali sa adottare strategie volte a fidelizzare i clienti esistenti e ad acquisirne di nuovi.

## Servizi forniti

### Dashboard (Customer - Cashier - Business Owner)
Raggiungibile da ```http://{client}:8501/```. In un container Docker, l'indirizzo IP di default è 0.0.0.0.
![Screenshot from 2023-12-13 15-29-05](https://github.com/Samuele95/IDSProject/assets/94041647/4f710ef9-dd99-4466-925c-65cfc3f4abd4)

## Admin dashboard
Raggiungibile da ```http://{server}:8000/admin/```
Profilo admin di default:
- username: admin
- password: admin

![Screenshot from 2023-12-13 14-54-27](https://github.com/Samuele95/IDSProject/assets/94041647/be1cca95-8b68-4e76-b92e-2736f55531a8)


### Swagger-UI API Documentation 

Raggiungibile da ```http://{server}:8000/api/schema/swagger-ui/```
![Screenshot from 2023-12-13 14-52-14](https://github.com/Samuele95/IDSProject/assets/94041647/7926213c-2531-4822-b467-59bdcbcdf377)
