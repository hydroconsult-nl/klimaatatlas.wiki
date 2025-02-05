# Welkom bij de Klimaatatlas!
Deze Wiki beschrijft de werking van het software-instrumentarium wat door het Hoogheemraadschap van Rijnland wordt ontwikkeld om te identificeren welke regio's en locaties in het beheergebied gevoelig zijn voor slechte waterkwaliteit. Denk hierbij aan het risico op drijflagen, botulisme of eutrofiëring in het algemeen.

## Toepassing
Dit instrumentarium kan worden gebruikt om in te schatten wat de impact is van klimaatverandering op de waterkwaliteit, maar ook om bij ingrepen in het watersysteem, bijvoorbeeld door nieuwbouwprojecten, te bepalen of aanvullende maatregelen nodig zijn om een goede waterkwaliteit te kunnen (blijven) garanderen. Hiermee sluit het Hoogheemraadschap met dit project aan op De Nieuwe Omgevingswet, die op 1 januari 2024 is ingegaan.

De software bestaat uit een verzameling aan tools en scripts. In deze Wiki leggen we de werking ervan uit en werken we een aantal workflows uit waarmee het risico op slechte waterkwaliteit in kaart kan worden gebracht.

## Flowchart
Het hele proces om te komen tot een inschatting van het risico op slechte waterkwaliteit vatten we samen in de onderstaande flowchart.

```mermaid
graph TD;
    
    A[Watervlakken] -->|Data| C
    A[Watervlakken] -->|Input| B[HydroToolbox]
    B -->|Verwerkt| C[Watervlakken+]
    J --> |Input| B[HydroToolbox]
    D -->|Input| B[HydroToolbox]
    E[Temperatuurreeks] -->|Input| H[QGIS]
    H[QGIS]-->C[Watervlakken+]
    C -->|Input| F[Klimaatatlas]
    F -->G[Watervlakken Resultaten]
    I -->|Input| F[Klimaatatlas]
    
    subgraph Gegevensbronnen
        A["Watervlakken<br><div style='text-align:left; font-size:12px'>- waterdiepte<br>- breedte<br>- bodemsoort<br>- doodlopend</div>"]
        D[SOBEK-model<br><div style='text-align:left; font-size:12px'>- overstortfractie<br>- concentratie stikstof<br>- concentratie fosfor</div>]
        E[Excel<br><div style='text-align:left; font-size:12px'>- temperatuurreeksen</div>]
        J[Shapefiles<br><div style='text-align:left; font-size:12px'>- toestroomgebieden<br>- centroïdes WQ-segmenten</div>]
    end

    subgraph Processen
        B[HydroToolbox<br><div style='text-align:left; font-size:12px'>- percentielwaarden SOBEK-resultaat bepalen<br>- percentielwaarden ruimtelijk interpoleren<br>- gebruikmakend van breaklines<br>- resultaat wegschrijven naar watervlakken</div>]
        C[Watervlakken+<br><div style='text-align:left; font-size:12px'>- waterdiepte<br>- breedte<br>- bodemsoort<br>- doodlopend<br>-T<sub>ex</sub><br>- overstortfractie<br>- concentratie Stikstof<br>- concentratie Fosfor</div>]
        F[Klimaatatlas]
        H[QGIS<br><div style='text-align:left; font-size:12px'>- T<sub>ex</sub>= afh diepte, klimaat</div>]
        I[Rekenregels<br><div style='text-align:left; font-size:12px'>- JSON-bestand</div>]
    end

    subgraph Resultaten
       G["Watervlakken<br><div style='text-align:left; font-size:12px'>- eindoordeel rekenregels<br>- aandeel per maatlat</div>"]
    end
```
Terminologie:

* [Hydrotoolbox](https://hydrotoolbox.hydromodelsuite.com/): desktop-applicatie van Hydroconsult. Deze applicatie leest waterkwaliteitsresultaten uit SOBEK, interpoleert ze ruimtelijk en schrijft kentallen van de uitkomsten weg naar de watervlakkenkaart. Hiermee wordt de watervlakkenkaart verrijkt met extra data, die weer gebruikt kan worden in de rekenregels. De functionaliteiten zijn beschikbaar in de Community-edition van HydroToolbox.

* Klimaatatlas: de desktop-applicatie die we in deze repository beheren. Hij neemt een watervlakkenkaart met attribuutdata als input, samen met rekenregels uit een JSON-bestand. Het resulterende oordeel bij iedere rekenregel wordt weer weggeschreven naar de watervlakkenkaart.



## Team
Bij de ontwikkeling zijn betrokken:
* Jorrit Timmers (Hoogheemraadschap; projectleider)
* Bruce Michielsen (Hoogheemraadschap; inhoudelijk specialist waterkwaliteit)
* Siebe Bosch (Hydroconsult; specialist modellering en ontwikkelaar software)
* Frank van Schaik (Hoogheemraadschap; specialist meetgegevens en GIS)
* Brous Ernst (Hoogheemraadschap; ecoloog en specialist GIS)
* Jasperien de Weert (Hoogheemraadschap; product owner)
* Erik van der Meer (Hoogheemraadschap; opdrachtgever)
* Marchel van Duin (Hoogheemraadschap; adviseur waterkwaliteit)

Laatste update: 1 juni 2023
