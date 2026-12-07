---
layout: default
title: Registries
parent: Uitvoeringsomgevingen
nav_order: 4
permalink: /registries.html
redirect_from:
  - /registries/list.html
  - /registries/registry-page.html
translated_from: 969aeb901b8b1a6bb5ae029a5ae8e653d4d9a048
---

# Registries
{: .no_toc }

Waar de images van uitvoeringsomgevingen heen gepusht en vandaan gepulld worden
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor beheerders: geef de container-registries een naam waar de uitvoeringsomgevingen van de Designer naartoe gepusht en vandaan gepulld worden, vanaf 7.9.0.

---

## Hoe het werkt

Vanaf 7.9.0 is een **registry** een eigen verbinding, toegevoegd onder **Verbindingen > Registries**, direct onder **Repositories**. Ze heeft deze velden:

| Veld | Wat het is |
|---|---|
| Naam | De naam die de `registry` van een uitvoeringsomgeving opgeeft om ernaartoe gepusht te worden, zoals `ghcr` |
| Beschrijving | Waarvoor ze dient, optioneel |
| Adres | De host van de registry, met haar poort en pad als die er zijn: `ghcr.io/myorg`, `registry.example.com:5000` |
| TLS-controle | Standaard aan: het certificaat van de registry wordt gecontroleerd. Uit voor een registry met een zelfondertekend certificaat |
| Inloggegevens | Optioneel: een referentie uit [Verbindingen > Inloggegevens](credentials.html), van het type **Container-registry**. Geen voor een openbare registry |
| Ingeschakeld | Standaard aan. Uitgeschakeld wordt er niets naartoe gebouwd en niets vandaan gepulld, zie [Een registry uitschakelen](#turning-a-registry-off) |

Een registry wordt altijd via https bereikt. Een adres dat met `https://` is ingetypt, wordt zonder bewaard, en elk ander schema, ook `http://`, wordt geweigerd. Met **TLS-controle** uit pusht een [builder](rte/builder.html) het image en ondertekent het zonder het certificaat van de registry te controleren, en ook **Verbinding testen** controleert het niet.

Een referentie van het type **Container-registry** is alleen een aanmelding: een gebruiker en zijn wachtwoord of token, zonder adres. De registry bewaart het adres, zodat één aanmelding meerdere registries van dezelfde dienst kan bedienen. Een registry heeft zelf geen geheim.

Een [uitvoeringsomgeving](rte/designer.html) noemt haar registry bij naam, met het pad van het image daarin en zijn tag:

```yaml
runner_execution_environments:
  - name: rte-netapp
    registry:
      name: ghcr               # a registry of Connections > Registries
      path: af/rte-netapp      # the image's path in it, its name when left out
      tag: app                 # the app's release, or a tag of your own
```

Een build pusht het image naar het adres van de registry met de aanmelding van haar referentie, en geeft haar TLS-controle door aan de builder. Een job van een formulier dat die uitvoeringsomgeving noemt (`executionEnvironment`), pullt het image uit dezelfde registry, met dezelfde aanmelding.

---

## De lijst

De pagina onder **Verbindingen > Registries** toont elke registry met deze kolommen:

| Kolom | Betekenis |
|---|---|
| Ingeschakeld | Of builds en jobs haar mogen gebruiken, zie [Een registry uitschakelen](#turning-a-registry-off) |
| Naam | Hoe een uitvoeringsomgeving ernaar verwijst, met `registry: { name: <name> }` |
| Adres | Haar host, met haar poort en pad als die er zijn |
| Beschrijving | Waarvoor ze dient |

**Kolommen** voegt **Gebruikt door** toe, standaard uit: hoeveel uitvoeringsomgevingen haar noemen (zie [Gebruikt door](#used-by)). Geen enkele kolom toont een gebruiker of een wachtwoord: de aanmelding is die van haar referentie, onder **Verbindingen > Inloggegevens**.

---

## Een registry toevoegen

**Registry toevoegen** opent een dialoogvenster in drie stappen, zoals dat van een runner.

| Stap | Velden |
|---|---|
| Registry | **Naam** en **Beschrijving**. De naam is verplicht, en uniek |
| Verbinding | **Adres**, verplicht: `registry.example.com`, `ghcr.io/myorg`. **TLS-controle**, aan: zet haar uit voor een zelfondertekend certificaat |
| Referenties | **Inloggegevens**, optioneel: een referentie van het type **Container-registry**. Alleen die worden aangeboden; geen voor een openbare registry |

In de stap **Referenties** opent **Referentie toevoegen** het dialoogvenster van een nieuwe referentie van het type **Container-registry** (zie [De pagina met inloggegevens](credentials/list.html)) en kiest die zodra ze is opgeslagen, zodat een registry en haar aanmelding in één keer kunnen worden toegevoegd. Die referentie vraagt een gebruiker en zijn **Wachtwoord of token**, en geen adres.

---

## Het rijmenu

Een rij opent de eigen pagina van de registry, en het menu biedt:

| Actie | Wat het doet |
|---|---|
| Bewerken | Opent haar pagina |
| Verbinding testen | Meldt zich aan bij de v2 API van de registry met de aanmelding van haar referentie, en zegt of het lukte |
| Inschakelen of Uitschakelen | Zet haar meteen aan of uit, wat van toepassing is |
| Verwijderen | Verwijdert de registry, na een bevestiging. Geweigerd zolang een uitvoeringsomgeving haar noemt; haar referentie blijft |

---

## De pagina van een registry

De pagina van een registry toont de stappen van haar dialoogvenster als tabbladen, plus de uitvoeringsomgevingen die haar noemen:

| Tabblad | Wat het bevat |
|---|---|
| Details | De **Naam**, die de `registry` van een uitvoeringsomgeving opgeeft, de **Beschrijving**, het **Adres** en **TLS-controle**, dan **Ingeschakeld** |
| Referenties | De **Inloggegevens** waarmee ze zich aanmeldt, een referentie uit Verbindingen > Inloggegevens van het type **Container-registry**, of geen voor een openbare registry |
| Gebruikt door | De uitvoeringsomgevingen die ernaartoe gepusht worden, met het aantal op het tabblad, zie [Gebruikt door](#used-by) |

Elk tabblad heeft een eigen adres, zoals `/settings/registries/<id>/used-by`, zodat een link of een bladwijzer het opent. De zoekfunctie van de titelregel filtert alle tabbladen tegelijk. Een registry die in een [git-repository](repositories/config-as-code.html) wordt bewaard, toont die repository bovenaan haar tabblad **Details**.

**Ingeschakeld** en **TLS-controle** zijn velden zoals de andere: ze markeren de pagina als gewijzigd en worden door **Opslaan** weggeschreven. Op het tabblad **Referenties** maakt **Referentie toevoegen** een nieuwe referentie van het type **Container-registry** en kiest die. Een wachtwoord of token wordt na het opslaan nooit meer getoond: wijzig het op de referentie.

---

## Gebruikt door

Het tabblad **Gebruikt door** toont de uitvoeringsomgevingen van de Designer waarvan de `registry` deze registry noemt. Een rij opent die uitvoeringsomgeving in de Designer. Als er geen is, zegt het tabblad **Geen uitvoeringsomgeving wordt naar deze registry gepusht**. Zolang het er een toont, kan de registry niet worden verwijderd.

---

## Verbinding testen en Verwijderen

De knoppen rechtsboven werken op de registry zoals ze is opgeslagen. **Verbinding testen** stuurt een verzoek naar de v2 API van de registry, `https://<host>/v2/`, met de gebruiker en het wachtwoord of token van haar referentie. Aan een registry die om een token vraagt, wordt dat eerst met die aanmelding gevraagd. Zonder referentie volstaat een registry die op haar API antwoordt. Het bericht zegt **&lt;name&gt; verbinding ok**, of waarom het mislukte: `the registry refused the login`, of `the registry needs a login: choose its credential`. Met **TLS-controle** uit wordt het certificaat niet gecontroleerd.

**Verwijderen** vraagt eerst, verwijdert dan de registry en gaat terug naar de lijst. Het wordt geweigerd zolang een uitvoeringsomgeving haar noemt, en noemt elk ervan. Haar referentie blijft onder **Verbindingen > Inloggegevens**. Ernaast slaat **Opslaan** de tabbladen Details en Referenties op.

---

## Een registry uitschakelen

Een uitgeschakelde registry blijft zoals ze is, maar niets gebruikt haar totdat ze weer wordt ingeschakeld. Schakel haar uit met **Uitschakelen** in het rijmenu, meteen, of met de schakelaar **Ingeschakeld** aan het eind van haar tabblad **Details**, die door **Opslaan** wordt weggeschreven. Zolang ze uit staat, worden een build van een uitvoeringsomgeving die haar noemt, een job waarvan het image uit haar wordt gepulld en haar **Verbinding testen** geweigerd, elk met de melding `The registry '<name>' is disabled`. Een andere registry komt nooit in haar plaats.

---

## Referenties in gebruik

Een referentie waarmee een registry zich aanmeldt, is in gebruik, net als een referentie waarmee een database verbinding maakt. Ze kan niet worden verwijderd of hernoemd zolang een registry haar noemt, en het tabblad **Gebruikt door** van haar pagina toont de registries (zie [Referenties in gebruik](credentials.html#credentials-in-use)). Een registry verwijderen laat haar referentie zoals ze is.

Een registry zelf kan niet worden verwijderd zolang een uitvoeringsomgeving haar noemt: de weigering noemt elk ervan. Noem daar eerst een andere registry.

---

## Wie registries beheert

De registries volgen de rolinstellingen van de andere verbindingen. De lijst, de pagina van een registry en de API ervan vereisen de rolinstelling `showSettings` of `showConnectionsSettings`. Een referentie van het type **Container-registry** mag alleen een admin wijzigen en noemen, net als die van een runner (zie [Wie een referentie mag wijzigen](credentials.html#who-may-change-a-credential)): alleen een admin kan een registry zich ermee laten aanmelden, of het adres wijzigen van een registry die er een noemt, omdat haar aanmelding dan naar dat adres zou gaan. Een andere gebruiker mag een registry opnieuw opslaan met de referentie die ze al noemt.

Een registry die in de [configuratie-seed](seed/) is gedeclareerd, is op haar pagina alleen-lezen: wijzig haar dan in het seedbestand.

---

## De configuratie-seed

Een seed declareert zijn registries in een sectie `registries:`, toegepast na de referenties die ze noemen. Elk item heeft een `name` en een `url`, en optioneel een `description`, een `credential` van het type registry, `tls_verify` (aan tenzij anders opgegeven) en `enabled` (`false` schakelt haar uit). De referentie kan uit de sectie `credentials` van dezelfde seed komen of in de app gemaakt zijn:

```yaml
credentials:
  items:
    - name: ghcr-login
      credential_type: registry   # a user and its password or token, no address
      user: af-bot
      password: ${SEED_GHCR_TOKEN}

registries:
  items:
    - name: ghcr                  # the name an execution environment's registry gives
      description: The team's images
      url: ghcr.io/myorg
      credential: ghcr-login      # a credential of type registry; none for a public registry
    - name: lab
      url: registry.lab.example.com:5000
      tls_verify: false           # a self-signed certificate
```

Zie het volledige [voorbeeld](seed/example.html) en [Beheerde objecten](seed/managed-objects.html) voor hoe de seed beheert wat hij declareert.

---

## In een git-repository

Een repository met het gebruik **Registries** (`use_for_registries`) bevat de registries, net als de andere verbindingen die hij kan bevatten. Elk item van een lijst `controller_registries:`, in elk YAML-bestand van die repository, is een item van de sectie `registries:` van de seed. Een item waarvan de referentie er nog niet is, wacht en wordt opnieuw gelezen wanneer de referenties de volgende keer worden gepulld. Een item dat een uitvoeringsomgeving nog noemt, kan niet worden verwijderd. Zie [Configuratie in git](repositories/config-as-code.html#registries).

---

## De REST API

Scripts beheren de registries via de [REST API](api/), onder `/api/v2/registry`, met dezelfde rolinstellingen als de pagina.

| Aanroep | Wat het doet |
|---|---|
| `GET /api/v2/registry` | Toont de registries, elk met hoeveel uitvoeringsomgevingen haar noemen (`used_by_count`) |
| `GET /api/v2/registry?name=<name>` | Haalt de registry met die naam op |
| `GET /api/v2/registry/<id>` | Haalt één registry op, met de uitvoeringsomgevingen die haar noemen (`used_by`) |
| `POST /api/v2/registry` | Voegt een registry toe: haar `name` en `url`, en optioneel `description`, `credential`, `tls_verify` en `enabled` |
| `PUT /api/v2/registry/<id>` | Wijzigt een registry |
| `DELETE /api/v2/registry/<id>` | Verwijdert een registry, geweigerd zolang een uitvoeringsomgeving haar noemt; haar referentie blijft |
| `POST /api/v2/registry/<id>/check` | Test haar: meldt zich aan bij haar v2 API met de aanmelding van haar referentie |

```bash
curl -X POST https://forms.example.com/api/v2/registry \
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  -d '{ "name": "ghcr", "url": "ghcr.io/myorg", "credential": "ghcr-login" }'
```

Een ongeldig adres, of een `credential` die niet bestaat of niet van het type registry is, wordt geweigerd met `400`.
