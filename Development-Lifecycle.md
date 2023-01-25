# Analyseren

Om mijn zoekbar correct te plaatsen en zo accesible mogelijk te maken ben ik gaan vragen naar feedback. Hier heb ik van de accesibility expert tips gekregen over labels en placeholders en van Berat heb ik een goed artikel over zoekbalken gekregen. Ook heb ik een artikel gekregen over filters waar ik het idee van kreeg dat ik uiteindelijk heb geimplementeerd.

Artikel 1: https://www.kodeco.com/718-6-best-practices-for-mobile-app-search-filtering  
Artikel 2: https://www.smashingmagazine.com/2019/01/design-search-mobile-app/

# Ontwerpen

Om mijn ideëen over de zoekbalk en de plaatsing hiervan eerst uit te testen, heb ik een wireflow gemaakt. Ik heb hier 2 verschillende ideëen uitgewerkt waarna ik er één van heb geimplementeerd.

Wireflow:  
 ![20230111_1053920](https://user-images.githubusercontent.com/45001009/211777171-a2a2c88f-b43a-4c0d-a7f5-175cd41cb54f.jpg)
# Bouwen

Omdat ik al een tijdje met de Maps API bezig ben geweest, ben ik de autocomplete API eerder tegengekomen. Ik wist dus dat er een bestaande functie was die ik hiervoor kon gebruiken. Het was dus vooral het integreren van de nieuwe functie met mijn bestaande map waar ik mee bezig was. Dit bleek geen groot probleem te zijn aangezien de nieuwe API toegevoegd kon worden met twee woorden aan mijn bestaande script src.

![image](https://user-images.githubusercontent.com/45001009/214463126-36bbe80d-5f08-4cc9-875f-7d3fb862a0c4.png)



### Zoekfunctie

De zoekfunctie maakt gebruik van een text input element in HTML dat vervolgens in JS wordt toegevoegd aan een variabele. Er kunnen veel verschillende opties meegegeven worden aan de autocomplete functie om deze te personaliseren naar wens. Ik heb wat basis opties gebruikt om de zoek te focussen op Nederland en om de data te specificeren die teruggegeven wordt als iemand gebruik maakt van de functie. De HTML input en opties worden in een variabele samengevoegd als een nieuw Autocomplete element.

![image](https://user-images.githubusercontent.com/45001009/214455023-d16d4bc6-01f0-4f5d-89fd-fdc8151b9337.png)

Er wordt verder een eventlistener toegevoegd aan de autocomplete resultaten zodat de functie kan uitgevoerd worden als iemand een resultaat selecteert. Er wordt gebruik gemaakt van de Places API om custom icons toe te voegen aan de verschillende resultaten. Verder worden de gebruikelijke functies gebruikt om de kaart te centreren en te zoomen op de geselecteerde plaats.

![image](https://user-images.githubusercontent.com/45001009/214456397-ede370c1-beed-4c70-906d-c08fa0ba15da.png)

## Filterfunctie aanvulling

Om duidelijk te maken dat er een filter toegepast is en welke dit is, is er een nieuwe functie toegevoegd aan de bestaande filterfunctie om kaarten te weergeven met het huidig toegepaste filter. Er zijn lege elementen toegevoegd in HTML voor elke filteroptie die standaard verstopt zijn. Deze elementen worden gevuld met de waarde van het geselecteerde filter als hierop gedrukt wordt. Deze elementen worden weer leeggemaakt als een ander filter wordt geselecteerd en opnieuw aangevuld met de huidige waarde.

![image](https://user-images.githubusercontent.com/45001009/214456349-d05637dc-66f0-43cc-91a3-f43a7c394be2.png)
# Integreren

Het integreren bestond uit de veranderingen pushen met gebruik van github desktop.

# Testen

Zie User Test.