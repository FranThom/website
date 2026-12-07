---
layout: default
title: Een repository toevoegen
parent: Git-repositories
nav_order: 1
translated_from: 070d50f4a7e0323d81006ce2a51dbba7b6118d14
---

# Een repository toevoegen
{: .no_toc }

De pagina Repositories, elk veld van een repository, en er een declareren in de config seed
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## De pagina Repositories

Repositories worden beheerd onder **Instellingen > Verbindingen > Repositories**, waarvoor de [roloptie](../repositories/roles.html#role-options) `showSettings` of, vanaf 7.3.0, `showConnectionsSettings` nodig is. Sommige wijzigingen zijn alleen voor een admin, zie [hieronder](#who-may-change-a-repository).

![Repositories](../assets/screenshots/git.jpg)

De lijst toont **Ingeschakeld** (vanaf 7.9.0), **Naam**, **Branch**, **Head** (de korte hash van de uitgecheckte commit), **Beschrijving**, **Pull** en **Push**. Het tabblad **Details** van een repository toont dezelfde badges Pull en Push boven de head:

| Kolom | Wat ze zegt |
|---|---|
| **Pull** | De laatste clone, pull of reset: **Bezig** terwijl git werkt, daarna **Geslaagd** of **Mislukt**; een streepje vóór de eerste |
| **Push** | **Mislukt** wanneer de laatste push mislukte; **Openstaande wijzigingen** wanneer wijzigingen die hier, door de ontwerper, zijn opgeslagen nog niet naar de remote zijn gepusht; **Geslaagd** wanneer er niets wacht; een streepje vóór de eerste push |

**Geslaagd** in de kolom Push betekent alleen dat er niets wacht om te worden gepusht: de remote kan nog nieuwere commits hebben die een pull binnenhaalt. Het menu van elke rij bevat deze acties:

| Actie | Wat ze doet |
|---|---|
| **Bewerken** | De velden hieronder wijzigen |
| **Pull** | De repository klonen, of pullen als de working tree al bestaat |
| **Push** | De working tree committen en pushen; alleen bij repositories met een aangevinkt gebruikstype, en alleen beschikbaar zolang er wijzigingen zijn die nog niet zijn gepusht |
| **Resetten** | De working tree verwijderen en opnieuw klonen, waarbij lokale wijzigingen verloren gaan |
| **Referenties wijzigen** | Het tabblad **Referenties** van de repository openen, om de referentie te kiezen die git gebruikt |
| **Inschakelen** of **Uitschakelen** | Zet haar meteen aan of uit, wat van toepassing is (vanaf 7.9.0), zie [Een repository uitschakelen](#turning-a-repository-off) |
| **Uitvoer van laatste pull tonen** | De uitvoer van git bij de laatste clone, pull of reset tonen, met het wachtwoord gemaskeerd |
| **Uitvoer van laatste push tonen** | De uitvoer van git bij de laatste push tonen, met het wachtwoord gemaskeerd |
| **Verwijderen** | Het record en de working tree onder `REPO_PATH` verwijderen; alleen voor een admin |

**Alles pullen**, boven de lijst, pullt alle repositories tegelijk, de uitgeschakelde niet meegerekend. Vanaf 7.9.0 heeft elke rij een selectievakje: de aangevinkte rijen worden samen verwijderd, behalve een repository die objecten van de app bevat, waarvan het verwijderen vanuit haar rij zijn eigen vraag stelt.

Er draait maar één git-bewerking tegelijk op een repository. Een tweede wordt geweigerd met `Repository '<name>' not found or already running, try again later`.

---

## Een repository toevoegen

Klik op **Repository toevoegen**: een wizard vraagt de velden in vier stappen (**Repository**, **Referenties**, **Gebruik**, **Pull-schema**), en AnsibleForms start de clone op de achtergrond zodra je opslaat.

![Edit Repository](../assets/screenshots/git-edit.jpg)

| Veld | Verplicht | Betekenis |
|---|---|---|
| **Naam** | ja | De mapnaam onder `REPO_PATH`; letters, cijfers, streepje, underscore en punt |
| **Branch** | ja | De branch om te klonen, te pullen en te pushen, bijvoorbeeld `main`; verplicht vanaf 7.3.0. Alleen een repository uit de config seed mag hem weglaten, om de standaardbranch van de remote te klonen |
| **Map** | nee | Vanaf 7.10.0, bijvoorbeeld `prod`. Alles wordt vanaf deze map gelezen. Leeg: de hele repository. Zie [Eén map als root](#one-folder-as-the-root) |
| **Referentie** | nee | Een referentie uit [Verbindingen > Inloggegevens](../credentials.html) met het wachtwoord of token dat git gebruikt, de gebruiker optioneel; **Referentie toevoegen** maakt er een aan |
| **Uri** | ja | De remote, `https://...` of SSH (`git@git.example.com:team/forms.git`, `ssh://...`) |
| **Geplande pull inschakelen** | nee | De repository volgens een schema pullen |
| **Pull-schema** | nee | Wanneer er wordt gepulld, als cron-expressie; zichtbaar zodra de geplande pull is ingeschakeld |
| **Beschrijving** | ja | Een vrije beschrijving |
| **Gebruik** | nee | De gebruikstypen, wat de repository bevat: elk een selectievakje, onder zes kopjes, zie [Configuratie in git](config-as-code.html#the-usage-types) |
| **Pullen bij het starten van de app** | nee | De repository klonen, of pullen, telkens als AnsibleForms start |
| **Ingeschakeld** | nee | Vanaf 7.9.0, aan het eind van **Details** van haar pagina, standaard aan: zie [Een repository uitschakelen](#turning-a-repository-off) |

Een repository hernoemen verplaatst de working tree naar de nieuwe map en neemt het pull-schema mee. Een repository van vóór 7 die nog een eigen gebruiker heeft, meldt dat op het tabblad **Referenties**: kies een referentie om die te vervangen.

---

## Eén map als root

Vanaf 7.10.0 kan een repository een van haar mappen lezen alsof die de hele repository is: haar veld **Map** (`path` in de seed).

Zo delen meerdere instanties één configuratierepository en één branch, en leest elk haar eigen map. Bijvoorbeeld een dev- en een prod-instantie, elk met een eigen runner, eigen referenties, een eigen SSO-provider, een eigen label en eigen schema's:

```
dev/
  forms/…
  roles/admin.yaml …
  credentials/controller.yaml     # controller_credentials: the dev controller's URL
  sso/entraid.yaml                # controller_sso: the dev app registration
  labels/env.yaml                 # controller_labels: DEV
  schedules/                      # empty: dev runs no schedules
prod/
  forms/…
  roles/admin.yaml …
  credentials/controller.yaml     # controller_credentials: the prod controller's URL
  sso/entraid.yaml                # controller_sso: the prod app registration
  labels/env.yaml                 # controller_labels: PRODUCTION
  schedules/patching.yaml         # controller_schedules: the recurring jobs
```

De repository van de dev-instantie heeft de map `dev`, die van de prod-instantie `prod`. Een promotie is dan een gewone pull request die een wijziging van `dev/` naar `prod/` kopieert, zonder een branch per omgeving. Met een map:

| Wat | Hoe het werkt |
|---|---|
| **Lezen** | Formulieren, playbooks, inventarissen, workflows, rollen, categorieën, constanten en de objecten van elk gebruikstype worden alleen uit de map gelezen; bestanden erbuiten worden genegeerd, dus twee mappen mogen een object met dezelfde naam bevatten |
| **Schrijven** | Wat de app terugschrijft, gaat in de map: de opslagen van de Designer, objecten die in de app zijn aangemaakt of bewerkt, en de bestanden die de [verkenners van de Designer](designer.html) tonen, allemaal relatief eraan |
| **Push** | Staget en commit alleen de map: de app commit nooit een andere map van de repository |
| **Git** | Clone, pull, resetten en de geschiedenis van een bestand werken nog steeds op de hele repository, waarvan de working tree onder `REPO_PATH/<name>` blijft |
| **Ontbrekende map** | Een pull van een branch zonder de map mislukt en zegt dat in de pull-uitvoer; er wordt niets gelezen en de objecten die ze bevat blijven zoals ze zijn |
| **Hem wijzigen** | Leest de repository opnieuw uit de nieuwe map, zoals een reset: een object dat de nieuwe map geeft, wordt overgenomen, een dat ontbreekt, wordt losgekoppeld en in de app gehouden. Geweigerd zolang de repository wijzigingen heeft die nog niet gepusht zijn |

De map is relatief aan de repository: `dev` of `envs/prod`, letters, cijfers, punten, streepjes en underscores, zonder `/` vooraan, `..`, `//` of een verborgen map. Een `/` op het einde vervalt. Net als de **Uri** en de **Branch** wijzigt alleen een admin hem.

De map moet al in de branch bestaan: de app maakt hem niet aan, commit hem dus eerst in git.

---

## Een repository uitschakelen

Vanaf 7.9.0 behoudt een uitgeschakelde repository haar instellingen en haar working tree, maar pullt de app haar niet en leest hij niets uit haar.

Schakel haar uit met **Uitschakelen** in het rijmenu, meteen, of met de schakelaar **Ingeschakeld** aan het eind van haar tabblad **Details**, die door **Opslaan** wordt weggeschreven. Zolang ze uit staat:

- wordt ze niet gepulld: niet volgens haar schema, niet bij het starten, niet door **Alles pullen**, en een **Pull**, **Push** of **Resetten** ervan wordt geweigerd, met de melding `The repository '<name>' is disabled`;
- wordt er niets uit gelezen: haar formulieren, playbooks, inventarissen, workflows, rollen, categorieën, constanten, uitvoeringsomgevingen en de objecten van haar gebruikstypen blijven weg, alsof ze er niet was;
- wordt er niets in opgeslagen: een opslag van de Designer of van een object dat ze bevat, wordt geweigerd, met een melding daarover.

Weer ingeschakeld wordt ze meteen op de achtergrond gepulld, of gekloond als dat nog nooit gebeurde. Een uitgeschakeld toegevoegde repository wordt niet gekloond tot ze wordt ingeschakeld.

---

## Wie een repository mag wijzigen

De inhoud van een repository wordt wat AnsibleForms laadt en uitvoert, dus vanaf 7.3.0 kan een gebruiker zonder de rol `admin` niet langer:

- een repository toevoegen of verwijderen;
- de **Uri**, de **Branch** of, vanaf 7.10.0, de **Map** ervan wijzigen;
- een van de gebruikstypen aan- of uitvinken.

Hij kan nog wel de beschrijving, het pull-schema en de referentie wijzigen, en de repository pullen, pushen of resetten. Een referentie die een runner, een verbinding of een aanmelding gebruikt, kan hij niet kiezen; de weigering noemt haar, en zegt niets over wat ze bevat.

---

## Repositories declareren in de config seed

Repositories kunnen ook in de [config seed](../seed/) worden gedeclareerd, zodat een nieuwe instantie ze bij haar eerste start kloont.

```yaml
repositories:
  items:
    - name: forms
      description: Forms and configuration
      uri: https://git.example.com/team/forms.git
      branch: main
      credential: git-bot
      use_for_forms: true
      use_for_roles: true
      use_for_categories: true
      use_for_constants: true
      rebase_on_start: true
      cron: "*/15 * * * *"
```

De velden zijn die van de pagina, inclusief `credential` (een referentie uit de seed of uit de app), `rebase_on_start` (**Pullen bij het starten van de app**) en `cron` (het pull-schema); `user` en `password` worden nog geaccepteerd in plaats van een referentie. Een repository uit de seed is in de interface alleen-lezen, en wordt bij het starten opnieuw gekloond als de working tree ontbreekt; zie [Beheerde objecten](../seed/managed-objects.html).

Vanaf 7.10.0 is `path` de **Map**. Met een map is de seed alles wat een instantie buiten de repository houdt. De prod-instantie van het voorbeeld hierboven declareert:

```yaml
repositories:
  items:
    - name: casc
      uri: https://git.example.com/org/forms-config.git
      branch: main
      path: prod            # dev on the dev instance
      credential: git
      use_for_forms: true
      use_for_roles: true
      use_for_categories: true
      use_for_constants: true
      use_for_schedules: true
      use_for_credentials: true
      use_for_sso: true
      use_for_labels: true
      cron: "*/5 * * * *"
```

Een repository met `enabled: false` is uitgeschakeld, en een `controller_repositories:`-item van een repository schrijft het als ze uit staat. Elk gebruikstype is een vlag `use_for_<type>`, zoals `use_for_credentials`. Sinds 7.8.0 is `use_for_config` een verouderde alias van `use_for_roles`, `use_for_categories` en `use_for_constants`, nog gelezen met een waarschuwing en verwijderd in 8.0.
