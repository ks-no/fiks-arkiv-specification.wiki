# Bruk av klassifikasjon ved arkivering

Som klientsystem ønsker jeg ikke å måtte ha forskjellige konfigurasjoner for klassifikasjon og klassifikasjonssystemer for hvert arkivsystem og kundeinstallasjon.
Jeg ønsker at alle arkivleverandører og deres kunder kan motta `klassifikasjon` slik de er definert for klientsystem og mappe det til riktig klassifikasjonssystem hos kunden.
Mapping må avtales og testes mellom klientsystem og arkivleverandør/kunde i sammenheng med å definere `regel` for de forskjellige brukstilfellene.
Arkivsystem kan vite hvilke mappinger (regler) som er aktuelle basert på klientsystemet identifiseres via `system` og `regel` atributtet i arkivmelding sammen med `klassifikasjonssystemID`.
Les mer om `regel` [her](Brukstilfelle-Regel.md).

### Klassifikasjon i arkivmeldingen
Klienten kan legge ved et vilkårlig antall av objektet `klassifikasjon`. Rekkefølgen er signifikant vs. oppsett i `regel`. D.v.s. at innenfor en `regel` vil det være et fast antall `klassifikasjon` med en fast rekkefølge. Men rekkefølgen kan gjøres om av arkivsystemet ut fra oppsett. D.v.s. at et klientsystem ikke kan forutsette en bestemt rekkefølge.

Klassifikasjonene kan angis med eller uten `klassifikasjonssystemID`.


### Klassifikasjon i regel
Klassifikasjonene i `regel` skal matche klassifikasjonene angitt fra fagsystemet, men kan angi flere klassifikasjoner enn de angitt av fagsystemet. Dette er aktuelt der fagsystemet angir en objekttype klassifikasjon (f.eks. matrikkelnummer eller fødselsnummer), mens arkivet i tillegg skal ha en fast klassifikasjon angitt i arkivnøkkelen.

Regeloppsettet kan stokke om rekkefølgen ved arkiveringen slik at bl.a. primær klassifikasjon blir i henhold til oppsettet angitt for arkivdelen (se matching under).

### Matching
1. Klassifikasjoner fra klienten der denne har angitt `klassifikasjonssystemID` kobles mot tilsvarende i `regel` om det finnes en med samme `klassifikasjonssystemID` der. Dette muliggjør at `regel` definerer skjerming.
2. Resterende, faste klassifikasjoner i `regel` legges til (`klassifikasjon` med angitt `klassifikasjonssystemID` og `klasseID`). Dette muliggjør at `regel` har standard klassifikasjoner, typisk ut fra arkivnøkkel.
3. Klassifikasjoner fra klienten der `klassifikasjonssystemID` mangler kobles mot første "ledige" (resterende etter 1 og 2) i `regel`. Oppsettet i `regel` for disse vil være med `klassifikasjonssystemID`, men uten `klasseID`. Dette muliggjør at klienten ikke trenger å vite hvilke verdier som benyttes for `klassifikasjonssystemID` i arkivsystemet. `regel` kan også definere skjerming.
4. Om første `klassifikasjon` ikke stemmer med oppsettet for arkivdelen, stokkes klassifikasjonene om. `Regel` kan også angi en bestemt rekkefølge.

### Eksempel
Eksempel for arkivering av `saksmappe` med 2 stk objekttype `klassifikasjon` knyttet til `system` "Klientsystem X" og `regel` med id "regel1":

```xml
<system>Klientsystem X</system>
<regel>regel1</regel>
<antallFiler>0</antallFiler>
<mappe xsi:type="saksmappe">
    <tittel>En saksmappe</tittel>
    <klassifikasjon>
       <klassifikasjonssystemID></klassifikasjonssystemID>
       <klasseID>123456789</klasseID> <!-- Organisasjonsnummeret til Toppen barneskole -->
       <tittel>Toppen barneskole</tittel>
    </klassifikasjon>
    <klassifikasjon>
       <klassifikasjonssystemID></klassifikasjonssystemID>
       <klasseID>01010012345</klasseID> <!-- Fødselsnummeret til Ola Nordmann -->
       <tittel>Ola Nordmann</tittel>
    </klassifikasjon>
    ...

</mappe>
```

