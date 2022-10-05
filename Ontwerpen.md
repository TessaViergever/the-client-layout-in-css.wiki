_Maak een snelle schets welke je gebruikt om de layout te implementeren._

_✔Onderzoek met behulp van CSS-Tricks hoe je de layout zou kunnen maken in CSS (Grid voor de basic layouts, misschien wat Flexbox bij de advanced layouts).<br>_
_✔Maak een breakdown schets en zet er wat hints bij over hoe je de vlakverdeling met CSS kunt bereiken.<br>_
_✔Teken het grid met een afwijkende kleur in jouw breakdown.<br>_
_✔Schrijf in de breakdown wat het header, nav, main en footer element is;<br>_
_✔Voeg een foto van de breakdown toe aan de wiki, <br>
... geef de pagina de naam van de betreffende layout.<br>_

Hieronder zie je de breakdown schetsen van de 9 Basic Layouts (+2 advanced)
<img width="750" alt="layout-challenge-breakdown-schets-basic-1-tm-3" src="https://user-images.githubusercontent.com/112861180/193575972-47065b7a-606a-4051-b74a-d7399132c44d.jpeg">
<br>
Bij de eerste schets liep ik gelijk vast. Het was me niet duidelijk waarom mijn code niet het resultaat van het voorbeeld gaf. Ik heb gebruik gemaakt van de bron ( https://css-tricks.com/snippets/css/complete-guide-grid/ ) en alles leek te kloppen. Maargoed, dat was dus niet het geval dus ergens moest iets niet goed zitten. Als eerste stap heb ik een klasgenoot gevraagd om te helpen, hij kwam er ook niet uit. Uiteindelijk een docent gevraagd en die kwam er ook niet uit. Na zelf nog een aantal keer goed kijken en vergelijken met css-tricks kwam ik erachter wat ik verkeerd had gedaan:<br>
`        grid-template-columns: 1fr 3fr;
        grid-template-rows: 1fr 2fr 1fr;
        grid-template-areas: `
Hierboven staat de juiste code. Wat ik had gedaan is: "grid-rows" & "grid-columns" gebruikt ipv "grid-**template**-rows" & "grid-**template**-columns". 
<br>
<br>
Daarna ging ik als een speer met de rest van de basic layouts, omdat ik, los van bovenstaande, dus wel doorhad hoe het werkt. Ook de eerste advanced ging makkelijk. Bij de tweede liep ik vast. Toen werd aangegeven dat de advanced layouts niet mandatory zijn. Ik ben nog even doorgegaan met proberen om de 2e op te lossen maar dat is niet gelukt en ik laat het vandaag even voor wat het is. 

<img width="750" alt="layout-challenge-breakdown-schets-basic-4-tm-7" src="https://user-images.githubusercontent.com/112861180/193576262-cb1d87fc-2eb6-4290-aa80-1a8cb510cc8d.jpeg">

<img width="750" alt="layout-challenge-breakdown-schets-basic-8-9-advanced-1-2" src="https://user-images.githubusercontent.com/112861180/193576464-81cc1cc5-73c7-4e9a-b733-d191609355fa.jpeg">

