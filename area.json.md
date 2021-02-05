## Tom JSON med alla inställningar
    {
        "name":"",
        "description": "",
        "latlng":[,],
        "zoom":,
        "locations":[
            {
                "name":"",
                "latlng":[,],
                "description":"",
                "image": "",
                "attribution":["",""]
                "style":"",
                "actions":[
                    {
                        "name":"",
                        "href":"",
                        "style":"",
                        "target":""
                    }

                ]
            }
        ]
    }

***

## area

* **name** _(Text, Obligatorisk)_ Anger namnet på området, syns i sidans <title>.
* **description** _(Text, Obligatorisk)_ Beskrivning av området, syns i ett informationsfönster när man byter område. Kan vara i form av text eller Markdown som stöds av [Showdown Markdown](https://github.com/showdownjs/showdown/wiki/Showdown's-Markdown-syntax).
* **latlng** _(Nummer, Obligatorisk)_ Latitud och Longitud för kartans centerpunkt.
* **zoom** _(Nummer, Valfri)_ Kartans zoomningsnivå. Standardvärde: 15
* **locations** _(Array, Obligatorisk)_ Alla platser som ska placeras ut på kartan.

### area.locations 

* **name** _(Text, Obligatorisk, Unik)_ Anger namnet på platser, syns i informationsfönster, fotmenyn och på kartmarkeringen. Viktigt att varje plats har ett unikt namn då det används för att generera informationsrutor och länkar.
* **description** _(Text, Obligatorisk)_ Beskrivning av platsen, syns i informationsfönstret. Kan vara i form av text eller Markdown som stöds av [Showdown Markdown](https://github.com/showdownjs/showdown/wiki/Showdown's-Markdown-syntax).
* **latlng** _(Nummer, Valfri)_ Latitud och Longitud platsens markör. Kan lämnas utelämnas (men inte lämnas tom) för att skapa en meny med länk i footer men utan markör på kartan.
* **image** _(Text: URL | color | trianglify, Valfri)_ Kopplar en bild till platsen, syns i informationsfönstret och fotmenyn. Ange som URL till en bild. Alternativ 1: Skriv in "trianglify" för att generera en unik geometrisk bild från platsens namn. Alternativ: Skriv in "color" för att istället för en bild generera en unik färg utifrån av platsens namn.
* **attribution** _(2 x Text, Valfri)_ Skapar en länk till bildens ursprung i bildens nederkant. Första texten är länkens text och den andra texten är länkens adress.
* **style** _(Text, Valfri)_ Ange alternativa stilklasser för platsen, använd [Bootstraps färgklasser](https://getbootstrap.com/docs/5.0/utilities/colors/), påverkar informationsruta och fotmenyn. Standardvärde: bg-light text-dark
* **actions** _(Array, Valfri)_ Knappar som läggs till längst ner på informationsrutan.

#### area.locations.actions

* **name** _(Text, Obligatorisk)_ Text som syns på knappen.
* **href** _(Text: URL, Obligatorisk)_ Sida som öppnas när knappen trycks.
* **target** _(Text, Valfri)_ Ange om sidan ska öppnas i samma eller nytt fönster, använd [HTML A target.](https://www.w3schools.com/tags/att_a_target.asp) Standardvärde: _self
* **style** _(Text, Valfri)_ Ange alternativa stilklasser för knappen, använd [Bootstraps knappklasser](https://getbootstrap.com/docs/5.0/components/buttons/), påverkar informationsruta och fotmenyn. Standardvärde: btn-primary

***

## Tom JSON med minimala inställningar
    {
        "name":"",
        "latlng":[,],
        "locations":[
            {
                "name":"",
                "latlng":[,],
                "description":"",
                "actions":[
                    {
                        "name":"",
                        "href":""
                    }

                ]
            }
        ]
    }

***

## JSON med minimala inställningar och exempel
    {
        "name":"Umeås Butiker",
        "latlng":[63.8256952,20.2631702],
        "locations":[
            {
                "name":"MVG Galleria",
                "latlng":[63.8250952,20.2631702],
                "description":"1. Ladda ner instruktionerna. \n 2. Prata tillsammans. \n 3. Maila in era svar.",
                "actions":[
                    {
                        "name":"Ladda ner instruktionerna",
                        "href":"https://binaries.templates.cdn.office.net/support/templates/sv-se/tf16412131_win32.dotx"
                    }

                ]
            }
        ]
    }
