# Funderingsrisico per gemeente

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25397890.svg)](https://doi.org/10.5281/zenodo.25397890)

Panden van vóór 1970 op een voor funderingen kwetsbare bodem, per Nederlandse gemeente.
*English version below.*

## Wat het is

Eén CSV-bestand met een rij per gemeente (355 gemeenten). Per gemeente: het aantal panden, het aantal panden van vóór 1970, en hoe die oude panden verdeeld zijn over de gebiedsklassen die RVO per postcode toekent. De cijfers zijn opgeteld uit 459.701 postcodes van zes tekens.

Interactieve versie, met een postcodecheck: https://huisfeiten.nl/funderingsrisico-per-gemeente

## Bron en licentie

Bron: Rijksdienst voor Ondernemend Nederland (RVO) / Ministerie van Economische Zaken, *Indicatieve aandachtsgebieden funderingsproblematiek* (editie 2017), verspreid via PDOK. Het datasetrecord in het Nationaal Georegister en op data.overheid.nl vermeldt Public Domain Mark 1.0; de PDOK-dienst vermeldt CC BY 4.0. Wij noemen de bron daarom altijd.

Dit afgeleide bestand valt onder **CC BY 4.0**. Vermeld bij hergebruik: "HuisFeiten (BSI OÜ), Funderingsrisico per gemeente, op basis van RVO, Indicatieve aandachtsgebieden funderingsproblematiek."

## Methode

RVO deelt elke postcode in op twee kenmerken: de overheersende bodem (fysisch-geografische regio) en het aandeel panden van vóór 1970. De klassen:

| RVO-klasse | Betekenis |
|---|---|
| Kwetsbaar gebied | Overheersende bodem met weinig draagkracht: laagveen, rivierengebied, zeeklei, afgesloten zeearmen, getijdengebied. |
| Niet kwetsbaar gebied | Duinen, heuvelland, hogere zandgronden, Noordzee. |
| Stedelijk gebied | Bebouwd gebied waar de bodem niet in te delen is. Niet ingedeeld betekent niet dat het risico laag is. |
| Overig | Rotterdam en Zaanstad. RVO deelt hier niets in en verwijst naar de eigen, meer gedetailleerde funderingskaart van de gemeente. |

Wij tellen per gemeente het aantal postcodes, het aantal panden en het aantal panden van vóór 1970 op, en splitsen die oude panden naar klasse. Postcodes en gemeentenamen zijn overgenomen zoals ze in de bron staan. We delen niets opnieuw in.

## Kolommen

| Kolom (CSV) | Nederlandse naam | Type | Omschrijving |
|---|---|---|---|
| `municipality` | gemeente | tekst | Gemeentenaam zoals in de bron. |
| `province` | provincie | tekst | Provincie zoals in de bron. |
| `rvo_classification` | rvo_indeling | tekst | `rvo`: RVO deelt de postcodes in. `municipal_map`: RVO deelt niets in en verwijst naar de eigen funderingskaart van de gemeente (Rotterdam, Zaanstad). |
| `postcodes` | postcodes | geheel getal | Aantal postcodes van zes tekens. |
| `buildings` | panden | geheel getal | Panden in de BAG. Panden, geen woningen. |
| `buildings_pre1970` | panden_voor_1970 | geheel getal | Panden met een bouwjaar vóór 1970. |
| `pre1970_vulnerable_area` | voor_1970_kwetsbaar_gebied | geheel getal | Panden van vóór 1970 in kwetsbaar gebied. Leeg bij `municipal_map`. |
| `pre1970_not_vulnerable_area` | voor_1970_niet_kwetsbaar_gebied | geheel getal | Panden van vóór 1970 in niet kwetsbaar gebied. Leeg bij `municipal_map`. |
| `pre1970_urban_area` | voor_1970_stedelijk_gebied | geheel getal | Panden van vóór 1970 in stedelijk gebied (niet ingedeeld). Leeg bij `municipal_map`. |
| `pre1970_municipal_map_area` | voor_1970_eigen_gemeentekaart | geheel getal | Panden van vóór 1970 in klasse Overig. Alleen gevuld bij `municipal_map`. |
| `pct_buildings_pre1970_vulnerable` | aandeel_panden_voor_1970_kwetsbaar_pct | getal | 100 × `pre1970_vulnerable_area` / `buildings`, één decimaal. De noemer is alle panden. Leeg bij `municipal_map`. |
| `pct_buildings_pre1970_unclassified` | aandeel_panden_voor_1970_niet_ingedeeld_pct | getal | 100 × (`pre1970_urban_area` + `pre1970_municipal_map_area`) / `buildings`, één decimaal. |

Een leeg veld betekent: niet bekend of niet van toepassing. Het betekent nooit nul.

## Beperkingen

- **Rotterdam en Zaanstad hebben geen RVO-klasse.** Hun klassekolommen en aandeel kwetsbaar zijn leeg. Lees dat niet als laag risico. Gebruik de funderingskaart van die gemeenten.
- **Stedelijk gebied is niet ingedeeld.** In steden als Amsterdam, Den Haag en Haarlem valt een groot deel van de oude panden in deze klasse. Een laag aandeel kwetsbaar zegt in zulke gemeenten weinig. Kijk ook naar `pct_buildings_pre1970_unclassified`.
- **Indicatie, geen oordeel.** De klasse komt uit bodemsoort en bouwjaar per postcode. Ze zegt niets over de fundering van één pand. Alleen funderingsonderzoek ter plaatse geeft zekerheid.
- **Peildata.** De bron is gemaakt met het postcodebestand van 1 januari 2017, de BAG-panden van 8 januari 2017 en de fysisch-geografische regio's van 2013. Panden gebouwd of gesloopt na januari 2017 ontbreken of tellen nog mee.
- **Gemeentelijke indeling 2019.** De gemeentenamen volgen de indeling van 2019 (355 gemeenten, in 2020 ongewijzigd). Latere fusies zijn niet verwerkt, zoals Eemsdelta (2021), Dijk en Waard, Land van Cuijk, Maashorst en Weesp bij Amsterdam (2022) en Voorne aan Zee (2023).
- **Panden zijn geen woningen.** Een appartementengebouw is één pand; schuren en garages kunnen eigen panden zijn.

## Kerncijfers (uit dit bestand)

Van de 10.050.726 panden zijn er 3.977.722 van vóór 1970. Daarvan staan 1.035.553 (26,0%) in kwetsbaar gebied, 1.609.328 (40,5%) in niet kwetsbaar gebied, 1.185.907 (29,8%) in stedelijk gebied en 146.934 (3,7%) in Rotterdam en Zaanstad, waar RVO naar de gemeentekaart verwijst.

## Bijwerken

De bron gebruikt peildata uit 2017 en de gemeentelijke indeling van 2019; een nieuwere editie is er niet. Wij maken een nieuwe versie als RVO nieuwe gegevens publiceert. Versie 1.0.0: 18 december 2026.

## Citeren

HuisFeiten (BSI OÜ) (2026). *Funderingsrisico per gemeente: panden van vóór 1970 op kwetsbare bodem* (versie 1.0.0) [dataset]. https://huisfeiten.nl/funderingsrisico-per-gemeente

Zie ook `CITATION.cff`.

## Contact

HuisFeiten (BSI OÜ), info@huisfeiten.nl

---

# Foundation risk per municipality (Netherlands)

Buildings from before 1970 on soil vulnerable to foundation problems, per Dutch municipality.

## What it is

One CSV file with one row per municipality (355 municipalities). For each: the number of buildings, the number built before 1970, and how those older buildings split across the area classes RVO assigns per postcode. The figures are summed from 459,701 six-position postcodes.

Interactive version, with a postcode lookup (Dutch): https://huisfeiten.nl/funderingsrisico-per-gemeente

## Method

RVO classes each postcode by its dominant soil (physical-geographic region) and its share of pre-1970 buildings. Classes: *Kwetsbaar gebied* (vulnerable: peat, river clay, marine clay, closed sea arms, tidal area), *Niet kwetsbaar gebied* (not vulnerable: dunes, hill country, higher sandy soils, North Sea), *Stedelijk gebied* (urban: built-up area where the soil could not be classed) and *Overig* (Rotterdam and Zaanstad, where RVO refers to the municipality's own, more detailed foundation map). We sum postcodes, buildings and pre-1970 buildings per municipality and split the pre-1970 buildings by class. Postcodes and municipality names are taken as they are in the source. Nothing is reclassified.

Column definitions are in the table above and in `datapackage.json`. An empty field means unknown or not applicable, never zero.

## Limitations

- **Rotterdam and Zaanstad have no RVO class.** Their class columns and vulnerable share are empty. Do not read that as low risk; use the municipalities' own foundation maps.
- **Urban area is not classified.** In Amsterdam, The Hague, Haarlem and other cities a large part of the older buildings falls in this class. A low vulnerable share says little there. Read `pct_buildings_pre1970_unclassified` alongside it.
- **An indication, not an assessment.** The class comes from soil type and construction year per postcode. It says nothing about the foundation of a single building.
- **Reference dates.** The source was built from the postcode file of 1 January 2017, BAG buildings of 8 January 2017 and physical-geographic regions of 2013.
- **2019 municipal division.** Names follow the 2019 division (355 municipalities, unchanged in 2020). Later mergers are not applied.
- **Buildings are not dwellings.** An apartment block is one building; sheds and garages can be separate buildings.

## Key figures (from this file)

Of 10,050,726 buildings, 3,977,722 were built before 1970. Of those, 1,035,553 (26.0%) are in vulnerable areas, 1,609,328 (40.5%) in not-vulnerable areas, 1,185,907 (29.8%) in urban (unclassified) areas and 146,934 (3.7%) in Rotterdam and Zaanstad.

## Source and licence

Source: Rijksdienst voor Ondernemend Nederland (RVO) / Ministry of Economic Affairs, *Indicatieve aandachtsgebieden funderingsproblematiek* (2017 edition), distributed via PDOK. Licence: Public Domain Mark 1.0 per the dataset record; the PDOK service lists CC BY 4.0. This derived file is released under **CC BY 4.0**. Please credit: "HuisFeiten (BSI OÜ), Funderingsrisico per gemeente, based on RVO, Indicatieve aandachtsgebieden funderingsproblematiek."

## Updates, citation, contact

The source uses 2017 reference data and the 2019 municipal division; no newer edition exists. New versions follow when RVO publishes new data. Version 1.0.0, 18 December 2026. Cite as shown above or use `CITATION.cff`. Contact: info@huisfeiten.nl
