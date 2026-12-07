---
layout: default
title: Hoe een job draait
nav_order: 1
permalink: /run/
translated_from: 3a457635b2564b97f6c78186139dcc5a43fe303a
---

# Hoe een job draait
{: .no_toc }

Van een gestart formulier tot een container van een uitvoeringsomgeving
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor beheerders: waar de jobs van AnsibleForms draaien, en de drie delen van deze sectie die ze daarheen brengen.

---

## Van een formulier naar een container

Een gestart formulier wordt een job, en de job zet drie stappen van de controller naar het playbook dat hij draait:

1. **De controller** : hij controleert het formulier, slaat de job op en geeft hem aan een runner, die het formulier noemt of de standaard van zijn type
2. **De runner** : de eigen runner van AnsibleForms voor playbooks en workflows, of AWX, AAP, Ascender, Jenkins, Rundeck of Semaphore
3. **De container** : de runner van AnsibleForms start voor de job een container met het image van een uitvoeringsomgeving, verwijderd aan het einde

De controller draait zelf geen playbook. De Node-runner, verouderd, draait in plaats daarvan elk playbook in zijn eigen container, waarvan het image dan de uitvoeringsomgeving is, en een runner van een ander product draait zijn templates en jobs zoals dat product dat doet.

---

## Op de AnsibleForms-runner

Een playbookjob op de AnsibleForms-runner, de Runner in Go, doorloopt deze stappen, genummerd zoals in het diagram:

<div class="af-diagram" markdown="0">
<svg viewBox="0 0 760 510" role="img" aria-labelledby="afg-title afg-desc" xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:100%;height:auto;color:var(--body-text-color);font-family:inherit">
<title id="afg-title">Hoe een job draait op de AnsibleForms-runner</title>
<desc id="afg-desc">Browser, controller, AnsibleForms-runner, jobcontainer, registry en beheerde hosts, met de stappen 1 tot 8 van de lijst onder het diagram.</desc>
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
<text class="afg-h" x="181" y="44">Containerhost of Kubernetes-cluster</text>
<text class="afg-s" x="181" y="61">door jou beheerd; een uitgaande runner kan in een ander netwerk staan</text>
<rect class="afg-box" x="12" y="106" width="118" height="64" rx="10"/>
<text class="afg-t" x="71" y="133" text-anchor="middle">Browser</text>
<text class="afg-s" x="71" y="151" text-anchor="middle">formulieren, jobs</text>
<rect class="afg-main" x="190" y="90" width="140" height="262" rx="12"/>
<text class="afg-h" x="260" y="114" text-anchor="middle">Controller</text>
<text class="afg-s" x="260" y="131" text-anchor="middle">webapp, API, worker</text>
<rect class="afg-inner" x="202" y="138" width="116" height="40" rx="8"/>
<text class="afg-t" x="260" y="155" text-anchor="middle">Runners</text>
<text class="afg-s" x="260" y="170" text-anchor="middle">verzegelen geheimen</text>
<rect class="afg-inner" x="202" y="186" width="116" height="44" rx="8"/>
<text class="afg-t" x="260" y="205" text-anchor="middle">Runner-hub</text>
<text class="afg-s" x="260" y="221" text-anchor="middle">slaat op, bevestigt</text>
<rect class="afg-main afg-solid" x="390" y="90" width="180" height="130" rx="12"/>
<text class="afg-h" x="480" y="114" text-anchor="middle">AnsibleForms-runner</text>
<text class="afg-s" x="480" y="131" text-anchor="middle">één Go-binary, uid 1000</text>
<text class="afg-s" x="480" y="146" text-anchor="middle">Docker, Podman of Kubernetes</text>
<rect class="afg-inner" x="402" y="164" width="156" height="42" rx="8"/>
<text class="afg-t" x="480" y="182" text-anchor="middle">Spool</text>
<text class="afg-s" x="480" y="197" text-anchor="middle">bewaard tot bevestiging</text>
<text class="afg-p" x="360" y="252" text-anchor="middle">één</text>
<text class="afg-p" x="360" y="267" text-anchor="middle">Web-</text>
<text class="afg-p" x="360" y="282" text-anchor="middle">Socket</text>
<rect class="afg-main afg-solid afg-back" x="406" y="248" width="164" height="144" rx="12"/>
<rect class="afg-main afg-solid afg-back" x="398" y="256" width="164" height="144" rx="12"/>
<rect class="afg-main afg-solid" x="390" y="264" width="164" height="136" rx="12"/>
<text class="afg-h" x="472" y="287" text-anchor="middle">Jobcontainer</text>
<text class="afg-s" x="472" y="303" text-anchor="middle">of pod, één per job</text>
<rect class="afg-proc" x="402" y="313" width="140" height="28" rx="6"/>
<text class="afg-p" x="472" y="331" text-anchor="middle">ansible-playbook</text>
<text class="afg-s" x="472" y="358" text-anchor="middle">Python, ansible-core,</text>
<text class="afg-s" x="472" y="372" text-anchor="middle">collecties</text>
<text class="afg-s" x="472" y="389" text-anchor="middle">weg als hij klaar is</text>
<rect class="afg-box" x="600" y="236" width="152" height="60" rx="10"/>
<text class="afg-t" x="676" y="261" text-anchor="middle">Registry</text>
<text class="afg-s" x="676" y="279" text-anchor="middle">uitvoeringsomgevingen</text>
<rect class="afg-box" x="600" y="326" width="152" height="60" rx="10"/>
<text class="afg-t" x="676" y="351" text-anchor="middle">Beheerde hosts</text>
<text class="afg-s" x="676" y="369" text-anchor="middle">ssh, WinRM, APIs</text>
<rect class="afg-box" x="190" y="440" width="140" height="60" rx="10"/>
<text class="afg-t" x="260" y="465" text-anchor="middle">MySQL / MariaDB</text>
<text class="afg-s" x="260" y="483" text-anchor="middle">alleen van de controller</text>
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

