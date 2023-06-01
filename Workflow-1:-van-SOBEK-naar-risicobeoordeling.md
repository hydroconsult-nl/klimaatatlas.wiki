# Workflow 1

## Introductie
De eerste workflow behelst het ruimtelijk interpoleren van modelresultaten uit SOBEK. Aan de hand van rekenregels waarin onder andere ook gebruik wordt gemaakt van kentallen van de watergangen (doodlopend, waterdiepte) en daaruit afgeleide temperatuurprofielen komen we uiteindelijk tot een eindoordeel per watervlak.

## Stap1: exporteren statistische kentallen waterkwaliteit uit SOBEK
We exporteren allereerst percentielwaarden van stoffenconcentraties naar een SQLite-database. Dit doen we met het programma HydroToolbox van Hydroconsult.

![image](https://github.com/SiebeBosch/klimaatatlas/assets/9431285/f0d2b7f3-c010-4144-95f5-6d5649f6bf39)

_Statistische kentallen van stoffenconcentraties uit SOBEK exporteren naar SQLite met HydroToolbox._

![image](https://github.com/SiebeBosch/klimaatatlas/assets/9431285/eb9bc274-8d02-4e63-bbb1-a9ecec6fd755)

_Statistische kentallen zoals weggeschreven naar de database._

## Stap 2: ruimtelijk interpoleren van de statistische kentallen
De volgende stap in deze workflow is om deze statistische kentallen voor puntlocaties, zoals vastgelegd in de database ruimtelijk te interpoleren. Dit doen we met het opensource Python-script [sobek_statistics_to_polygons_within_peilgebied.py](https://github.com/SiebeBosch/klimaatatlas/blob/main/Backend/Python/sobek_statistics_to_polygons_within_peilgebied.py); te vinden in deze GIT-repository.

Dit script voert een ruimtelijke interpolatie uit van de opgegeven percentielen en stoffen met de IDW-methode (Inverse Distance Weighting). Bij het interpoleren houdt het script rekening met de aanwezigheid van peilgebiedsgrenzen.

Het resultaat van deze stap wordt weggeschreven naar de database in de tabel WQPOLYGONSTATISTICS.

## Stap 3: uitvoeren van rekenregels
Nu we op het detailniveau van watervlakken de beschikking hebben over (ruimtelijk geïnterpoleerde) concentratiewaarden kunnen we rekenregels gaan toepassen. Dit doen we met het [waterquality_assessment.py](https://github.com/SiebeBosch/klimaatatlas/blob/main/Backend/Python/waterquality_assessment.py).

Het script laadt een JSON-bestand in waarin we de te gebruiken datasets en rekenregels configureren. Vervolgens doorloopt het script voor ieder watervlak en scenario de bijbehorende rekenregels.

De rekenregels beoordelen in hoeverre een watervlak aan bepaalde criteria voldoet. Is bijvoorbeeld de concentratie stikstof te hoog, dan krijgt het watervlak een of meer punten aftrek op het rapportcijfer. Ook kan in de rekenregels worden vastgelegd dat bijvoorbeeld doodlopende of ondiepe watergangen gevoeliger zijn voor slechte waterkwaliteit. Op die manier komt een ruimtelijk divers beeld tot stand. Het resultaat wordt weggeschreven naar de shapefile met watervlakken.

[Hier](https://github.com/SiebeBosch/klimaatatlas/blob/main/rekenregels/20230530_rekenregels.json) een voorbeeld van een JSON-configuratie met verwijzingen naar datasets en rekenregels. 





