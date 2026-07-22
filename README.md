# Stapeling van publiekrechtelijke beperkingen op rijksmonumentpercelen

Analyse van de Kadaster Kennisgraaf: van elk perceel met een rijksmonument-beperking (EWE) is nagegaan welke andere publiekrechtelijke beperkingen er daarnaast nog op liggen.

Bekijk het rapport: [`index.html`](./index.html) (interactief HTML-artefact, open lokaal in de browser of via GitHub Pages).

## Vraagstelling

Op hoeveel percelen met een EWE-beperking (rijksmonument) staat er ook nog een heel andere publiekrechtelijke beperking — zoals bodemsanering, een Wabo-last, of een natuurbeschermingscode — en welke combinaties komen het vaakst voor?

## Bestanden

- `index.html` — het rapport zelf: samenvatting, methode, resultaten (grafieken via Chart.js), duiding, kanttekeningen, vervolgstappen, en een bijlage met de volledige tabel per grondslagcode en de gebruikte SPARQL-query.
- `index_files/` — ondersteunende bestanden bij `index.html`.

## Data en methode

Uitgevoerd rechtstreeks op het KKG SPARQL-endpoint (`data.kkg.kadaster.nl`), met de imxgeo-ontologie. Een beperking is een `imxgeo:Beperking` met een grondslagcode en een koppeling `imxgeo:isBeperkingOpPerceel` naar het perceel.

Werkwijze:

1. Bepaal de percelen die een beperking met grondslagcode `EWE` dragen (rijksmonument, inschrijving rijksmonumentenregister).
2. Zoek voor diezelfde percelen alle overige beperkingen op, ongeacht grondslagcode.
3. Sluit de erfgoed-gerelateerde codes zelf uit (`EWE`, `EWD`, `EWC`, `EWA`, `EW`, `GWA`).
4. Groepeer de resterende beperkingen op grondslagcode en tel unieke percelen per code.

Eén EWE-beperking kan op meerdere percelen liggen (een rijksmonument kan meerdere kadastrale percelen beslaan), wat verklaart waarom het aantal EWE-percelen (88.621) hoger ligt dan het aantal EWE-beperkingen (63.101).

### Kernquery

```sparql
PREFIX imxgeo: <http://modellen.geostandaarden.nl/def/imx-geo#>
SELECT ?grondslagcode (COUNT(DISTINCT ?perceel) AS ?aantal) WHERE {
  {
    SELECT DISTINCT ?perceel WHERE {
      ?ewe imxgeo:grondslagcode "EWE" ;
           imxgeo:isBeperkingOpPerceel ?perceel .
    }
  }
  ?other imxgeo:isBeperkingOpPerceel ?perceel ;
         imxgeo:grondslagcode ?grondslagcode .
  FILTER(?grondslagcode NOT IN ("EWE","EWD","EWC","EWA","EW","GWA"))
}
GROUP BY ?grondslagcode
ORDER BY DESC(?aantal)
```

Uitgevoerd op 6 juli 2026, via POST (i.v.m. de bekende HTTP 431-beperking bij grote GET-requests op dit endpoint).

## Resultaten

- **88.621** percelen met een EWE-beperking (rijksmonument).
- **16.358** daarvan (18,5%) dragen ook nog minstens één andere publiekrechtelijke beperking.
- Grootste categorieën: Huisvestingswet-splitsingsvergunning (11.538), Wet Natuurbescherming (2.547), bodemgerelateerde beperkingen op basis van de Wet bodembescherming / Omgevingswet-nazorg (samen ruim 2.400).
- Volledige verdeling over 32 grondslagcodes: zie de tabel in `index.html`.

## Kanttekeningen

- De KKG-registratie van EWE-beperkingen is een surrogaat voor het rijksmonumentenregister, niet het register zelf.
- Beperkingen in het KKG betreffen alleen actuele, ingeschreven publiekrechtelijke aantekeningen; historische of doorgehaalde beperkingen zijn niet meegenomen.
- Deze analyse telt percelen, niet monumenten: één monument kan meerdere percelen beslaan.
- De thematische categorisering (bodem, natuur, woningwet, ...) is handmatig toegekend op basis van de wettelijke grondslag-omschrijving, geen officiële KKG-classificatie.

## Vervolgwerk

Dit rapport is de basis voor twee vervolganalyses:

- Een landelijke koppeling van de stapeling-percelen aan RCE-monumentnummers en -functies (CSV).
- Een verdiepende analyse of bodem-beperkingen oververtegenwoordigd zijn bij industriële monumenttypen — zie de repository *Industriële monumenten en bodembeperkingen*.

## Herkomst

Rijksdienst voor het Cultureel Erfgoed, 6 juli 2026. Bron: Kadaster Kennisgraaf (`data.kkg.kadaster.nl`), SPARQL-endpoint.
