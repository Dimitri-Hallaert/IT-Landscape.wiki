#Wat is MogoDB en NoSQL?
MongoDB is een van de populairste NoSQL (Not Only SQL) databases ter wereld. In tegenstelling tot relationele databases zoals SQL server is MongoDB een document-oriented database.
Data wordt opgeslagen in zogenaamde BSON files. Dit betekent dat niet elk document in dezelfde collectie dezelfde velden moet hebben.
NoSQL databases zoals MongoDB hebben dus een aantal voordelen:
- Flexibiliteit: Je kan nieuwe velden aan data toevoegen zonder dat je de database structuur hoeft te wijzigen
- Data wordt als een soort JSON-object opgeslaan wat heel goed aansluit bij moderne programmeertalen 
- Ideaal voor het snel schrijven en lezen van grote hoeveelheden ongestructureerde data

## Praktische toepassingen
MongoDB wordt meestal ingezet in situaties waar data snel verandert of waar enorme hoeveelheden data verwerkt moeten worden zoals:
- Internet of Things: Gigantische hoeveelheden metingen per minuut
- Productcatalogus: Waar elk product andere eigenschappen heeft
- Real-time Analytics: Het loggen van gebruikersgedrag op websites

# Installatie via Docker container (zonder GUI)
Om via Docker een container met MongoDB te gebruiken kunnen we het volgende commando runnen in een terminal om een container aan te maken

`docker run -d \
  --name simpele_mongodb \
  -e MONGO_INITDB_ROOT_USERNAME=admin \
  -e MONGO_INITDB_ROOT_PASSWORD=secretpassword \
  -p 27017:27017 \
  mongo:latest`

Met dit commando maak je een container genaamd simpele_mongodb en stel je meteen ook de admin en het wachtwoord in. Ook worden de 