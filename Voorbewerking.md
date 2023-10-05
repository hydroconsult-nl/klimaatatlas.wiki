# Introductie
De klimaatatlas bestaat voor een groot gedeelte uit Python-scripts, maar deels ook uit formules die we in QGis implementeren. 
Met de scripts bewerken we diverse gegeven vóór om de uitkomsten ervan te kunnen wegschrijven naar de watervlakkenkaart:

* meet- en modelgegevens over waterkwaliteit
* dimensies van watergangen 
* informatie over klimaat

De uitkomsten van de voorbewerkingen komen dus uiteindelijk terecht in de watervlakkenkaart. 
Van daaruit worden ze met behulp van de desktop-applicatie verwerkt tot risicokaarten.

## Formules




De volgende relevante scripts werken we onderstaand uit:
* waterquality_assessment.py - beoordeelt watervlakken op basis van waterkwaliteitsstatistieken, afmetingen van watergangen en klimaat
* sobek_statistics_to_polygons.py - voert een ruimtelijke interpolatie uit van waterkwaliteitsstatistieken op puntlocaties naar watervlakken

# Scripts

## [waterquality_assessment.py](https://github.com/SiebeBosch/klimaatatlas/blob/main/Backend/Python/waterquality_assessment.py)

### Omschrijving
Dit is het belangrijkste script van de klimaatatlas. Het beoordeelt waterkwaliteitsparameters samen met informatie over het watersysteem en het klimaat en produceert een afgewogen kwaliteitsoordeel voor ieder watervlak. Om te komen tot dit kwaliteitsoordeel maakt het script gebruik van validatieregels. Als een watervlak niet voldoet aan de voorwaarden uit een bepaalde regel, volgt een aantal punten aftrek op het 'rapportcijfer'. Het eindcijfer én de totstandkoming daarvan worden weggeschreven naar de shapefile met watervlakken en kunnen verder in het proces worden gebruikt om interactieve en visuele weergaven te maken.

### Methode
Het script leest een JSON-bestand in. In dit bestand zijn gespecificeerd:
* De gegevensbronnen (polygonen-shapefile voor de watervlakken en een SQLite-database voor de waterkwaliteitsparameters)
* De validatieregels

Het script doorloopt vervolgens alle scenario's zoals opgegeven in het JSON-bestand en berekent het kwaliteitsoordeel voor ieder watervlak. Het resultaat schrijft hij terug naar de polygonen-shapefile.

### Invoer
* Een JSON-bestand voor de configuratie is sowieso nodig. [Hier](https://github.com/SiebeBosch/klimaatatlas/blob/main/rekenregels/20230530_rekenregels.json) vindt u een voorbeeld. 
* Het script gaat ervan uit dat er een polygonen-shapefile is die de watervlakken vertegenwoordigt. 
* Daarnaast moet er een SQLite-database zijn die de statistische waterkwaliteitskentallen per watervlak bevat.

De structuur en naam van de tabel met waterkwaliteits-kentallen is vrij in te vullen omdat de namen van de velden in de JSON kunnen worden gespecificeerd. Wij hanteren in het project een tabel genaamd WQPOLYGONSTATISTICS, met de volgende velden:

* DATASOURCE (TEXT): herkomst van de gegevens, bijv. interpolatie
* SCENARIO (TEXT): naam van het (klimaat)scenario, bijv. 2014
* LOCATIONID (TEXT): optioneel, naam van de locatie
* SUBSTANCE (TEXT): naam van de chemische stof of fractie
* PERCENTILE (NUMERIC): percentielwaarde (tussen 0 en 100)
* DATAVALUE (REAL): waarde die hoort bij de onderhavige percentielwaarde
* FEATUREIDX (INTEGER): indexnummer van de bijbehorende shape uit de shapefile 

## [sobek_statistics_to_polygons.py](https://github.com/SiebeBosch/klimaatatlas/blob/main/Backend/Python/sobek_statistics_to_polygons.py)

### Omschrijving
Dit script voert een ruimtelijke interpolatie uit van statistische kentallen van waterkwaliteitsparameters op puntlocaties. Deze parameters kunnen zijn afgeleid uit een SOBEK-simulatie, maar het kunnen ook meetgegevens uit bijv. de ZICHT-database zijn.

### Methode
De interpolatie wordt uitgevoerd volgens Inverse Distance Weighting, met medeneming van barrières. Als barrières is gekozen voor de peilgebiedsgrenzen. Hiermee wordt voorkomen dat concentraties, vrachten of fracties van boezemwateren ten onrechte naar polderslootjes worden geïnterpoleerd of vice versa.

### Invoer
Het script gaat ervan uit dat de statistische kentallen bestaan uit percentielwaarden en dat die zijn opgeslagen in een SQLite-database, in de tabel genaamd WQPOINTSTATISTICS. Het resultaat van de interpolatie wordt weggeschreven naar de tabel WQPOLYGONSTATISTICS in dezelfde database.

De structuur van WQPOINTSTATISTICS is:
* DATASOURCE (TEXT): de herkomst van de gegevens, bijv. SOBEK
* SCENARIO (TEXT): het (klimaat)scenario, bijv. 2014
* SUBSTANCE (TEXT): de chemische stof of naam van de fractie
* LOCATIONID (TEXT): de naam van de locatie, knoopID van het resultaat. In geval van SOBEK het DELWAQ segmentnummer
* X (REAL): X-coordinaat van de locatie
* Y (REAL): Y-coordinaat van de locatie
* LON (REAL): Longitude van de locatie, ten behoeve van plotten op webkaarten
* LAT (REAL): Latitude van de locatie, ten behoeve van plotten op webkaarten
* PERCENTILE (REAL): percentiel (tussen 0 en 1)
* DATAVALUE (REAL): de concentratiewaarde behorende bij het onderhavige percentiel

Verder heeft het script een shapefile nodig, bestaande uit polygonen. Deze shapefile vertegenwoordigt de watervlakken in het beheergebied. Het script zal ruimtelijk interpoleren naar deze watervlakken en de resultaten wegschrijven naar de database.

### Overig
Om de tabel WQPOINTSTATISTICS te vullen met data uit SOBEK verwijzen we naar het programma [HydroToolbox](https://www.sobek.tools/category/sbkutils/) 
(Hydroconsult) wat dit kan doen.

