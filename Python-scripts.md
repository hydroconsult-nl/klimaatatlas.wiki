# Introductie
De klimaatatlas bestaat voor een groot gedeelte uit Python-scripts waarmee meet- en modelgegevens over waterkwaliteit, dimensies van watergangen en informatie over klimaat worden verwerkt tot een uiteindelijke kaart met kwaliteitsoordeel. Op deze pagina geven we een overzicht van de diverse scripts, wat deze doen en welke input ze verlangen.

# Scripts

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

