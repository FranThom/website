---
layout: default
title: De Node-runner
parent: AnsibleForms-runner
nav_order: 7
translated_from: 39e9885f5278f9f8bceb69c734b8b26cad757e5d
---

# De Node-runner
{: .no_toc }

De runner in Node.js: verouderd, verwijderd in 8.0 samen met de databasemodus
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor beheerders: de Node-runner draait door heel 7.x, maar een nieuwe runner is de [Runner](runner/) in Go, elke job in een container.

---

## Wat het is

De Node-runner is de controller gestart met `AF_ROLE=rte`, naast python en ansible, zonder webinterface. Hij is de eerste runner van AnsibleForms 7, en de enige die de verouderde databasemodus spreekt. Zijn image is de uitvoeringsomgeving zelf: een van de [gepubliceerde images](images.html), `ansibleforms-rte-base`, `-core` of `-full`, of een die erop is gebouwd, en elk playbook draait in zijn container als kindproces. Hij is verouderd, en wordt in 8.0 samen met de databasemodus verwijderd.

---

## Hoe hij een job draait

De Node-runner is een container die je zelf draait, naast de controller of in een ander netwerk: AnsibleForms maakt er nooit een aan. Hieronder zie je wat hij met de controller deelt, en wat er binnenin gebeurt vanaf het moment dat een formulier wordt gestart tot het proces van het playbook verdwenen is:

