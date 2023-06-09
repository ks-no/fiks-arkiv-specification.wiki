## Tilgang

### Test
Fiks har et komplett testmiljø som er koplet til testmiljøer av andre løsninger. For å få tilgang til Fiks test må en sende en liten mail til **fiks@ks.no** med hva en skal bruke testmiljøet til og om dere har testbrukere i idporten eller trenger det.

En må også ha en maskinporten klient fra idporten. Oppskrift på det ligger her: https://developers.fiks.ks.no/felles/difiidportenklient/

### Prod
Avtaler må signeres for bruke av Fiks, avtaler ligger her: https://svarut.wordpress.com/fiks/avtalen/
Når avtaler er signert og tilgang til fiks er gitt, må en ha maskinporten klient for prod: https://developers.fiks.ks.no/felles/difiidportenklient/

## Fiks konfigurasjon
En må så konfigurere opp Fiks IO i fiks platformen. Gå til https://forvaltning.fiks.test.ks.no/ for test eller https://forvaltning.fiks.ks.no/ for prod.
Aktiver tjenesten Fiks IO og lag en konto for Fagsystem eller Arkivsystem.

Arkivsystem bør velge at de støtter Gi Arkiv protokollen. Da vil andre kunne finne systemet om de søker etter det.

## Utvikle integrasjon

KS har laget klienter for java og .net. Informasjon om hvordan Fiks-Protokoll og Fiks-Arkiv henger sammen finnes her:
https://developers.fiks.ks.no/tjenester/fiksprotokoll/

Der finner man lenker videre til GitHub repositories for f.eks. Fiks-IO klienter for Java og .NET, bibliotek for Fiks-Arkiv protokollen, osv. 