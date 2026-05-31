![WordPress-logo](https://logos-world.net/wp-content/uploads/2020/10/WordPress-Logo.png)

# WordPress
WordPress is 's werelds meest populaire Content Management System en in deze guide wordt het gebruikt voor het maken van een online CV. WordPress is initieel ontworpen als een blogplatform en is uitgegroeid tot een volwaardig Content Management System.

## Waarom WordPress
Ik koos voor WordPress omdat het het meest gebruikte CMS is wereldwijd. Het heeft een officiële Docker-ondersteuning en een hoop documentatie en gratis thema's die mij zullen helpen bij het ontwerpen van een CV.

## Belangrijkste concepten
- WordPress is geschreven in PHP en maakt standaard gebruik van een MySQL database voor het opslaan van content, gebruikers en instellingen
- Gutenberg Editor: De standaard pagina-bouwer van WordPress werkt met blokken

## Populaire websites
WordPress wordt wereldwijd door 43% van alle websites gebruikt. Een aantal bekende voorbeelden zijn:
- The Walt Disney Company
- New York Times
- Microsoft
- Mozilla

# WordPress opstarten via Docker
Omdat WordPress afhankelijk is van een database om te kunnen werken, moeten er twee containers gestart worden: één voor de database en één voor WordPress zelf. De beste manier om dit te doen is door gebruik te maken van Docker Compose. Hieronder wordt in stappen uitgelegd hoe je dit kan doen:

## 1. Configuratie aanmaken

Maak een nieuwe map aan op je computer (bijv. `cv-website`) en maak daarin een bestand `docker-compose.yml`. Plaats volgende inhoud in het bestand:

```yaml
version: '3.8'

services:
  db:
    image: mysql:8.0
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: root_password
      MYSQL_DATABASE: wordpress_db
      MYSQL_USER: wp_user
      MYSQL_PASSWORD: wp_password
    volumes:
      - db_data:/var/lib/mysql

  wordpress:
    depends_on:
      - db
    image: wordpress:latest
    restart: always
    ports:
      - "8000:80"
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_USER: wp_user
      WORDPRESS_DB_PASSWORD: wp_password
      WORDPRESS_DB_NAME: wordpress_db
    volumes:
      - wp_data:/var/www/html

volumes:
  db_data:
  wp_data:
```

Met deze Docker Compose file start je zowel een MySQL database op als WordPress zelf.

## 2. Containers opstarten

Open een terminal in de map die je net aanmaakte en voer het volgende commando uit:

`docker compose up -d`

De images voor MySQL en WordPress worden gedownload en op de achtergrond opgestart.

<img width="600" height="111" alt="image" src="https://github.com/user-attachments/assets/c4b7a324-9243-4754-a86c-6d17e59d4a44" />

## 3. WordPress installeren

Navigeer in een browser naar http://localhost:8000 . Je krijgt dit scherm te zien:

<img width="800" height="457" alt="image" src="https://github.com/user-attachments/assets/b058415e-84ad-4702-9af0-dfd61d020232" />

Kies een taal en klik op continue. Voer een sitetitel en gebruikersgegevens in:

<img width="800" height="436" alt="image" src="https://github.com/user-attachments/assets/8ea69605-0415-46eb-b28c-90919677e9a5" />

Na het invullen van dit formulier kan je beginnen met WordPress.

<img width="800" height="437" alt="image" src="https://github.com/user-attachments/assets/77ee6f70-dddd-47e7-8bfc-8f6f1d6e8265" />

Bij problemen tijdens de installatie kan je volgende bronnen raadplegen:
- [Officiële WordPress Docker Hub documentatie](https://hub.docker.com/_/wordpress)
- [WordPress Support](https://nl.wordpress.org/support/)

# CV website
Deze lokale installatie van WordPress kan nu gebruikt worden om onze CV-website te maken.

## Custom thema
Om WordPress ten volle te benutten en het CV een mooie layout te geven heb ik een custom thema ingesteld. Dit kan je doen door naar `Appearance -> Themes` te gaan.

<img width="800" height="448" alt="image" src="https://github.com/user-attachments/assets/fe0c67bf-f6f1-4658-a497-a0f02d640175" />

Hier kan je op `add theme` klikken om te browsen in een gigantische collectie aan thema's. Ik koos voor deze CV-website voor het thema `Mavix resume`

<img width="525" height="479" alt="image" src="https://github.com/user-attachments/assets/fd7a6f15-a271-4284-b7aa-a284b7d9232d" />

klik op install om het toe te voegen aan jouw geïnstalleerde thema's en klik vervolgens op activate om het in te stellen als jouw website-thema.

<img width="800" height="434" alt="image" src="https://github.com/user-attachments/assets/4d40de3e-3f09-4745-b05b-0e4fd882d9ec" />

## Gekozen Thema customizen
Zodra je het thema geïnstalleerd hebt kan je op de customize knop klikken om het thema aan te passen. Hier kan je van alles aanpassen tot het eruit ziet zoals je wilt.

<img width="800" height="436" alt="image" src="https://github.com/user-attachments/assets/d3d63b1d-45f1-4a39-b065-7d4834b8a1d9" />

Zodra je al de aanpassingen hebt gemaakt die je wilt maken mag je niet vergeten op 'publish' te klikken. Vervolgens kan je vanuit het dashboard linksboven over je username hoveren en klikken op visit site om de site te bekijken zoals hij aan de gebruiker getoond zal worden.

<img width="800" height="436" alt="image" src="https://github.com/user-attachments/assets/37046893-550f-4da8-ad47-dc1a413e9a6c" />

<img width="800" height="351" alt="image" src="https://github.com/user-attachments/assets/b41672e7-0aa3-434d-a63a-58e303e380d6" />




# Bronnen
- [Websites built with WordPress](https://www.wpwebelite.com/blog/websites-built-with-wordpress/)
- [Youtube: How to run WordPress locally with Docker](https://www.youtube.com/watch?v=CnaROd6vyWc)
- [Medium: WordPress Dev environment with Docker](https://medium.com/@richardevcom/wordpress-development-environment-with-docker-ba52427bdd65)
- [Officiële WordPress Docker Hub documentatie](https://hub.docker.com/_/wordpress)
- [WordPress Support](https://nl.wordpress.org/support/)