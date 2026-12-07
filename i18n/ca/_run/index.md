---
layout: default
title: Com s'executa una tasca
nav_order: 1
permalink: /run/
translated_from: 3a457635b2564b97f6c78186139dcc5a43fe303a
---

# Com s'executa una tasca
{: .no_toc }

D'un formulari llançat a un contenidor de la imatge d'un entorn d'execució
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a administradors: on s'executen les tasques d'AnsibleForms, i les tres parts d'aquesta secció que les hi porten.

---

## D'un formulari a un contenidor

Un formulari llançat es converteix en una tasca, i la tasca fa tres passos des del controlador fins al playbook que executa:

1. **El controlador** : comprova el formulari, desa la tasca i la lliura a un runner, el que nomena el formulari o el predeterminat del seu tipus
2. **El runner** : el runner propi d'AnsibleForms per a playbooks i workflows, o AWX, AAP, Ascender, Jenkins, Rundeck o Semaphore
3. **El contenidor** : el runner d'AnsibleForms inicia per a la tasca un contenidor de la imatge d'un entorn d'execució, que s'elimina en acabar

El controlador no executa cap playbook ell mateix. El runner de Node, obsolet, executa en canvi cada playbook al seu propi contenidor, la imatge del qual és llavors l'entorn d'execució, i un runner d'un altre producte executa les seves plantilles i tasques com ho fa aquell producte.

---

## Al runner d'AnsibleForms

Una tasca de playbook al runner d'AnsibleForms, el Runner en Go, segueix aquests passos, numerats com al diagrama:

