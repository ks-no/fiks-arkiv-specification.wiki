# UTKAST: Notat på en saksmappe ved hjelp av merknad

_Under arbeid_

Som klientsystem trenger jeg å kunne lagre et notat som "fritekst" på en saksmappe, uten at det må være et dokument.
Analogien kan være gule lapper på en fysisk saksmappe.

## Merknad
Objektene saksmappe, registrering og dokumentbeskrivelse har mulighet for å ha en liste med "merknad" objekter.
Disse kan settes når man oppretter f.eks. en saksmappe, men nye notater i form av ``merknad`` må opprettes via en oppdateringsmelding.

### Ny merknad gjennom oppdatering
Man må sende inn nye merknader via meldingstypen "oppdater arkivmelding" : [no.ks.fiks.arkiv.v1.arkivering.arkivmelding.oppdater](Melding-Oppdater-arkivmelding)

### Merknadstype
Feltet `merknadstype` er ikke obligatorisk, men vil bli satt av arkivet hvis man ikke setter det selv.
Eller man kan bruke regel slik at arkivet setter dette slik man ønsker.

Les mer om regel i [Brukstilfelle - Regel](Brukstilfelle-Regel.md)

