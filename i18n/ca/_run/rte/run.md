---
layout: default
title: El runner de Node
parent: Runner d'AnsibleForms
nav_order: 7
translated_from: 09d7d9e2404cf1f24fd7a8d4ca61ba71a7ad3260
---

# El runner de Node
{: .no_toc }

El runner en Node.js: obsolet, s'elimina a la 8.0 amb el mode base de dades
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a administradors: el runner de Node funciona durant tota la 7.x, però un runner nou és el [Runner](runner/) en Go, cada tasca en un contenidor.

---

## Què és

El runner de Node és el controlador iniciat amb `AF_ROLE=rte`, al costat de python i ansible, sense interfície web. És el primer runner d'AnsibleForms 7, i l'únic que parla el mode base de dades obsolet. La seva imatge és el mateix entorn d'execució: una de les [imatges publicades](images.html), `ansibleforms-rte-base`, `-core` o `-full`, o una construïda a partir d'elles, i cada playbook s'executa dins del seu contenidor com a procés fill. És obsolet, i s'elimina a la 8.0 juntament amb el mode base de dades.

---

## Com executa una tasca

El runner de Node és un contenidor que executes tu mateix, al costat del controlador o en una altra xarxa: AnsibleForms mai no en crea cap. Aquí es repassa què comparteix amb el controlador i què hi passa a dins des del moment que es llança un formulari fins que el procés del playbook desapareix:

