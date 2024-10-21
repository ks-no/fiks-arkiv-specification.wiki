# Meldingstyper

Hver meldingstype som har innhold har et tilhørende skjema, med samme navn, som følger med i denne versjonen av protokollen.
Mottat-melding f.eks. har ikke noe skjema da den ikke har noe innhold.

## Oversikt over meldingstypene

Merk at ikke alle kvitteringsmeldinger inneholder en payload (xml) tilbake fra arkivet. Dette er fordi ikke alle "opprett-meldinger" fører til noe informasjon som skal tilbake til avsender ut over det at det ble gjennomført.

| Meldingstype med lenke til forklaring                                                                         | Bruksområde                                                          | Har payload og skjema |
|---------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------|-----------------------|
| [no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett](Melding-Opprett-arkivmelding)                           | Arkivere mapper, journalposter m.m                                   | Ja                    |
| [no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.mottatt](Melding-Opprett-arkivmelding)                   | Svar fra arkiv om at melding er mottatt                              | Nei                   |
| [no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.kvittering](Melding-Opprett-arkivmelding-kvittering)     | Kvittering fra arkiv om at det er arkivert, med evt. identifikatorer | Ja                    |
| [no.ks.fiks.arkiv.v1.arkivering.arkivmelding.oppdater](Melding-Oppdater-arkivmelding)                         | Oppdatere objekter i arkiv                                           | Ja                    |
| [no.ks.fiks.arkiv.v1.arkivering.arkivmelding.oppdater.mottatt](Melding-Oppdater-arkivmelding)                 | Svar fra arkiv om at melding er mottatt                              | Nei                   |
| [no.ks.fiks.arkiv.v1.arkivering.arkivmelding.oppdater.kvittering](Melding-Oppdater-arkivmelding)              | Kvittering fra arkiv om at oppdatering er gjennomført                | Nei                   |
| [no.ks.fiks.arkiv.v1.arkivering.avskrivning.opprett](Melding-Opprett-avskrivning)                             | Opprette en avskrivning                                              | Ja                    |
| [no.ks.fiks.arkiv.v1.arkivering.avskrivning.opprett.mottatt](Melding-Opprett-avskrivning)                     | Svar fra arkiv om at melding er mottatt                              | Nei                   |
| [no.ks.fiks.arkiv.v1.arkivering.avskrivning.opprett.kvittering](Melding-Opprett-avskrivning)                  | Kvittering fra arkiv om at avskrivning er opprettet                  | Nei                   |
| [no.ks.fiks.arkiv.v1.arkivering.avskrivning.slett](Melding-Slett-avskrivning)                                 | Slette en avskrivning i arkivet                                      | Ja                    |
| [no.ks.fiks.arkiv.v1.arkivering.avskrivning.slett.mottatt](Melding-Slett-avskrivning)                         | Svar fra arkiv om at meldinger er mottatt                            | Nei                   |
| [no.ks.fiks.arkiv.v1.arkivering.avskrivning.slett.kvittering](Melding-Slett-avskrivning)                      | Kvittering fra arkiv om sletting er gjennomført                      | Nei                   |
| [no.ks.fiks.arkiv.v1.arkivering.dokumentobjekt.opprett](Melding-Opprett-dokumentobjekt)                       | Opprette et dokumentobjekt                                           | Ja                    |
| [no.ks.fiks.arkiv.v1.arkivering.dokumentobjekt.opprett.mottatt](Melding-Opprett-dokumentobjekt)               | Svar fra arkiv om at melding er mottatt                              | Nei                   |
| [no.ks.fiks.arkiv.v1.arkivering.dokumentobjekt.opprett.kvittering](Melding-Opprett-dokumentobjekt-kvittering) | Kvittering fra arkiv om dokumentobjekt er opprettet                  | Ja                    |
| [no.ks.fiks.arkiv.v1.innsyn.sok](Melding-Sok)                                                                 | Søk i arkivet                                                        | Ja                    |
| [no.ks.fiks.arkiv.v1.innsyn.sok.resultat.utvidet](Melding-Sok-resultat-utvidet)                               | Resultat fra søk med utvidet data i resultatet                       | Ja                    |
| [no.ks.fiks.arkiv.v1.innsyn.sok.resultat.minimum](Melding-Sok-resultat-minimum)                               | Resultat fra søk med mininum sett med data i resultatet              | Ja                    |
| [no.ks.fiks.arkiv.v1.innsyn.sok.resultat.noekler](Melding-Sok-resultat-noekler)                               | Resultat fra søk med kun nøkler i resultatet                         | Ja                    |
| [no.ks.fiks.arkiv.v1.innsyn.mappe.hent](Melding-Hent-mappe)                                                   | Hente mappe                                                          | Ja                    |
| [no.ks.fiks.arkiv.v1.innsyn.mappe.hent.resultat](Melding-Hent-mappe-resultat)                                 | Resultat ved henting av mappe                                        | Ja                    |
| [no.ks.fiks.arkiv.v1.innsyn.registrering.hent](Melding-Hent-registrering)                                     | Hente registrering (f.eks. journalpost)                              | Ja                    |
| [no.ks.fiks.arkiv.v1.innsyn.registrering.hent.resultat](Melding-Hent-registrering-resultat)                   | Resultat ved henting av registrering                                 | Ja                    |
| [no.ks.fiks.arkiv.v1.innsyn.dokumentfil.hent](Melding-Hent-dokumentfil)                                       | Hente en dokumentfil                                                 | Ja                    |
| [no.ks.fiks.arkiv.v1.innsyn.dokumentfil.hent.resultat](Melding-Hent-dokumentfil)                              | Resultatet ved henting av fil                                        | Ja                    |
| [no.ks.fiks.arkiv.v1.feilmelding.serverfeil](Melding-Feilmelding-serverfeil)                                  | Feilmelding v/ serverfeil                                            | Ja                    |
| [no.ks.fiks.arkiv.v1.feilmelding.ikkefunnet](Melding-Feilmelding-ikkefunnet)                                  | Feilmelding når noe som ble etterspurt ikke ble funnet               | Ja                    |
| [no.ks.fiks.arkiv.v1.feilmelding.ugyldigforespoersel](Melding-Feilmelding-ugyldigforespoersel)                | Feilmdling når noe var galt med forespørsel                          | Ja                    |



## Kart med sammenhenger

Dette kartet er generert ut i fra `meldingstyper.json` vha PlantUML og viser hvilke meldingstyper som eksisterer i protokollen og hvordan meldingstypene henger sammen.

### Forklaringer til meldingstyper.json

**id**: Navn på meldingstypen.

**harPayload**: Skal melding inneholde payload.

**payloadFilnavn**: Navnet payload-filen skal ha. Payload er meldingen som skal være i henhold til skjemaet som tilhører denne meldingstypen.

**kanSvareMed**: Meldingstyper denne meldingen kan svare med. Typisk en respons, kvittering, mottatt eller eventuelle feilmeldinger.

**erSvarPaa**: Hvilken melding(er) er denne meldingen et svar på.


![meldingstyper](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Schema/V1/meldingstyper/meldingstyper.svg)

### Oversikt med tilhørende skjema

Oversikt over skjema og hvilke felles xsd-skjema med felles datatyper som er inkludert hvor:
![skjema-oversikt](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Dokumentasjon/V1/SchemaModels/xsd-schemas-overview.svg)
For å se hele bildet i full størrelse gå direkte her til [SVG-filen for alle skjema](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Dokumentasjon/V1/SchemaModels/xsd-schemas-overview.svg)
