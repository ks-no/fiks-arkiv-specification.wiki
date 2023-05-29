# Meldingstyper

Hver meldingstype som har innhold har et tilhørende skjema, med samme navn, som følger med i denne versjonen av protokollen.
Mottat-melding f.eks. har ikke noe skjema da den ikke har noe innhold.

## Kart over meldingstypene

Dette kartet er generert ut i fra `meldingstyper.json` vha PlantUML

### Forklaringer til meldingstyper.json

**id**: Navn på meldingstypen.

**harPayload**: Skal melding inneholde payload.

**payloadFilnavn**: Navnet payload-filen skal ha. Payload er meldingen som skal være i henhold til skjemaet som tilhører denne meldingstypen.

**kanSvareMed**: Meldingstyper denne meldingen kan svare med. Typisk en respons, kvittering, mottatt eller eventuelle feilmeldinger.

**erSvarPaa**: Hvilken melding(er) er denne meldingen et svar på.


![meldingstyper](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Schema/V1/meldingstyper/meldingstyper.svg)


## Arkivering
 
### [no.ks.fiks.arkiv.v1.arkivering.arkivmelding](https://github.com/ks-no/fiks-arkiv-specification/blob/main/Schema/V1/no.ks.fiks.arkiv.v1.arkivering.arkivmelding.xsd)

**Formål**: Arkivere. Opprette mappe, saksmappe, journalpost, dokument osv i et arkiv.  

### [no.ks.fiks.arkiv.v1.arkivering.arkivmelding.kvittering](https://github.com/ks-no/fiks-arkiv-specification/blob/main/Schema/V1/no.ks.fiks.arkiv.v1.arkivering.arkivmelding.kvittering.xsd)

**Formål**: Svar på arkivmelding `no.ks.fiks.arkiv.v1.arkivering.arkivmelding`

### [no.ks.fiks.arkiv.v1.arkivering.arkivmelding.oppdater]((https://github.com/ks-no/fiks-arkiv-specification/blob/main/Schema/V1/no.ks.fiks.arkiv.v1.arkivering.arkivmelding.oppdater.xsd))

**Formål**: Begrenset mulighet for oppdateringer på arkivert data. F.eks. oppdatering på en journalpost

## Innsyn

### [no.ks.fiks.arkiv.v1.innsyn.sok](https://github.com/ks-no/fiks-arkiv-specification/blob/main/Schema/V1/no.ks.fiks.arkiv.v1.innsyn.sok.xsd)

**Formål**: Søk i arkiv

### [no.ks.fiks.arkiv.v1.innsyn.sok.resultat.utvidet](https://github.com/ks-no/fiks-arkiv-specification/blob/main/Schema/V1/no.ks.fiks.arkiv.v1.innsyn.sok.resultat.utvidet.xsd)

**Formål**: Resultat av typen utvidet, det vil si maksimalt med data i søkeresultat. Bestemt av parametere i søk forespørsel. 

### [no.ks.fiks.arkiv.v1.innsyn.sok.resultat.minimum](https://github.com/ks-no/fiks-arkiv-specification/blob/main/Schema/V1/no.ks.fiks.arkiv.v1.innsyn.sok.resultat.minimum.xsd)

**Formål**: Resultat av typen minimum, det vil si minimalt med data i søkeresultat. Bestemt av parametere i søk forespørsel.

### [no.ks.fiks.arkiv.v1.innsyn.sok.resultat.noekler](https://github.com/ks-no/fiks-arkiv-specification/blob/main/Schema/V1/no.ks.fiks.arkiv.v1.innsyn.sok.resultat.noekler.xsd)

**Formål**: Resultat av typen nøkler, det vil si kun nøkler på objektene man får i søkeresultatet. Bestemt av parametere i søk forespørsel.

### [no.ks.fiks.arkiv.v1.innsyn.mappe.hent](https://github.com/ks-no/fiks-arkiv-specification/blob/main/Schema/V1/no.ks.fiks.arkiv.v1.innsyn.mappe.hent.xsd)

**Formål**: Forespørsel om å hente en mappe/saksmappe i arkivet

### [no.ks.fiks.arkiv.v1.innsyn.mappe.hent.resultat](https://github.com/ks-no/fiks-arkiv-specification/blob/main/Schema/V1/no.ks.fiks.arkiv.v1.innsyn.mappe.hent.resultat.xsd)

**Formål**: Svar på meldingstypen `no.ks.fiks.arkiv.v1.innsyn.mappe.hent` med eventuelt mappe/saksmappe som ble forespurt

### [no.ks.fiks.arkiv.v1.innsyn.registrering.hent](https://github.com/ks-no/fiks-arkiv-specification/blob/main/Schema/V1/no.ks.fiks.arkiv.v1.innsyn.registrering.hent.xsd)

**Formål**: Forespørsel om å hente en registrering (f.eks. journalpost) i arkivet

### [no.ks.fiks.arkiv.v1.innsyn.registrering.hent.resultat](https://github.com/ks-no/fiks-arkiv-specification/blob/main/Schema/V1/no.ks.fiks.arkiv.v1.innsyn.registrering.hent.resultat.xsd)

**Formål**: Svar på meldingstypen `no.ks.fiks.arkiv.v1.innsyn.registrering.hent` med eventuelt registrering som ble forespurt

### [no.ks.fiks.arkiv.v1.innsyn.dokumentfil.hent](https://github.com/ks-no/fiks-arkiv-specification/blob/main/Schema/V1/no.ks.fiks.arkiv.v1.innsyn.dokumentfil.hent.xsd)

**Formål**: Hente en dokumentfil i arkivet

## Mottatt

### [no.ks.fiks.arkiv.v1.mottatt]()

**Formål**: Svar på arkiverings meldinger om at melding er mottat og sendes som svar før man sender tilbake en kvittering. Har ikke noe innhold og dermed ikke noe skjema.

## Feilmelding

Feilmeldinger skal inneholde en meldingstekst som kan hjelpe med å oppklare hvorfor det gikk galt

### [no.ks.fiks.arkiv.v1.feilmelding.serverfeil](https://github.com/ks-no/fiks-arkiv-specification/blob/main/Schema/V1/no.ks.fiks.arkiv.v1.feilmelding.serverfeil.xsd)

**Formål**: Sendes i retur ved intern serverfeil

### [no.ks.fiks.arkiv.v1.feilmelding.ikkefunnet](https://github.com/ks-no/fiks-arkiv-specification/blob/main/Schema/V1/no.ks.fiks.arkiv.v1.feilmelding.ikkefunnet.xsd)

**Formål**: Sendes i retur i tilfeller det er naturlig å gi en feil som indikerer at det som ble etterspurt/referert til ikke finnes i arkivet

### [no.ks.fiks.arkiv.v1.feilmelding.ugyldigforespoersel](https://github.com/ks-no/fiks-arkiv-specification/blob/main/Schema/V1/no.ks.fiks.arkiv.v1.feilmelding.ugyldigforespoersel.xsd)

**Formål**: Sendes i return når noe var galt med melding mottatt. F.eks. ugyldig xml i henhold til xsd.