<div class="af-diagram" markdown="0">
<svg viewBox="0 0 760 500" role="img" aria-labelledby="afr-title afr-desc" xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:100%;height:auto;color:var(--body-text-color);font-family:inherit">
<title id="afr-title">Com executa un playbook el runner de Node</title>
<desc id="afr-desc">En un host de contenidors o en un clúster de Kubernetes, tots dos gestionats per l'operador, el contenidor del controlador i un o més contenidors del runner de Node mantenen cadascun un WebSocket entre ells, obert pel controlador (entrant) o pel runner (sortint). Només el controlador parla amb la base de dades. 1: el navegador llança un formulari al controlador. 2: el controlador desa la tasca a la base de dades, tria el runner i hi segella els secrets de la tasca. 3: el controlador envia la tasca pel sòcol. 4: el runner la reclama i obté els fitxers de la tasca, de la seva memòria cau o del controlador. 5: el runner inicia ansible-playbook com a procés fill, un per tasca, fins a RTE_MAX_JOBS. 6: el playbook arriba als hosts gestionats. 7: el runner escriu la sortida, els esdeveniments i el final al seu spool i els envia pel sòcol; el controlador els desa a la base de dades i en confirma la recepció. 8: el navegador segueix la tasca a través del controlador. El volum del controlador només es munta al runner amb RTE_FILES=local.</desc>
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
<text class="afr-h" x="181" y="44">Host de contenidors o clúster de Kubernetes</text>
<text class="afr-s" x="181" y="61">gestionat per tu; un runner sortint pot ser en una altra xarxa</text>
<rect class="afr-box" x="12" y="106" width="118" height="64" rx="10"/>
<text class="afr-t" x="71" y="133" text-anchor="middle">Navegador</text>
<text class="afr-s" x="71" y="151" text-anchor="middle">formularis, tasca</text>
<rect class="afr-main" x="190" y="90" width="140" height="262" rx="12"/>
<text class="afr-h" x="260" y="114" text-anchor="middle">Controlador</text>
<text class="afr-s" x="260" y="131" text-anchor="middle">web, API, worker</text>
<rect class="afr-inner" x="202" y="142" width="116" height="44" rx="8"/>
<text class="afr-t" x="260" y="161" text-anchor="middle">Runners</text>
<text class="afr-s" x="260" y="177" text-anchor="middle">segellen els secrets</text>
<rect class="afr-inner" x="202" y="296" width="116" height="44" rx="8"/>
<text class="afr-t" x="260" y="315" text-anchor="middle">Hub del runner</text>
<text class="afr-s" x="260" y="331" text-anchor="middle">desa i confirma</text>
<rect class="afr-main afr-solid afr-back" x="411" y="74" width="165" height="278" rx="12"/>
<rect class="afr-main afr-solid afr-back" x="403" y="82" width="165" height="278" rx="12"/>
<rect class="afr-main afr-solid" x="395" y="90" width="165" height="278" rx="12"/>
<text class="afr-h" x="477" y="114" text-anchor="middle">Runner de Node</text>
<text class="afr-s" x="477" y="131" text-anchor="middle">AF_ROLE=rte, uid 1000</text>
<rect class="afr-inner" x="407" y="142" width="141" height="38" rx="8"/>
<text class="afr-t" x="477" y="160" text-anchor="middle">Fitxers de la tasca</text>
<text class="afr-s" x="477" y="174" text-anchor="middle">en memòria cau per hash</text>
<rect class="afr-proc" x="407" y="206" width="141" height="28" rx="6"/>
<text class="afr-p" x="477" y="224" text-anchor="middle">ansible-playbook</text>
<rect class="afr-proc" x="407" y="242" width="141" height="28" rx="6"/>
<text class="afr-p" x="477" y="260" text-anchor="middle">ansible-playbook</text>
<rect class="afr-proc afr-opt" x="407" y="278" width="141" height="28" rx="6"/>
<text class="afr-s" x="477" y="296" text-anchor="middle">fins a RTE_MAX_JOBS</text>
<rect class="afr-inner" x="407" y="318" width="141" height="40" rx="8"/>
<text class="afr-t" x="477" y="336" text-anchor="middle">Spool</text>
<text class="afr-s" x="477" y="351" text-anchor="middle">fins a la confirmació</text>
<text class="afr-p" x="362" y="245" text-anchor="middle">un</text>
<text class="afr-p" x="362" y="260" text-anchor="middle">Web-</text>
<text class="afr-p" x="362" y="275" text-anchor="middle">Socket</text>
<rect class="afr-box" x="616" y="190" width="136" height="60" rx="10"/>
<text class="afr-t" x="684" y="215" text-anchor="middle">Hosts gestionats</text>
<text class="afr-s" x="684" y="233" text-anchor="middle">ssh, WinRM, APIs</text>
<rect class="afr-box afr-opt" x="616" y="276" width="136" height="74" rx="10"/>
<text class="afr-t" x="684" y="300" text-anchor="middle">Volum de l'app</text>
<text class="afr-s" x="684" y="318" text-anchor="middle">playbooks, inventaris</text>
<text class="afr-s" x="684" y="334" text-anchor="middle">només RTE_FILES=local</text>
<rect class="afr-box" x="190" y="430" width="140" height="60" rx="10"/>
<text class="afr-t" x="260" y="455" text-anchor="middle">MySQL / MariaDB</text>
<text class="afr-s" x="260" y="473" text-anchor="middle">només del controlador</text>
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
<circle class="afr-n" cx="548" cy="142" r="9"/><text class="afr-nt" x="548" y="146" text-anchor="middle">4</text>
<circle class="afr-n" cx="461" cy="192" r="9"/><text class="afr-nt" x="461" y="196" text-anchor="middle">5</text>
<circle class="afr-n" cx="595" cy="220" r="9"/><text class="afr-nt" x="595" y="224" text-anchor="middle">6</text>
<circle class="afr-n" cx="361" cy="338" r="9"/><text class="afr-nt" x="361" y="342" text-anchor="middle">7</text>
<circle class="afr-n" cx="295" cy="405" r="9"/><text class="afr-nt" x="295" y="409" text-anchor="middle">7</text>
<circle class="afr-n" cx="148" cy="152" r="9"/><text class="afr-nt" x="148" y="156" text-anchor="middle">8</text>
</svg>
</div>

El diagrama mostra un sòcol per runner, l'obri qui l'obri: el controlador truca a un runner entrant, un runner sortint truca al controlador (vegeu [Modes](modes.html)). Un cop obert, hi circulen els mateixos missatges en tots dos sentits, i només el controlador llegeix i escriu la base de dades.

**Què hi ha a dins.** Un contenidor, amb el que cal per executar un playbook i res més:

