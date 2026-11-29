# my-food — Visie

## Doel

Een gezinswebsite die het boodschappen doen volledig automatiseert. Elke twee weken
wordt een menu opgesteld op basis van de Google Agenda en het seizoen, wordt gekeken
wat er al in huis is, en wordt de bestelling klaargezet. Wij hoeven enkel nog bij te sturen.

## Einddoel

1. **Gerechten beheren** — recepten opslaan met ingrediënten, stappen en seizoen.
2. **Geschiedenis** — bijhouden wat we wanneer gegeten hebben.
3. **Google Agenda-integratie** — afspraken, etentjes en drukke dagen meenemen in de menuplanning.
4. **Menuplanning** — de geplande maaltijden voor de komende week en de komende twee weken zichtbaar in de site.
5. **Voorraad via kasbonnen** — kasbonnen inlezen zodat de AI weet wat er in huis is, en patronen herkennen.
6. **AI-agent** — per twee weken:
   - een menu voorstellen (rekening houdend met agenda, seizoen, geschiedenis en voorraad);
   - voorspellen wat we de volgende keer nodig hebben;
   - de bestelling klaarzetten in Collect&Go.
7. **Menselijke finetuning** — wij keuren het menu en de bestelling goed of passen ze aan. De AI doet het zware werk.

## Principes

- **Stapsgewijs bouwen.** Elke fase moet op zichzelf bruikbaar zijn voordat de volgende start.
- **Mens blijft in de lus.** Er wordt niets besteld zonder goedkeuring, totdat we dat zelf willen automatiseren.
- **Eenvoudig voor de gebruikers.** De interface moet ook bruikbaar zijn voor iemand die niet technisch is.
- **Gegevens bij ons.** Recepten, geschiedenis en kasbon-data blijven onder controle van het gezin.

## Fasering

| Fase | Scope | Status |
|------|-------|--------|
| 1 | Gerechten beheren (CRUD: naam, ingrediënten, stappen, seizoen) | Gepland |
| 2 | Geschiedenis: wat hebben we wanneer gegeten | Gepland |
| 3 | Google Agenda-integratie | Gepland |
| 4 | Weekmenu en tweewekelijks menu in de site | Gepland |
| 5 | Kasbon-import en voorraadinzicht | Gepland |
| 6 | AI-agent voor menu-voorstel en boodschappenlijst | Gepland |
| 7 | Automatisch klaarzetten van de bestelling in Collect&Go | Gepland |

## Open vragen

- Welke technische stack (frontend/backend, hosting, database)?
- Hoe gebeurt de koppeling met Collect&Go (API, scraping of handmatig)?
- Welke formaten komen de kasbonnen in (foto, PDF, e-mail, app-export)?
- Hoe wordt het seizoen bepaald (vaste maanden of per gerecht)?
