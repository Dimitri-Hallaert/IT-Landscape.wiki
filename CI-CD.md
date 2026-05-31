![GitHub Actions logo](https://codefresh.io/wp-content/uploads/2023/06/1_GitHub_Actions_logo.png)

# Wat is CI/CD?
CI/CD staat voor Continuous Integration en Continuous Deployment (of Delivery). Het is een methode die helpt applicaties sneller op te leveren door het automatiseren van het build-, test- en releaseproces.

## Continuous Integration
Bij Continuous Integration is het de bedoeling dat developers code snel en vaak pushen. Elke aanpassing die werkt wordt meteen ook gepusht naar een repository zoals GitHub. Vervolgens wordt de applicatie automatisch gebuild en getest om te controleren of alles nog werkt zoals verwacht.

## Continuous Deployment/Delivery
Zodra het CI-gedeelte afgerond is, zorgt de CD-fase ervoor dat er volledig automatisch een release wordt voorbereid. Bij Continuous Delivery wordt deze release klaargezet en moet er nog manueel worden gereleased naar productie. Bij Continuous Deployment wordt de release ook automatisch gereleased.

# Voordelen van CI/CD
- Snellere releases: Nieuwe features en fixes komen sneller bij de klant terecht
- Betere code kwaliteit: Een belangrijk onderdeel van CI/CD zijn geautomatiseerde tests. Deze tests maken het mogelijk om consistent en vaak te testen. Zo worden bugs sneller opgespoord en kunnen ze opgelost worden voor er andere code bovenop gemaakt wordt.
- Kortere feedback loops: In plaats van manueel door het volledig releaseproces te moeten lopen en tegen het einde plots door te hebben dat er iets niet klopt, kan je met CI/CD snel feedback krijgen

# Een CI/CD Pipeline Opzetten
Hieronder wordt getoond hoe een geautomatiseerde CI/CD pipeline kan worden opgezet met behulp van GitHub Actions. Elke keer als er een aanpassing wordt gemaakt in de code, zal GitHub automatisch een nieuwe Docker Image bouwen en publiceren.

## 1. De applicatie en Dockerfile
Om een CI/CD pipeline te kunnen aanmaken heb je een applicatie en een Dockerfile nodig. Voor het opzetten van dit voorbeeld gebruikte ik de Todo-applicatie uit de [Docker getting started tutorial](https://docs.docker.com/get-started/workshop/02_our_app/).
De code kan je binnenhalen door in een folder het volgende commando uit te voeren:
```bash
git clone https://github.com/docker/getting-started-app.git
```

<img width="800" height="106" alt="image" src="https://github.com/user-attachments/assets/f9b80931-9874-45b1-8d7d-ceb728f2231e" />

Zodra je deze code hebt binnengehaald plaats je in de hoofdmap (waar ook de README.MD staat) een Dockerfile met de volgende inhoud:
```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY . .
RUN yarn install --production
EXPOSE 3000
CMD ["node", "src/index.js"]
```

<img width="700" height="296" alt="image" src="https://github.com/user-attachments/assets/b03901c9-e659-4584-b42c-30d9b3a51c9c" />


Zodra deze code lokaal in orde was. Heb ik deze via de Visual Studio Code interface naar mijn GitHub repository gepusht

<img width="800" height="420" alt="image" src="https://github.com/user-attachments/assets/a4810064-2b3d-46ad-a83b-93de4fae008b" />

## 2. GitHub actions configureren
Zodra dat onze applicatie op onze repository staat kunnen we een pipeline opzetten met GitHub Actions. In je GitHub repository ga je naar het tablad 'Actions':

<img width="800" height="419" alt="image" src="https://github.com/user-attachments/assets/1dee9b53-bb28-4f81-a6c9-e7764bef9630" />

Hier staan een aantal voorgestelde actions. Voor het bouwen en publiceren van de image zullen we de code van [GitHub docs](https://docs.github.com/en/actions/tutorials/publish-packages/publish-docker-images#publishing-images-to-github-packages) gebruiken. Klik dus op `set up a workflow yourself`

<img width="800" height="421" alt="image" src="https://github.com/user-attachments/assets/53e37660-a6f3-4ad2-8f82-33ff91818560" />

Er worden automatisch de juiste folders en bestanden aangemaakt in je repository en je komt in een texteditor terecht. Plak in deze editor de code van GitHub Docs en verander de branches naar de branch(es) die de build moeten triggeren (in deze repository `main`).
```yaml
#
name: Create and publish a Docker image

# Configures this workflow to run every time a change is pushed to the branch called `release`.
# Verander dit naar de branch die je wilt
on:
  push:
    branches: ['main']

# Defines two custom environment variables for the workflow. These are used for the Container registry domain, and a name for the Docker image that this workflow builds.
env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

# There is a single job in this workflow. It's configured to run on the latest available version of Ubuntu.
jobs:
  build-and-push-image:
    runs-on: ubuntu-latest
    # Sets the permissions granted to the `GITHUB_TOKEN` for the actions in this job.
    permissions:
      contents: read
      packages: write
      attestations: write
      id-token: write
      #
    steps:
      - name: Checkout repository
        uses: actions/checkout@v6
      # Uses the `docker/login-action` action to log in to the Container registry registry using the account and password that will publish the packages. Once published, the packages are scoped to the account defined here.
      - name: Log in to the Container registry
        uses: docker/login-action@65b78e6e13532edd9afa3aa52ac7964289d1a9c1
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      # This step uses [docker/metadata-action](https://github.com/docker/metadata-action#about) to extract tags and labels that will be applied to the specified image. The `id` "meta" allows the output of this step to be referenced in a subsequent step. The `images` value provides the base name for the tags and labels.
      - name: Extract metadata (tags, labels) for Docker
        id: meta
        uses: docker/metadata-action@9ec57ed1fcdbf14dcef7dfbe97b2010124a938b7
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
      # This step uses the `docker/build-push-action` action to build the image, based on your repository's `Dockerfile`. If the build succeeds, it pushes the image to GitHub Packages.
      # It uses the `context` parameter to define the build's context as the set of files located in the specified path. For more information, see [Usage](https://github.com/docker/build-push-action#usage) in the README of the `docker/build-push-action` repository.
      # It uses the `tags` and `labels` parameters to tag and label the image with the output from the "meta" step.
      - name: Build and push Docker image
        id: push
        uses: docker/build-push-action@f2a1d5e99d037542a71f64918e516c093c6f3fc4
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
      
      # This step generates an artifact attestation for the image, which is an unforgeable statement about where and how it was built. It increases supply chain security for people who consume the image. For more information, see [Using artifact attestations to establish provenance for builds](/actions/security-guides/using-artifact-attestations-to-establish-provenance-for-builds).
      - name: Generate artifact attestation
        uses: actions/attest@v4
        with:
          subject-name: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME}}
          subject-digest: ${{ steps.push.outputs.digest }}
          push-to-registry: true
```

<img width="800" height="420" alt="image" src="https://github.com/user-attachments/assets/9fc70cc5-2d11-4587-8193-62daa7d28276" />

Wil je meer uitleg over wat elk onderdeel van de code doet dan kan je terecht op [GitHub Docs](https://docs.github.com/en/actions/tutorials/publish-packages/publish-docker-images#publishing-images-to-github-packages)

Geef de file een logische naam bv: `docker-publish.yml` en klik op Commit changes.

<img width="800" height="418" alt="image" src="https://github.com/user-attachments/assets/5882d1bd-1a5b-45c1-b651-2f1a3ea53e1a" />

In de pop-up die tevoorschijn komt geef je een commit message met eventueel een description en duid je de branch aan waarop je wilt committen (hier opnieuw `main`) en bevestig door op commit te klikken.

<img width="500" height="541" alt="image" src="https://github.com/user-attachments/assets/79e93240-21c4-446b-8bc5-90295d9662f1" />

In de actions tab van de repository zie je nu dat de action een eerste keer runt

<img width="800" height="419" alt="image" src="https://github.com/user-attachments/assets/93921151-b9c1-43c3-a0eb-78676f0128ad" />

Uiteindelijk zal de action completen

<img width="800" height="417" alt="image" src="https://github.com/user-attachments/assets/b4946c22-0d3c-48a4-8ec7-7e53e0b0c832" />

## 3. De action testen
Om te testen of de automatisering echt werkt kunnen we nu een kleine aanpassing maken in de applicatie. Ik veranderde bijvoorbeeld een button in `src\static\js\app.js`
Zodra we die code pushen zou de action automatisch in gang moeten schieten:

<img width="800" height="156" alt="image" src="https://github.com/user-attachments/assets/e5ea27b5-4c7c-4c89-8277-3bf001f0d480" />

## 4. De gepubliceerde image
Na een succesvolle run is de Docker image beschikbaar. Je vindt deze terug onder packages op de hoofdpagina van de GitHub repository

<img width="800" height="420" alt="image" src="https://github.com/user-attachments/assets/4a219dcb-759d-4278-ab5f-53d9e5cdeb65" />

De image staat nu op GitHub Container Registry en kan door iedereen met toegang aan de repository opgehaald worden met `docker pull ghcr.io/dimitri-hallaert/it-landscape:main`

<img width="800" height="160" alt="image" src="https://github.com/user-attachments/assets/ca66a0f9-f9a8-4f6e-bd38-3ca75bdb10db" />


# Bronnen:
- [GitHub: Understanding GitHub Actions](https://docs.github.com/en/actions/learn-github-actions/understanding-github-actions)
- [Jetbrains: Benefits of CI/CD](https://www.jetbrains.com/teamcity/ci-cd-guide/benefits-of-ci-cd/)
- [Docker: Getting started app](https://docs.docker.com/get-started/workshop/02_our_app/)
- [GitHub: publish images to GitHub packages](https://docs.github.com/en/actions/tutorials/publish-packages/publish-docker-images#publishing-images-to-github-packages)
- [GitHub blog: How to build a CI/CD Pipeline](https://github.blog/enterprise-software/ci-cd/build-ci-cd-pipeline-github-actions-four-steps/)