---
layout: default
title: Een runner toevoegen
parent: Runners
nav_order: 2
redirect_from:
  - /runners/registration.html
  - /runners/permissions.html
translated_from: 9f6a3cdf6969efc5281815990e6800f8ccefbede
---

# Een runner toevoegen
{: .no_toc }

Wie er een toevoegt, de lijst, en een runner goedkeuren die lid wil worden
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Wie er een mag toevoegen

Een runner ontvangt de referenties van elke job die hij draait, dus alleen de rol **admin** beheert de runners. Een admin voegt runners toe, wijzigt ze, schakelt ze in of uit en verwijdert ze, en keurt een runner die vroeg om lid te worden goed of wijst hem af. Gebruikers met toegang tot de instellingen zien ze en kunnen ze testen, maar niet wijzigen. Een runner die in de [configuratie-seed](../seed/) is gedeclareerd, is op zijn pagina alleen-lezen: wijzig hem dan in het seedbestand.

---

## De lijst

De pagina onder **Verbindingen > Runners** toont elke runner met deze kolommen:

| Kolom | Betekenis |
|---|---|
| Ingeschakeld | Of hij jobs aanneemt. Een uitgeschakelde runner krijgt geen job, ook niet als standaard van zijn type. |
| Naam | Hoe formulieren ernaar verwijzen, met `runner: <name>`. |
| Type | AnsibleForms, AWX, Ansible Automation Platform, Ascender, Semaphore UI, Rundeck of Jenkins. De standaardrunner van zijn type heeft een pilletje **Standaard** erachter. |
| Beschrijving | Waarvoor hij dient. |

**Kolommen** voegt er nog twee toe, standaard uit: **Modus**, de modus van een AnsibleForms-runner (Uitgaand, Inkomend of Database (verouderd), zie [Modi](../rte/modes.html)), en **Verbinding**, of een controller-node een socket naar een runner in een socketmodus vasthoudt: **Verbonden** of **Niet verbonden**.

