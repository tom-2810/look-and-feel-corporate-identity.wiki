# Korte uitleg

# Ervaring

Ik maakte al wat gebruik van custom properties, om mijn code te structureren en consistent te maken.
Voor de living-styleguide opdracht heb ik dit niet toegepast, omdat er geen herhaling plaats vind in de code. Daarentegen gebruiken we wel allemaal dezelfde layout, welke custom properties heeft. Maar dit zijn properties zoals, `--c-white` en `--c-black`, wat geen goede benamingen zijn aangezien het niets zegt over waarvoor ze worden gebruikt.

Voor mijn website voor Vervoerregio Amsterdam gebruik ik wel veel custom properties, zoals `--c-achtergrond` en `--medium-size`. Hier heb ik vanaf het begin mee gewerkt, om later makkelijk alle waardes te kunnen aanpassen. Ook gebruik ik deze in media queries om de website responsive te maken.

<img src="https://user-images.githubusercontent.com/112861614/204767160-97f670fd-91f0-428b-99e8-d2f0db14704f.png" width="400">
<img src="https://user-images.githubusercontent.com/112861614/204767063-00cacb6d-f303-4379-9a7a-556074cb6735.png" width="400">

***

Ik heb tijdens het maken van mijn website gemerkt dat custom properties als `--c-grijs: #ececec;` niet handig is, maar `--c-achtergrond: #f3f3f3;`. Dit brengt mij bij het volgende onderwerp. En ik structureer mijn css-bestanden zo in dat ik bovenaan alle gebruikte html elementen heb staan, vervolgens classes en id's in html-bestand volgorde, met als laatste media queries gesorteerd op scherm grootte.

# Dark mode

Nu ik bezig ben om een darkmode te maken, komen m'n custom properties erg van pas. Door middel van een checkbox en een paar regels JavaScript, kan ik een data-theme aanroepen. Deze data-theme overschrijft simpelweg wat custom properties, waardoor de website er op een consistente manier compleet anders uit kan zien. Voordat ik custom properties kende, dacht ik dat alles met JavaScript aangepast moest worden. Dat was ontzettend veel werk geweest en nu heeft het eigenlijk maar één if-statement nodig. Nu sla ik de aanpassingen nog niet op in de local storage, dus zodra er genavigeerd word naar een ander html-bestand, word de dark-mode teniet gedaan. Om het script nog compacter te maken, gebruik ik een shorthand if-statement.

light-dark-mode.js

<img src="https://user-images.githubusercontent.com/112861614/204766071-e7568f0c-9d76-4bf3-a11d-4c79198bc383.png" width="700">

***

styles.css

<img src="https://user-images.githubusercontent.com/112861614/204767719-db0ad377-29be-40c5-a2d9-490d1ee33723.png" width="700">