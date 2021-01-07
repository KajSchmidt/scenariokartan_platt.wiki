Scenariokartan har flera inställningar som kan skickas via URL-parametrar för att styra funktioner i sidan.

## ?area=

*area* (Text: filnamn)

**Area** används för att byta vilken area-fil som laddas in. Viktigt är att det kommer att sparas i webbläsaren som standard för sidan istället för den som anges i *settings.json*.

> Exempel: https://exempel.se/?area=my_area.json


## ?location=

*location* (Text: ID)

**Location** används för att automatiskt öppna en specifik informationsruta, det är ett bra sätt att länka till en specifik plats från en annan sida. **Location** måste vara ett ID på informationsrutan som skapas från platsens namn, det enklaste sättet att få fram det är att klicka på länk-ikonen i informationsrutan du vill länka till. Viktigt är att om du byter namn på en plats så kommer gamla länkar till den plasten inte att fungera. 

> Exempel: https://exempel.se/?location=Exempelplats%20med%20markdown-beskrivning%20och%20bild