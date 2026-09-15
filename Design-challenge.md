# Africanair.org
Opdrachtgever: KNMI 

## Over het project

**Africanair.org** maakt luchtkwaliteitsmetingen in Afrikaanse steden toegankelijk. De huidige website biedt een ingang naar metingen in **Accra** en **Kumasi**. Het project richt zich op het begrijpelijk, betrouwbaar en bruikbaar presenteren van meetdata over luchtkwaliteit.

Luchtkwaliteit is een onderwerp met directe maatschappelijke betekenis. Bezoekers moeten daarom niet alleen data kunnen bekijken, maar ook kunnen begrijpen wat die data betekent, hoe actueel deze is en welke onzekerheden of beperkingen eraan verbonden zijn.

## Achtergrond en aanleiding
Er is een werkende basis voor africanair.org. In de repository is een bestaande SvelteKit aplicatie met Directus API endpoints voor meetlocaties en metingen. De publieke data kan onder meer worden gefilterd op actieve meetpunten, locatie, startperiode en meetperiode. De applicatie bevat al afhankelijkheden voor visualisatie en kaartweergave, waaronder D3 en Leaflet.


## Design challenge

**Ontwerp en ontwikkel een tweede release van africanair.org die luchtkwaliteitsmetingen voor Accra en Kumasi toegankelijk, begrijpelijk en betrouwbaar presenteert.**


## Feature wishlist

| Functionaliteit | Gebruikerswaarde | Passend bij Workflow, Tooling & Frameworks |
| --- | --- | --- |
| Stadsoverzicht en stadselectie | Bezoekers kunnen een stad kiezen en direct zien welke data beschikbaar is. | Dynamische routes, data fetching, loading/error/empty states, responsive navigatie. |
| Dashboard per stad | Een bezoeker ziet de recente luchtkwaliteit, meetlocaties en een korte duiding in één overzicht. | Frameworkcomponenten, server/client rendering-keuze, toegankelijke datavisualisatie. |
| Tijdreeks en periodefilter | Bezoekers vergelijken metingen over een zelfgekozen periode en herkennen ontwikkeling of datagaten. | Queryparameters, API-filters, URL-state, forms, progressive enhancement. |
| Kaart met meetlocaties | Bezoekers begrijpen waar meetpunten staan en kunnen vanuit kaart én lijst een meetpunt kiezen. | Leaflet of alternatief, toegankelijke kaartalternatieven, lazy loading, performance. |
| Meetpuntdetail | Per meetpunt: locatie, status, startdatum, recente metingen, datadekking en context. | Dynamische detailpagina’s, datacontract, semantische contentstructuur en SEO. |
| Uitleg bij waarden en meetmethode | Niet-experts begrijpen welke stof of waarde wordt getoond, welke eenheid geldt en wat de beperkingen zijn. | Contentmodellering in een headless CMS, herbruikbare uitlegcomponenten, content design. |
| Vergelijken van steden of meetpunten | Bezoekers kunnen een afgebakende vergelijking maken zonder verschillen te oversimplificeren. | Gedeelde state, vergelijkingstabellen/-grafieken, toegankelijke interactie en performancebudget. |
| Download en deelbare weergave | Onderzoekers en partners kunnen een afgebakende dataset of een link naar een gefilterde weergave gebruiken. | API-ontwerp, exportformaten, validatie, URL-state, rate limiting en foutafhandeling. |
| Datakwaliteit en actualiteit | Bezoekers kunnen zien wanneer data voor het laatst is bijgewerkt, hoeveel metingen ontbreken en wat de dekking is. | Datatransformaties, metadata, scheduled jobs of build hooks, transparante states. |
| Beheeromgeving met steden als scope | Beheerders beheren alleen data binnen hun eigen stad of rol. | Authenticatie en autorisatie, city-scoped users, beveiliging, auditbare workflow. |
| Componentbibliotheek en documentatie | Volgende teams gebruiken consistente, geteste UI-componenten en datapatronen. | Design tokens, atomic/component architecture, Storybook of alternatief, documentatie en tests. |

## Resources

### Project

- [Live website — africanair.org](https://africanair.org/)
- [Projectrepository — fdnd-agency/africanair.org](https://github.com/fdnd-agency/africanair.org)
- [Open issues en backlog](https://github.com/fdnd-agency/africanair.org/issues)

### Directus API endpoints

