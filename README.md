# kantoor-formulieren

Statische verzameling kantoorformulieren, gepubliceerd via GitHub Pages.

## Status

Repository is net opgezet; de formulieren volgen nog. Werk deze README bij zodra de inhoud is toegevoegd.

## Structuur

- index.html - overzichtspagina met links naar de formulieren
- formulieren/ - losse formulieren, elk een standalone HTML-bestand
- assets/ - afbeeldingen, stylesheets en overige statische bestanden

## Publicatie

De site draait op GitHub Pages. Instellen via Settings > Pages, bron: branch main, map /(root).
Na een push naar main staat de site op https://jeroen-o.github.io/kantoor-formulieren/

## Uitgangspunten

- Elk formulier is een standalone HTML-bestand: geen build-step, geen externe API's.
- Nederlandse getalnotatie in de UI: euro-bedragen als 1.234,56 met duizendtalscheiding.
- Printen vanuit een iframe via window.open(), niet via window.print().

## Gebruik

Bedoeld voor intern kantoorgebruik. Neem geen klant- of persoonsgegevens op in deze repository; de repo is publiek.
