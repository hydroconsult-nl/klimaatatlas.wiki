# Kroos
Het risico op kroos berekenen we op basis van de volgende maatlatten:

* Watertemperatuur
* Doodlopendheid
* Breedte

## Watertemperatuur
Kroos groeit bij watertemperaturen tussen de 15 en 35 graden Celcius. De groeisnelheid is het grootst bij 27 graden. In de maatlat hebben we daarom waarde 0 (geen risico) toegekend aan de temperaturen 15 en 35 graden en waarde 1 (hoog risico) aan 27 graden. Daartussenin worden lineair geïnterpoleerd.

Als representant voor de temperatuur hebben we gekozen voor de _watertemperatuur die gemiddeld ééns per jaar gedurende een hele week wordt overschreden_.

Om deze maatlat te kunnen invullen was het vervolgens nog nodig om de watertemperatuur te kunnen inschatten. Deze analyse is uitgevoerd door Bruce Michielsen. Hij komt tot de volgende toewijzing van de representatieve temperatuur van ieder waterlichaam:

* Meren en plassen: 23.19 graden celcius. Deze waarde is afgeleid uit een temperatuurreeks.
* Vaarten en kanalen: 23.59 graden celcius. Ook deze waarde is afgeleid uit een temperatuurreeks.
* Sloten: -1.4841 * waterdiepte + 25.373

Dit betreft dus de temperatuur die gemiddeld ééns per jaar gedurende een hele week wordt overschreden.

We hebben de temperatuurwaarde toegekend aan de shapefile met watervlakken met behulp van de formule-editor in QGis. De volgende formule pasten we toe:
CASE WHEN "type_water" = 'diep meer' THEN 23.18965607 WHEN "type_water" = 'Ondiep meer' THEN 23.18965607 WHEN "type_water" = 'kanaal' THEN 23.58543091 WHEN "type_water" = 'vaart' THEN 23.58543091 ELSE -1.4841 *  "WATERDIEPT" + 25.373 END 

Voor klimaatscenario 2085 zijn we uitgegaan van een stijging van de temperatuur met 3.5 graden. De formule in QGis wordt dan:
CASE WHEN "type_water" = 'diep meer' THEN 26.48965607 WHEN "type_water" = 'Ondiep meer' THEN 26.48965607 WHEN "type_water" = 'kanaal' THEN 27.08543091 WHEN "type_water" = 'vaart' THEN 27.08543091 ELSE -1.4841 *  "WATERDIEPT" + 29.073 END 

## Doodlopendheid
Doodlopendheid is een discrete classificatie (ja/nee). Door Frank van Schaik is in de watervlakkenkaart voor ieder watervlak vastgelegd of het doodlopend is. Bij doodlopende watergangen achten we het risico op kroos hoog (waarde 1) en bij niet-doodlopende laag (waarde 0).

## Breedte
Smalle watergangen hebben een groter risico op kroos. In de maatlat hebben wij 5m als ondergrens genomen. Bij breedtes tot 5 m krijgt de maatlat 'breedte' een waarde van 1 (maximaal risico) toegekend. Bij breedtes vanaf 15 m wordt dit 0. Ertussenin wordt lineair geïnterpoleerd.