<div class="af-diagram" markdown="0">
<svg viewBox="0 0 760 500" role="img" aria-labelledby="afr-title afr-desc" xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:100%;height:auto;color:var(--body-text-color);font-family:inherit">
<title id="afr-title">Hoe de Node-runner een playbook draait</title>
<desc id="afr-desc">Op een containerhost of in een Kubernetes-cluster, beide beheerd door de operator, houden de controller-container en een of meer Node-runnercontainers elk één WebSocket tussen hen open, geopend door de controller (inkomend) of door de runner (uitgaand). Alleen de controller praat met de database. 1: de browser start een formulier op de controller. 2: de controller slaat de job op in de database, kiest de runner en verzegelt de geheimen van de job ervoor. 3: de controller stuurt de job over de socket. 4: de runner claimt hem en haalt de bestanden van de job op, uit zijn cache of bij de controller. 5: de runner start ansible-playbook als kindproces, één per job, tot RTE_MAX_JOBS. 6: het playbook bereikt de beheerde hosts. 7: de runner schrijft de uitvoer, de events en het einde naar zijn spool en stuurt ze over de socket; de controller slaat ze op in de database en bevestigt ze. 8: de browser volgt de job via de controller. Het volume van de controller wordt alleen met RTE_FILES=local in de runner gekoppeld.</desc>
<style>
.afr-box{fill:var(--af-accent-soft);stroke:currentColor;stroke-opacity:.45;stroke-width:1.2}
.afr-main{fill:none;stroke:var(--link-color);stroke-width:1.8}
.afr-solid{fill:var(--body-background-color)}
.afr-back{stroke-opacity:.45}
.afr-zone{fill:none;stroke:currentColor;stroke-opacity:.5;stroke-width:1.3;stroke-dasharray:7 5}
.afr-inner{fill:var(--body-background-color);stroke:currentColor;stroke-opacity:.35;stroke-width:1}
.afr-proc{fill:var(--af-accent-soft);stroke:var(--link-color);stroke-opacity:.6;stroke-width:1}
.afr-opt{stroke-dasharray:5 4}
.afr-t{fill:currentColor;font-size:13px;font-weight:600}
.afr-p{fill:currentColor;font-size:12px;font-weight:600}
.afr-s{fill:var(--af-muted);font-size:11px}
.afr-h{fill:var(--link-color);font-size:14px;font-weight:700}
.afr-line{stroke:currentColor;stroke-opacity:.6;stroke-width:1.3;fill:none}
.afr-ws{stroke:var(--link-color);stroke-width:2;fill:none}
.afr-n{fill:var(--link-color)}
.afr-nt{fill:var(--body-background-color);font-size:11px;font-weight:700}
</style>
<defs>
<marker id="afr-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="currentColor" fill-opacity=".7"/></marker>
</defs>
<rect class="afr-zone" x="165" y="20" width="425" height="380" rx="14"/>
<text class="afr-h" x="181" y="44">Containerhost of Kubernetes-cluster</text>
<text class="afr-s" x="181" y="61">door jou beheerd; een uitgaande runner kan in een ander netwerk staan</text>
<rect class="afr-box" x="12" y="106" width="118" height="64" rx="10"/>
<text class="afr-t" x="71" y="133" text-anchor="middle">Browser</text>
<text class="afr-s" x="71" y="151" text-anchor="middle">formulieren, jobs</text>
<rect class="afr-main" x="190" y="90" width="140" height="262" rx="12"/>
<text class="afr-h" x="260" y="114" text-anchor="middle">Controller</text>
<text class="afr-s" x="260" y="131" text-anchor="middle">webapp, API, worker</text>
<rect class="afr-inner" x="202" y="142" width="116" height="44" rx="8"/>
<text class="afr-t" x="260" y="161" text-anchor="middle">Runners</text>
<text class="afr-s" x="260" y="177" text-anchor="middle">verzegelen geheimen</text>
<rect class="afr-inner" x="202" y="296" width="116" height="44" rx="8"/>
<text class="afr-t" x="260" y="315" text-anchor="middle">Runner-hub</text>
<text class="afr-s" x="260" y="331" text-anchor="middle">slaat op, bevestigt</text>
<rect class="afr-main afr-solid afr-back" x="411" y="74" width="165" height="278" rx="12"/>
<rect class="afr-main afr-solid afr-back" x="403" y="82" width="165" height="278" rx="12"/>
<rect class="afr-main afr-solid" x="395" y="90" width="165" height="278" rx="12"/>
<text class="afr-h" x="477" y="114" text-anchor="middle">Node-runner</text>
<text class="afr-s" x="477" y="131" text-anchor="middle">AF_ROLE=rte, uid 1000</text>
<rect class="afr-inner" x="407" y="142" width="141" height="38" rx="8"/>
<text class="afr-t" x="469" y="160" text-anchor="middle">Jobbestanden</text>
<text class="afr-s" x="469" y="174" text-anchor="middle">gecachet op hash</text>
<rect class="afr-proc" x="407" y="206" width="141" height="28" rx="6"/>
<text class="afr-p" x="477" y="224" text-anchor="middle">ansible-playbook</text>
<rect class="afr-proc" x="407" y="242" width="141" height="28" rx="6"/>
<text class="afr-p" x="477" y="260" text-anchor="middle">ansible-playbook</text>
<rect class="afr-proc afr-opt" x="407" y="278" width="141" height="28" rx="6"/>
<text class="afr-s" x="477" y="296" text-anchor="middle">tot RTE_MAX_JOBS</text>
<rect class="afr-inner" x="407" y="318" width="141" height="40" rx="8"/>
<text class="afr-t" x="477" y="336" text-anchor="middle">Spool</text>
<text class="afr-s" x="477" y="351" text-anchor="middle">bewaard tot bevestiging</text>
<text class="afr-p" x="362" y="245" text-anchor="middle">één</text>
<text class="afr-p" x="362" y="260" text-anchor="middle">Web-</text>
<text class="afr-p" x="362" y="275" text-anchor="middle">Socket</text>
<rect class="afr-box" x="616" y="190" width="136" height="60" rx="10"/>
<text class="afr-t" x="684" y="215" text-anchor="middle">Beheerde hosts</text>
<text class="afr-s" x="684" y="233" text-anchor="middle">ssh, WinRM, APIs</text>
<rect class="afr-box afr-opt" x="616" y="276" width="136" height="74" rx="10"/>
<text class="afr-t" x="684" y="300" text-anchor="middle">Volume van de app</text>
<text class="afr-s" x="684" y="318" text-anchor="middle">playbooks, inventories</text>
<text class="afr-s" x="684" y="334" text-anchor="middle">alleen RTE_FILES=local</text>
<rect class="afr-box" x="190" y="430" width="140" height="60" rx="10"/>
<text class="afr-t" x="260" y="455" text-anchor="middle">MySQL / MariaDB</text>
<text class="afr-s" x="260" y="473" text-anchor="middle">alleen van de controller</text>
<line class="afr-line" x1="130" y1="124" x2="188" y2="124" marker-end="url(#afr-arrow)"/>
<line class="afr-line" x1="188" y1="152" x2="132" y2="152" marker-end="url(#afr-arrow)"/>
<line class="afr-ws" x1="330" y1="161" x2="393" y2="161" marker-end="url(#afr-arrow)"/>
<line class="afr-ws" x1="393" y1="338" x2="332" y2="338" marker-end="url(#afr-arrow)"/>
<line class="afr-line" x1="440" y1="180" x2="440" y2="204" marker-end="url(#afr-arrow)"/>
<line class="afr-line" x1="576" y1="220" x2="614" y2="220" marker-end="url(#afr-arrow)"/>
<line class="afr-line afr-opt" x1="576" y1="313" x2="614" y2="313" marker-start="url(#afr-arrow)" marker-end="url(#afr-arrow)"/>
<line class="afr-line" x1="225" y1="352" x2="225" y2="428" marker-end="url(#afr-arrow)"/>
<line class="afr-line" x1="295" y1="352" x2="295" y2="428" marker-end="url(#afr-arrow)"/>
<circle class="afr-n" cx="148" cy="124" r="9"/><text class="afr-nt" x="148" y="128" text-anchor="middle">1</text>
<circle class="afr-n" cx="225" cy="405" r="9"/><text class="afr-nt" x="225" y="409" text-anchor="middle">2</text>
<circle class="afr-n" cx="361" cy="161" r="9"/><text class="afr-nt" x="361" y="165" text-anchor="middle">3</text>
<circle class="afr-n" cx="532" cy="161" r="9"/><text class="afr-nt" x="532" y="165" text-anchor="middle">4</text>
<circle class="afr-n" cx="461" cy="192" r="9"/><text class="afr-nt" x="461" y="196" text-anchor="middle">5</text>
<circle class="afr-n" cx="595" cy="220" r="9"/><text class="afr-nt" x="595" y="224" text-anchor="middle">6</text>
<circle class="afr-n" cx="361" cy="338" r="9"/><text class="afr-nt" x="361" y="342" text-anchor="middle">7</text>
<circle class="afr-n" cx="295" cy="405" r="9"/><text class="afr-nt" x="295" y="409" text-anchor="middle">7</text>
<circle class="afr-n" cx="148" cy="152" r="9"/><text class="afr-nt" x="148" y="156" text-anchor="middle">8</text>
</svg>
</div>

