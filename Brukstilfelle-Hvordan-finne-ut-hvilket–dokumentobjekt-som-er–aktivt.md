# Hvordan finne ut hvilket dokumentobjekt som er aktivt


## Problemstilling

Tekst som følger er hentet fra beskrivelsen til issue [#217](https://github.com/ks-no/fiks-arkiv-specification/issues/217)

---

Når det legges ved flere dokumentobjekt kan det ikke angis hvilket som skal være aktiv versjon.

Klientene kan evt. ha logikk for hvilket objekt de vil ta utgangspunkt i i brukerdialoger der dokumenter forhåndsvises eller man kan klikke på dem, eller så må de få beskjed fra arkivkjernen om dette.

I Noark 4 fantes feltet ve.aktiv.
Noark 5 ble laget som avleveringsmodell der kun "aktiv" (egentlig arkivversjon) skulle avleveres.

For brukere med full tilgang vil det normalt være siste versjon (høyeste versjonsnummer) som er den aktive og da variant A om denne finnes, ellers variant P.

For brukere med begrenset tilgang og der dokumentet er unntatt offentlighet, vil det være siste versjon med variant O om denne finnes, ellers ingen.

Et alternativ til å angi aktivt dokumentobjekt er å ha et tydelig brukstilfelle med anbefalinger.

---

## Retningslinjer

Når en klient henter dokumenter fra et arkiv, så kan det komme mange dokumentobjekter tilbake i resultatet. Hvilket er da aktivt når det ikke er markert?
Vi må da på dette ut i fra use-cases. Aktiv ser man ut i fra behov, altså den som henter fra arkiv. Rekkefølgen dokumentobjektene returneres er ikke betydningsfullt for aktiv.
Det blir opp til klienten å finne riktig dokument ut i fra use-case.

### Use-cases
Use-casene kan ansees som i prioritert rekkefølge ved vurdering

#### 1. Ved innsyn
Dokumentet med det høyeste nummeret. Man får metadata til alle.

#### 2. Offentlig
Det høyeste nummeret som er sladdet.

#### 3. Offentlig og det ikke er sladdet, og det er tilgangskode
I så fall  skal man ikke vise noe dokument. Men man kan vise metadata. 
Man skal ikke kunne åpne dokument da uten innsynsbegjæring.

#### 4. Ellers ved innsyn
Velg dokument ut i fra arkivvariant, hvis det finnes.

#### 5. Redigering - videre arbeid på dokument
Hvis man skal hente dokument for å jobbe videre på det, så må man hente produksjonsvariant.


