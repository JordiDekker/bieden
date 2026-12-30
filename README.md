# Bieden ♠️♥️♣️♦️

Scorebord, uitleg en spelregels voor het kaartspel Bieden, in één webpagina.

**[Open de site](https://jordidekker.github.io/bieden/)**

![De pagina Bieden met de menukaarten Spelen, Stand, Regels en Punten](docs/screenshot.png)

## Wat kun je ermee?

| Kaart | Inhoud |
| --- | --- |
| ♠️ **Spelen** | Vul per ronde het bod, de troef, de maat en de roem in en kies of het bod gehaald is. De pagina rekent de punten uit. |
| ♥️ **Stand** | De ranglijst, alle gespeelde rondes en de statistieken. Opent vanzelf na het opslaan van een ronde. |
| ♣️ **Regels** | Een ronde in zes stappen, en daarna alle regels van maat vragen tot pandoer. |
| ♦️ **Punten** | De rangorde, de puntwaarden, de roem en uitgewerkte voorbeelden. |

Het scorebord heeft ook:

- een ranglijst en een overzicht van alle gespeelde rondes
- rondes achteraf bewerken of verwijderen
- spelers van plek laten wisselen, met behoud van ieders punten
- statistieken per speler: winstpercentage als bieder, maat en tegenstander, hoe vaak iemand biedt, het gemiddelde bod en de langste winstreeks
- hoe vaak elk duo samen speelde en won

## Het spel in het kort

Bieden speel je met vier spelers en 32 kaarten, van 7 t/m aas. De hoogste bieder kiest de troef en vraagt een kaart. Wie die kaart heeft, is de maat: de teamgenoot van de bieder in die ronde. Samen proberen ze het bod te halen met kaartpunten en roem.

| Bod | Punten per speler |
| --- | ---: |
| Zitten voor 90 | 2 |
| 100 t/m 140 | 2 |
| 150 t/m 190 | 3 |
| 200 t/m 240 | 4 |
| 250 | 5 |
| Pandoer | 15 |
| Pandoer op tafel | 18 |

De winnaars krijgen deze punten, de verliezers raken er evenveel kwijt. Bij pandoer speelt de bieder alleen en gelden de punten voor de bieder. Elke tegenstander krijgt of verliest dan een derde: 5 of 6.

## Lokaal gebruiken

Er is niets te installeren of te bouwen. Download de code en open `index.html` in je browser:

```bash
git clone https://github.com/JordiDekker/bieden.git
cd bieden
open index.html   # macOS; dubbelklik op Windows of Linux
```

## Techniek

- Eén bestand: `index.html` bevat alle HTML, CSS, JavaScript en afbeeldingen van de pagina.
- Geen frameworks, externe lettertypen of andere bestanden van buitenaf.
- Werkt op telefoon, tablet en computer.

> [!NOTE]
> Namen en scores worden alleen in je eigen browser bewaard (`localStorage`). Ze worden nergens naartoe gestuurd en zijn niet zichtbaar op andere apparaten. Wis je de browsergegevens, dan is de stand weg.

## Licentie

[MIT](LICENSE)
