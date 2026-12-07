---
layout: default
title: Wie ein Job läuft
nav_order: 1
permalink: /run/
translated_from: 3a457635b2564b97f6c78186139dcc5a43fe303a
---

# Wie ein Job läuft
{: .no_toc }

Vom gestarteten Formular zum Container einer Ausführungsumgebung
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für Administratoren: wo die Jobs von AnsibleForms laufen, und die drei Teile dieses Abschnitts, die sie dorthin bringen.

---

## Von einem Formular zu einem Container

Ein gestartetes Formular wird zu einem Job, und der Job geht drei Schritte vom Controller bis zum Playbook, das er ausführt:

1. **Der Controller** : Er prüft das Formular, speichert den Job und übergibt ihn einem Runner, dem vom Formular genannten oder dem Standard seines Typs
2. **Der Runner** : der eigene Runner von AnsibleForms für Playbooks und Workflows, oder AWX, AAP, Ascender, Jenkins, Rundeck oder Semaphore
3. **Der Container** : Der Runner von AnsibleForms startet für den Job einen Container mit dem Image einer Ausführungsumgebung, an seinem Ende entfernt

Der Controller führt selbst kein Playbook aus. Der veraltete Node-Runner führt stattdessen jedes Playbook in seinem eigenen Container aus, dessen Image dann die Ausführungsumgebung ist, und ein Runner eines anderen Produkts führt seine Templates und Jobs so aus, wie dieses Produkt es tut.

---

## Auf dem AnsibleForms-Runner

Ein Playbook-Job auf dem AnsibleForms-Runner, dem Runner in Go, durchläuft diese Schritte, nummeriert wie im Diagramm:

<div class="af-diagram" markdown="0">
<svg viewBox="0 0 760 510" role="img" aria-labelledby="afg-title afg-desc" xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:100%;height:auto;color:var(--body-text-color);font-family:inherit">
<title id="afg-title">Wie ein Job auf dem AnsibleForms-Runner läuft</title>
<desc id="afg-desc">Browser, Controller, AnsibleForms-Runner, Job-Container, Registry und verwaltete Hosts, mit den Schritten 1 bis 8 der Liste unter dem Diagramm.</desc>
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
<text class="afg-h" x="181" y="44">Container-Host oder Kubernetes-Cluster</text>
<text class="afg-s" x="181" y="61">von Ihnen betrieben; ein ausgehender Runner auch in anderem Netz</text>
<rect class="afg-box" x="12" y="106" width="118" height="64" rx="10"/>
<text class="afg-t" x="71" y="133" text-anchor="middle">Browser</text>
<text class="afg-s" x="71" y="151" text-anchor="middle">Formulare, Jobseite</text>
<rect class="afg-main" x="190" y="90" width="140" height="262" rx="12"/>
<text class="afg-h" x="260" y="114" text-anchor="middle">Controller</text>
<text class="afg-s" x="260" y="131" text-anchor="middle">Web-App, API, Worker</text>
<rect class="afg-inner" x="202" y="138" width="116" height="40" rx="8"/>
<text class="afg-t" x="260" y="155" text-anchor="middle">Runners</text>
<text class="afg-s" x="260" y="170" text-anchor="middle">siegeln Geheimnisse</text>
<rect class="afg-inner" x="202" y="186" width="116" height="44" rx="8"/>
<text class="afg-t" x="260" y="205" text-anchor="middle">Runner-Hub</text>
<text class="afg-s" x="260" y="221" text-anchor="middle">speichert, bestätigt</text>
<rect class="afg-main afg-solid" x="390" y="90" width="180" height="130" rx="12"/>
<text class="afg-h" x="480" y="114" text-anchor="middle">AnsibleForms-Runner</text>
<text class="afg-s" x="480" y="131" text-anchor="middle">ein Go-Binary, uid 1000</text>
<text class="afg-s" x="480" y="146" text-anchor="middle">Docker, Podman oder Kubernetes</text>
<rect class="afg-inner" x="402" y="164" width="156" height="42" rx="8"/>
<text class="afg-t" x="480" y="182" text-anchor="middle">Spool</text>
<text class="afg-s" x="480" y="197" text-anchor="middle">bis zur Bestätigung</text>
<text class="afg-p" x="360" y="252" text-anchor="middle">ein</text>
<text class="afg-p" x="360" y="267" text-anchor="middle">Web-</text>
<text class="afg-p" x="360" y="282" text-anchor="middle">Socket</text>
<rect class="afg-main afg-solid afg-back" x="406" y="248" width="164" height="144" rx="12"/>
<rect class="afg-main afg-solid afg-back" x="398" y="256" width="164" height="144" rx="12"/>
<rect class="afg-main afg-solid" x="390" y="264" width="164" height="136" rx="12"/>
<text class="afg-h" x="472" y="287" text-anchor="middle">Job-Container</text>
<text class="afg-s" x="472" y="303" text-anchor="middle">oder Pod, einer pro Job</text>
<rect class="afg-proc" x="402" y="313" width="140" height="28" rx="6"/>
<text class="afg-p" x="472" y="331" text-anchor="middle">ansible-playbook</text>
<text class="afg-s" x="472" y="358" text-anchor="middle">Python, ansible-core,</text>
<text class="afg-s" x="472" y="372" text-anchor="middle">Collections</text>
<text class="afg-s" x="472" y="389" text-anchor="middle">am Ende entfernt</text>
<rect class="afg-box" x="600" y="236" width="152" height="60" rx="10"/>
<text class="afg-t" x="676" y="261" text-anchor="middle">Registry</text>
<text class="afg-s" x="676" y="279" text-anchor="middle">Ausführungsumgebungen</text>
<rect class="afg-box" x="600" y="326" width="152" height="60" rx="10"/>
<text class="afg-t" x="676" y="351" text-anchor="middle">Verwaltete Hosts</text>
<text class="afg-s" x="676" y="369" text-anchor="middle">ssh, WinRM, APIs</text>
<rect class="afg-box" x="190" y="440" width="140" height="60" rx="10"/>
<text class="afg-t" x="260" y="465" text-anchor="middle">MySQL / MariaDB</text>
<text class="afg-s" x="260" y="483" text-anchor="middle">nur die des Controllers</text>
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

