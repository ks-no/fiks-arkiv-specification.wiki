# Arkivmelding opprett kvittering

_Dokumentasjonen er under arbeid_

**Meldingstype**

`no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.kvittering`

Meldinger sendt med den meldingstypen skal være i henhold til dette skjema

**Skjema**

[no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.kvittering.xsd](https://github.com/ks-no/fiks-arkiv-specification/blob/main/Schema/V1/no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.kvittering.xsd)

**Definisjon**

Dette er en kvittering som sendes som svar på en opprett arkivmelding, `no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett`. 
Kvitteringen inneholder da eventuelt id'er på det som er opprettet. 

## Innhold

Dokumentasjonen her er gruppert på objekter (complexType) i kvitteringen som f.eks. arkivmelding, mappe, saksmappe, journalpost, osv.
Under hvert objekt (complexType) listes **Felter** under objektet.

---
## arkivmeldingKvittering 
arkivmeldingKvittering er topp-objektet 

**Arv:** Nei

### Felter:

### `mappeKvittering`
#### Definisjon
Liste med kvitteringer for mapper, hvis det var mappe(r) som ble arkivert i opprett arkivmelding  

### `registreringKvitteringer`
#### Definisjon
Liste med kvitteringer for registreringer, hvis det var registrering(er) som ble arkivert i opprett arkivmelding  