* **El servidor** : el mateix servidor Node.js que el controlador, iniciat amb `AF_ROLE=rte` (definit a la imatge) sota `tini`
* **El que queda fora** : la interfície web, l'inici de sessió, el planificador, el worker i tots els mòduls de base de dades, que aquest rol no carrega
* **On escolta** : al seu `PORT` (`8000`): `/live` i `/ready` per a les sondes i `/metrics` per a Prometheus, i en mode entrant el sòcol al qual truca el controlador, `/rte/v1/socket`. Un runner sortint no accepta cap connexió del controlador
* **Python i ansible** : els aporta la capa d'imatge que triïs (vegeu [Les imatges de l'RTE](images.html#the-rte-images))
* **L'usuari** : el servidor i tots els playbooks s'executen com a `node` (uid 1000), mai com a root

**Què comparteix amb el controlador.** El seu token, i amb `RTE_FILES=local` els fitxers del controlador. Amb `RTE_FILES=transfer`, el predeterminat, els playbooks i els inventaris arriben amb cada tasca, i el runner no necessita cap disc compartit:

| Compartit amb el controlador | Què en fa el runner |
|---|---|
| `RTE_TOKEN` | El presenta quan truca al controlador (sortint), o el comprova quan el controlador li truca (entrant). El controlador té el mateix valor a la credencial AnsibleForms del runner, i els secrets de la tasca es segellen amb ell |
| El volum persistent, `/app/dist/persistent`, només amb `RTE_FILES=local` | La carpeta de playbooks ([`ANSIBLE_PATH`](../customization/paths.html#env_ANSIBLE_PATH)), o el repositori de playbooks que el worker ha clonat sota [`REPO_PATH`](../customization/paths.html#env_REPO_PATH), els inventaris ([`INVENTORY_PATH`](../customization/paths.html#env_INVENTORY_PATH) i els repositoris d'inventari) i els fitxers pujats. El runner escriu els fitxers d'extravars de la tasca a la carpeta del playbook, així que munta-la en lectura i escriptura |
| La carpeta ssh, `/home/node/.ssh` | La clau privada i el `known_hosts` que fan servir les connexions ssh del playbook: munta la del controlador, gestionada a les seves pàgines de configuració, o dona al runner la seva pròpia |

El runner no clona res: un repositori li arriba als fitxers d'una tasca, o al volum que comparteix amb el controlador. Les col·leccions, els rols i `ansible.cfg` vénen de la imatge, de les carpetes `/etc/ansible/collections`, `/etc/ansible/roles` i `/etc/ansible/ansible.cfg` quan les hi muntes (el projecte Docker Compose ho fa), o d'un `ansible.cfg` al costat dels playbooks.

**La vida d'una tasca.** Els números de sota són els del diagrama, per a un formulari de playbook llançat des del navegador o l'API:

1. **Llançament** : el controlador comprova el formulari i els seus valors, construeix les extravars i desa la tasca amb l'estat `running`. Un formulari amb una [aprovació](../forms/approval.html) s'atura aquí fins que un aprovador l'accepta, i abans no arriba a cap runner
2. **Tria del runner** : el controlador pren el runner que el formulari nomena amb `runner: <name>`, o si no el runner d'AnsibleForms predeterminat, i en desa el nom a la tasca. Resol les credencials de la tasca a partir de la base de dades o d'un [magatzem de secrets](../secret-stores/), el seu accés d'ansible i la seva contrasenya de vault, i les segella amb AES-256-GCM sota una clau derivada del token d'aquell runner i de l'id de la tasca
3. **Lliurament** : el node del controlador que té el sòcol del runner li envia la tasca: les extravars, les opcions del formulari, els secrets segellats i els hashes dels fitxers de la tasca. Qualsevol node del controlador pot llançar la tasca; el que té el sòcol l'envia en menys de dos segons. Un runner ple, o un que no està connectat, fa esperar la tasca, fins a [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES)
4. **Reclamació** : el runner respon `claimed`, o `refused` quan està ple, s'està aturant, no pot obrir els secrets, o la tasca arriba amb un altre [contracte](images.html#the-contract) que el seu. Amb `RTE_FILES=transfer` pren els playbooks i els inventaris de la seva memòria cau pel seu hash, demana al controlador un hash que no té, i els desempaqueta en una carpeta pròpia de la tasca
5. **Inici** : a la carpeta del playbook (més el `playbookSubPath` del formulari, que ha d'existir) escriu dos fitxers: `extravars_<id>.json` amb els valors del formulari i les credencials, i un d'ocult amb l'accés d'ansible. Després inicia `ansible-playbook` com a procés fill seu, sense shell, en un grup de processos propi, amb `-e @` aquests fitxers, un `-i` per inventari, i els tags, el limit, el check, el diff i la verbositat del formulari. La contrasenya de vault entra per stdin, mai en un fitxer ni a la línia d'ordres, i el procés s'executa com a `node` amb un entorn filtrat (vegeu més avall)
6. **Execució** : el playbook es connecta als hosts gestionats des del contenidor del runner, per ssh amb la clau i el `known_hosts` de `/home/node/.ssh`, amb `sshpass` per a un accés amb contrasenya, o per les API que criden els seus mòduls. És el runner, no el controlador, qui hi ha d'arribar
7. **Sortida i final** : el runner agrupa stdout i stderr cada mig segon o cada 64 KB, amb les credencials emmascarades, i numera cada lot. Escriu cada element a l'spool de la tasca al seu disc abans d'enviar-lo: la sortida, els esdeveniments, el registre de la tasca de `.joblogs/job_log_<id>.log` (cada 2 segons), l'inici i el final amb l'estat final (`success`, `failed` o `aborted`). El controlador desa cada element una sola vegada i en confirma la recepció, i el runner descarta l'spool un cop desat el final. Passats [`PROCESS_MAX_BUFFER`](../customization/server.html#env_PROCESS_MAX_BUFFER) bytes en un flux (50 MB per defecte) ja no n'envia més, i el playbook continua. El controlador envia llavors les [notificacions](../forms/notifications.html) del formulari
8. **Seguiment** : el navegador mai no parla amb el runner: la pàgina del formulari torna a llegir la tasca a través del controlador cada 2 segons, i la pàgina Tasques la segueix en directe a mesura que el controlador desa cada element

**Un sòcol que cau.** El playbook continua. El runner torna a trucar (sortint), o un node del controlador hi torna a trucar (entrant), i torna a enviar el que el controlador no havia confirmat: el controlador salta el que ja havia desat, de manera que no es perd ni es desa dues vegades cap línia. Això val mentre el sòcol torni dins de [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES), 60 per defecte: el controlador escriu el heartbeat del runner només mentre el seu sòcol està obert, i quan aquest heartbeat és més antic que això el worker acaba les tasques en execució del runner com a abandonades, encara que els seus playbooks continuïn funcionant, i posa en pausa les que han desat [punts de control](../jobs/pausing.html#resuming-after-a-runner-restart). Mantén l'spool ([`RTE_SPOOL_PATH`](../customization/server.html#env_RTE_SPOOL_PATH)) en un volum, perquè un runner reiniciat encara enviï el que havia conservat. Un playbook que s'estava executant quan el seu runner s'ha reiniciat no pot continuar: el controlador n'acaba la tasca com a abandonada quan el runner torna sense ell.

**Avortament.** Un avortament activa l'indicador d'avortament de la tasca, i el node del controlador que té el sòcol del runner envia `cancel` en menys de dos segons. El runner envia `SIGTERM` al grup de processos del playbook, de manera que `ansible-playbook` i tots els forks que ha iniciat s'aturen alhora, i la tasca acaba `aborted`. Una cancel·lació que arriba abans que la seva tasca es conserva durant un minut, i llavors la tasca comença avortada.

**Neteja.** Tan bon punt el procés acaba, sigui quin sigui el resultat, el runner elimina els dos fitxers d'extravars (un formulari amb `keepExtravars` conserva el visible, mai l'ocult), el fitxer d'artefactes de `/tmp`, el fitxer de registre de la tasca i la carpeta de fitxers pròpia de la tasca. El final es desa una sola vegada: un segon escriptor, com ara el controlador fent fallar una tasca que el runner ja ha acabat, no canvia res.

**Un procés per tasca, no un contenidor per tasca.** AWX i AAP inicien un pod o un contenidor nou a partir d'una imatge d'execution environment per a cada tasca. El runner de Node no inicia res: el seu contenidor ja està en marxa, i cada tasca és un procés fill a dins seu. Una tasca comença sense descarregar cap imatge ni planificar cap pod, i AnsibleForms no necessita cap permís sobre el teu motor de contenidors o el teu clúster. A canvi, els playbooks que s'executen en un runner de Node en comparteixen la CPU, la memòria, `/tmp`, la carpeta personal i python: dona al contenidor prou recursos per a `RTE_MAX_JOBS` playbooks amb els seus forks. Per canviar el que pot fer servir un playbook, canvia la imatge, no la tasca.

---

## Ajustos

El que necessita un runner depèn del seu mode (vegeu [Modes](modes.html)). Tots els runners llegeixen aquests:

| Variable | Significat |
|---|---|
| [`RTE_MODE`](../customization/server.html#env_RTE_MODE) | Des de la 7.3.0: `outbound` (truca al controlador), `inbound` (el controlador li truca) o `database` (obsolet, el predeterminat durant tota la 7.x) |
| [`RTE_TOKEN`](../customization/server.html#env_RTE_TOKEN) | El token entre el controlador i el runner, d'almenys 16 caràcters; el runner es nega a arrencar sense ell |
| [`RTE_MAX_JOBS`](../customization/server.html#env_RTE_MAX_JOBS) | Quants playbooks executa alhora, `10` per defecte (`0` no posa cap límit). Una tasca per a un runner ple espera fins que acaba un playbook |
| [`RTE_DRAIN_SECONDS`](../customization/server.html#env_RTE_DRAIN_SECONDS) | En aturar-se, quant de temps espera els seus playbooks en execució, `25` per defecte; els que encara s'executen llavors acaben com a abandonats |
| [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES) | La llegeixen els nodes del controlador i el worker, no el runner: quant de temps espera una tasca un runner ple o que s'està aturant, `60` per defecte |
| [`ANSIBLE_PATH`](../customization/paths.html#env_ANSIBLE_PATH), `PROCESS_MAX_BUFFER` | La carpeta de playbooks i el límit de sortida: les llegeix el runner, així que defineix-les al seu entorn |
| `LISTEN_HOST` | Des de la 7.3.0: l'adreça on escolten els seus listeners, totes les interfícies per defecte; `127.0.0.1` quan res no li truca des de fora (un runner sortint) |

Un runner en un mode de sòcol, `outbound` o `inbound`, també llegeix aquests, i cap `DB_*` ni cap `ENCRYPTION_SECRET`:

| Variable | Significat |
|---|---|
| [`CONTROLLER_URL`](../customization/server.html#env_CONTROLLER_URL) | L'adreça del controlador tal com l'obre la gent, com ara `https://forms.example.com`. Sortint: l'adreça a la qual truca. Entrant: l'adreça de la seva única crida de registre |
| [`CONTROLLER_TLS_VERIFY`](../customization/server.html#env_CONTROLLER_TLS_VERIFY) | `1` (predeterminat): el certificat del controlador ha de ser vàlid. `0` n'accepta qualsevol, només dins d'una xarxa de confiança |
| [`RTE_NAME`](../customization/server.html#env_RTE_NAME) | El nom del seu runner, el que els formularis nomenen amb `runner:`. Si no es defineix: el seu id de node, `rte-<hostname>-<port>`, que canvia amb el contenidor: defineix-lo en producció |
| [`RTE_JOIN_TOKEN`](../customization/server.html#env_RTE_JOIN_TOKEN) | Opcional, només la primera vegada: un token d'unió, creat a través de l'API, que aprova el seu runner a l'instant en lloc d'esperar un admin (vegeu [Tokens d'unió](../runners/list.html#join-tokens)) |
| [`RTE_URL`](../customization/server.html#env_RTE_URL) | Entrant, quan demana unir-se: l'adreça a la qual truca el controlador, com ara `http://rte-dmz.example.com:8000` |
| [`RTE_FILES`](../customization/server.html#env_RTE_FILES) | `transfer` (predeterminat): el controlador envia els playbooks i els inventaris amb la tasca. `local`: s'executa des de les seves pròpies carpetes muntades |
| [`RTE_SPOOL_PATH`](../customization/server.html#env_RTE_SPOOL_PATH) | On esperen la sortida, els esdeveniments i el final de cada tasca fins que el controlador els ha desat, `<persistent>/rte-spool` per defecte: mantén-lo en un volum |
| [`RTE_CACHE_PATH`](../customization/server.html#env_RTE_CACHE_PATH) | Amb `transfer`: on es conserven les carpetes que ha enviat el controlador, `<persistent>/rte-files` per defecte |
| [`RTE_CACHE_MB`](../customization/server.html#env_RTE_CACHE_MB) | Amb `transfer`: quant poden ocupar aquestes carpetes, `1024` per defecte; primer surten les que fa més temps que no es fan servir, i `0` no en conserva cap |
| [`RTE_FILES_MAX_MB`](../customization/server.html#env_RTE_FILES_MAX_MB) | La llegeix el controlador, no el runner: la carpeta més gran que envia amb `transfer`, `512` per defecte |

`CONTROLLER_URL` i `CONTROLLER_TLS_VERIFY` són noves a la 7.8.0: un runner d'una versió anterior llegeix `APP_URL` i `APP_TLS_VERIFY`. Els noms antics són obsolets des de la 7.8.0 i s'eliminen a la 8.0. Un runner encara en llegeix un quan el seu nom nou no està definit, amb un avís en arrencar, i el nom nou guanya quan tots dos estan definits.

En un runner en un mode de sòcol, `RTE_MAX_JOBS`, `RTE_DRAIN_SECONDS`, `RTE_FILES` i `RTE_CACHE_MB` també es poden definir a la seva pàgina de runner, a la pestanya Configuració: un valor definit allà guanya a la variable, que llavors només omple un camp deixat buit (vegeu [La pestanya Configuració](../runners/runner-page.html#the-settings-tab)). Un valor fora de rang es porta al seu límit, i el runner ho indica quan arrenca.

Un runner en mode base de dades (obsolet) llegeix en canvi els ajustos de la base de dades, i es registra ell mateix:

| Variable | Significat |
|---|---|
| `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD` | Els mateixos valors que el controlador: el runner llegeix les seves tasques de la base de dades i hi escriu la sortida |
| [`RTE_URL`](../customization/server.html#env_RTE_URL) | L'adreça on el controlador crida el runner, com ara `http://rte:8000`. El runner rep el nom del seu host (`rte`), de manera que els formularis poden fer servir `runner: rte` |
| [`RTE_REGISTER`](../customization/server.html#env_RTE_REGISTER) | Obsolet a la 7.3.0, juntament amb el mode base de dades: un runner en mode de sòcol s'uneix amb un token d'unió. `1` (predeterminat): el runner s'afegeix ell mateix a **Connexions > Runners** en arrencar, i el primer passa a ser el runner predeterminat. `0`: afegeix-lo tu mateix allà, o a la [llavor de configuració](../seed/) |
| [`ENCRYPTION_SECRET`](../customization/security.html#env_ENCRYPTION_SECRET) | El mateix valor que el controlador, necessari només per registrar-se ell mateix (el token del runner es desa xifrat); deixa'l fora amb `RTE_REGISTER=0` |

En mode base de dades, sense `RTE_URL` el runner registra la seva adreça IP i el seu port amb el nom `rte-<hostname>-<port>`, que canvien quan es recrea el contenidor: defineix `RTE_URL` en producció. El worker elimina un runner que s'ha registrat ell mateix 10 minuts després del seu darrer heartbeat.

---

## Iniciar-lo

El runner executa els playbooks, així que necessita la seva carpeta ssh, amb la clau privada i el `known_hosts` que fan servir els playbooks, i una carpeta persistent per al seu spool i els fitxers que envia el controlador. Tria el mode:

<div class="af-tabs" data-tab-group="rtemode">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="outbound" aria-selected="true">Sortint</button>
<button type="button" role="tab" class="af-tab" data-tab="inbound" aria-selected="false">Entrant</button>
<button type="button" role="tab" class="af-tab" data-tab="database" aria-selected="false">Base de dades (obsolet)</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="outbound" markdown="1">

Inicia el runner en qualsevol host que arribi al controlador, amb el seu propi token i el nom amb què apareix a la llista:

```bash
docker run -d --name rte-dmz --restart unless-stopped --stop-timeout 40 \
  -e RTE_MODE=outbound -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=rte-dmz -e RTE_TOKEN=<at least 16 characters> -e HTTPS=0 \
  -v /srv/apps/rte/persistent:/app/dist/persistent \
  -v /srv/apps/rte/ssh:/home/node/.ssh \
  ghcr.io/ansibleforms/ansibleforms-rte-full:7
```

Truca al controlador i demana unir-se: **Connexions > Runners** mostra el runner `rte-dmz` pendent d'aprovació, i el seu registre mostra l'empremta del seu token. Comprova que la revisió mostra la mateixa empremta, i després fes clic a **Aprova** (vegeu [Aprovar un runner](../runners/list.html#approving-a-runner)): a partir d'aleshores rep tasques, i inicia sessió amb el seu propi `RTE_TOKEN`. Per a un inici desatès, afegeix `-e RTE_JOIN_TOKEN=<a join token, afj_...>`, que l'aprova a l'instant. Res no ha d'arribar a aquest host: no publiquis cap port. Al seu `PORT` només escolten `/live`, `/ready` i `/metrics`, per a les sondes.

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="inbound" markdown="1" hidden>

Inicia el runner on hi arribi el controlador. Aquest s'executa al costat del controlador i executa els playbooks des de les seves carpetes (`RTE_FILES=local`):

```bash
docker run -d --name rte --network ansibleforms --restart unless-stopped --stop-timeout 40 \
  -e RTE_MODE=inbound -e RTE_TOKEN=<at least 16 characters> \
  -e RTE_FILES=local -e PORT=8000 -e HTTPS=0 \
  -v /srv/apps/ansibleforms/persistent:/app/dist/persistent \
  -v /srv/apps/ansibleforms/ssh:/home/node/.ssh \
  ghcr.io/ansibleforms/ansibleforms-rte-full:7
```

Després dona al controlador el seu runner: a la [llavor de configuració](../seed/), una credencial AnsibleForms i un runner entrant que hi inicia sessió:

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

O afegeix aquests dos a mà: la credencial a **Connexions > Credencials**, de tipus AnsibleForms, i el runner a **Connexions > Runners**, de tipus AnsibleForms, mode **Entrant**, amb aquesta credencial. Per deixar que el runner demani unir-se, inicia'l amb `CONTROLLER_URL` i `RTE_URL`, i aprova'l a **Connexions > Runners** (vegeu [Entrant](modes.html#inbound)).

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="database" markdown="1" hidden>

Obsolet des de la 7.3.0 i eliminat a la 8.0.0. El runner executa els playbooks des del seu propi disc, així que munta-hi també el volum persistent del controlador (playbooks, repositoris, fitxers pujats) i la seva carpeta ssh. Un exemple amb Docker, amb el controlador accessible com a `ansibleforms` a la mateixa xarxa:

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

Mantén un runner entrant fora de la xarxa pública: el seu sòcol respon a qualsevol que tingui el token. `docker stop` només espera 10 segons abans de matar un contenidor, així que dona al runner un temps d'aturada més llarg (`--stop-timeout`, o `stop_grace_period` a compose) o redueix `RTE_DRAIN_SECONDS`. Kubernetes espera 30 segons per defecte.

L'[instal·lador](../installation/installer.html) configura un runner en un servidor propi, el [Runner](runner/) amb Docker o Podman, o un runner de Node [sense contenidors](../installation/native.html), i mostra l'empremta amb què s'ha d'aprovar. Per configurar a mà un runner en un altre centre de dades, segueix [Un altre centre de dades](another-datacenter.html).

---

## Mode base de dades (obsolet)

El runner de Node de la 7.0 a la 7.2, sense `RTE_MODE`, funciona durant tota la 7.x i s'elimina a la 8.0.0. Es diferencia dels passos de més amunt en quatre punts:

* **Té la base de dades** : els seus ajustos `DB_*`, i `ENCRYPTION_SECRET` quan es registra ell mateix ([`RTE_REGISTER`](../customization/server.html#env_RTE_REGISTER))
* **El lliurament és una crida HTTP** : el controlador crida `POST <address>/rte/v1/jobs` amb el token i els secrets segellats, i el runner reclama la tasca escrivint-hi el seu nom a la base de dades (passos 3 i 4)
* **Escriu ell mateix la sortida** : a la base de dades, per lots, sense spool (pas 7). Un avortament li arriba per l'indicador d'avortament de la tasca, que llegeix cada 2 segons, i per una crida `/cancel`
* **Llegeix els fitxers del volum del controlador** : necessita el mateix disc que el controlador, com amb `RTE_FILES=local`

La seva pàgina no té cap dels camps de la [pestanya Configuració](../runners/runner-page.html#the-settings-tab): llegeix les seves pròpies variables. Per passar-lo a un mode de sòcol, vegeu [Modes](modes.html#database-deprecated).
