# Kleuren component

Voor de living-style-guide hadden we meerdere componenten bedacht en aangeleverd gekregen vanuit de opdracht instructions. Tijdens de taakverdeling gaf ik aan het component te willen behandelen die betrekking heeft tot de kleuren. Hier had ik voor gekozen, omdat ik al een idee had hoe ik dit wilde tonen, zodat de gebruiker makkelijk alle kleuren bij de hand zou hebben. Aangezien er toen geen andere componenten meer beschikbaar waren, voegde Wesley zich bij mij aan.

# Analyseren

Om de benodigdheden voor het kleuren component in kaart te brengen heb ik mij bekommerd tot ons Miro-board en gezamenlijk Figma bestand. Op het Miro board had ik al wat informatie direct vanuit de styleguide verwerkt. Ook hebben we gekeken naar de verschillende kleuren categorieën en hoe we deze konden toepassen.

# Ontwerpen

Vervolgens hebben Wesley en ik in een apart Figma bestand meerdere ontwerpen gemaakt. Hierdoor kreeg het ontwerp door middel van divergeren en convergeren steeds meer vorm. Tijdens het bouwen merkte ik dat het ontwerp wel overzichtelijk was, maar niet perse handig. Nadat ik wat aanpassingen had aangebracht, vond ook Wesley het een beter ontwerp.

# Bouwen

Eerst heb ik een geraamte gemaakt waarin later de juiste informatie en kleuren kon worden toegevoegd. Voor de kleuren heb ik op verschillende manieren flexbox gebruikt. De kleuren zijn onderverdeeld in verschillende categorieën, zoals `#contrast-kleuren`. Deze vallen allemaal onder een `.kleuren-uitleg` welke een `flex-direction: column;` heeft. Binnen deze secties zitten `.kleurblokken` die door middel van `flex-wrap: wrap;` alle kleuren responsive kunnen tonen. Een `.item` heeft ook een flexbox, zodat de tekstuele content en kleur vlakken (`.kleurblok`) onder elkaar staan. Om de gradient hoofdkleur breder te maken, heb ik deze met `.item.groot` een `flex-grow: 1;` gegeven. Hiermee pakt die alle overige ruimte in de breedte.

Het doel van het kleuren component was niet alleen de kleuren en bijbehorende hex, rgb waarden te tonen. Maar ook een handige interface te kunnen bieden aan de gebruiker. Om dit te bereiken heb ik ervoor gekozen om de waarden clickable te maken, zodat deze naar het plakbord worden gekopieerd. Hiervoor heb ik even simpel gebruik gemaakt van een inline onclick. Liever had ik een addEventListener gebruikt. Maar aangezien we niet met verschillende branches binnen het team werkte, leek me dit verstandiger.
Een voorbeeld om een hex waarde op te halen ziet er als volgt uit.

inline code:
`<p class="hex" onclick="getValueOfColor(this)">#C9B5B2<img src="copy.svg"></p>`

Binnen een `<script>` tag:

`navigator.clipboard.writeText(kleur.textContent);`

Uiteindelijk vond ik dit best een leuke oplossing, om met weinig code dit voor mekaar te krijgen. Toch vind ik het niet heel verstandig om een stukje tekst als waarde op te halen. Dit is namelijk foutgevoelig, terwijl een lijst in JavaScript dit misschien zou kunnen voorkomen.

# Integreren

Binnen het team werkten we in een opgeleverde layout. In het begin van de opdracht had ik hier zo mijn twijfels bij, omdat ik dacht dat alle verschillende breedtes een conflict zouden aangaan. Daarom heb ik direct in de betreffende layout gewerkt om dit te voorkomen. Ook hadden we met ons team wat problemen met betrekking tot de samenwerking, wat erin resulteerde dat het werken met GitHub ook niet helemaal vlekkeloos verliep. Toch slaagden we erin om ook het kleurencomponent live op de main branch te krijgen.

# Testen

Helaas bleek het algemene stylesheet bestand wat specifieke styling te overschrijven, waardoor sommige headings niet goed getoond werden. Daarentegen wil ik niet overal `!important` achter zetten, dus heb ik het voor nu even gelaten. De belangrijkste content, oftewel de kleurblokken, kwamen wel goed door. Los van de kleuren werkte het ontwerp nog niet goed op mobiel, dus ben ik even terug gegaan naar de bouwfase. Ik heb dit opgelost door middel van een percentuele width mee tegen aan de items. Terwijl deze op mobiel via een mediaquery 100% vult.