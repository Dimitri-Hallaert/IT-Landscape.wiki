Docker is een software voor het maken en runnen van containers. Het laat toe om applicaties te draaien in hun eigen geisoleerde "containers". Hierdeoor hebben zee geen directe toegang tot de rest van het systeem of andere applicaties. 
Containers delen de kernel van het Operating System (OS) van de host. Daardoor werken applicaties binnen een container op vrijwel elk systeem dus hetzelfde.

## Voor Docker
Voor Docker de standaard werd runde servers applicaties op hun eigen systeem. Dit had echter veel nadelen: Alle applicaties konden aan het OS van de server, als er een van deze applicaties een crash veroorzaakte lag de hele server plat en dus ook alle andere applicaties. De oplossing voor deze problemen was het invoeren van Virtual Machines.

### Virtual Machines
Een Virtual Machine (VM) is een emulatie van een computer systeem binnen een ander systeem. Een VM heeft zijn eigen OS die volledig afzonderlijk is van die van de Host Server. Op een Host Server kan je meerder VM's hebben die elk een eigen applicatie draaien. Dit zorgt ervoor dat als een applicatie een van de VM's crasht, dat de andere VM's verder kunnen draaien en dus niet elke applicatie op de server down is.
Met zo'n Virtual Machines voorkom je ook het probleem van Dedicated Servers. Dit is wanneer je een server koopt om er dan maar een applicatie op te runnen. In dat geval gebruik je maar een klein deel van de resources van de server en betaal je dus veel geld voor een applicatie. Met Virtual Machines kan je dus op een server meerdere applicaties runnen en de resources ten volle benutten.

Virtual Machines brengen echter een aantal nadelen met zich mee. Het is een onefficient gebruik van resources aangezieen er een heel ander OS moet draaien op je systeem, De opstarttijd van een applicatie is langer aangezien er elke keer een heel systeem moet opstarten alvorens de applicatie kan starten, Wil je een nieuwe applicatie opstarten dan moet je een nieuwe VM aanmaken wat tijd, opslag en RAM kost, bovendien zijn de bestanden voor VM's ook groot wat het overzetten naar andere servers minder makkelijk maakt.
Om deze nadelen op te lossen kwamen er containers

### Containers
