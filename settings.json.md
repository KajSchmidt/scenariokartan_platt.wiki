## Tom JSON med alla inställningar
    {
        "map_key":"",
        "name":"",
        "area":"",
        "style":"",
        "default_style":"",
        "logo":"",
        "favicon":""
    }

***

## site

* **map_key** _(Text, Obligatorisk)_ Nyckel för Google Maps API.
* **name** _(Text, Obligatorisk)_ Namn på sidan, syns i sidans <title>.
* **area** _(Text, Obligatorisk)_ Filnamnet på JSON-filen för sidans standardområde, måste vara en fil i mappen _/areas/_.
* **style** _(Text, valfri)_ Ange alternativa stilklasser för sidans menyer, använd [Bootstraps färgklasser](https://getbootstrap.com/docs/5.0/utilities/colors/), påverkar fotmenyn. Standardvärde: bg-dark text-light
* **default_style** _(Text, valfri)_ Ange alternativa stilklasser för platser utan specifika stilar, använd [Bootstraps färgklasser](https://getbootstrap.com/docs/5.0/utilities/colors/), påverkar informationsruta och fotmenyn. Standardvärde: bg-light text-dark
* **logo** _(Text: URL, valfri)_ URL till en bild som visas i sidans övre, högra hörn.
* **favicon** _(Text: URL, valfri)_ URL till en bild som används som sidans favicon.

***

## Tom JSON med minimala inställningar
    {
        "map_key":"",
        "name":"",
        "area":""
    }

***

## JSON med minimala inställningar och exempel
    {
        "map_key":"ABCDEFGHIJKLMNOPQRSTUVXYZ1234567890",
        "name":"Butikskartan",
        "area":"butiker_umea.json"
    }
