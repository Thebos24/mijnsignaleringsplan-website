# Website www.mijnsignaleringsplan.nl

Gewone HTML en CSS, zonder bouwstap. Geen cookies, geen tracking en geen bestanden van andere sites. Het lettertype Atkinson
Hyperlegible staat in `assets/fonts/` (licentie: `OFL.txt`).

Bekijken op de eigen computer: `python3 -m http.server 4173`, open daarna `http://localhost:4173`.

## Afbeeldingen vervangen

`app-plan.jpg` en `stap-1.jpg` t/m `stap-3.jpg` zijn echte schermafbeeldingen van de app. `over-ons.jpg` en `plan-foto.jpg` zijn nog grijze vlakken met een korte tekst. Zet een nieuw bestand met **dezelfde naam** op dezelfde plek;
aan de pagina's hoeft dan niets te veranderen. Pas daarna in `index.html` de alt-tekst aan, voor mensen die een schermlezer gebruiken.

| Bestand | Maat (pixels) | Wat erop staat | Alt-tekst bij de echte afbeelding |
| --- | --- | --- | --- |
| `over-ons.jpg` | 1200 x 900 | Een bureau met de app op een telefoon, zonder mensen | Een bureau met een telefoon waarop de app openstaat. |
| `plan-foto.jpg` | 1200 x 1600 | Foto van een uitgeprint, verzonnen plan: hetzelfde plan van Sam als in `app-plan.jpg` | Foto van een uitgeprint voorbeeldplan met signalen per kleur. |
| `app-plan.jpg` | 804 x 1748 | De app met hetzelfde verzonnen plan | Hetzelfde voorbeeldplan in de app: signalen onder Rood, Oranje en Groen. |
| `stap-1.jpg` | 804 x 1748 | Het plan invullen | Het invulscherm van de app met de kleuren van het plan. |
| `stap-2.jpg` | 804 x 1748 | Signalen aantikken | Het scherm "Wat merk je?" met één aangetikt signaal. |
| `stap-3.jpg` | 804 x 1748 | Het resultaat | Het scherm "Je zit in Oranje" met wat er is afgesproken. |

Een schermafbeelding van een iPhone omzetten op de Mac:

    sips -s format jpeg -s formatOptions 85 -z 1748 804 scherm.png --out assets/photos/app-plan.jpg

Controleer elke foto voordat hij online gaat:

- Alleen verzonnen plannen, nooit een plan van een echte cliënt en geen sjabloon van een zorgorganisatie.
- Geen namen, gezichten, logo's, badges, briefhoofden, andere schermen of herkenbare ruimtes.
- Verwijder de verborgen gegevens uit het bestand (plaats, toestel, maker). `sips` doet dat niet.