<div class="af-diagram" markdown="0">
<svg viewBox="0 0 760 510" role="img" aria-labelledby="afg-title afg-desc" xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:100%;height:auto;color:var(--body-text-color);font-family:inherit">
<title id="afg-title">Com s'executa una tasca al runner d'AnsibleForms</title>
<desc id="afg-desc">Navegador, controlador, runner d'AnsibleForms, contenidor de la tasca, registre i hosts gestionats, amb els passos 1 a 8 de la llista sota el diagrama.</desc>
<style>
.afg-box{fill:var(--af-accent-soft);stroke:currentColor;stroke-opacity:.45;stroke-width:1.2}
.afg-main{fill:none;stroke:var(--link-color);stroke-width:1.8}
.afg-solid{fill:var(--body-background-color)}
.afg-back{stroke-opacity:.45}
.afg-zone{fill:none;stroke:currentColor;stroke-opacity:.5;stroke-width:1.3;stroke-dasharray:7 5}
.afg-inner{fill:var(--body-background-color);stroke:currentColor;stroke-opacity:.35;stroke-width:1}
.afg-proc{fill:var(--af-accent-soft);stroke:var(--link-color);stroke-opacity:.6;stroke-width:1}
.afg-opt{stroke-dasharray:5 4}
.afg-t{fill:currentColor;font-size:13px;font-weight:600}
.afg-p{fill:currentColor;font-size:12px;font-weight:600}
.afg-s{fill:var(--af-muted);font-size:11px}
.afg-h{fill:var(--link-color);font-size:14px;font-weight:700}
.afg-line{stroke:currentColor;stroke-opacity:.6;stroke-width:1.3;fill:none}
.afg-ws{stroke:var(--link-color);stroke-width:2;fill:none}
.afg-n{fill:var(--link-color)}
.afg-nt{fill:var(--body-background-color);font-size:11px;font-weight:700}
</style>
<defs>
<marker id="afg-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="currentColor" fill-opacity=".7"/></marker>
</defs>
<rect class="afg-zone" x="165" y="20" width="420" height="390" rx="14"/>
<text class="afg-h" x="181" y="44">Host de contenidors o clúster de Kubernetes</text>
<text class="afg-s" x="181" y="61">gestionat per tu; un runner sortint pot ser en una altra xarxa</text>
<rect class="afg-box" x="12" y="106" width="118" height="64" rx="10"/>
<text class="afg-t" x="71" y="133" text-anchor="middle">Navegador</text>
<text class="afg-s" x="71" y="151" text-anchor="middle">formularis, tasca</text>
<rect class="afg-main" x="190" y="90" width="140" height="262" rx="12"/>
<text class="afg-h" x="260" y="114" text-anchor="middle">Controlador</text>
<text class="afg-s" x="260" y="131" text-anchor="middle">web, API, worker</text>
<rect class="afg-inner" x="202" y="138" width="116" height="40" rx="8"/>
<text class="afg-t" x="260" y="155" text-anchor="middle">Runners</text>
<text class="afg-s" x="260" y="170" text-anchor="middle">segellen els secrets</text>
<rect class="afg-inner" x="202" y="186" width="116" height="44" rx="8"/>
<text class="afg-t" x="260" y="205" text-anchor="middle">Hub del runner</text>
<text class="afg-s" x="260" y="221" text-anchor="middle">desa i confirma</text>
<rect class="afg-main afg-solid" x="390" y="90" width="180" height="130" rx="12"/>
<text class="afg-h" x="480" y="114" text-anchor="middle">Runner d'AnsibleForms</text>
<text class="afg-s" x="480" y="131" text-anchor="middle">un binari Go, uid 1000</text>
<text class="afg-s" x="480" y="146" text-anchor="middle">Docker, Podman o Kubernetes</text>
<rect class="afg-inner" x="402" y="164" width="156" height="42" rx="8"/>
<text class="afg-t" x="480" y="182" text-anchor="middle">Spool</text>
<text class="afg-s" x="480" y="197" text-anchor="middle">fins a la confirmació</text>
<text class="afg-p" x="360" y="252" text-anchor="middle">un</text>
<text class="afg-p" x="360" y="267" text-anchor="middle">Web-</text>
<text class="afg-p" x="360" y="282" text-anchor="middle">Socket</text>
<rect class="afg-main afg-solid afg-back" x="406" y="248" width="164" height="144" rx="12"/>
<rect class="afg-main afg-solid afg-back" x="398" y="256" width="164" height="144" rx="12"/>
<rect class="afg-main afg-solid" x="390" y="264" width="164" height="136" rx="12"/>
<text class="afg-h" x="472" y="287" text-anchor="middle">Contenidor</text>
<text class="afg-s" x="472" y="303" text-anchor="middle">o pod, un per tasca</text>
<rect class="afg-proc" x="402" y="313" width="140" height="28" rx="6"/>
<text class="afg-p" x="472" y="331" text-anchor="middle">ansible-playbook</text>
<text class="afg-s" x="472" y="358" text-anchor="middle">Python, ansible-core,</text>
<text class="afg-s" x="472" y="372" text-anchor="middle">col·leccions</text>
<text class="afg-s" x="472" y="389" text-anchor="middle">s'elimina en acabar</text>
<rect class="afg-box" x="600" y="236" width="152" height="60" rx="10"/>
<text class="afg-t" x="676" y="261" text-anchor="middle">Registre</text>
<text class="afg-s" x="676" y="279" text-anchor="middle">entorns d'execució</text>
<rect class="afg-box" x="600" y="326" width="152" height="60" rx="10"/>
<text class="afg-t" x="676" y="351" text-anchor="middle">Hosts gestionats</text>
<text class="afg-s" x="676" y="369" text-anchor="middle">ssh, WinRM, APIs</text>
<rect class="afg-box" x="190" y="440" width="140" height="60" rx="10"/>
<text class="afg-t" x="260" y="465" text-anchor="middle">MySQL / MariaDB</text>
<text class="afg-s" x="260" y="483" text-anchor="middle">només del controlador</text>
<line class="afg-line" x1="130" y1="124" x2="188" y2="124" marker-end="url(#afg-arrow)"/>
<line class="afg-line" x1="188" y1="152" x2="132" y2="152" marker-end="url(#afg-arrow)"/>
<line class="afg-ws" x1="330" y1="158" x2="388" y2="158" marker-end="url(#afg-arrow)"/>
<line class="afg-ws" x1="388" y1="208" x2="332" y2="208" marker-end="url(#afg-arrow)"/>
<line class="afg-line" x1="440" y1="220" x2="440" y2="262" marker-end="url(#afg-arrow)"/>
<line class="afg-line" x1="520" y1="262" x2="520" y2="222" marker-end="url(#afg-arrow)"/>
<line class="afg-line" x1="598" y1="282" x2="572" y2="282" marker-end="url(#afg-arrow)"/>
<line class="afg-line" x1="572" y1="356" x2="598" y2="356" marker-end="url(#afg-arrow)"/>
<line class="afg-line" x1="225" y1="352" x2="225" y2="438" marker-end="url(#afg-arrow)"/>
<line class="afg-line" x1="295" y1="352" x2="295" y2="438" marker-end="url(#afg-arrow)"/>
<circle class="afg-n" cx="148" cy="124" r="9"/><text class="afg-nt" x="148" y="128" text-anchor="middle">1</text>
<circle class="afg-n" cx="225" cy="405" r="9"/><text class="afg-nt" x="225" y="409" text-anchor="middle">2</text>
<circle class="afg-n" cx="359" cy="158" r="9"/><text class="afg-nt" x="359" y="162" text-anchor="middle">3</text>
<circle class="afg-n" cx="586" cy="268" r="9"/><text class="afg-nt" x="586" y="272" text-anchor="middle">4</text>
<circle class="afg-n" cx="440" cy="241" r="9"/><text class="afg-nt" x="440" y="245" text-anchor="middle">5</text>
<circle class="afg-n" cx="586" cy="342" r="9"/><text class="afg-nt" x="586" y="346" text-anchor="middle">6</text>
<circle class="afg-n" cx="520" cy="241" r="9"/><text class="afg-nt" x="520" y="245" text-anchor="middle">7</text>
<circle class="afg-n" cx="359" cy="208" r="9"/><text class="afg-nt" x="359" y="212" text-anchor="middle">7</text>
<circle class="afg-n" cx="295" cy="405" r="9"/><text class="afg-nt" x="295" y="409" text-anchor="middle">7</text>
<circle class="afg-n" cx="148" cy="152" r="9"/><text class="afg-nt" x="148" y="156" text-anchor="middle">8</text>
</svg>
</div>

