# Workflow 1

## Introductie
De eerste workflow behelst het ruimtelijk interpoleren van modelresultaten uit SOBEK. Aan de hand van rekenregels waarin onder andere ook gebruik wordt gemaakt van kentallen van de watergangen (doodlopend, waterdiepte) en daaruit afgeleide temperatuurprofielen komen we uiteindelijk tot een eindoordeel per watervlak.

## Stap1: exporteren statistische kentallen waterkwaliteit uit SOBEK
We exporteren allereerst percentielwaarden van stoffenconcentraties naar een SQLite-database. Dit doen we met het programma HydroToolbox van Hydroconsult.

![image](https://github.com/SiebeBosch/klimaatatlas/assets/9431285/f0d2b7f3-c010-4144-95f5-6d5649f6bf39)

_Statistische kentallen van stoffenconcentraties uit SOBEK exporteren naar SQLite met HydroToolbox._



