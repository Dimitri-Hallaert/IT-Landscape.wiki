![Docker logp](https://logos-world.net/wp-content/uploads/2021/02/Docker-Logo.png)
Docker is een software voor het maken en runnen van containers. Het laat toe om applicaties te draaien in hun eigen geïsoleerde "containers". Hierdoor hebben ze geen directe toegang tot de rest van het systeem of andere applicaties. 
Containers delen de kernel van het Operating System (OS) van de host. Daardoor werken applicaties binnen een container op vrijwel elk systeem dus hetzelfde.

# Voor Docker
Voordat Docker de standaard werd, runden servers applicaties op hun eigen systeem. Dit had echter veel nadelen: Alle applicaties deelden hetzelfde OS. Als één applicatie een crash veroorzaakte, lag de hele server plat en dus ook alle andere applicaties. De oplossing voor deze problemen was het invoeren van Virtual Machines.

## Virtual Machines
Een Virtual Machine (VM) is een emulatie van een computersysteem binnen een ander systeem. Een VM heeft zijn eigen OS die volledig afzonderlijk is van die van de Host Server. Op een Host Server kan je meerdere VM's hebben die elk een eigen applicatie draaien. Dit zorgt ervoor dat als een applicatie een van de VM's crasht, dat de andere VM's verder kunnen draaien en dus niet elke applicatie op de server down is.
Met Virtual Machines voorkom je ook het probleem van Dedicated Servers. Dit is wanneer je een server koopt om er dan maar één applicatie op te runnen. In dat geval gebruik je maar een klein deel van de resources van de server en betaal je dus veel geld voor een applicatie. Met Virtual Machines kan je dus op een server meerdere applicaties runnen en de resources ten volle benutten.

Virtual Machines brengen echter een aantal nadelen met zich mee. Het is een inefficiënt gebruik van resources aangezien er een heel ander OS moet draaien op je systeem. De opstarttijd van een applicatie is langer aangezien er elke keer een heel systeem moet opstarten alvorens de applicatie kan starten. Wil je een nieuwe applicatie opstarten dan moet je een nieuwe VM aanmaken wat tijd, opslag en RAM kost. Bovendien zijn de bestanden voor VM's ook groot wat het overzetten naar andere servers minder makkelijk maakt.
Om deze nadelen op te lossen kwamen er containers.

## Docker Containers
Containers doen aan virtualisatie op het niveau van het besturingssysteem. In plaats van telkens een volledig besturingssysteem te draaien, delen alle containers op een systeem de kernel van de host. Containers blijven wel steeds van elkaar geïsoleerd. Het feit dat niet elke container ook een volledige OS met zich mee moet dragen maakt ze enorm lichtgewicht wat een hoop voordelen biedt:
* Consistentie: Een container runt op elk systeem hetzelfde
* Efficiëntie: Containers zijn lichter dan VM's en je kan er dus meer draaien op een server
* Isolatie: Als één container crasht hebben de andere containers op dezelfde server daar geen last van
* Schaalbaarheid: Omdat containers zo efficiënt en snel zijn kunnen er ook heel snel nieuwe containers opgestart worden om bijvoorbeeld een plotselinge verhoging van verkeer te compenseren

Containers bieden dus extra voordelen bovenop de voordelen van Virtuele Machines. In onderstaande afbeelding wordt er een grafische voorstelling gegeven van het verschil in architectuur tussen het gebruik van Virtuele Machines en containers.
![vergelijking VMs en Containers](https://wac-cdn.atlassian.com/dam/jcr:92adde69-f728-4cfc-8bab-ba391c25ae58/SWTM-2060_Diagram_Containers_VirtualMachines_v03.png?cdnVersion=1374)
Bron: [Atlassian](https://www.atlassian.com/microservices/cloud-computing/containers-vs-vms)

## Huidige toepassingen
Vandaag de dag is Docker de standaard in de software-industrie. Hieronder enkele voorbeelden van toepassingen waar containers vaak voor gebruikt worden:
* CI/CD pipelines: voor het automatiseren van testing in verschillende environments (DEV, TST, PROD) door één keer een image te builden en deze te runnen in alle environments
* Cloud migration: Het containeren van oude applicaties om ze makkelijk te runnen op cloud platforms
* Schaalbare web-applicaties: Op momenten met een groot verkeer kunnen er snel nieuwe containers opgezet worden
* Lokale ontwikkelomgevingen: Developers kunnen snel aan een project meewerken, zonder dat ze zelf handmatig databases moeten opzetten of programmeertalen moeten installeren op hun systeem

# Docker installatie

Om Docker te kunnen gebruiken heeft een systeem Docker Engine nodig. Op Linux systemen kan dit rechtstreeks geïnstalleerd worden. Voor Windows en MacOS gaat dit enkel via Docker Desktop. In deze wiki toon ik hoe je Docker Desktop kan installeren op een Windows systeem.
De installatie gebeurt via een installer die men kan vinden op de [officiële Docker website](https://docs.docker.com/desktop/setup/install/windows-install/)

Docker desktop maakt gebruik van Linux. Om het te gebruiken op Windows moet je dus eerst Windows Subsystem for Linux (WSL) aanzetten in je Windows settings. De volgende stappen tonen hoe je WSL aanzet en de Docker Desktop installer runt:
1. Zoek in het startmenu van Windows naar "Turn Windows features on or off"
<img width="364" height="61" alt="image" src="https://github.com/user-attachments/assets/cf3e44dc-c1e2-4201-897a-b59df0ec0c43" />

2. Zoek in deze window naar Windows Subsystem for Linux en vink het aan:
<img width="300" height="269" alt="image" src="https://github.com/user-attachments/assets/f5e2c66f-0dd7-4eef-a00d-960852215f36" />

3. Herstart je computer
4. Eens dat WSL aan staat kan je de installer runnen
5. Vink tijdens de installatie de optie "Use WSL 2 instead of Hyper-V" aan
<img width="542" height="243" alt="image" src="https://github.com/user-attachments/assets/f0298a02-2885-4eb7-a00b-c08238826098" />

6. Na een succesvolle installatie kan je op "close" klikken (eventueel je systeem heropstarten als dit gevraagd wordt) en Docker Desktop starten

## Het gebruiken van Docker
Docker Desktop heeft een handige UI om containers op jouw systeem te managen.

<img width="600" height="266" alt="image" src="https://github.com/user-attachments/assets/7b28cd86-bd85-44b9-ac53-3d0b2472e752" />


Het is echter een goed idee om ook de commando's te kennen in het geval dat een server of een ander systeem geen GUI heeft om containers te managen. In dit deel van de wiki toon ik enkele basiscommando's die je helpen bij het opzetten en managen van containers.

**In de voorbeeldcommando's worden veranderlijke delen getoond met <>. Onder de commando's staat telkens een uitleg wat er op die plaats moet staan**

## Aanmaken van containers
Voor het aanmaken van een Docker container heb je een Dockerfile nodig. Deze Dockerfile gebruik je voor het aanmaken van een image en die image wordt gebruikt bij het aanmaken van een container.

### Docker build
Om een image te maken van een Dockerfile gebruik je het commando docker build:

`docker build -t <tag> .`

Met optie -t kan je zelf een `<tag>` schrijven die dan als "human-readable name" gebruikt wordt voor jouw container. Het punt `.` zegt tegen te terminal dat het in de huidige directory moet zoeken naar de Dockerfile.

### Docker run
Dit commando start een image op in een nieuwe container:

`docker run -d -p <host_port>:<container_port> --name <naam> <image_name>`

* optie -d draait de container op de achtergrond zodat de terminal vrij blijft
* optie -p koppelt een poort van je eigen systeem `<host_port>` met een poort binnen de container `<container_port>`
* optie --name geeft je container een `<naam>`
* '<image_name>' geeft aan welke image je wilt draaien.

## Managen van containers
Eens je containers hebt aangemaakt op je systeem kan je ze met volgende commando's managen

### Containers oplijsten
Met commando `docker ps` lijst je al de actieve containers op. Optie -a kan worden meegegeven om ook alle niet actieve containers op te lijsten:

<img width="600" height="151" alt="image" src="https://github.com/user-attachments/assets/9d471ea3-298a-47f4-b240-e48f97dc716b" />

### Starten en stoppen van containers
`docker start <container_id>` start een container met de gegeven id op en `docker stop <container_id>` stopt een container.
_Tip: gebruik `docker ps -a` om makkelijk id's van containers terug te vinden_

<img width="600" height="50" alt="image" src="https://github.com/user-attachments/assets/2d9339cf-9203-40b1-b22e-5251ef479014" />

### Containers verwijderen
`docker rm <container_id>` verwijdert een niet actieve container

<img width="600" height="27" alt="image" src="https://github.com/user-attachments/assets/1bfe7cea-7c59-4235-952e-ae5362ede299" />

### Images verwijderen
`docker rmi <image_id>` verwijdert een image.

### Container logs bekijken
Het commando `docker logs <container_id>` toont de console-output van een bepaalde container wat handig is voor het opsporen van bugs.


# Dockerfile
Om een Docker container aan te maken heb je een Dockerfile nodig. Dit is een soort recept dat instructies bevat om de image te bouwen. Hierin vermeld je bijvoorbeeld vanaf welk besturingssysteem je wilt starten en welke dependencies geïnstalleerd moeten worden. Zodra je deze Dockerfile build, wordt er een image gegenereerd.

## Voorbeeld
Het volgende voorbeeld toont een Dockerfile voor een simpele Node.js webapplicatie met telkens een korte uitleg bij elke regel

```dockerfile
# 1. Bepaal de basis-image
FROM node:18-alpine

# 2. Stel de werkmap in binnen de container
WORKDIR /app

# 3. Kopieer package-bestanden voor de dependencies
COPY package*.json ./

# 4. Voer een commando uit om de dependencies te installeren
RUN npm install

# 5. Kopieer de rest van de broncode naar de container
COPY . .

# 6. Documenteer op welke poort de container intern luistert
EXPOSE 3000

# 7. Het uiteindelijke commando dat start zodra de container opstart
CMD ["node", "server.js"]
```
# Docker Compose
Wanneer applicaties complexer worden bestaan ze vaak uit verschillende componenten. Zo heeft een applicatie misschien zowel een frontend als een backend en een database. Het handmatig moeten opstarten van al deze aparte componenten wordt snel vervelend. Hiervoor bestaat er Docker Compose.

Docker Compose is een tool waarmee je applicaties met meerdere containers kunt beheren. In plaats van elke container apart te moeten starten, maak je een `docker-compose.yaml` bestand aan die een configuratie bevat om alle containers in één commando te kunnen opstarten.
Zo'n bestand zou er als volgt kunnen uitzien:

```yaml
version: '3.8'

services:
  web:
    build: .
    ports:
      - "5000:5000"
    volumes:
      - .:/code
    depends_on:
      - redis

  redis:
    image: "redis:alpine"
```

Hier wordt er een redis-database gekoppeld aan een webapplicatie. Om deze `docker-compose.yaml` uit te voeren en de containers te starten gebruik je het commando `docker compose up` met eventueel een -d optie om het detached te runnen.


# Bronnen
- [Atlassian: Containers vs VMs](https://www.atlassian.com/microservices/cloud-computing/containers-vs-vms)
- [Docker: What is a container](https://www.docker.com/resources/what-container/)
- [Docker: Install docker desktop](https://docs.docker.com/desktop/setup/install/windows-install/)
- [How to enable WSL](https://www.supportyourtech.com/articles/how-to-enable-wsl-in-windows-11-a-step-by-step-guide/)
- [Medium: Docker From Basics to Real-World Use Cases](https://medium.com/@abbaskhizar/docker-from-basics-to-real-world-use-cases-e3d18fe9b8d0)
- [GeeksForGeeks: What is Dockerfile](https://www.geeksforgeeks.org/cloud-computing/what-is-dockerfile/)
- [Docker: How compose works](https://docs.docker.com/compose/intro/compose-application-model/)