1. **Start** : de browser start een formulier, en de controller controleert het met zijn waarden en slaat de job op
2. **Keuze en zegel** : de controller neemt de runner die het formulier noemt, anders de standaard van zijn type, en verzegelt de geheimen van de job voor hem
3. **Overdracht** : de controllernode die de socket van de runner houdt, stuurt hem de job, met zijn bestanden en zijn verzegelde geheimen
4. **Pull** : de image van de job, een uitvoeringsomgeving, wordt uit zijn registry gehaald met de login van die registry
5. **Container** : de runner start een nieuwe container van die image, een pod op Kubernetes, en schrijft de job op zijn stdin
6. **Uitvoering** : in die container voert ansible-core het playbook uit, dat de beheerde hosts bereikt via ssh, WinRM of hun API's
7. **Uitvoer** : de runner leest de regels van de job uit de logs van de container, houdt ze in zijn spool en stuurt ze over de socket; de controller slaat elke regel één keer op en bevestigt hem
8. **Volgen** : de browser volgt de job via de controller, en de container wordt verwijderd zodra de job eindigt

De runner bereikt nooit de database, en de controller praat nooit met de container-engine: zie [AnsibleForms-runner](../rte/runner/).

---

## In deze sectie

Elke groep van deze sectie behandelt een van die delen:

| Groep | Wat er aan bod komt |
|---|---|
| [Runners](../runners.html) | De typen runners, er een toevoegen en er een goedkeuren die vraagt om lid te worden, en de instellingen van een runner |
| [AnsibleForms-runner](../rte/runner/) | De eigen runner van AnsibleForms: zijn modi en instellingen, op Docker, Podman of Kubernetes, en meerdere ervan |
| [Uitvoeringsomgevingen](../runtime-environments.html) | Wat het image van een job bevat, er een definiëren in de Designer, de builder, de registries |
