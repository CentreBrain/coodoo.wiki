Het **Repo-overzicht** laat in één scherm al je repositories op GitHub zien, met voor elk een gezondheidsscore. Je ziet meteen welke aandacht nodig hebben. Je opent het met het hartje in de linkerbalk, of zonder geopend project met **Repo-overzicht** op het welkomstscherm.

Coodoo laat alle repositories zien waar je GitHub-token bij kan. Gearchiveerde repositories staan er niet bij.

## De score

Elke repository begint met **100** punten. Er gaat af voor wat hem kwetsbaar maakt:

| Wat | Aftrek |
|---|---|
| Kritieke beveiligingsmelding | 25 per melding, hoogstens 60 |
| Ernstige beveiligingsmelding | 10 per melding, hoogstens 40 |
| Middelmatige melding | 3 per melding, hoogstens 15 |
| Lichte melding | 1 per melding, hoogstens 5 |
| Hoofdbranch niet beschermd | 10 |

| Score | Betekent |
|---|---|
| **90 of meer** | Gezond |
| **70 tot 90** | Aandacht |
| **Onder de 70** | Risico |

Onder elke repository staat waarom de score is wat hij is.

## Dependabot uit is een fout

Staan de **Dependabot-meldingen** uit, dan hoor je niets over bekende lekken in de packages die je project gebruikt. Coodoo markeert die repository daarom rood met **Dependabot uit**, en de score is dan hoogstens 40.

Klik op **Dependabot aanzetten** bij de repository, of bovenaan op **Dependabot aanzetten bij alle …** om het overal in één keer aan te zetten. Coodoo leest de repository daarna meteen opnieuw.

Daarvoor heeft je token de permissie **Administration (lezen en schrijven)** nodig; een nieuw token van Coodoo heeft die al. Dependabot weer uitzetten doet Coodoo nooit; dat kan alleen op GitHub zelf.

## Verder

- **Meldingen** opent de beveiligingsmeldingen van die repository op GitHub.
- **Openen** opent de repository als project in Coodoo, als je hem al hebt toegevoegd.
- **Zoek een repository** en **Alleen met problemen** maken een lange lijst korter.
- **Opnieuw controleren** leest alles opnieuw bij GitHub. Anders gebruikt Coodoo vijf minuten lang wat het al wist.
