# Registrering med eksisterende eksternNoekkel

Et klientsystem kan sende inn arkivmelding med registrering som har en eksternNoekkel som allerede er registrert i arkivet.

Da gjelder følgende regler:
- Dette skal ikke føre til en feilmelding men arkivet skal sende en kvittering melding av typen `no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.kvittering.xsd` som inneholder de nøkler for registreringen slik den allerede er i arkivet.
- Feltet `opprettetEllerEksisterende` i kvitteringen settes til verdien '**Eksisterende**' for å vise at dette ikke er opprettet.
- Arkivet skal ikke utføre noen endringer hvis registreringen inneholder noen endringer. 

## 

