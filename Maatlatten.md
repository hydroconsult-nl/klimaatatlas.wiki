Hier bespreken we de diverse maatlatten die de basiscomponenten vormen voor het beoordelen van risico op slechte waterkwaliteit.

# Watertemperatuur
De watertemperatuur is een van de belangrijkste factoren bij het risico op slechte waterkwaliteit.
Om de Klimaatatlas te kunnen configureren met de juiste rekenregels hebben we daarom diverse temperatuurfuncties bepaald.

## Kroos
Als temperatuurindicator voor Kroos is door Bruce Michielsen een basistemperatuurreeks opgesteld voor haarvaten/sloten. In deze basisreeks is de dagelijkse maximale temperatuur als functie van de tijd uitgezet. Vervolgens is een correctie opgesteld voor waterdiepte. Uit de hieruit volgende reeksen hebben we de temperatuur afgeleid waarvoor geldt dat gemiddeld ééns per jaar gedurende 7 aaneengesloten dagen die drempelwaarde wordt overschreden.

Dit resulteerde in de volgende formule:

![image](https://github.com/SiebeBosch/klimaatatlas/assets/9431285/22fe675b-9ad5-4d59-8296-15f4af68af25)

Waarin:
* x = waterdiepte (m)
* y = temperatuur die gemiddeld ééns per jaar gedurende 7 aaneengesloten dagen wordt overschreden.

De hieruit voortvloeiende temperatuur kunnen we beoordelen aan de hand van de volgende groeicurve voor kroos:

![image](https://github.com/SiebeBosch/klimaatatlas/assets/9431285/ec6540fe-b958-416d-a8a9-3b31aa66b1f3)

Het resultaat verwerken we in de maatlat 'temperatuur voor kroos':




