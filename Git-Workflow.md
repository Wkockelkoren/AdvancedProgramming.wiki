In deze wiki word de workflow uitgelegd die gehanteerd word bij de development van de DRV Website

***

# Overzicht
## `Master`
De laatste stabiele versie van de applicatie. Dit is een snapshot van werkende code. Dit is je uitgangspunt van een nieuwe feature, zodat je zeker weet dat je nieuwe feature gebaseerd is op een werkende versie.
## `Staging`
Onze test omgeving, de beta-versie van master. Nadat je de development fase hebt afgerond, kan je een pull-request doen naar staging. Dit zodat de feature getest kan worden op de test-omgeving.
## `Feature development`
Hierin worden de features ontwikkeld. Bijvoorbeeld members, crews of events. De branches zijn altijd via de volgende conventie genoemd: `ft_[feature_name]`.

***

# Master -- Staging
Ontwikkeling vind plaats in een feature/development-branch. Zodra een feature is **afgerond** komt er een pull request naar **staging**. In staging worden de tests gedaan zoals beschreven staan in cyclus-beschrijvingen + standaard testen.

**Kleine bugs** kunnen gefixt worden in staging!
**Grote bugs/verbetering features** moeten gefixt worden in hun eigen branch!

Blijkt dat staging goed door de tests komt dan volgt er een pull-request naar master.

**Er mogen dus geen pull requests gedaan worden naar master vanuit een development branch!**

***

# Workflow
Als je een nieuwe feature wilt gaan bouwen word de volgende workflow aangeraden:

1. Pull master, dit is de laatste stabiele versie en zou het dus sowieso moeten doen
2. Creeer een nieuwe branch. Naam conventie is alsvolgt: `git checkout -b ft_[name_of_feature]`
3. Push een lege setup van de nieuwe feature naar github: `git push origin ft_[name_of_feature]`, hierdoor heb je een goed startpunt waarop je altijd kan terugvallen.
4. Develop je nieuwe feature:
4.1. Doe je development en vergeet niet regelmatig te committen en te pushen
4.2. Mocht er in de tussentijd een nieuwe master uitkomen zorg er voor dat deze in in je branch terechtkomt via `git rebase master`. Hiermee zorg je ervoor dat branche weer op de laatste versie van master zit (zie deze [uitleg](https://git-scm.com/docs/git-rebase))
6. Alles klaar om te testen? Pull request naar staging

## Problemen
Doe je een merge request naar stage en krijg je merge conflicts dan zal dit waarschijnlijk gaan om gedeelde bestanden. Los deze problemen op in de staging branche! Anders komen er natuurlijk problemen met de verschillende features die getest moeten worden.
**Zit het probleem niet in een van gedeelde file los dan het probleem op in je feature branche.**

Werk je met twee personen aan feature en ontstaan hierdoor merge-conflicts, want je was vergeten te pullen of iets anders, dan moeten deze natuurlijk in de eigen branche opgelost worden.

Als het goed is zullen er nooit merge-conflicts ontstaan van de pull request van staging naar development. Mocht dit toch gebeuren dan heb je verloren.

***

Bij andere problemen is het natuurlijk altijd van belang om even te overleggen.