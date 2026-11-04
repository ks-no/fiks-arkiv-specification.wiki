# Arkivering med eksisterende eksternNoekkel

Som klientsystem ønsker jeg å kunne sende inn arkivmelding med mappe eller registrering som har en eksternNoekkel som allerede er lagret i arkivet.

Da gjelder følgende regler:
- Dette skal ikke føre til en feilmelding men arkivet skal sende en kvittering melding av typen `no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.kvittering.xsd` som inneholder de nøkler for objektet slik den allerede er i arkivet.
- Feltet `opprettetEllerEksisterende` i kvitteringen settes til verdien '**Eksisterende**' for å vise at dette ikke er opprettet.
- Arkivet skal ikke utføre noen endringer hvis selve objektet (mappen, registreringen) inneholder noen endringer. 

### Definisjon i xsd-skjema

Enum i xsd:
```
<xs:simpleType name="opprettetEllerEksisterende" final="restriction" >
    <xs:restriction base="xs:string">
        <xs:enumeration value="Opprettet" />
        <xs:enumeration value="Eksisterende" />
    </xs:restriction>
</xs:simpleType>
```