1. **Start** : der Browser startet ein Formular, der Controller prüft es und seine Werte und speichert den Job
2. **Wahl und Siegel** : der Controller nimmt den Runner, den das Formular nennt, sonst den Standard seines Typs, und versiegelt die Geheimnisse des Jobs für ihn
3. **Übergabe** : der Controller-Knoten, der den Socket des Runners hält, sendet ihm den Job, mit seinen Dateien und seinen versiegelten Geheimnissen
4. **Pull** : das Image des Jobs, eine Ausführungsumgebung, wird mit dem Login seiner Registry aus dieser Registry geholt
5. **Container** : der Runner startet einen neuen Container dieses Images, auf Kubernetes einen Pod, und schreibt den Job auf dessen stdin
6. **Ausführung** : in diesem Container führt ansible-core das Playbook aus, das die verwalteten Hosts über ssh, WinRM oder ihre APIs erreicht
7. **Ausgabe** : der Runner liest die Zeilen des Jobs aus den Logs des Containers, hält sie in seinem Spool und sendet sie über den Socket; der Controller speichert jede einmal und bestätigt sie
8. **Verfolgen** : der Browser verfolgt den Job über den Controller, und der Container wird entfernt, sobald der Job endet

Der Runner erreicht nie die Datenbank, und der Controller spricht nie mit der Container-Engine: siehe [AnsibleForms-Runner](../rte/runner/).

---

## In diesem Abschnitt

Jede Gruppe dieses Abschnitts behandelt einen dieser Teile:

| Gruppe | Inhalt |
|---|---|
| [Runner](../runners.html) | Die Runner-Typen, einen hinzufügen und einen freigeben, der beitreten will, und die Einstellungen eines Runners |
| [AnsibleForms-Runner](../rte/runner/) | Der eigene Runner von AnsibleForms: seine Modi und Einstellungen, auf Docker, Podman oder Kubernetes, und mehrere davon |
| [Ausführungsumgebungen](../runtime-environments.html) | Was das Image eines Jobs enthält, eine im Designer definieren, der Builder, die Registries |
