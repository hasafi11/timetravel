# Timetravel

Et tidslinjespill for spillkvelden. Hør en låt eller les et kort, og plasser det på riktig sted i tidslinja di. Først til valgt antall kort vinner.

## Spill

**[Spill Timetravel i nettleseren](https://hasafi11.github.io/timetravel/)**

Ingen installasjon, men lydklippene krever internett. Du kan også laste ned `index.html` og åpne den lokalt.

- 2–10 spillere eller lag på én felles skjerm
- 911 kort i fire temaer: Musikk (546), Historie (127), Vitenskap og teknologi (118) og Film og TV (120)
- Velg Musikk, Kunnskap eller Blanding på forsiden
- Kort dere har hatt, huskes på enheten og kommer sist i bunken
- Musikken kan filtreres på tiår, norsk, MGP/Eurovision og jul
- Tre nivåer per spiller: Lett, Pro og Ekspert
- Jetonger, utfordringer, nedtelling og angring
- DJ-modus for dem som vil spille hele låter selv

## Teknisk

Alt ligger i én HTML-fil uten byggesteg. Lydklippene er 30-sekunders forhåndsvisninger som hentes direkte fra iTunes Search API. Ingen lydfiler ligger i repoet.

Legg nye låter **sist** i `SONGS` og nye kort **sist** i sitt tema i `FACTS`, siden lagrede spill viser til plassen i lista. Årstallene i `FACTS` er kontrollert mot Wikipedia.

## Farger

Tre farger etter 60/30/10: petroleum `#153c44`, papir `#edefe9` og korall `#ff7a59`.

Dette er et selvstendig hobbyprosjekt med eget navn, utseende og egen låtliste, uten tilknytning til kommersielle musikkspill.
