# Hvordan finne ut hvilket dokumentobjekt som skal brukes


## Problemstilling

Det kan ligge flere dokumentobjekt på en dokumentbeskrivelse. Hvilken av dem som er aktuell avhenger av situasjonen. Klienten må derfor ha logikk for å velge den rette.

### Felt benyttet i utplukket:
`versjonsnummer` Eldste versjon av dokumentet har versjon 1.\
`variantformat` De vanligste formatene er `P` for produksjonsformat (ofte Word), `A` for arkivformat (ofte PDF) og `O` for offentlig sladdet variant

### Use-cases
Her er noen scenarier:

#### Internt innsyn
Dokumentet med det høyeste versjonsnummeret vises som standard, valgfritt om `variantformat` A eller P skal velges. Man har metadata til alle og kan evt. gi bruker valgfrihet.

#### Offentlig innsyn og dokumentbeskrivelsen er uten tilgangskode
Det høyeste versjonsnummeret i sladdet format (om det finnes) eller i arkivformat vises. Metadata trengs kun for `filnavn` og evt. `mimeType`.

#### Offentlig innsyn og dokumentbeskrivelsen har tilgangskode
Det høyeste versjonsnummeret i sladdet format (om det finnes) vises. Hvis ikke vises ingenting, men man kan tilby tjeneste for å bestille innsyn. Metadata trengs kun for `filnavn` og evt. `mimeType`.

#### Redigering - videre arbeid på dokument
Hvis man skal hente dokument for å jobbe videre på det, så må man hente varianten i produksjonformat med høyest versjonsnummer. Man har metadata til alle og kan evt. gi bruker valgfrihet.

### Dokumentet skal sendes
Reglene blir som for innsyn, men hvis mottager skal ha fullt innsyn kan man se bort fra evt. tilgangskode og sende høyeste versjon i arkivformat.


