_Deze opdracht is done als:_

 _✔De 9 basis layouts zijn geïmplementeerd;_<br>
 _extra: De 9 Advanced layouts zijn geïmplementeerd;_<br>
 _✔Al je werk te bekijken is via GitHub pages;_<br>
 _✔Alle breakdown schetsen voor de 9 (extra:18) layouts in je wiki zijn opgenomen;_<br>
 _✔Bij elke schets staat een korte uitleg hoe je code werkt._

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








