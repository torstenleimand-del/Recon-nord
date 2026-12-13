# Nordsjælland recon: jeres egen udgave med deling af position

Pakken indeholder:

| Fil | Hvad |
|---|---|
| `index.html` | Selve programmet |
| `data.json` | Kortdata for Nordsjælland (6,6 MB) |
| `three.min.js` | 3D-motoren |
| `mqtt.min.js` | Forbindelse til serveren |
| `config.js` | Serveradresse, så alle får den udfyldt (valgfri) |

Alle filer skal ligge i **samme mappe**. Der må ikke være undermapper.

Siden skal ligge på en **https-adresse**. Ellers giver iPhone ikke lov til at bruge GPS.

---

## Trin 1: Lav en MQTT-server (gratis, ca. 10 min)

Serveren sender positioner videre mellem telefonerne. Eksemplet her bruger HiveMQ Cloud, men alle MQTT-servere med WebSocket over TLS (wss) kan bruges.

1. Gå til **console.hivemq.cloud** og opret en konto.
2. Opret en **Serverless**-cluster (den gratis), og vælg en region i EU.
3. Åbn clusteren, gå til **Access Management**, og opret et brugernavn og et kodeord.
   - Enten ét fælles login til gruppen, eller ét pr. person. Ét pr. person er bedst, fordi I så kan lukke én person ude.
4. Kopiér clusterens adresse, fx `abc123.s1.eu.hivemq.cloud`.
   - Adressen til siden bliver: `wss://abc123.s1.eu.hivemq.cloud:8884/mqtt`

## Trin 2: Læg siden på nettet (gratis, ca. 10 min)

Med GitHub Pages kan det gøres fra iPhone i Safari:

1. Opret en konto på **github.com**.
2. Opret et nyt repository (**+ › New repository**), fx `nordsjaelland`, og sæt det til **Public**. Gratis GitHub Pages kræver et offentligt repository.
3. Tryk **Add file › Upload files**, og vælg alle filerne fra pakken. Tryk **Commit changes**.
4. Gå til **Settings › Pages**. Under "Branch" vælger du `main` og `/ (root)`, og trykker **Save**.
5. Efter 1–2 minutter ligger siden på `https://DIT-BRUGERNAVN.github.io/nordsjaelland/`.

**Siden er offentlig, men det gør ikke noget.** Den indeholder kun kort. Positionerne ligger aldrig i siden. De går krypteret gennem serveren og kræver både login og gruppenøgle.

Hvis I vil have serveradressen udfyldt automatisk hos alle, kan I skrive den i `config.js`, før I uploader. **Skriv aldrig kodeord eller gruppenøgle i `config.js`.**

## Trin 3: På hver telefon

1. Åbn adressen i **Safari**.
2. Tryk på **Del**-knappen, og vælg **Føj til hjemmeskærm**. Så åbner den som en app.
3. Tryk **Gruppe › Forbindelse og deling**, og udfyld:
   - **Server**: `wss://…:8884/mqtt`
   - **Brugernavn** og **kodeord** fra trin 1
   - **Gruppenøgle**: en lang, fælles hemmelig sætning, fx 4–5 tilfældige ord. Den skal være ens hos alle, og I skal give den til hinanden personligt, ikke på sms.
4. Tryk **Forbind**.
5. Skriv dit **kaldenavn**, og slå **Del telefonens position** til. Tillad lokalitet, når iPhone spørger.

Du ser selv dig i listen som "(dig)", og de andre dukker op, når de deler.

## Det skal I vide

- **Skærmen skal være tændt og siden åben.** iPhone stopper GPS for websider, når skærmen låses eller man skifter app. Siden prøver at holde skærmen tændt, mens den deler. Det bruger batteri, så tag en powerbank med.
- **Positionen sendes** hvert 20. sekund, når du har flyttet dig over 10 m, og ellers mindst hvert minut.
- **Kryptering**: med gruppenøgle krypteres positionerne på telefonen (AES-256), før de sendes. Serveren ser kun krypteret data, et tilfældigt telefon-ID og jeres IP-adresse. Uden gruppenøgle står der "UKRYPTERET" i status.
- **Sidste position gemmes** krypteret på serveren, så en der forbinder senere straks ser, hvor de andre sidst var.
- **Mister nogen telefonen**, skal I skifte gruppenøgle, og kodeordet på serveren, hvis personen havde sit eget login.
- **Kræver mobildækning.** Uden net sendes intet. Det er det, Meshtastic-radioerne senere kan løse.
- Det her er til øvelse og træning. Det er ikke godkendt til tjenestebrug eller klassificerede oplysninger.

## Senere: Meshtastic-radioer

Siden kan også vise positioner fra Meshtastic-radioer, som sendes videre til den samme server. Det kræver:

- MQTT slået til i Meshtastic-appen med den samme server,
- "JSON output" slået til,
- emnet `msh/EU_868/2/json/#`.

Radioernes JSON er ikke krypteret med gruppenøglen. Beskyt dem med serverens login, og brug kun jeres egen server.
