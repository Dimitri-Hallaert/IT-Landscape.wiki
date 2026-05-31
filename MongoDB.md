![MongoDB logo](https://dbdb.io/media/logos/MongoDB_Logo_FullColor_RGB.png)

# Wat is MongoDB en NoSQL?
MongoDB is een van de populairste NoSQL (Not Only SQL) databases ter wereld. In tegenstelling tot relationele databases zoals SQL Server is MongoDB een document-geörienteerde database.
Data wordt opgeslagen in zogenaamde BSON files. Dit betekent dat niet elk document in dezelfde collectie dezelfde velden moet hebben.
NoSQL databases zoals MongoDB hebben dus een aantal voordelen:
- Flexibiliteit: Je kan nieuwe velden aan data toevoegen zonder dat je de databasestructuur hoeft te wijzigen
- Data wordt als een soort JSON-object opgeslagen wat heel goed aansluit bij moderne programmeertalen 
- Ideaal voor het snel schrijven en lezen van grote hoeveelheden ongestructureerde data

## Praktische toepassingen
MongoDB wordt meestal ingezet in situaties waar data snel verandert of waar enorme hoeveelheden data verwerkt moeten worden zoals:
- Internet of Things: Gigantische hoeveelheden metingen per minuut
- Productcatalogus: Waar elk product andere eigenschappen heeft
- Real-time Analytics: Het loggen van gebruikersgedrag op websites

# Installatie via Docker container (zonder GUI)

## 1. Container opstarten
Om via Docker een container met MongoDB te gebruiken kunnen we het volgende commando runnen in een terminal om een container aan te maken.

```bash
docker run -d --name simpele_mongodb -e MONGO_INITDB_ROOT_USERNAME=admin -e MONGO_INITDB_ROOT_PASSWORD=secretpassword -p 27017:27017 mongo:latest
```

Met dit commando maak je een container genaamd simpele_mongodb en stel je meteen ook de admin en het wachtwoord in. Ook wordt poort 27017 op je eigen systeem gelinkt met die van de container.

<img width="800" height="232" alt="image" src="https://github.com/user-attachments/assets/c83ad6c5-f396-480d-8a5c-c4087c60eb24" />

## 2. Verbinden via Mongo Shell
Nu de database draait, willen we erin kunnen werken. MongoDB heeft een ingebouwde command-line tool genaamd mongosh (Mongo Shell). We kunnen via Docker deze shell binnen de draaiende container openen met het volgende commando:

```bash
docker exec -it simpele_mongodb mongosh -u admin -p secretpassword
```

In de terminal zien we nu dit:

<img width="800" height="363" alt="image" src="https://github.com/user-attachments/assets/dffe0cc4-90b8-4ceb-a01a-631a80a1d25a" />

Dit betekent dat je bent ingelogd in de databaseomgeving.

## 3. Enkele basiscommando's in mongosh
Zodra we in mongosh zitten, kunnen we data aanmaken en opvragen.

### Lijst databases op
`show dbs`

Toont een lijst van alle huidige databases op de server.

<img width="288" height="122" alt="image" src="https://github.com/user-attachments/assets/f35aa13e-20ca-48c5-bbbf-b39afd368fc4" />

### Nieuwe database aanmaken en selecteren
`use test_database`

Als de database nog niet bestaat, wordt deze automatisch aangemaakt.

<img width="403" height="61" alt="image" src="https://github.com/user-attachments/assets/b74e55f6-a0b0-4ac8-9327-71cb03fcc9fa" />

### Data toevoegen
Om een document toe te voegen aan een collectie gebruik je
```javascript
db.testCollectie.insertOne({
  stringField: "Dit is een testfield",
  nummerField: 2,
  booleanField: true
})
```
Indien de collectie `testCollectie` nog niet bestaat wordt deze aangemaakt en wordt er één document aan toegevoegd.

<img width="720" height="287" alt="image" src="https://github.com/user-attachments/assets/b56cb3f2-01c4-458f-89f6-9e8ce435f661" />

Om meerdere documenten tegelijk toe te voegen, kan het volgende commando gebruikt worden:
```javascript
db.testCollectie.insertMany([
  { name: "Trigger Happy", element: "Tech" },
  { name: "Gill Grunt", element: "Water" }
])
```

<img width="668" height="337" alt="image" src="https://github.com/user-attachments/assets/54ec7bc9-9053-4628-bb49-5bb54f5f00ca" />

### Data opvragen
Om data op te vragen gebruiken we het .find() commando
```javascript
db.testCollectie.find()
```
Dit commando toont alle documenten in `testCollectie`

<img width="666" height="566" alt="image" src="https://github.com/user-attachments/assets/4f532a15-acbe-495b-8f29-eb6e97b45351" />

Hier dus de drie documenten die we net hebben aangemaakt.

Met een leeg `find()` commando krijg je alle documenten te zien. Je kan ook tussen de haakjes van het commando een query meegeven:

```javascript
db.testCollectie.find({element: "Tech"})
```
Dit commando zal enkel documenten tonen die voldoen aan de query.

<img width="784" height="256" alt="image" src="https://github.com/user-attachments/assets/46388ff9-a136-45fe-8b5a-cb84205ce6e8" />

Hier dus enkel documenten waar het element "Tech" is.

### Data verwijderen
Wil je data verwijderen? Dan gebruik je het `deleteOne` of `deleteMany` commando.
```javascript
db.testCollectie.deleteOne({element: "Tech"})
```
Het `deleteOne` commando zal het eerste document vinden dat voldoet aan de query en dit verwijderen. Het `deleteMany` verwijdert alle documenten die aan de query voldoen.

<img width="856" height="90" alt="image" src="https://github.com/user-attachments/assets/590f137a-79a5-4d45-8c3d-5f3238a7454d" />

Als we nu gaan kijken naar alle documenten (met het `find()` commando) in onze collectie zien we dat dit object verwijderd is.

<img width="672" height="431" alt="image" src="https://github.com/user-attachments/assets/7bbf041b-054f-4e1e-83fc-616607b829bf" />

## De shell afsluiten
Om terug uit de mongosh shell te gaan gebruik je simpelweg `exit`. Zo kom je terug terecht in de terminal van je eigen computer

# Installatie via Docker Compose (MongoDB + GUI)
Als je niet telkens met commando's wilt werken kan je naast de database ook een Graphical User Interface (GUI) gebruiken. Hier gebruiken we Mongo Express, een beheersoftware speciaal voor MongoDB.

Om de installatie te doen van zowel de MongoDB database en de GUI gebruiken we Docker Compose.

## 1. Configuratie
Maak op je PC een nieuwe folder aan en maak in deze folder een `docker-compose.yml` bestand aan. Open de folder in een texteditor zoals Visual Studio Code en voeg het volgende toe aan het `docker-compose.yml` bestand:

```yaml
version: '3.8'

services:
  mongodb:
    image: mongo:latest
    container_name: mijn_mongodb
    restart: always
    environment:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: secretpassword
    ports:
      - "27017:27017"
    volumes:
      - mongodb_data:/data/db

  mongo-express:
    image: mongo-express:latest
    container_name: mijn_mongo_express
    restart: always
    ports:
      - "8081:8081"
    environment:
      ME_CONFIG_MONGODB_ADMINUSERNAME: admin
      ME_CONFIG_MONGODB_ADMINPASSWORD: secretpassword
      ME_CONFIG_MONGODB_URL: mongodb://admin:secretpassword@mongodb:27017/
    depends_on:
      - mongodb

volumes:
  mongodb_data:
```

Zo worden zowel de database als de beheersoftware gedefinieerd en aan elkaar gelinkt. Ook wordt er een Docker Volume aangemaakt zodat data behouden blijft tussen het stoppen en starten van de container.

## 2. Containers opstarten
Open in deze map (die je net aanmaakte) een terminal en voer het `docker compose up -d` commando uit om alles te downloaden en op te starten.

<img width="800" height="137" alt="image" src="https://github.com/user-attachments/assets/52ddab32-bb1d-4bd9-aae3-b952500b7b15" />

## 3. Gebruik van Mongo Express
In onze Docker Compose configuratie hebben we Mongo Express gekoppeld aan poort 8081. Om toegang te krijgen tot de beheersoftware kunnen we in een browser dus naar http://localhost:8081 gaan. Hier word je gevraagd om een username en password te geven. Aangezien we in onze `docker-compose.yml` geen wachtwoord instelden voor Mongo Express kan je hier inloggen met de default user van Mongo Express:
username: `admin`
password: `pass`

Je krijgt het Mongo Express dashboard te zien:

<img width="800" height="436" alt="image" src="https://github.com/user-attachments/assets/f982e029-08f9-4644-b073-f41bc64359be" />

Hier kan je makkelijk via de interface databases aanmaken.

<img width="800" height="284" alt="image" src="https://github.com/user-attachments/assets/cf4d7621-2bcf-44c3-b809-50e9dadee678" />

Ook kun je eenvoudig collecties toevoegen.

<img width="800" height="138" alt="image" src="https://github.com/user-attachments/assets/81075d70-26ba-4f6e-9f89-b5196f7a372a" />

En tot slot kun je je documenten visueel beheren.

<img width="800" height="220" alt="image" src="https://github.com/user-attachments/assets/d3b05f16-0e99-493d-b478-7956d8291ef7" />

<img width="800" height="650" alt="image" src="https://github.com/user-attachments/assets/30469de0-8135-4fb2-bac2-aeb21d576995" />

<img width="800" height="112" alt="image" src="https://github.com/user-attachments/assets/c62f9615-4ca2-4054-bd87-9973219c8d44" />

Je kan ook gemakkelijk query's uitvoeren.

<img width="800" height="223" alt="image" src="https://github.com/user-attachments/assets/a58e56be-70c2-4b5e-8c70-9529e7c9b26d" />

# Beheer
## Back-ups
In het beheer van data is het belangrijk om back-ups te maken. Met het `mongodump` commando wordt een volledige back-up gemaakt van de database:
```bash
docker exec mijn_mongodb mongodump --username admin --password secretpassword --out /mongodb/backup
```

<img width="800" height="94" alt="image" src="https://github.com/user-attachments/assets/50d1178f-c363-4f3a-a0fd-a705ea9830f6" />

Deze backup is nu opgeslagen binnenin de container. Om deze over te zetten naar je eigen computer kan je het volgende commando gebruiken:
```bash
docker cp mijn_mongodb:/mongodb/backup ./backup
```
In de folder backup, die is aangemaakt op de plaats waar de terminal geopend was, zien we nu de backup staan

<img width="800" height="111" alt="image" src="https://github.com/user-attachments/assets/e67d47a9-d1f7-4299-b4f9-62374aa68baf" />

## Docker Volumes
Een Docker container is vluchtig. Als de container verwijderd wordt, wordt ook alle data die erin zit verwijderd. Om dit te voorkomen gebruikten we in het voorgaande voorbeeld Docker Volumes
```yaml
volumes:
  mongodb_data:
```
Hierdoor wordt data opgeslagen in een permanent Volume op de harde schijf van de computer die de containers draait. Als je dus de container stopt wordt er geen data verloren en zal de data nog aanwezig zijn de volgende keer dat je de container opnieuw opstart.

# Bronnen
- [Docker hub: Official MongoDB image](https://hub.docker.com/_/mongo/)
- [Docker Hub: Official Mongo-Express image](https://hub.docker.com/_/mongo-express/)
- [Medium: NoSQL, MongoDB, Mongo Express, and Docker](https://medium.com/javarevisited/nosql-mongodb-mongo-express-and-docker-d6a4355ff395)
- [MongoDB: NoSQL explained](https://www.mongodb.com/resources/basics/databases/nosql-explained)
- [MongoDB: CRUD operations](https://www.mongodb.com/docs/manual/crud/)
- [Docker: Volumes documentatie](https://docs.docker.com/engine/storage/volumes/)
- [MongoDB: Backup using mongodump](https://www.mongodb.com/docs/manual/core/backups/#back-up-with-mongodump)