Het diagram toont één socket per runner, welke kant hem ook opende: de controller belt een inkomende runner, een uitgaande runner belt de controller (zie [Modi](modes.html)). Zodra hij open is, gaan dezelfde berichten beide kanten op, en alleen de controller leest en schrijft de database.

**Wat erin zit.** Eén container, met wat nodig is om een playbook te draaien en niets meer:

* **De server** : dezelfde Node.js-server als de controller, gestart met `AF_ROLE=rte` (ingesteld in de image) onder `tini`
* **Weggelaten** : de webinterface, de aanmelding, de planner, de worker en elke databasemodule, die deze rol niet laadt
* **Waarop hij luistert** : zijn `PORT` (`8000`): `/live` en `/ready` voor probes en `/metrics` voor Prometheus, en bij inkomend de socket die de controller belt, `/rte/v1/socket`. Een uitgaande runner neemt geen verbinding van de controller aan
* **Python en ansible** : meegebracht door de imagelaag die je kiest (zie [De EE-images](images.html#the-ee-images))
* **De gebruiker** : de server en elk playbook draaien als `node` (uid 1000), nooit als root

**Wat hij met de controller deelt.** Zijn token, en met `RTE_FILES=local` de bestanden van de controller. Met `RTE_FILES=transfer`, de standaard, komen de playbooks en inventories met elke job mee, en heeft de runner geen gedeelde schijf nodig:

| Gedeeld met de controller | Wat de runner ermee doet |
|---|---|
| `RTE_TOKEN` | Presenteert het als hij de controller belt (uitgaand), of controleert het als de controller hem belt (inkomend). De controller bewaart dezelfde waarde in de AnsibleForms-referentie van de runner, en de geheimen van de job worden ermee verzegeld |
| Het persistente volume, `/app/dist/persistent`, alleen met `RTE_FILES=local` | De playbookmap ([`ANSIBLE_PATH`](../customization/paths.html#env_ANSIBLE_PATH)), of de playbookrepository die de worker onder [`REPO_PATH`](../customization/paths.html#env_REPO_PATH) heeft gekloond, de inventories ([`INVENTORY_PATH`](../customization/paths.html#env_INVENTORY_PATH) en de inventoryrepositories) en de uploads. De runner schrijft de extravars-bestanden van de job in de playbookmap, dus koppel die met lees- en schrijfrechten |
| De ssh-map, `/home/node/.ssh` | De privésleutel en de `known_hosts` die de ssh-verbindingen van het playbook gebruiken: koppel die van de controller, beheerd op de instellingenpagina's, of geef de runner een eigen |

De runner kloont niets: een repository bereikt hem in de bestanden van een job, of op het volume dat hij met de controller deelt. Collecties, rollen en `ansible.cfg` komen uit de image, uit de mappen `/etc/ansible/collections`, `/etc/ansible/roles` en `/etc/ansible/ansible.cfg` als je ze daar koppelt (het Docker Compose-project doet dat), of uit een `ansible.cfg` naast de playbooks.

**Het leven van een job.** De nummers hieronder zijn de nummers in het diagram, voor een playbookformulier dat vanuit de browser of de API wordt gestart:

1. **Starten** : de controller controleert het formulier en zijn waarden, bouwt de extravars en slaat de job op met status `running`. Een formulier met een [goedkeuring](../forms/approval.html) stopt hier totdat een goedkeurder het accepteert, en bereikt daarvoor geen runner
2. **De runner kiezen** : de controller neemt de runner die het formulier noemt met `runner: <name>`, anders de standaard-AnsibleForms-runner, en slaat de naam ervan op de job op. Ze lost de referenties van de job op uit de database of een [secret store](../secret-stores/), de ansible-aanmelding en het vault-wachtwoord, en verzegelt ze met AES-256-GCM onder een sleutel die is afgeleid van het token van die runner en het job-id
3. **Overdracht** : de controller-node die de socket van de runner vasthoudt, stuurt hem de job: de extravars, de opties van het formulier, de verzegelde geheimen en de hashes van de bestanden van de job. Elke controller-node mag de job starten; degene die de socket vasthoudt, stuurt hem binnen twee seconden. Een volle runner, of een die niet verbonden is, laat de job wachten, tot [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES)
4. **Claimen** : de runner antwoordt `claimed`, of `refused` als hij vol is, stopt, de geheimen niet kan openen, of de job met een ander [contract](images.html#the-contract) komt dan het zijne. Met `RTE_FILES=transfer` haalt hij de playbooks en de inventories op hun hash uit zijn cache, vraagt de controller om een hash die hij niet heeft, en pakt ze uit in een eigen map van de job
5. **Starten van het proces** : in de playbookmap (plus de `playbookSubPath` van het formulier, die moet bestaan) schrijft hij twee bestanden: `extravars_<id>.json` met de waarden van het formulier en de referenties, en een verborgen bestand met de ansible-aanmelding. Daarna start hij `ansible-playbook` als zijn eigen kindproces, zonder shell, in een eigen procesgroep, met `-e @` die bestanden, één `-i` per inventory, en de tags, limit, check, diff en verbosity van het formulier. Het vault-wachtwoord gaat via stdin naar binnen, nooit in een bestand of op de opdrachtregel, en het proces draait als `node` met een gefilterde omgeving (zie hieronder)
6. **Draaien** : het playbook maakt vanuit de container van de runner verbinding met de beheerde hosts, via ssh met de sleutel en de `known_hosts` van `/home/node/.ssh`, met `sshpass` voor een aanmelding met wachtwoord, of via de API's die de modules aanroepen. De runner, niet de controller, moet ze kunnen bereiken
7. **Uitvoer en einde** : de runner bundelt stdout en stderr elke halve seconde of per 64 KB, met de referenties gemaskeerd, en nummert elke bundel. Hij schrijft elk item naar de spool van de job op zijn schijf voordat hij het verstuurt: de uitvoer, de events, het joblog van `.joblogs/job_log_<id>.log` (elke 2 seconden), de start en het einde met de eindstatus (`success`, `failed` of `aborted`). De controller slaat elk item één keer op en bevestigt het, en de runner gooit de spool weg zodra het einde is opgeslagen. Boven [`PROCESS_MAX_BUFFER`](../customization/server.html#env_PROCESS_MAX_BUFFER) bytes op een stream (standaard 50 MB) stuurt hij niets meer, en gaat het playbook door. De controller verstuurt dan de [meldingen](../forms/notifications.html) van het formulier
8. **Volgen** : de browser praat nooit met de runner: de formulierpagina leest de job elke 2 seconden opnieuw via de controller, en de pagina Jobs volgt hem live terwijl de controller elk item opslaat

**Een verbroken socket.** Het playbook gaat door. De runner belt opnieuw (uitgaand), of een controller-node belt hem opnieuw (inkomend), en stuurt opnieuw wat de controller nog niet had bevestigd: de controller slaat over wat hij al had opgeslagen, zodat geen regel verloren gaat of twee keer wordt opgeslagen. Dat geldt zolang de socket binnen [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES) terug is, standaard 60: de controller schrijft de heartbeat van de runner alleen zolang zijn socket open is, en zodra die heartbeat ouder is dan dat, beëindigt de worker de lopende jobs van de runner als verlaten, ook als hun playbooks nog draaien, en pauzeert hij die welke [checkpoints](../jobs/pausing.html#resuming-after-a-runner-restart) bijhielden. Houd de spool ([`RTE_SPOOL_PATH`](../customization/server.html#env_RTE_SPOOL_PATH)) op een volume, zodat een herstarte runner nog verstuurt wat hij had bewaard. Een playbook dat draaide toen zijn runner herstartte, kan niet doorgaan: de controller beëindigt zijn job als verlaten wanneer de runner zonder hem terugkomt.

**Afbreken.** Een afbreking zet de afbreekvlag van de job, en de controller-node die de socket van de runner vasthoudt, stuurt binnen twee seconden `cancel`. De runner stuurt `SIGTERM` naar de procesgroep van het playbook, zodat `ansible-playbook` en elke fork die het startte samen stoppen, en de job eindigt als `aborted`. Een cancel die vóór zijn job aankomt, wordt een minuut bewaard, en de job start dan afgebroken.

**Opruimen.** Zodra het proces eindigt, wat de uitkomst ook is, verwijdert de runner beide extravars-bestanden (een formulier met `keepExtravars` houdt het zichtbare, nooit het verborgen), het artifactsbestand in `/tmp`, het joblogbestand en de eigen map met bestanden van de job. Het einde wordt één keer opgeslagen: een tweede schrijver, zoals de controller die een job laat mislukken die de runner al had beëindigd, verandert niets.

**Eén proces per job, niet één container per job.** AWX en AAP starten voor elke job een nieuwe pod of container vanuit een execution environment-image. De Node-runner start niets: zijn container draait al, en elke job is een kindproces daarin. Een job start zonder een image te pullen of een pod te schedulen, en AnsibleForms heeft geen rechten op je container-engine of cluster nodig. Daar staat tegenover dat de playbooks die op één Node-runner draaien zijn CPU, geheugen, `/tmp`, thuismap en python delen: geef de container genoeg resources voor `RTE_MAX_JOBS` playbooks met hun forks. Wijzig de image om te veranderen wat een playbook kan gebruiken, niet de job.

---

## Instellingen

Wat een runner nodig heeft, hangt af van zijn modus (zie [Modi](modes.html)). Elke runner leest deze:

| Variabele | Betekenis |
|---|---|
| [`RTE_MODE`](../customization/server.html#env_RTE_MODE) | Sinds 7.3.0: `outbound` (hij belt de controller), `inbound` (de controller belt hem) of `database` (verouderd, de standaard in heel 7.x) |
| [`RTE_TOKEN`](../customization/server.html#env_RTE_TOKEN) | Het token tussen de controller en de runner, minstens 16 tekens; zonder token weigert de runner te starten |
| [`RTE_MAX_JOBS`](../customization/server.html#env_RTE_MAX_JOBS) | Hoeveel playbooks hij tegelijk draait, standaard `10` (`0` stelt geen limiet in). Een job voor een volle runner wacht tot een playbook eindigt |
| [`RTE_DRAIN_SECONDS`](../customization/server.html#env_RTE_DRAIN_SECONDS) | Bij een stop, hoe lang hij op zijn lopende playbooks wacht, standaard `25`; de playbooks die dan nog draaien, eindigen als verlaten |
| [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES) | Gelezen door de controller-nodes en de worker, niet door de runner: hoe lang een job wacht op een volle of stoppende runner, standaard `60` |
| [`ANSIBLE_PATH`](../customization/paths.html#env_ANSIBLE_PATH), `PROCESS_MAX_BUFFER` | De playbookmap en de uitvoerlimiet: gelezen door de runner, dus stel ze in zijn omgeving in |
| `LISTEN_HOST` | Sinds 7.3.0: het adres waaraan zijn listeners binden, standaard elke interface; `127.0.0.1` als niets hem van buitenaf belt (een uitgaande runner) |

Een runner in een socketmodus, `outbound` of `inbound`, leest ook deze, en geen `DB_*` en geen `ENCRYPTION_SECRET`:

| Variabele | Betekenis |
|---|---|
| [`CONTROLLER_URL`](../customization/server.html#env_CONTROLLER_URL) | Het adres van de controller zoals mensen hem openen, zoals `https://forms.example.com`. Uitgaand: het adres dat hij belt. Inkomend: het adres van zijn ene registratieaanroep |
| [`CONTROLLER_TLS_VERIFY`](../customization/server.html#env_CONTROLLER_TLS_VERIFY) | `1` (standaard): het certificaat van de controller moet geldig zijn. `0` accepteert elk certificaat, alleen binnen één vertrouwd netwerk |
| [`RTE_NAME`](../customization/server.html#env_RTE_NAME) | De naam van zijn runner, die formulieren noemen met `runner:`. Niet ingesteld: zijn node-id, `rte-<hostname>-<port>`, dat met de container verandert: stel het in productie in |
| [`RTE_JOIN_TOKEN`](../customization/server.html#env_RTE_JOIN_TOKEN) | Optioneel, alleen de eerste keer: een jointoken, gemaakt via de API, dat zijn runner meteen goedkeurt in plaats van op een admin te wachten (zie [Jointokens](../runners/list.html#join-tokens)) |
| [`RTE_URL`](../customization/server.html#env_RTE_URL) | Inkomend, als hij vraagt om lid te worden: het adres dat de controller belt, zoals `http://rte-dmz.example.com:8000` |
| [`RTE_FILES`](../customization/server.html#env_RTE_FILES) | `transfer` (standaard): de controller stuurt de playbooks en inventories met de job mee. `local`: hij draait vanuit zijn eigen gekoppelde mappen |
| [`RTE_SPOOL_PATH`](../customization/server.html#env_RTE_SPOOL_PATH) | Waar de uitvoer, de events en het einde van elke job wachten tot de controller ze heeft opgeslagen, standaard `<persistent>/rte-spool`: houd het op een volume |
| [`RTE_CACHE_PATH`](../customization/server.html#env_RTE_CACHE_PATH) | Met `transfer`: waar de mappen die de controller stuurde worden bewaard, standaard `<persistent>/rte-files` |
| [`RTE_CACHE_MB`](../customization/server.html#env_RTE_CACHE_MB) | Met `transfer`: hoeveel ruimte die mappen mogen innemen, standaard `1024`; de mappen die het langst geleden zijn gebruikt gaan eerst, en `0` bewaart er geen |
| [`RTE_FILES_MAX_MB`](../customization/server.html#env_RTE_FILES_MAX_MB) | Gelezen door de controller, niet door de runner: de grootste map die hij met `transfer` verstuurt, standaard `512` |

`CONTROLLER_URL` en `CONTROLLER_TLS_VERIFY` zijn nieuw in 7.8.0: een runner van een oudere release leest `APP_URL` en `APP_TLS_VERIFY`. De oude namen zijn verouderd sinds 7.8.0 en verdwijnen in 8.0. Een runner leest er nog een als de nieuwe naam niet is ingesteld, met een waarschuwing bij het starten, en de nieuwe naam wint als beide zijn ingesteld.

Op een runner in een socketmodus kunnen `RTE_MAX_JOBS`, `RTE_DRAIN_SECONDS`, `RTE_FILES` en `RTE_CACHE_MB` ook op zijn runnerpagina worden ingesteld, onder het tabblad Instellingen: een waarde daar wint van de variabele, die dan alleen een leeg gelaten veld invult (zie [Het tabblad Instellingen](../runners/runner-page.html#the-settings-tab)). Een waarde buiten het bereik wordt op haar grens gebracht, en de runner meldt dat bij het starten.

Een runner in databasemodus (verouderd) leest in plaats daarvan de database-instellingen, en registreert zichzelf:

| Variabele | Betekenis |
|---|---|
| `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD` | De eigen waarden van de controller: de runner leest zijn jobs uit de database en schrijft hun uitvoer daarheen |
| [`RTE_URL`](../customization/server.html#env_RTE_URL) | Het adres waarop de controller de runner aanroept, zoals `http://rte:8000`. De runner krijgt de naam van zijn host (`rte`), zodat formulieren `runner: rte` kunnen gebruiken |
| [`RTE_REGISTER`](../customization/server.html#env_RTE_REGISTER) | Verouderd in 7.3.0, samen met de databasemodus: een runner in socketmodus wordt in plaats daarvan lid met een jointoken. `1` (standaard): de runner voegt zichzelf bij het starten toe onder **Verbindingen > Runners**, en de eerste wordt de standaardrunner. `0`: voeg hem daar zelf toe, of in de [configuratie-seed](../seed/) |
| [`ENCRYPTION_SECRET`](../customization/security.html#env_ENCRYPTION_SECRET) | De eigen waarde van de controller, alleen nodig om zichzelf te registreren (het token van de runner wordt versleuteld opgeslagen); laat het weg met `RTE_REGISTER=0` |

In databasemodus registreert de runner zonder `RTE_URL` zijn IP-adres en poort onder de naam `rte-<hostname>-<port>`, die veranderen wanneer de container opnieuw wordt aangemaakt: stel `RTE_URL` in productie in. De worker verwijdert een runner die hij zelf heeft geregistreerd 10 minuten na zijn laatste heartbeat.

---

## Hem starten

De runner draait de playbooks, dus hij heeft zijn ssh-map nodig, met de privésleutel en de `known_hosts` die de playbooks gebruiken, en een persistente map voor zijn spool en de bestanden die de controller stuurt. Kies de modus:

<div class="af-tabs" data-tab-group="rtemode">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="outbound" aria-selected="true">Uitgaand</button>
<button type="button" role="tab" class="af-tab" data-tab="inbound" aria-selected="false">Inkomend</button>
<button type="button" role="tab" class="af-tab" data-tab="database" aria-selected="false">Database (verouderd)</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="outbound" markdown="1">

Start de runner op elke host die de controller bereikt, met zijn eigen token en de naam waaronder hij in de lijst staat:

```bash
docker run -d --name rte-dmz --restart unless-stopped --stop-timeout 40 \
  -e RTE_MODE=outbound -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=rte-dmz -e RTE_TOKEN=<at least 16 characters> -e HTTPS=0 \
  -v /srv/apps/rte/persistent:/app/dist/persistent \
  -v /srv/apps/rte/ssh:/home/node/.ssh \
  ghcr.io/ansibleforms/ansibleforms-rte-full:7
```

Hij belt de controller en vraagt om lid te worden: **Verbindingen > Runners** toont de runner `rte-dmz` als wachtend op goedkeuring, en zijn log toont de vingerafdruk van zijn token. Controleer dat de beoordeling dezelfde vingerafdruk toont, en klik dan op **Goedkeuren** (zie [Een runner goedkeuren](../runners/list.html#approving-a-runner)): vanaf dan krijgt hij jobs, en meldt hij zich aan met zijn eigen `RTE_TOKEN`. Voeg voor een onbeheerde start `-e RTE_JOIN_TOKEN=<a join token, afj_...>` toe, dat hem meteen goedkeurt. Niets hoeft deze host te bereiken: publiceer geen poort. Alleen `/live`, `/ready` en `/metrics` luisteren op zijn `PORT`, voor de probes.

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="inbound" markdown="1" hidden>

Start de runner waar de controller hem bereikt. Deze draait naast de controller en draait de playbooks vanuit zijn mappen (`RTE_FILES=local`):

```bash
docker run -d --name rte --network ansibleforms --restart unless-stopped --stop-timeout 40 \
  -e RTE_MODE=inbound -e RTE_TOKEN=<at least 16 characters> \
  -e RTE_FILES=local -e PORT=8000 -e HTTPS=0 \
  -v /srv/apps/ansibleforms/persistent:/app/dist/persistent \
  -v /srv/apps/ansibleforms/ssh:/home/node/.ssh \
  ghcr.io/ansibleforms/ansibleforms-rte-full:7
```

Geef de controller daarna zijn runner: in de [configuratie-seed](../seed/), een AnsibleForms-referentie en een inkomende runner die zich ermee aanmeldt:

```yaml
credentials:
  items:
    - name: rte
      credential_type: rte
      description: The RTE_TOKEN of the rte container, and its address
      url: http://rte:8000          # where the controller dials it
      password: ${RTE_TOKEN}        # its RTE_TOKEN, from the controller's environment
runners:
  items:
    - name: rte
      type: rte
      rte_mode: inbound
      credential: rte
      is_default: true              # playbook forms that name no runner run here
```

Of voeg dezelfde twee met de hand toe: de referentie onder **Verbindingen > Inloggegevens**, type AnsibleForms, en de runner onder **Verbindingen > Runners**, type AnsibleForms, modus **Inkomend**, met die referentie. Om de runner in plaats daarvan te laten vragen om lid te worden, start je hem met `CONTROLLER_URL` en `RTE_URL`, en keur je hem goed onder **Verbindingen > Runners** (zie [Inkomend](modes.html#inbound)).

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="database" markdown="1" hidden>

Verouderd sinds 7.3.0 en verwijderd in 8.0.0. De runner draait de playbooks vanaf zijn eigen schijf, dus koppel ook het persistente volume van de controller (playbooks, repositories, uploads) en zijn ssh-map erop. Een Docker-voorbeeld, met de controller bereikbaar als `ansibleforms` op hetzelfde netwerk:

```bash
docker run -d --name rte --network ansibleforms \
  -e DB_HOST=192.168.0.1 -e DB_PORT=3306 -e DB_USER=ansibleforms -e DB_PASSWORD=<password> \
  -e ENCRYPTION_SECRET=<the controller's> -e RTE_TOKEN=<at least 16 characters> \
  -e RTE_URL=http://rte:8000 -e HTTPS=0 \
  -v /srv/apps/ansibleforms/persistent:/app/dist/persistent \
  -v /srv/apps/ansibleforms/ssh:/home/node/.ssh \
  ghcr.io/ansibleforms/ansibleforms-rte-full:7
```

</div>
</div>

Houd een inkomende runner buiten het openbare netwerk: zijn socket antwoordt iedereen die het token heeft. `docker stop` wacht maar 10 seconden voordat het een container afschiet, dus geef de runner een langere stoptime-out (`--stop-timeout`, of `stop_grace_period` in compose) of verlaag `RTE_DRAIN_SECONDS`. Kubernetes wacht standaard 30 seconden.

Het [installatieprogramma](../installation/installer.html) zet een runner op een eigen server op, de [Runner](runner/) met Docker of Podman, of een Node-runner [zonder containers](../installation/native.html), en drukt de vingerafdruk af waarmee je hem goedkeurt. Volg [Een ander datacenter](another-datacenter.html) om een runner met de hand in een ander datacenter op te zetten.

---

## Databasemodus (verouderd)

De Node-runner van 7.0 tot en met 7.2, zonder `RTE_MODE`, draait door heel 7.x en wordt in 8.0.0 verwijderd. Hij verschilt op vier punten van de stappen hierboven:

* **Hij heeft de database** : zijn `DB_*`-instellingen, en `ENCRYPTION_SECRET` als hij zichzelf registreert ([`RTE_REGISTER`](../customization/server.html#env_RTE_REGISTER))
* **De overdracht is een HTTP-aanroep** : de controller roept `POST <address>/rte/v1/jobs` aan met het token en de verzegelde geheimen, en de runner claimt de job door zijn naam erop te schrijven in de database (stappen 3 en 4)
* **Hij schrijft de uitvoer zelf** : in de database, in bundels, zonder spool (stap 7). Een afbreking bereikt hem via de afbreekvlag van de job, die hij elke 2 seconden leest, en een aanroep `/cancel`
* **Hij leest de bestanden van het volume van de controller** : hij heeft dezelfde schijf nodig als de controller, zoals bij `RTE_FILES=local`

Zijn pagina heeft geen van de velden van het [tabblad Instellingen](../runners/runner-page.html#the-settings-tab): hij leest zijn eigen variabelen. Zie [Modi](modes.html#database-deprecated) om hem naar een socketmodus te verplaatsen.