Regeloppsettet vil kunne legge til ekstra klassifikasjoner i tillegg til utfylling av manglende verdier.

#### Forklaring til eksempelet over - system, regel og klassifikasjonssystemID
`System` er en entydig definisjon av en klient på tvers av alle mulige klienter som benytter Fiks Arkiv. Feltet er obligatorisk.
System vil normalt være det samme som produktnavnet til klienten.

`Regel` er identifikator for hvilken regel man ønsker skal benyttes av arkivsystemet. Regel er valgfri.
Regel, om angitt, vil sørge for å fylle ut felter som klientsystemet ikke trenger å fylle ut selv og som skal være likt for alle mapper/registreringer laget med samme regel.

`KlassifikasjonssystemID` er ikke angitt i eksempelet da dette varierer fra kunde til kunde. Det er heller ikke angitt skjerming, noe som kan være aktuelt for fødselsnummeret. `Regel` fyller da inn disse dataene.

Klientsystem kan da ha forskjellige mappinger som skal gjøres med forskjellige klassifikasjonssystemer hos kunden.
Mapping kan gjøres ved å se på `system` + `regel` + rekkefølge i meldingen.

### Klassifikasjon
Rekkefølgen til klassifikasjonselementene er i utgangspunktet likegyldig og viser ikke til f.eks. primær og sekundær klassifikasjon. Arkivet vil selv sørge for at den klassifikasjonen som kan være primær klassifikasjon plukkes som dette. Men rekkefølgen fra klienten må følge rekkefølgen i oppsettet av `regel` hvis regelen skal fylle ut manglende data i elementene. Dette er nærmere beskrevet under.

#### KlassifikasjonssystemID
Denne angir hva slags type klassifikasjon dette er, f.eks. arkivnøkkel, ansattnummer, organisasjonsnummer, eiendom. Koden varierer fra kunde til kunde.

#### KlasseID
Identifiserer f.eks. organsiasjonen eller eiendommen. For klassifikasjonssystemer som har arkivnøkler, er dette selve arkivkoden. I K-kodesystemet kan dette f.eks. være 033 (Styrer, råd og utvalg) eller L42 (Byggesøknad). Merk at det for slike systemer normalt er krav om at klasseID må være en av verdiene som er registrert i systemet. For klassifikasjonssystemer som angir objekter, er det som regel oppsett som tillater nye verdier.

#### Tittel
Første gang man sender inn en klassifikasjon med en `klasseID` som ikke eksisterer i arkivet fra før kan arkivet opprette den med den `tittel` som var angitt, for eksempel navn på person. Hvis man sender en påfølgende melding senere, hvor det følger med en navnendring for personen via `tittel`, vil ikke arkivet garantere at dette blir endret i arkivet for den `klasseID` det gjelder.

#### erSkjermet
Denne vil ofte være satt på klassifikasjoner som identifiserer personer. Dette kan gjøres via `regel`.

### Etter håndtering via regel
Hvis regel har sagt at primær klassifikasjon skal være K-koden A29 Grunnskole - Annet kan resultatet bli som følger for `klassifikasjon`:

```xml
<klassifikasjon>
   <klassifikasjonssystemID>KKODE</klassifikasjonssystemID>
   <klasseID>A29</klasseID>
   <tittel>Grunnskole - Annet</tittel>
   <erSkjermet>false</erSkjermet>
</klassifikasjon>
<klassifikasjon>
   <klassifikasjonssystemID>ORG</klassifikasjonssystemID>
   <klasseID>123456789</klasseID>
   <tittel>Toppen barneskole</tittel>
   <erSkjermet>false</erSkjermet>
</klassifikasjon>
<klassifikasjon>
   <klassifikasjonssystemID>ELEV</klassifikasjonssystemID>
   <klasseID>01010012345</klasseID>
   <tittel>Ola Nordmann</tittel>
   <erSkjermet>true</erSkjermet>
</klassifikasjon>
```

Her har KKODE blitt satt som første (primære) klassifikasjon, mens ORG og ELEV har beholdt sin innbyrdes rekkefølge. Også rekkefølgen på disse vil kunne konfigureres via `regel`, men det er ikke noe krav om at dette må være mulig.


Se issue og kommentarer her: https://github.com/ks-no/fiks-arkiv-specification/issues/205


