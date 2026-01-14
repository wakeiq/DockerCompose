Compito Docker

Descrizione:
Progetto con Docker Compose che crea due servizi: web (applicazione web) e db (MySQL con persistenza dei dati).

Struttura:
docker-compose.yaml
.env (variabili d'ambiente)
README.md

Avvio:
Assicurarsi di avere Docker e Docker Compose installati
Copiare il file .env con le credenziali del database

Eseguire:

docker-compose up -d

Controllare i container con:

docker-compose ps

Lo status del db deve essere hHalty

Servizi:
web: applicazione web, dipende dal db
db: MySQL con volume per persistenza e healthcheck

Note:
Le variabili d'ambiente vengono caricate dal file .env
