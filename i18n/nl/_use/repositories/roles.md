---
layout: default
title: Rollen
parent: Git-repositories
nav_order: 6
redirect_from:
  - /config/roles.html
translated_from: d8f1e94b5f472de55673a33593062db118cf8d52
---

# Rollen
{: .no_toc }

Gebruikers en groepen aan rollen koppelen, bewaard onder controller_roles: in git
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor beheerders: de rollen bepalen wie zich mag aanmelden, welke formulieren elke gebruiker ziet en uitvoert, en wat hij verder in de app mag doen.

---

## De rollen in een repository

De rollen zijn een lijst onder `controller_roles:`, gelezen uit de repository met het gebruikstype **Rollen**, hoogstens één repository.

```yaml
# roles.yaml
controller_roles:
  - name: admin
    groups:
      - local/admins
      - ldap/Domain Admins
  - name: operators
    description: Run the daily forms
    groups:
      - local/operators
      - entraid/6f1c2a4e-0b7d-4c55-9a1e-3d2f8b7c9e10
    users:
      - ldap/jdoe
    runners:
      - rte-main
    options:
      allowJobRelaunch: true
  - name: default
    groups: []
    options:
      showDebugButtons: false
```

Het gebruikstype **Rollen** staat onder **Toegang** in de stap **Gebruik** van een repository (zie [De gebruikstypen](config-as-code.html#the-usage-types)). Elk YAML-bestand van de repository, met elke naam en in elke map, dat `controller_roles:` op het hoogste niveau geeft, bevat rollen: één bestand kan ze allemaal bevatten, of ze kunnen over meerdere zijn verspreid, gebruikt in de volgorde van hun bestanden. Een rol wordt herkend aan zijn naam, dus hij wordt één keer gegeven, in één bestand.

Elke rol wordt apart gecontroleerd: een ongeldige wordt apart geweigerd, terwijl zijn laatst gelezen versie in gebruik blijft, en de andere worden gebruikt. Een rol die een lokale groep of gebruiker, een runner of een secret store noemt die er niet is, wordt gebruikt zoals hij is, en de naam wordt gemeld op de pagina van de repository en in haar pull-uitvoer, zodat een tikfout niet onopgemerkt blijft. De rollen `admin` en `default` zijn er altijd: een die een pull niet meer geeft, houdt zijn laatste versie, anders bevat `admin` `local/admins` en `default` niets meer dan de standaardwaarden van de app.

Zonder repository ervoor zijn de rollen die van de basisconfiguratie: haar kopie in de database, of het bestand op [`CONFIG_PATH`](../customization/paths.html#env_CONFIG_PATH) (zie [Waar de basisconfiguratie wordt gelezen](../customization/configuration.html#where-the-base-configuration-is-read-from)). **Rollen** inschakelen voor een repository schrijft ze ernaar, wachtend op haar **Push** (zie [Een gebruik in- of uitschakelen](config-as-code.html#turning-a-usage-on-or-off)).

---

## Velden van een rol

Elk item van `controller_roles:` heeft deze velden; een rol noemt minstens één groep of één gebruiker, de rol `default` uitgezonderd.

| Veld | Wat het bevat |
|---|---|
| `name` | De naam van de rol, uniek onder de rollen; een formulier noemt hem in zijn `roles` |
| `description` | Waarvoor de rol dient, getoond in de lijst van rollen |
| `groups` | De groepen waarvan de leden de rol krijgen, elk met zijn prefix: `local/operators`, `ldap/Domain Admins` |
| `users` | De gebruikers die de rol krijgen, elk met zijn prefix: `local/jane`, `ldap/jdoe`, `entraid/jane@example.com` |
| `options` | Wat de gebruikers van de rol mogen doen, zie [Rolinstellingen](#role-options) |
| `credentials` | De referenties die de gebruikers van de rol mogen gebruiken, als reguliere expressies die de hele naam matchen (vanaf 7.0.0) |
| `secretStores` | De secret stores die de gebruikers van de rol inline mogen lezen, op naam (vanaf 7.0.0) |
| `runners` | De runners waarop de jobs van de rol mogen draaien, op naam (vanaf 7.0.0) |

Een gebruiker van wie geen enkele rol `credentials` noemt, mag elke referentie gebruiken. Zodra een van zijn rollen ze noemt, mag hij gebruiken wat een van de rollen die ze noemen toestaat, en de rol `admin` is nooit beperkt; `__self__` is de eigen database van AnsibleForms. Een start die een referentie nodig heeft die de rollen niet toestaan, wordt geweigerd voordat de job wordt aangemaakt. `secretStores` en `runners` worden op dezelfde manier over de rollen gecombineerd: `runners` beperkt de `runner` van het formulier, of de standaardrunner als het er geen noemt.

---

## Wie een rol krijgt

Een rol noemt zijn leden met hun bron en hun naam, en een gebruiker krijgt elke rol die hem of een van zijn groepen noemt.

| Prefix | Noemt | Koppeling |
|---|---|---|
| `local/` | Een lokale gebruiker of groep | [Lokale accounts](../authentication/local.html#mapping-to-roles) |
| `ldap/` | Een LDAP-gebruiker op zijn gebruikersnaam, een groep op zijn CN, beide hoofdlettergevoelig | [LDAP](../authentication/ldap.html#mapping-to-roles) |
| `entraid/` | Een Microsoft Entra ID-gebruiker op zijn UPN, een groep op zijn object-id (aanbevolen) of weergavenaam | [Microsoft Entra ID](../authentication/entra-id.html#mapping-to-roles) |
| `oidc/` | Een OIDC-gebruiker op zijn `preferred_username`, een groep zoals de groups-claim van de provider hem geeft | [OpenID Connect](../authentication/oidc.html#mapping-to-roles) |

`azuread/`, de Entra ID-prefix van vóór 7.3, werkt nog net als `entraid/`, verouderd en verwijderd in 8.0; de app schrijft `entraid/`. Een [JWT](../authentication/jwt.html)-bearertoken wordt gematcht als een OIDC-aanmelding. Hoe een aanmelding de groepen van een gebruiker vindt, staat in [Van gebruiker naar rollen](../authentication/#from-user-to-roles), en de weergaven [Account](../profile/account.html) en [Rechten](../profile/permissions.html) van het profiel tonen elke gebruiker wat hij kreeg.

---

## De rollen admin en default

Elke set rollen heeft een rol `admin` en een rol `default`, en de rollenpagina toont beide als **Vereist**: opslaan zonder een van beide wordt geweigerd. De leden van `admin` zijn beheerders: elk formulier, de designer, de instellingen en de gebruikers. Een rol met een andere naam maakt zijn leden ook beheerder met de [instelling `admin`](#role-options), zodat een team zijn eigen naamgeving houdt (`platformAdmins`, `infra_admins`). Als de rollen helemaal niet kunnen worden gelezen, krijgen de leden van `local/admins` nog steeds de rol `admin`, zodat ze zich kunnen aanmelden en ze herstellen.

Elke aangemelde gebruiker heeft de rol `default`, dus een formulier met `roles: [default]` staat open voor iedereen die zich kan aanmelden. Er is geen anonieme toegang: niemand krijgt deze rol zonder zich aan te melden. Hij noemt geen groepen en geen gebruikers, omdat hij al voor iedereen geldt, en zijn `options` zijn de standaardwaarden voor iedereen, zoals beschreven onder [Rolinstellingen](#role-options).

`default` heette vóór 7.0.0 `public`, en de oude naam blijft werken:

- **In een formulier** matcht `roles: [public]` nog elke gebruiker, dus formulieren in je repositories hoeven niet te wijzigen.
- **In de basisconfiguratie** wordt een rol met de naam `public` bij het laden hernoemd naar `default`, na een back-up.
- **In een ytt-template** wordt de rol alleen hernoemd in wat hij produceert, met een waarschuwing; 8.0 weigert `public` daar.

Een set rollen met zowel een rol `default` als een rol `public` wordt geweigerd, omdat het dezelfde rol is.

---

## De rollen in de app bewerken

De rollen worden ook bewerkt onder **Instellingen > Toegang > Rollen**, en opslaan schrijft ze terug waar ze vandaan worden gelezen. **Rol toevoegen** opent de wizard **Nieuwe rol**, sinds 7.8.0 in vier stappen:

| Stap | Wat ze vraagt |
|---|---|
| **Details** | De naam, uniek onder de rollen, en de beschrijving. **Volgende** wacht op een naam die geen andere rol heeft |
| **Rechten** | De [rolinstellingen](#role-options), in hun vier groepen, met de standaardwaarden van iedereen als begin |
| **Gebruikers** | De gebruikers die de rol noemt, elk gekozen met **Gebruiker toevoegen** |
| **Groepen** | De groepen die de rol noemt, elk gekozen met **Groep toevoegen** |

**Opslaan**, op de laatste stap, voegt de rol toe en slaat de rollen op; als het opslaan wordt geweigerd, blijft de wizard open en wordt er niets toegevoegd. Een rij van de lijst opent de pagina van de rol, met de tabbladen **Details** (naam, beschrijving en rechten), **Gebruikers**, **Groepen** en **Formulieren**. **Rol toevoegen** is uitgeschakeld zolang de rollen niet vanaf de pagina kunnen worden opgeslagen, bijvoorbeeld als ze uit een ytt-template komen.

Een gebruiker met toegang tot de instellingen wijzigt de rollen, maar alleen een beheerder wijzigt wie de rol `admin` beheerder maakt, en geen enkele opslag mag de beheerder die opslaat zijn beheerdersrechten afnemen. Opslaan wordt geweigerd zolang iemand het [designer-slot](../designer/lock.html) heeft.

Met een repository voor de rollen schrijft opslaan alleen de rollen die het wijzigde, elk in zijn eigen bestand, met behoud van de commentaren en de andere items, en de wijziging wacht op de **Push** van de repository. Het wordt geweigerd zolang de repository niet gekloond is, zolang haar rollen een ytt-template zijn, of zolang git een rol bevat die de app weigert: herstel die eerst in git.

---

## Rolinstellingen

De `options` van een rol schakelen functies in of uit voor de leden ervan. De pagina van de rol toont ze in vier groepen, elke instelling met een (i) die zegt wat ze geeft, dezelfde tekst die de weergave **Rechten** van het profiel toont:

| Instelling | Laat de gebruiker toe om | Standaard |
|---|---|---|
| **Instellingen** | | |
| `showSettings` | Elke instellingenpagina te zien en te wijzigen; het serverlog en de back-ups hebben eigen instellingen | Alleen admins |
| `showAppearanceSettings` | De instellingen voor het uiterlijk te wijzigen, zonder de andere instellingen (vanaf 7.3.0) | Uit |
| `showConnectionsSettings` | De verbindingsinstellingen te beheren (referenties, runners en meer), zonder de andere instellingen (vanaf 7.3.0) | Uit |
| `showLogs` | Het serverlog te zien | Alleen admins |
| `showAuditLog` | Het auditlogboek te zien, zonder de andere instellingen (vanaf 7.3.0) | Alleen admins |
| `allowBackupOps` | Back-ups van de database te maken en terug te zetten | Alleen admins |
| **Designer** | | |
| `showDesigner` | De designer te zien en te gebruiken | Alleen admins |
| `allowFormDesign` | De formulieren, de categorieën en de constanten in de designer te bewerken. Zonder deze instelling alleen-lezen (vanaf 7.3.0) | Aan |
| `designAllForms` | Elk formulier in de designer te zien en te bewerken. Zonder deze instelling alleen de formulieren van de rollen van de gebruiker (vanaf 7.5.0) | Aan |
| `allowPlaybookDesign` | De playbooks in de designer te bewerken: opslaan, aanmaken, verwijderen en pushen. Zonder deze instelling alleen-lezen | Aan |
| `designAllPlaybooks` | Elk playbook in de designer te zien en te bewerken. Zonder deze instelling alleen die de formulieren van de gebruiker gebruiken of die nog geen formulier gebruikt (vanaf 7.5.0) | Aan |
| `allowWorkflowDesign` | De workflows in de designer te bewerken: opslaan, aanmaken, verwijderen en pushen. Zonder deze instelling alleen-lezen | Aan |
| `designAllWorkflows` | Elke workflow in de designer te zien en te bewerken. Zonder deze instelling alleen die de formulieren van de gebruiker gebruiken of die nog geen formulier gebruikt (vanaf 7.5.0) | Aan |
| `allowInventoryDesign` | De inventories in de designer te bewerken: opslaan, aanmaken, verwijderen en pushen. Zonder deze instelling alleen-lezen | Aan |
| `allowVarsFileDesign` | De vars-bestanden in de designer te bewerken: opslaan, aanmaken, verwijderen en pushen. Zonder deze instelling alleen-lezen | Aan |
| `allowRteDesign` | De [uitvoeringsomgevingen](../rte/designer.html) in de designer te bewerken. Zonder deze instelling alleen-lezen (vanaf 7.8.0) | Aan |
| `allowRteBuild` | De uitvoeringsomgevingen te bouwen op een [builder](../rte/builder.html) (vanaf 7.8.0) | Alleen admins |
| `manageBuilders` | De builders toe te voegen, goed te keuren, af te wijzen en te verwijderen (vanaf 7.8.0) | Alleen admins |
| **Jobs** | | |
| `showJobs` | De jobpagina te zien | Aan |
| `showAllJobLogs` | De jobs van elke gebruiker te zien, niet alleen de eigen | Alleen admins |
| `manageAllJobs` | De jobs van elke gebruiker af te breken, te verwijderen en opnieuw te starten; verwijderen en opnieuw starten vereisen ook de twee instellingen hieronder (vanaf 7.3.0) | Alleen admins |
| `showExtravars` | De extravars van een formulier en van een job te zien | Aan |
| `showDebugButtons` | De debugknoppen op een formulier te zien | Aan |
| `showArtifacts` | De artifacts van een job te zien: wat een AWX-job teruggeeft, of wat een playbook met `set_stats` heeft verzameld | Aan |
| `allowVerboseMode` | Jobs in verbose-modus uit te voeren | Aan |
| `allowJobRelaunch` | Een job opnieuw te starten met de formuliergegevens van een eerdere uitvoering | Alleen admins |
| `allowJobDeletion` | Jobs te verwijderen: de eigen, of die van elke gebruiker met `manageAllJobs`. Zonder deze instelling blijft de jobgeschiedenis volledig (vanaf 7.3.0) | Aan |
| `allowScheduledJobs` | Terugkerende en eenmalige planningen aan te maken en te beheren, op de pagina **Planner** (zie de waarschuwing hieronder) | Alleen admins |
| `allowPlannedJobs` | Een job te plannen om eenmaal op een vast tijdstip te draaien (**Later uitvoeren**) | Aan |
| `allowStoredJobs` | De gegevens van een formulier op te slaan en later weer te laden | Aan |
| `allowStoredJobsShare` | Een [opgeslagen job](../jobs/stored-jobs.html) te delen met andere gebruikers, die hem vanuit het formulier laden; hij blijft van de eigenaar (vanaf 7.5.0) | Alleen admins |
| `allowStoredJobsViewAll` | De opgeslagen jobs te zien en te laden die andere gebruikers deelden (vanaf 7.5.0) | Alleen admins |
| `allowFileUploads` | Bestanden te uploaden via de bestandsvelden van een formulier (vanaf 7.3.0) | Aan |
| **Toegang en integraties** | | |
| `admin` | Beheerder te zijn, zoals de leden van de rol `admin`: elk formulier, de designer, de instellingen en de gebruikers (vanaf 7.6.0) | Uit; altijd aan voor `admin`, nooit voor `default` |
| `allowLogin` | Zich aan te melden bij AnsibleForms | Aan |
| `allowChat` | De [chat-assistent](../chat/) te gebruiken, als die is ingeschakeld | Aan |
| `allowMcp` | De [MCP-server](../mcp/) vanuit een AI-agent te gebruiken, als die is ingeschakeld | De `allowChat` van de rol |
| `allowApiTokens` | [API-tokens](../profile/api-token.html) voor scripts te maken, tot de langste levensduur die de instantie toestaat (vanaf 7.3.0) | Alleen admins |
| `extendedTokenExpiration` | Ook API-tokens te maken die nooit verlopen; vereist `allowApiTokens` | Uit |

Sommige instellingen omvatten andere, en de pagina van de rol toont de inbegrepen instellingen als aan en grijs:

- **`showSettings`** geeft ook `showAppearanceSettings`, `showConnectionsSettings` en `showAuditLog`.
- **`manageAllJobs`** geeft ook `showAllJobLogs`, omdat handelen op de jobs van elke gebruiker betekent dat je ze ziet.
- **De ontwerpinstellingen** tellen alleen mee met `showDesigner`, en `extendedTokenExpiration` alleen met `allowApiTokens`.

Tot en met 7.2.0 liet `showAllJobLogs` een gebruiker ook de getoonde jobs afbreken en verwijderen; vanaf 7.3.0 is daarvoor `manageAllJobs` nodig. Een rol van vóór 7.3.0 met `extendedTokenExpiration` en zonder `allowApiTokens` krijgt `allowApiTokens`, zodat hij zijn tokens behoudt.

`designAllForms`, `designAllPlaybooks` en `designAllWorkflows` staan altijd aan voor admins, en wat de designer een gebruiker zonder deze instellingen toont, staat in [Beperkte ontwerpers](../designer/#limited-designers).

`admin` maakt de gebruikers van een rol beheerder, hoe de rol ook heet: ze krijgen bij het aanmelden de rol `admin`, met de standaardwaarden ervan. Alleen een beheerder zet het aan voor een rol met leden, of voegt leden toe aan zo'n rol, en het opslaan van rollen waardoor de beheerder die opslaat geen beheerder meer zou zijn, wordt geweigerd.

**Alleen admins** betekent aan voor gebruikers met de rol `admin`, en uit voor alle anderen. Als een gebruiker met meerdere rollen overeenkomt, worden de instellingen als volgt gecombineerd:

- **Tussen de rollen van de gebruiker** is een instelling alleen aan als elke rol die haar instelt het eens is: een expliciete `false` wint.
- **De rol `default`** vult de instellingen aan die geen van de andere rollen van de gebruiker instelt, zodat hij standaardwaarden voor iedereen kan bevatten.
- **Instellingen die nergens zijn ingesteld** nemen de standaardwaarde uit de tabel.

`showExtraVars`, met een hoofdletter V, wordt geaccepteerd als andere schrijfwijze van `showExtravars`; als een van beide schrijfwijzen `false` is, staat de instelling uit.

{: .warning }
> Behandel `allowScheduledJobs` als een instelling op adminniveau. Planningen zijn geen eigendom van de gebruiker die ze heeft aangemaakt: elke gebruiker met de instelling ziet alle planningen en kan ze wijzigen. Een planning draait ook met adminrechten, voor elk formulier, ongeacht de eigen toegang van de maker. Geef haar alleen aan rollen die je als admins zou vertrouwen.

{: .warning }
> `allowLogin: false` op de rol `default` sluit elke gebruiker buiten wiens andere rollen geen `allowLogin: true` instellen, inclusief de admins. Geef haar terug aan de rollen die zich moeten aanmelden voordat je opslaat.
