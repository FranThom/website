---
layout: default
title: Ontwerper
nav_order: 1
has_children: true
has_toc: false
permalink: /designer/
translated_from: 40ab619838ce4a2134530470e2a0bbf49e81d8eb
---

# Ontwerper
{: .no_toc }

Bewerk formulieren, playbooks, inventarissen en workflows in de browser
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor formulierauteurs: de secties van de ontwerper, en wat elk van hun tabbladen toont.

De ontwerper vereist de [roloptie](../repositories/roles.html#role-options) `showDesigner`. Hij bewerkt één item tegelijk, een formulier, een playbook of een workflowbestand, met zijn secties in het linkermenu. Elk soort bestand vereist ook een eigen optie, die allemaal standaard aanstaan: `allowPlaybookDesign` voor de **Playbooks**, `allowWorkflowDesign` voor de **Workflows**, `allowInventoryDesign` voor de **Inventarissen** en `allowVarsFileDesign` voor de **Variabelenbestanden**. Zonder die optie is de sectie alleen-lezen en weigert de server de bestanden op te slaan, aan te maken, te verwijderen of te pushen; formulieren en workflows kunnen ze nog wel kiezen. De **Formulieren**, **Categorieën** en **Constanten** vereisen op dezelfde manier `allowFormDesign`: zonder die optie zijn ze alleen-lezen, en weigert de server ze op te slaan, te pullen of te pushen. Er bewerkt maar één persoon tegelijk: zie [De vergrendeling van de ontwerper](lock.html). Een rol kan ook de formulieren, playbooks en workflows van andere teams verbergen: zie [Beperkte ontwerpers](#limited-designers).

---

## De secties

Elke sectie bewerkt één soort bestand, lokaal bewaard of in een [repository](../repositories/):

| Sectie | Wat ze bewerkt |
|---|---|
| **Formulieren** | De formulierbestanden |
| **Categorieën** | De categorieën, in één bestand of verspreid over meerdere (zie [Rollen, categorieën en constanten](../repositories/config-as-code.html#roles-categories-and-constants)) |
| **Constanten** | De constanten, in één bestand of verspreid over meerdere, zoals de categorieën |
| **Variabelenbestanden** | De variabelenbestanden die formulieren laden |
| **Playbooks** | De playbooks die formulieren en workflows uitvoeren: die van de eerste playbookrepository, daarna elke andere in een map met haar naam |
| **Inventarissen** | De inventarissen: `inventory.yaml`, `group_vars` en `host_vars` |
| **Workflows** | De [workflow](../workflows/)bestanden |
| **Uitvoeringsomgevingen** | De [uitvoeringsomgevingen](../rte/designer.html#build-it-in-the-designer) die een builder bouwt, vanaf 7.9.0 |

Elke sectie toont haar bestanden in een bestandsverkenner naast haar editor en opent het eerste; een sectie die nog geen bestanden heeft, zegt dat.

---

## De bestandsverkenners

Vanaf 7.9.0 werkt de bestandsverkenner van elke sectie op dezelfde manier, met dezelfde knoppen in zijn kop.

| Knop | Wat hij doet |
|---|---|
| **>** | Klapt de verkenner weg om de editor ruimte te geven; dezelfde knop brengt hem terug |
| **Alles inklappen** | Klapt elke map in, en klapt ze weer allemaal uit zodra ze allemaal ingeklapt zijn |
| **Zoeken** | Het vergrootglas opent een vak dat de bestanden op naam filtert |
| **Nieuwe map**, **Nieuw bestand** | Een map of een bestand op het pad dat je typt. In Formulieren, Categorieën, Constanten, Playbooks, Variabelenbestanden en Workflows |

Het bestand waarop je klikt, opent in de editor, en een bestand wordt verwijderd met de rode **×** op zijn rij, na een vraag met zijn naam. Een map blijft bestaan zodra er een bestand in is opgeslagen. Inventarissen toont elke inventaris met zijn bestanden in `group_vars` en `host_vars`, en Uitvoeringsomgevingen elke definitie, met **Nieuwe uitvoeringsomgeving** in de kop.

Het zoekvak op de titelregel vindt een tekst in de YAML die open is: het markeert elke plek waar die voorkomt. Het werkt op het tabblad **YAML**, zodra de vergrendeling van de ontwerper van jou is.

---

## De tabbladen

Elke sectie heeft dezelfde drie tabbladen, allemaal op dezelfde YAML: een wijziging in het ene is te zien in de andere, en **Opslaan** slaat haar op.

- **YAML** is het bestand zoals het geschreven is.
- **Visueel** bewerkt het met velden. Alleen de sleutels die een wijziging raakt, veranderen, dus commentaar en de rest blijven zoals ze geschreven zijn.
- **Voorbeeld** toont wat het doet, en bewerkt niets.

Wat de tabbladen Visueel en Voorbeeld tonen, per sectie:

| Sectie | Visueel | Voorbeeld |
|---|---|---|
| **Formulieren** | De instellingen en de velden van het formulier, met lijsten van de playbooks (en hun repository), inventarissen en workflows van de ontwerper | Het formulier zoals het nu is, niet-opgeslagen wijzigingen inbegrepen; verzenden voert niets uit |
| **Categorieën** | De categorieën als tabel, bewerkbaar | Het menu van de pagina Formulieren, daaruit opgebouwd |
| **Constanten** | De constanten als overzicht, bewerkbaar (een sleutel verplaats je met de pijltjestoetsen) | Elke constante met haar verwijzing, `$(NAME)`, om te kopiëren, en de formulieren die haar gebruiken |
| **Variabelenbestanden** | De variabelen, bewerkbaar | Elke variabele met haar verwijzing in een playbook, {% raw %}`{{ name }}`{% endraw %}, om te kopiëren, en de formulieren die het bestand laden |
| **Playbooks** | De plays: van elke play de naam, hosts, **Become**, **Facts verzamelen** en rollen, en de taken, elk met module en argumenten | Het overzicht van het playbook: de plays, met hun hosts, rollen en taken, en de playbooks die het importeert |
| **Inventarissen** | De groepen, hun subgroepen, hun hosts, en de variabelen die elk instelt | De inventaris als boom, met zijn `group_vars` en `host_vars` |
| **Workflows** | De graaf van de workflow, om [hem te bewerken](../workflows/designer.html) | Een [proefrun](../workflows/designer.html#trying-it-out): klik op een knooppunt om het te laten mislukken |

Kan de YAML niet worden gelezen, dan zeggen de tabbladen Visueel en Voorbeeld waarom, met **Tonen in YAML** om de YAML op de regel te openen.

---

## De werkbalk

Vanaf 7.9.0 heeft elke sectie dezelfde werkbalk: dezelfde actie heeft in elke sectie hetzelfde pictogram, op dezelfde plaats.

Een knop die een sectie heeft, wordt altijd getoond, en grijs zolang hij niets kan doen, zoals **Push** voordat er iets te pushen is.

| Knop | Wat hij doet |
|---|---|
| **Nieuw bestand** | Eerst op elke werkbalk: een nieuw formulierbestand, een nieuw bestand met categorieën of constanten, een playbook, een variabelenbestand. In Inventarissen is het **Nieuwe inventaris**, in Workflows **Nieuwe workflow**, in Uitvoeringsomgevingen **Nieuwe uitvoeringsomgeving** |
| **Importeren** | Haalt inhoud binnen uit een bestand van je computer, zie [Importeren](#import) |
| **Valideren** | Controleert wat open is. In Formulieren, Categorieën en Constanten de hele configuratie, zoals voorheen; in elk YAML-bestand (playbooks, variabelenbestanden, inventarissen, workflows, uitvoeringsomgevingen) zijn YAML: `The YAML is valid.`, of waarom niet |
| **Opslaan** | Schrijft de wijzigingen weg; **Opslaan (lokaal)** in een sectie met een repository |
| **Push** | Commit en pusht de repository, oranje zolang opgeslagen wijzigingen erop wachten. Inhoud die nog in geen repository staat, vraagt waar ze heen moet, zie [Lokale inhoud pushen](../repositories/designer.html#pushing-local-content) |
| **Herstellen** | Zet een eerdere versie terug, zie [Eerdere versie terugzetten](#restore-an-earlier-version) |
| **Toevoegen** | Op het tabblad Visueel: een veld, een categorie, een constante, of een variabele van het geopende variabelenbestand |
| **Opnieuw laden** | Eén in elke sectie. Formulieren, Categorieën en Constanten pullen eerst hun repositories als die er zijn (**Laden (repository)**), anders worden ze opnieuw gelezen; de andere secties lezen hun bestanden opnieuw |
| **Terugzetten** | Terug naar het bestand zoals het het laatst is opgeslagen |

Het tabblad YAML voegt in elke sectie de knoppen van de teksteditor toe, ook in Uitvoeringsomgevingen: ongedaan maken, opnieuw, knippen, kopiëren, plakken, opmaken, zoeken en vervangen, de wijzigingen sinds de laatste opslag, en **YAML downloaden**.

---

## Importeren

Vanaf 7.9.0 heeft elke sectie een **Importeren**, grijs zolang de sectie niet kan schrijven.

| Sectie | Wat ze importeert |
|---|---|
| **Formulieren** | De formulieren van een YAML-bestand, aangevinkt in een lijst, in het gekozen formulierenbestand; een naam die al bezet is, wordt onder een nieuwe geïmporteerd |
| **Categorieën**, **Constanten**, **Uitvoeringsomgevingen** | De items van een YAML-bestand, aangevinkt in een lijst. De categorieën en constanten gaan in het geopende bestand, een uitvoeringsomgeving wordt als nieuwe opgeslagen; een naam die er al is, krijgt de markering **bestaat al** en wordt overgeslagen |
| **Playbooks**, **Variabelenbestanden**, **Workflows** | Eén bestand van je computer als nieuw bestand, op het pad dat je opgeeft, gecontroleerd terwijl je typt. Een variabelenbestand of een workflowbestand moet YAML zijn |
| **Inventarissen** | Een YAML- of INI-bestand als nieuwe [lokale inventaris](#local-inventories): zijn `inventory.yaml` of `inventory.ini`, onder de naam die je opgeeft, gecontroleerd zoals **Nieuwe inventaris** het controleert |

---

## Eerdere versie terugzetten

Vanaf 7.9.0 kan elke sectie in één dialoogvenster een eerdere versie terugzetten van wat open is.

| Sectie | De getoonde versies |
|---|---|
| **Playbooks**, **Variabelenbestanden**, **Inventarissen**, **Workflows** | Een bestand in een repository: zijn git-geschiedenis, de laatste 30 commits, met hernoemingen gevolgd. Een lokaal bestand: een snapshot van elke opslag, de tekst die de opslag verving, de laatste 10 per bestand |
| **Uitvoeringsomgevingen** | De git-geschiedenis van het bestand met de definitie, elke versie met het item van die definitie |
| **Formulieren**, **Categorieën**, **Constanten** | De configuratiebackups, zoals voorheen (alleen zonder formulierenrepository, of met de configuratie in de database) |

**Eerdere versie terugzetten** toont de versies, nieuwste eerst. Een gekozen versie toont hoe ze verschilt van de open tekst, onder **Wat Terugzetten wijzigt**; **Terugzetten** zet haar in de editor, niet opgeslagen, dus **Opslaan** bewaart haar en **Terugzetten** (naar de opgeslagen staat) laat haar vallen. Een versie van het bestand van een uitvoeringsomgeving zonder haar item toont het hele bestand, en kan niet worden teruggezet. De lokale snapshots staan in een verborgen map van [`FORMS_BACKUP_PATH`](../customization/paths.html#env_FORMS_BACKUP_PATH).

---

## Lokale inventarissen

Vanaf 7.9.0 maakt **Nieuwe inventaris** de inventaris eerst in de map met lokale inventarissen, zodat er geen repository nodig is om er een te beginnen.

Het vraagt eerst de naam van de inventaris, gecontroleerd terwijl je typt: letters, cijfers, punten, streepjes en underscores, en nog geen inventaris met die naam. De inventaris is dan een map van [`INVENTORY_PATH`](../customization/paths.html#env_INVENTORY_PATH) met haar `inventory.yaml` en `group_vars/all.yaml`, en een formulier noemt haar met `inventory:` zoals elke andere.

Zijn **Push**, oranje zodra ze is opgeslagen, bewaart haar in git: elke inventarissenrepository is één inventaris, dus ze gaat altijd in een nieuwe repository. Het dialoogvenster **Nieuw** van de repositories opent, met de naam van de inventaris en het gebruik **Inventarissen** aangevinkt; zodra de repository is gekloond, verhuist de inventaris erheen en wordt gepusht. Dit vraagt `allowInventoryDesign` en toegang tot **Instellingen > Repositories**.

---

## Beperkte ontwerpers

Vanaf 7.5.0 beperken drie rolopties welke formulieren, playbooks en workflows de ontwerper toont, zodat elk team zijn eigen ontwerpt. Alle drie staan standaard aan en altijd aan voor admins:

| Optie | Uitgeschakeld toont de ontwerper alleen |
|---|---|
| `designAllForms` (**Alle formulieren bewerken**) | De formulieren waarvan de `roles` een van de rollen van de gebruiker bevatten, en de subformulieren die geen verborgen formulier gebruikt |
| `designAllPlaybooks` (**Alle playbooks bewerken**) | De playbooks die de formulieren van de gebruiker uitvoeren, en die nog geen formulier gebruikt |
| `designAllWorkflows` (**Alle workflows bewerken**) | De workflowbestanden die de formulieren van de gebruiker uitvoeren, geneste inbegrepen, en die nog geen formulier gebruikt |

Een formulier voert een playbook uit via zijn `playbook`, zijn ansible-stappen en de workflows die het uitvoert, geteld met de repository die het noemt (`playbookRepository`, sinds 7.8.0, waarbij `__self__` die is waarin het formulier staat): `playbooks/site.yml` van de ene repository is niet `site.yml` van een andere. Zie [Een repository in de eigen indeling van Ansible](../repositories/ansible-layout.html). Wat een beperkte ontwerper niet kan:

- **Een verborgen bestand zien.** Het wordt nooit getoond of genoemd: wie er een opent, krijgt het antwoord van een ontbrekend bestand, en een nieuw bestand met zijn naam dat van een bestand dat er al is.
- **Ernaar verwijzen.** Een formulier dat een verborgen formulier als subformulier noemt, toont er niets van, en een formulier of workflowbestand dat een verborgen playbook of workflow noemt, wordt geweigerd.
- **Een gedeeld subformulier wijzigen.** Een subformulier dat ook een verborgen formulier gebruikt, is alleen-lezen, en een opgeslagen formulier moet een van de rollen van de gebruiker houden.
- **De verborgen formulieren van een bestand aanraken.** Een bestand met meerdere formulieren houdt de verborgen formulieren bij het opslaan zoals ze zijn, en het terugzetten van een back-up van de formulieren wordt geweigerd.
- **Code toevoegen die de server uitvoert.** Een opgeslagen formulier mag er geen expressie of query bij krijgen die de server uitvoert, en de voorvertoning van een nog niet opgeslagen formulier voert geen eigen expressie uit.
- **Bestandsnamen lezen in de uitvoer van git.** De uitvoer van een pull of een push laat de regels weg die bestanden noemen.

`allowFormDesign`, `allowPlaybookDesign` en `allowWorkflowDesign` bepalen nog steeds of de getoonde bestanden gewijzigd kunnen worden. Inventarissen, variabelenbestanden, categorieën en constanten blijven zichtbaar voor elke ontwerper. Een gebruiker met maar een deel van de instellingen ziet op de tabbladen **Formulieren** van de instellingenpagina's en op het tabblad **Gebruikt door** van een referentie alleen zijn eigen formulieren en workflowbestanden.