1. **Llançament** : el navegador llança un formulari, i el controlador el comprova amb els seus valors i desa la tasca
2. **Elecció i segell** : el controlador pren el runner que el formulari anomena, si no el predeterminat del seu tipus, i hi segella els secrets de la tasca
3. **Lliurament** : el node del controlador que té el socket del runner li envia la tasca, amb els seus fitxers i els seus secrets segellats
4. **Pull** : la imatge de la tasca, un entorn d'execució, es baixa del seu registre amb l'inici de sessió d'aquest registre
5. **Arrencada** : el runner arrenca un contenidor nou d'aquesta imatge, un pod a Kubernetes, i escriu la tasca al seu stdin
6. **Execució** : en aquest contenidor ansible-core executa el playbook, que arriba als hosts gestionats per ssh, WinRM o les seves API
7. **Sortida** : el runner llegeix les línies de la tasca dels logs del contenidor, les guarda al seu spool i les envia pel socket; el controlador desa cadascuna un cop i la confirma
8. **Seguiment** : el navegador segueix la tasca a través del controlador, i el contenidor s'elimina tan bon punt la tasca acaba

El runner no arriba mai a la base de dades, i el controlador no parla mai amb el motor de contenidors: vegeu [Runner d'AnsibleForms](../rte/runner/).

---

## En aquesta secció

Cada grup d'aquesta secció tracta una d'aquestes parts:

| Grup | Què hi trobaràs |
|---|---|
| [Runners](../runners.html) | Els tipus de runner, com afegir-ne un i aprovar-ne un que demana unir-se, i la configuració d'un runner |
| [Runner d'AnsibleForms](../rte/runner/) | El runner propi d'AnsibleForms: els seus modes i la seva configuració, a Docker, Podman o Kubernetes, i diversos runners |
| [Entorns d'execució](../runtime-environments.html) | Què conté la imatge d'una tasca, com definir-ne una al Dissenyador, el builder, els registres |
