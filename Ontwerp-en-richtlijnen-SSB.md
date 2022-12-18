# Ontwerp richtlijnen

De verwachte ontwerp richtlijnen

1. Klein en moet kunnen werken op zonnepaneel.
2. Bestand tegen regen.
3. Automatisch starten en moet blijven werken tot het bewust wordt uitgeschakeld.
4. Zo goedkoop mogelijk.
5. Moet veilig kunnen achtergelaten worden op moeilijk te bereiken plaatsen.
6. Moet luid genoeg zijn
7. Luidspreker moet voldoen aan frequentie karakteristieken van het voort te brengen geluid. Vlakke frequentie response rond 8khz tot 13khz. Lage tonen niet belangrijk. 

# Ontwerp keuzes

`voor getailleerde stuk beschrijving en huidige prijs per onderdeel zie de BOM-lijst (Bill Of Materials)` [[BOM / kostprijs berekening.]] 
* Vermits iedereen wel ergens een USB lader heeft gaat de voedings aansluiting bestaan uit een USB connector.  
* Vermits het tegen regen bestand moet zijn best inbouwen in een IP64 gekeurde omsluiting. Keuze een aftakdoos van 70mm op 70mm.   
* Vermits de frequentie karakteristieken en weerbestendigheid werd besloten om een luidspreker van Visaton te gebruiken ([K40SQ](https://www.visaton.de/en/products/drivers/miniature-speakers/k-40-sq-8-ohm)). Deze is IP65 en heeft een goede frequentie bereik ([Technische Fiche](https://www.visaton.de/sites/default/files/dd_product/K%2040%20SQ.pdf)). Het nadeel van deze keuze is echter de iets hogere prijs +/- 5 euro per stuk duurder dan niet IP65 varianten. De K40SQ heeft een maximum vermogen van 1W dus in de praktijk zal de software op de ATiny84 het volume automatisch begrenzen. (de andere reden voor deze begrenzing is het beperken van de belasting van de versterker chip)

![image](https://user-images.githubusercontent.com/119813734/207292701-cee2eed6-f2ed-40f1-8a1e-24b5c6c753c1.png)

![image](https://user-images.githubusercontent.com/119813734/207292937-6a3ae2d4-3b70-4ec6-af8b-e452c90ee868.png)
* Een mooi alternatief voor de luidspreker is ook van Visaton de [K50FLS](https://www.visaton.de/en/products/drivers/miniature-speakers/k-50-fls-8-ohm). Deze voldoet perfect en is iets goedkoper. Het grote voordeel is dat deze continue met het volle volume kan gestuurd worden. De K40SQ moet altijd begrensd worden (door een volume begrenzing in de software van de ATTiny45). Deze luidspreker is ook IP65.
![image](https://user-images.githubusercontent.com/119813734/208316606-a8f4c7a6-6c5c-4bd4-89ec-356f28c56629.png)
![image](https://user-images.githubusercontent.com/119813734/208316626-9704d5da-3a1d-433f-92bd-4c9411ba0609.png)

* Vermits kosten en gebruiksgemak is gekozen voor de mp3 module van DFRobot [DFPlayer](https://www.dfrobot.com/product-1121.html). Deze is bij aankoop zeer goedkoop, kan eenvoudig aangestuurd worden en heeft een versterker aan boord. Deze geluids versterker, zeker geen HIFI kwaliteit, heeft een vermogen van max 3W (luidspreker van 4ohm) / 1,5W (luidspreker 8ohm). Dit blijkt luid genoeg te zijn. Nadeel de module kan enkel geluid afspelen van een Micro SD kaart. De mp3 chip is een YX5200-24SS en de versterker chip een 8002. **En intussen heb ik geleerd dat niet iedereen die zomaar voorhanden heeft.**    
* Vermits een praktische productie procedure belangrijk is, is er besloten om een professionele PCB (Printed Circuit Board) aan te maken. Het voordeel is een efficiënte en doeltreffende productie van de SSB. Nadeel is de kostprijs. Omwille van ISO en milieu certificering wilde ik dit niet laten maken bij een niet verifieerbaar bedrijf. Uiteindelijk is gebruik gemaakt van [EUROcircuits](https://www.eurocircuits.com/), een bedrijf met hoofdzetel in Mechelen en fabrieken in Duitsland en Hongarije. Dit blijkt een zeer betrouwbaar bedrijf. Nadeel is de kostprijs, de productie kost is niet zo hoog maar de administratie en opstart kost is voor een particulier behoorlijk hoog. Maar de kwaliteit en service maken dit ruimschoots de moeite.
* Na testen en experimenteren is gekozen voor een [ATTiny45](https://www.microchip.com/en-us/product/ATtiny45) microcontroller om de mp3 module aan te sturen en om de watchdog functie te implementeren. Na uitvoerige testen is gebleken dat de mp3 speler soms stopt, dit is nu voorkomen door een automatische herstart (watchdog) functie in te bouwen. De ATTiny45 is op dit moment nog steeds gemakkelijk te verkrijgen (wat niet zo is voor de ATTiny85 en ATTiny84, deze zijn op vele plaatsen uitverkocht)
* Om eenvoudige programmatie van de microcontroller te garanderen is gekozen om gebruik te maken van het [Arduino](https://www.arduino.cc/) platform en ISP programmeer functie ([Programming ATTiny84](https://www.instructables.com/Arduino-Uno-to-Program-ATTINY84-Arduino-V-185/) [Aansluitingen ATTiny85&45](https://www.instructables.com/Arduino-ISP-to-ATTiny85/)).
* **Alles bij elkaar maakt dat dit zeer toegankelijke project een zeer mooi STEM project is om op scholen uit te voeren.**
