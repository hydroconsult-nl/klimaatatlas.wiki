# Introductie
De klimaatatlas-applicatie zelf heeft een redelijk eenvoudige werking: op basis van parameters en wegingsfactoren stellen we maatlatten samen die resulteren in een indicatie voor het risico op slechte waterkwaliteit.

Maar van die parameters moeten eerst de waarden worden bepaald en weggeschreven naar het bronbestand met watervlakken en/of peilgebieden. 
Dit gebeurt op verschillende manieren: 

* parameterwaarden afleiden uit SOBEK-modelresultaten
* parameterwaarden afleiden uit klimaatdata
* parameterwaarden afleiden uit gebiedskenmerken

De uitkomsten van deze voorbewerkingen komen uiteindelijk terecht in de watervlakkenkaart en/of peilgebiedenkaart. 
Van daaruit worden ze door de desktop-applicatie verwerkt in de maatlatten.

In dit hoofdstuk bespreken we hoe we data uit modellen, klimaatscenario's en gebiedskenmerken verwerken tot input voor de Klimaatatlas.

## SOBEK-modelresultaten

Het nabewerken van SOBEK-resultaten tot input voor de klimaatatlas is een tweetrapsraket. 
1. Eerst exporteren we statistische kentallen van de gevraagde waterkwaliteitsparameter naar een SQLite database. Dit doen we met het programma HydroToolbox van Hydroconsult (de _community edition_ is kosteloos te gebruiken). Voor ieder DELWAQ-segment in het SOBEK-model worden percentielwaarden van de parameter weggeschreven naar de tabel WQPOINTSTATISTICS.
2. Met het Python-script sqlite_percentiles_to_polygons.py interpoleren we ruimtelijk de percentielwaarden en leggen we die vast voor ieder peilgebied en watervlak. Het resultaat wordt weggeschreven naar GeoPackage files (.gpkg).

De GeoPackage zal een laag met polygonen (watervlakken en/of peilgebieden) bevatten met een gegevensveld voor iedere combinatie van klimaatscenario, kwaliteitsparameter en percentielwaarde.

> Het resultaat kan bijvoorbeeld een veld zijn met de naam 2014_ResTim_0.5. Dit veld bevat voor het klimaatscenario 2014 de 50-percentielwaarde (mediaan) van de parameter verblijftijd (ResTim in SOBEK geheten).

![image](https://github.com/SiebeBosch/klimaatatlas/assets/9431285/ccbed2fb-d1c3-4e1a-8e3a-64b7080677e4)
> Voorbeeld van een ruimtelijk geïnterpoleerde waterkwaliteitsparameter uit SOBEK: de 50-percentielwaarde van verblijftijd, geïnterpoleerd naar de watervlakken.

## Klimaatgegevens

Een van de belangrijkste factoren bij de totstandkoming van slechte waterkwaliteit is de watertemperatuur. Omdat die temperatuur sterk gerelateerd is aan de luchttemperatuur hebben we de volgende rekenregels ontwikkeld:

Voor het huidige klimaat (2014) hebben we een representatieve temperatuurwaarde weggeschreven naar de shapefile met watervlakken, met behulp van de formule-editor in QGis. De volgende formule pasten we toe: CASE WHEN "type_water" = 'diep meer' THEN 23.18965607 WHEN "type_water" = 'Ondiep meer' THEN 23.18965607 WHEN "type_water" = 'kanaal' THEN 23.58543091 WHEN "type_water" = 'vaart' THEN 23.58543091 ELSE -1.4841 * "WATERDIEPT" + 25.373 END

Voor klimaatscenario 2085 zijn we uitgegaan van een stijging van de temperatuur met 3.5 graden. De formule in QGis wordt dan: CASE WHEN "type_water" = 'diep meer' THEN 26.48965607 WHEN "type_water" = 'Ondiep meer' THEN 26.48965607 WHEN "type_water" = 'kanaal' THEN 27.08543091 WHEN "type_water" = 'vaart' THEN 27.08543091 ELSE -1.4841 * "WATERDIEPT" + 29.073 END

## Gebiedskenmerken