Vanaf 7.3.0 staan de runners die op goedkeuring wachten niet in de lijst maar in een melding erboven, zie [Een runner goedkeuren](#approving-a-runner). **Runner toevoegen** opent een dialoogvenster in stappen: **Runner** (naam en beschrijving), **Type** en **Referenties**. Een AnsibleForms-runner heeft er na **Type** nog twee: **Modus** (Uitgaand, de standaard voor een nieuwe, Inkomend of Database (verouderd)) en **Image**, het image dat zijn container draait, om hem van te starten. In de stap **Type** heeft elk product een hint: die van AnsibleForms luidt *De eigen runner van AnsibleForms, voor playbooks en workflows*. Een rij opent de eigen pagina van de runner, en het menu ervan biedt:

| Actie | Wat ze doet |
|---|---|
| Bewerken | Opent de pagina |
| Verbinding testen | Controleert of hij antwoordt en zijn referentie accepteert, zie [Verbinding testen](runner-page.html#test-connection) |
| Inschakelen, Uitschakelen | Schakelt hem in of uit, wat hij nog niet is |
| Referenties wijzigen | Opent het tabblad Referenties van de pagina |
| Verwijderen | Verwijdert hem |

---

## Standaard en Ingeschakeld

De standaard van elk type is waar de formulieren van dat type draaien als ze geen runner noemen:

| Standaard voor | Waar deze formulieren draaien als ze geen runner noemen |
|---|---|
| Playbookformulieren en workflows | `ansible`-formulieren en workflows, op een AnsibleForms-runner |
| AWX-, AAP- en Ascender-formulieren | `awx`-, `aap`- en `ascender`-formulieren, op een AWX-runner |
| Semaphore-formulieren | `semaphore`-formulieren |
| Rundeck-formulieren | `rundeck`-formulieren |
| Jenkins-formulieren | `jenkins`-formulieren |

De eerste runner van een type wordt de standaard, dus voor één runner per type is geen extra stap nodig. Om een andere runner de standaard te maken, zet je de schakelaar **Standaard** op zijn pagina aan (zie [Runnerinstellingen](runner-page.html)).

Een uitgeschakelde runner blijft met zijn instellingen in de lijst staan, maar er gaat geen job naartoe, ook niet als standaard van zijn type. Een job voor hem mislukt met *Runner '&lt;name&gt;' is disabled - enable it under Connections > Runners, or name another runner on the form with runner: &lt;name&gt;*. Schakel hem in of uit met **Inschakelen** of **Uitschakelen** in het menu van zijn rij, of met de schakelaar **Ingeschakeld** op zijn pagina. Een nieuwe runner staat aan, en de runners die vóór 7.3.0 bestonden, staan na de upgrade aan. De [configuratie-seed](../seed/example.html) kan er een uitschakelen met `enabled: false`.

---

## Vragen om lid te worden

Sinds 7.3.0 vraagt een AnsibleForms-runner in een socketmodus (`outbound` of `inbound`) die de controller nog niet kent om lid te worden. Hij meldt zich met zijn eigen `RTE_TOKEN` en zijn `RTE_NAME`: een uitgaande runner wanneer hij de controller voor het eerst belt, een inkomende in zijn ene registratieaanroep. Zonder jointoken doet de controller dan het volgende:

1. Ze slaat het `RTE_TOKEN` van de runner op in een nieuwe referentie van het type AnsibleForms met de naam `<name>-rte` (met een nummer erbij als die naam bezet is), en voor een inkomende runner ook zijn adres, `RTE_URL`
2. Ze voegt een runner toe met de naam uit `RTE_NAME`, type AnsibleForms, in zijn modus, die zich met die referentie aanmeldt, gemarkeerd als **Wacht op goedkeuring** en uitgeschakeld. De beschrijving noemt de host waarvandaan hij het vroeg

Een uitgaande runner blijft verbonden terwijl hij wacht, maar krijgt geen job. De controller belt een inkomende runner pas als hij is goedgekeurd. Beide loggen dat ze wachten tot een admin ze goedkeurt onder **Verbindingen > Runners**, met de vingerafdruk van hun token.

Een inkomende runner met een `RTE_URL` die met `https://` begint, stuurt bij het vragen om lid te worden ook zijn certificaat mee, en de controller pint het: vanaf dan belt de controller die runner alleen als hij hetzelfde certificaat presenteert, zodat een zelfondertekend certificaat werkt zonder CA (zie [Inkomend](../rte/modes.html#inbound)).

Er wachten maximaal 20 runners tegelijk op goedkeuring: meer worden geweigerd totdat er enkele zijn goedgekeurd of afgewezen. Een aanvraag die niemand binnen 24 uur afhandelt, wordt door de worker verwijderd, met haar referentie.

Een runner met de naam van een runner die de controller al kent, maar met een ander token, wordt geweigerd en vraagt niet om lid te worden. Geef hem het token van die runner, of verwijder de runner zodat hij vraagt om lid te worden. Een [jointoken](#join-tokens) helpt alleen zolang die runner nog op goedkeuring wacht.

---

## Een runner goedkeuren

De runners die op goedkeuring wachten, verdwijnen uit de lijst van **Verbindingen > Runners** naar een oranje melding erboven, zoals **2 Runners wachten op goedkeuring**, met een regel per runner: de naam, host, het IP-adres, de modus, het adres en de vingerafdruk. De bel in de kopbalk telt ze, voor de gebruikers die de runners kunnen zien (zie [de bel](../jobs/#the-jobs-page)). Een klik op de melding opent het dialoogvenster **Goedkeuring beoordelen** voor elke runner om de beurt; een klik op een naam opent alleen die runner. Zijn pagina toont dezelfde gegevens in een geel vak, **Deze runner vraagt om lid te worden**. Controleer dat het er een is die je zelf hebt gestart voordat je hem goedkeurt:

| Veld | Wat het toont |
|---|---|
| Vingerafdruk | De eerste 8 hexadecimale cijfers van de SHA-256 van zijn `RTE_TOKEN`, als `abcd-ef12`. De runner logt hem bij het starten, en het [installatieprogramma](../installation/installer.html#a-runner) drukt hem aan het einde af. Hij moet gelijk zijn |
| Vingerafdruk van het certificaat | In het dialoogvenster, voor een inkomende runner via HTTPS: de eerste 8 hexadecimale cijfers van de SHA-256 van het certificaat dat de controller pint (de DER-bytes), als `abcd-ef12`. De runner logt hem bij het starten en het [installatieprogramma](../installation/installer.html#a-runner) drukt hem aan het einde af. Hij moet gelijk zijn |
| Host | De host waarop hij draait |
| IP-adres | Het adres van waaruit hij de controller aanriep |
| Modus | Uitgaand of Inkomend |
| Uri | Het adres van een inkomende runner, waar de controller hem belt |
| Versie | Zijn release |
| Aangevraagd op | Wanneer hij vroeg om lid te worden |

**Goedkeuren** en **Afwijzen**, in het dialoogvenster of in het vak op zijn pagina, beslissen:

| Actie | Wat er gebeurt |
|---|---|
| Goedkeuren | De runner wordt ingeschakeld en krijgt vanaf nu jobs. Hij wordt de standaard van zijn type als er geen is |
| Afwijzen | De runner wordt met zijn referentie verwijderd, en zijn socket wordt gesloten. Hij mag opnieuw vragen om lid te worden; hij wacht dan opnieuw op goedkeuring |

Alleen een admin keurt een runner goed of wijst hem af.

---

## Jointokens

Een jointoken keurt een runner meteen goed, voor onbeheerde installaties: een runner die is gestart met [`RTE_JOIN_TOKEN`](../customization/server.html#env_RTE_JOIN_TOKEN), of geïnstalleerd met `--join` van het installatieprogramma, presenteert het één keer en wordt ingeschakeld toegevoegd, zonder te wachten. Jointokens hebben geen pagina in de interface: een admin maakt ze via de [REST API](../api/), onder `/api/v2/runner`:

| Aanroep | Wat ze doet |
|---|---|
| `POST /api/v2/runner/jointoken` | Maakt een jointoken. De body bevat de `name`, en optioneel `expiresInHours` (geen: verloopt nooit) en `maxUses` (geen: een willekeurig aantal runners) |
| `GET /api/v2/runner/jointoken` | Toont de jointokens, de nieuwste eerst, met hun gebruik en of ze nog bruikbaar zijn; nooit de tokens zelf |
| `POST /api/v2/runner/jointoken/<id>/revoke` | Trekt het in: het voegt geen runner meer toe, en blijft in de lijst staan |
| `DELETE /api/v2/runner/jointoken/<id>` | Verwijdert het |

```bash
curl -X POST https://forms.example.com/api/v2/runner/jointoken \
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  -d '{ "name": "dmz-runners", "expiresInHours": 24, "maxUses": 5 }'
```

Het antwoord bevat het token, dat met `afj_` begint, deze ene keer: alleen de SHA-256 ervan wordt opgeslagen. Een runner die het presenteert, krijgt dezelfde referentie en runner als een runner die [vraagt om lid te worden](#asking-to-join), ingeschakeld, en de beschrijving noemt het jointoken. Vanaf dan meldt de runner zich aan met zijn eigen token, zodat het jointoken kan verlopen of worden ingetrokken zonder dat dat hem raakt. Het intrekken of verwijderen van een jointoken laat de runners staan die het heeft toegevoegd.

Een jointoken geeft een goedgekeurde runner nooit een nieuw token. Als er al een AnsibleForms-runner met die naam bestaat:

| De runner | Wat er gebeurt |
|---|---|
| Wacht op goedkeuring | Hij krijgt het nieuwe token in zijn referentie, en wacht nog steeds op de goedkeuring van een admin |
| Is goedgekeurd | Geweigerd met `409`: *runner '&lt;name&gt;' exists and is approved: a join token cannot give it a new token. Use its current RTE_TOKEN, or have an admin change the token in its credential (or remove the runner) under Connections*. Het jointoken wordt niet verbruikt |
| Komt uit de [configuratie-seed](../seed/) | Geweigerd: *runner '&lt;name&gt;' is managed by the config seed: its token is set there* |

Een runner die opnieuw met een nieuw token is geïnstalleerd, meldt zich daarom aan met het token uit zijn referentie, of een admin wijzigt dat token onder **Verbindingen > Inloggegevens**, of verwijdert de runner zodat hij als nieuwe lid wordt.

---

## Registratie in databasemodus

Een Node-runner in databasemodus, verouderd sinds 7.3.0, registreert zichzelf standaard, op zijn `RTE_URL` of anders op zijn eigen adres en poort. De worker verwijdert zo'n runner zodra hij 10 minuten lang geen heartbeat heeft geschreven. Een runner die met de hand, door de configuratie-seed of door een runner in een socketmodus is toegevoegd, wordt nooit op die manier verwijderd. [`RTE_REGISTER`](../customization/server.html#env_RTE_REGISTER), dat deze registratie in- of uitschakelt, is in 7.3.0 samen met de databasemodus verouderd: een runner in een socketmodus vraagt om lid te worden, of wordt lid met een jointoken. Om zulke runners in de tussentijd zelf te beheren, start je de runner met `RTE_REGISTER=0` en voeg je hem hier toe met type AnsibleForms, modus **Database (verouderd)**, en een AnsibleForms-referentie met zijn adres en hetzelfde token. Zie [Modi](../rte/modes.html#database-deprecated) om hem naar een socketmodus te verplaatsen.
