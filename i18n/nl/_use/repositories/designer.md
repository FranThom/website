---
layout: default
title: Ontwerper en push
parent: Git-repositories
nav_order: 4
translated_from: 13e22a4a1089dcf2c81788749b175343b8c4b932
---

# Ontwerper en push
{: .no_toc }

Formulieren bewerken in de ontwerper en ze naar de repository pushen
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Bewerken en pushen vanuit de ontwerper

Met een repository die voor formulieren wordt gebruikt, bewerkt de ontwerper de bestanden in haar working tree en pusht hij ze terug naar de remote.

| Knop | Wat ze doet |
|---|---|
| **Opslaan (lokaal)** | Schrijft de formulieren, de categorieën en de constanten naar de working trees, zonder te committen |
| **Opslaan (repository)** | Commit en pusht de opgeslagen wijzigingen; beschikbaar zodra er wijzigingen zijn die nog niet zijn gepusht |
| **Laden (repository)** | Pullt de formulierenrepositories en laadt de ontwerper opnieuw, na een bevestiging als er niet-opgeslagen wijzigingen zijn |

Formulieren blijven in hun repository; nieuwe wachten, al bruikbaar, in [`FORMS_STAGING_PATH`](../customization/paths.html#env_FORMS_STAGING_PATH) tot je pusht. Een formulier dat in een submap is opgeslagen, houdt zijn relatieve pad: `team/deploy.yaml` wordt gepusht naar `team/deploy.yaml` onder de formulierenmap van de repository. Een nieuw formulier waarvan het pad daar al bestaat, wordt niet overschreven; het blijft in staging, dus geef het een andere naam. Met meerdere formulierenrepositories vragen **Opslaan (repository)** en **Laden (repository)** welke, met als standaard die met het gecombineerde configuratiebestand van vroeger, anders de eerste; vanaf 7.9.0 vraagt de push het in het dialoogvenster van [Lokale inhoud pushen](#pushing-local-content), met **Alles pushen** naast **Push**.

Een push zet alle wijzigingen klaar, commit ze als `AnsibleForms` met het bericht `Forms sync by <user>`, en doet daarna een fetch, een rebase op de remote en een push, met tot vijf nieuwe pogingen. Een rebaseconflict wordt afgebroken en de bestanden met een conflict worden opgesomd; los ze op in de remote, of gebruik **Resetten** op de pagina Repositories. **Push** op de pagina Repositories doet hetzelfde.

Wordt één enkele formulierenrepository leeg gekloond, dan kopieert AnsibleForms de basisconfiguratie en de formulieren naar haar working tree, zodat een push (**Opslaan (repository)**, of **Push** op de pagina Repositories) ze publiceert. Meer over de ontwerper staat in [Ontwerper en git](../gui/designer-and-git.html).

---

## Lokale inhoud pushen

Vanaf 7.9.0 heeft inhoud die in nog geen repository staat ook een **Push**, die vraagt waar ze heen moet, in hetzelfde dialoogvenster in elke sectie.

Lokale inhoud is een formulier in lokale modus (geen formulierenrepository), de categorieën of de constanten die geen repository bevat, een playbook, variabelenbestand of workflowbestand van de lokale mappen, en een [lokale inventaris](../designer/#local-inventories). Eenmaal opgeslagen wordt haar **Push**, met de titel **Naar een repository pushen**, oranje. Het opent één dialoogvenster: de repositories van de sectie in een dropdownmenu, en **Nieuwe repository** op een eigen regel eronder, dat het dialoogvenster **Nieuw** van de repositories opent met het gebruik van de sectie aangevinkt en de nieuwe kiest zodra ze is gekloond. **Pushen** verplaatst de inhoud dan naar de gekozen repository en pusht haar:

| Sectie | Wat Push doet |
|---|---|
| **Formulieren** | Een nieuwe formulierenrepository neemt de lokale formulieren over bij haar eerste kloon; de formulierenrepository wordt daarna gecommit en gepusht |
| **Categorieën**, **Constanten** | Hun lokale bestanden verhuizen naar de repository, in dezelfde bestanden, en daarna wordt gepusht |
| **Playbooks**, **Variabelenbestanden** | Elk lokaal bestand verhuist naar hetzelfde pad in de repository, en daarna wordt gepusht |
| **Workflows** | Het geopende bestand verhuist naar hetzelfde pad in de repository, en daarna wordt gepusht |
| **Inventarissen** | Alleen een nieuwe repository: elke inventarissenrepository is één inventaris. Ze is naar de inventaris genoemd, die erheen verhuist zodra ze is gekloond, en wordt meteen gepusht |

Een bestand houdt zijn pad in de repository. Heeft de repository al een bestand op een pad dat wordt verplaatst, dan wordt de verplaatsing geweigerd en verhuist er niets.

**Nieuwe repository** vraagt toegang tot **Instellingen > Repositories**; zonder die toegang biedt het dropdownmenu de bestaande repositories, en als er geen zijn, zegt het dialoogvenster `No repository yet: an admin adds one in Settings > Repositories.` Inhoud die al in een repository staat, houdt haar **Push** met één klik, die niets vraagt.
