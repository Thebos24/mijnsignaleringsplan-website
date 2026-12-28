# Website www.mijnsignaleringsplan.nl

Gewone HTML en CSS, zonder bouwstap. Geen cookies, geen tracking en geen bestanden van andere sites. Het lettertype Atkinson
Hyperlegible staat in `assets/fonts/` (licentie: `OFL.txt`).

Bekijken en teksten aanpassen op de eigen computer: `python3 tools/website/edit.py` vanuit de hoofdmap, open daarna
`http://localhost:4173`. Klik op een tekst, pas hem aan en kies Opslaan (of Cmd + S). Wat nog niet is opgeslagen, blijft bewaard in
dezelfde browser. Alleen de gewijzigde tekst verandert in de bestanden; de balk
en de bewerkstand komen nooit in de bestanden of op de live site. Niet aan te passen: menu, onderkant, kleurnamen en afbeeldingen.

## Online zetten

Draai eerst `python3 tools/website/stamp-css.py`: dat zet een versienummer achter `style.css`. Zonder dat nummer gebruikt een browser tot tien minuten de
oude opmaak bij de nieuwe pagina. Kopieer daarna deze map naar de website-repo (D-087), **ook de verborgen map `.well-known`**.

`code.html` en `.well-known/` horen bij de QR-code (D-135, R-050): hernoem, verplaats of stuur ze niet door. Kijk na het online zetten of deze adressen werken:
`/code`, `/.well-known/apple-app-site-association` en `/.well-known/assetlinks.json`.

## Afbeeldingen vervangen

`assets/deel-afbeelding.jpg` (1200 x 630) verschijnt als iemand de link deelt.

Alle afbeeldingen in `assets/photos/` zijn echte schermafbeeldingen van de app met een verzonnen plan. Zet een nieuw bestand met **dezelfde naam**
op dezelfde plek; aan de pagina's hoeft dan niets te veranderen. De alt-teksten staan in `index.html`.

| Bestand (804 x 1748) | Wat erop staat | Waar op de pagina |
| --- | --- | --- |
| `stap-1.jpg` | Het plan invullen | Hoe het werkt |
| `stap-2.jpg` | Signalen aantikken | Bovenaan en Hoe het werkt |
| `stap-3.jpg` | Resultaat Oranje | Bovenaan, Hoe het werkt en een uitsnede bij Plan Eenvoudig |
| `regulier.jpg` | Resultaat Geel | Uitsnede bij Plan Regulier |

Verandert de indeling van een scherm, pas dan de uitsnede aan in `style.css` (`.crop-simple`, `.crop-regular`). De tekeningen in `assets/pictos/`
komen uit de app (Asset Catalog, 180 px).

Een schermafbeelding van een iPhone omzetten op de Mac:

    sips -s format jpeg -s formatOptions 85 -z 1748 804 scherm.png --out assets/photos/stap-2.jpg

Controleer elke foto voordat hij online gaat:

- Alleen verzonnen plannen, nooit een plan van een echte cliënt en geen sjabloon van een zorgorganisatie.
- Geen namen, gezichten, logo's, badges, briefhoofden, andere schermen of herkenbare ruimtes.
- Verwijder de verborgen gegevens uit het bestand (plaats, toestel, maker). `sips` doet dat niet.
