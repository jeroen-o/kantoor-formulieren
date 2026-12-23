# kantoor-formulieren

Tool waarmee een adviseur één keer zijn kantoorgegevens invult en daarna 20 kantoordocumenten (Onderhoud en nazorg, abonnementen, algemene voorwaarden) ingevuld en opgemaakt krijgt, gepubliceerd via GitHub Pages.

Live: https://jeroen-o.github.io/kantoor-formulieren/

## Wat de tool doet

- **Gegevens:** kantoor (naam, adres, contact, KvK-, AFM- en Kifid-nummer, logo, accentkleur, adviseur, SEPA-incassant-ID, link Vergelijkingskaart), klant, opdracht, abonnementen/incasso en uitbesteding.
- **Formulieren:** worden direct ingevuld, met logo en kantoorgegevens in de kop en KvK/AFM/Kifid in de voettekst. Lege velden worden in de afdruk een invullijn, zodat ook blanco formulieren mogelijk zijn.
- **Uitvoer:** Print/PDF en Word-download, per formulier of voor een selectie.
- **Kantoorprofiel:** op te slaan en te laden als JSON-bestand.

## Formulieren

0. Inhoudsopgave

**Oriëntatie en opdracht**

1. Vergelijkingskaarten AFM (het deel voor het kantoor komt niet in de afdruk)
2. Opdracht tot oriëntatiegesprek
3. Overeenkomst tot dienstverlening advies en bemiddeling hypotheek
4. Algemene voorwaarden

**Onderhoud en nazorg**

5. Informatie over wettelijke nazorg
6. Beknopt overzicht diensten Onderhoud en Nazorg
7. Onze vraag aan u per dienstverlening

**Abonnementen en incasso**

8. Abonnement Financieel Rust Basis
9. Abonnement Financieel Rust Plus
10. Abonnement Financieel Rust Pro
11. Abonnement Belasting Rust
12. Abonnement Digitale Kluis – klantportaal
13. Machtigingsformulier automatische incasso

**Website**

14. Disclaimer
15. Privacystatement
16. Cookiebeleid

**Voor het kantoor**

17. Toelichting algemene voorwaarden (intern, standaard niet in de selectie)
18. Procesbeschrijving beheerst beloningsbeleid (intern, standaard niet in de selectie)
19. Modelovereenkomst uitbesteding van dienstverlening

## Structuur

- index.html - de volledige tool: opmaak, script en alle formulierteksten in één bestand

## Publicatie

De site draait op GitHub Pages (Settings > Pages, bron: branch main, map /(root)).
Na een push naar main staat de nieuwe versie binnen enkele minuten live.

## Uitgangspunten

- Eén standalone HTML-bestand: geen build-step, geen externe API's.
- Nederlandse getalnotatie in de UI: euro-bedragen als 1.234,56 met duizendtalscheiding.
- Printen via window.open(), niet via window.print() (werkt ook in een iframe).
- Geen localStorage of andere browseropslag: ingevulde gegevens blijven in het geheugen en zijn weg na het sluiten van de pagina.

## Let op bij gebruik

- **Nummers worden niet geverifieerd.** KvK-, AFM- en Kifid-nummer worden alleen op vorm gecontroleerd, niet tegen het AFM-register of Kifid.
- **Btw.** De abonnementen noemen de vergoeding "vrijgesteld van btw"; voor nazorg of beheer zonder bemiddeling is dat niet vanzelfsprekend. Laat dit fiscaal toetsen.
- **Algemene voorwaarden (4).** Standaardmodel; lees de toelichting (17) en laat ze juridisch toetsen voordat ze van toepassing worden verklaard.
- **Uitbestedingsovereenkomst (19).** Het model stelt dat de vergoeding van de geldverstrekker niet onder het provisieverbod valt (met verwijzing naar artikel 4:21 Wft). Laat de constructie en de wetsverwijzing vooraf juridisch controleren.
- **Belasting Rust (11) en Digitale Kluis (12).** De overeenkomsten vermelden niet of de maandprijs inclusief btw is; leg de btw-behandeling vast.
- **Beheerst beloningsbeleid (18).** Ingevuld voorbeeld van een ander kantoor: de lijst met diensten en de beloningscomponenten moeten kloppen met de eigen AFM-vergunning en praktijk. Het model spreekt zichzelf tegen over variabele beloning.
- **Vergelijkingskaarten (1).** Dit is een toelichting en vervangt de vergelijkingskaart zelf niet.
- **Privacy en cookies.** De modelteksten moeten kloppen met wat het kantoor en de website feitelijk doen.

## Privacy

De repository is publiek. Neem geen klant- of persoonsgegevens op in deze repository; een opgeslagen kantoorprofiel hoort hier ook niet in.
