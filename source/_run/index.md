---
layout: default
title: How a job runs
nav_order: 1
permalink: /run/
---

# How a job runs
{: .no_toc }

From a launched form to a container of an execution environment's image
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

For administrators: where the jobs of AnsibleForms run, and the three parts of this section that take them there.

---

## From a form to a container

A launched form becomes a job, and the job takes three steps from the controller to the playbook it runs:

1. **The controller** : it checks the form, stores the job and hands it to a runner, the one the form names or its type's default
2. **The runner** : AnsibleForms' own runner for playbooks and workflows, or AWX, AAP, Ascender, Jenkins, Rundeck or Semaphore
3. **The container** : AnsibleForms' runner starts a container of an execution environment's image for the job, removed at its end

The controller runs no playbook itself. The Node runner, deprecated, runs every playbook in its own container instead, whose image is then the execution environment, and a runner of another product runs its templates and jobs as that product does.

---

## On AnsibleForms' runner

A playbook job on AnsibleForms' runner, the Runner in Go, takes these steps, numbered as in the diagram:

<div class="af-diagram" markdown="0">
<svg viewBox="0 0 760 510" role="img" aria-labelledby="afg-title afg-desc" xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:100%;height:auto;color:var(--body-text-color);font-family:inherit">
<title id="afg-title">How a job runs on AnsibleForms' runner</title>
<desc id="afg-desc">Browser, controller, AnsibleForms runner, job container, registry and managed hosts, with the steps 1 to 8 of the list under the diagram.</desc>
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
<text class="afg-h" x="181" y="44">Container host or Kubernetes cluster</text>
<text class="afg-s" x="181" y="61">run by you; an outbound runner may sit in another network</text>
<rect class="afg-box" x="12" y="106" width="118" height="64" rx="10"/>
<text class="afg-t" x="71" y="133" text-anchor="middle">Browser</text>
<text class="afg-s" x="71" y="151" text-anchor="middle">forms, job page</text>
<rect class="afg-main" x="190" y="90" width="140" height="262" rx="12"/>
<text class="afg-h" x="260" y="114" text-anchor="middle">Controller</text>
<text class="afg-s" x="260" y="131" text-anchor="middle">web app, API, worker</text>
<rect class="afg-inner" x="202" y="138" width="116" height="40" rx="8"/>
<text class="afg-t" x="260" y="155" text-anchor="middle">Runners</text>
<text class="afg-s" x="260" y="170" text-anchor="middle">seal the secrets</text>
<rect class="afg-inner" x="202" y="186" width="116" height="44" rx="8"/>
<text class="afg-t" x="260" y="205" text-anchor="middle">Runner hub</text>
<text class="afg-s" x="260" y="221" text-anchor="middle">stores, then acks</text>
<rect class="afg-main afg-solid" x="390" y="90" width="180" height="130" rx="12"/>
<text class="afg-h" x="480" y="114" text-anchor="middle">AnsibleForms runner</text>
<text class="afg-s" x="480" y="131" text-anchor="middle">one Go binary, uid 1000</text>
<text class="afg-s" x="480" y="146" text-anchor="middle">Docker, Podman or Kubernetes</text>
<rect class="afg-inner" x="402" y="164" width="156" height="42" rx="8"/>
<text class="afg-t" x="480" y="182" text-anchor="middle">Spool</text>
<text class="afg-s" x="480" y="197" text-anchor="middle">kept until acked</text>
<text class="afg-p" x="360" y="252" text-anchor="middle">one</text>
<text class="afg-p" x="360" y="267" text-anchor="middle">Web-</text>
<text class="afg-p" x="360" y="282" text-anchor="middle">Socket</text>
<rect class="afg-main afg-solid afg-back" x="406" y="248" width="164" height="144" rx="12"/>
<rect class="afg-main afg-solid afg-back" x="398" y="256" width="164" height="144" rx="12"/>
<rect class="afg-main afg-solid" x="390" y="264" width="164" height="136" rx="12"/>
<text class="afg-h" x="472" y="287" text-anchor="middle">Job container</text>
<text class="afg-s" x="472" y="303" text-anchor="middle">or pod, one per job</text>
<rect class="afg-proc" x="402" y="313" width="140" height="28" rx="6"/>
<text class="afg-p" x="472" y="331" text-anchor="middle">ansible-playbook</text>
<text class="afg-s" x="472" y="358" text-anchor="middle">Python, ansible-core,</text>
<text class="afg-s" x="472" y="372" text-anchor="middle">collections</text>
<text class="afg-s" x="472" y="389" text-anchor="middle">removed when it ends</text>
<rect class="afg-box" x="600" y="236" width="152" height="60" rx="10"/>
<text class="afg-t" x="676" y="261" text-anchor="middle">Registry</text>
<text class="afg-s" x="676" y="279" text-anchor="middle">execution environments</text>
<rect class="afg-box" x="600" y="326" width="152" height="60" rx="10"/>
<text class="afg-t" x="676" y="351" text-anchor="middle">Managed hosts</text>
<text class="afg-s" x="676" y="369" text-anchor="middle">ssh, WinRM, APIs</text>
<rect class="afg-box" x="190" y="440" width="140" height="60" rx="10"/>
<text class="afg-t" x="260" y="465" text-anchor="middle">MySQL / MariaDB</text>
<text class="afg-s" x="260" y="483" text-anchor="middle">the controller's only</text>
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

1. **Launch** : the browser launches a form, and the controller checks it and its values and stores the job
2. **Choose and seal** : the controller takes the runner the form names, else its type's default, and seals the job's secrets for it
3. **Hand-over** : the controller node that holds the runner's socket sends it the job, with its files and its sealed secrets
4. **Pull** : the job's image, an execution environment, is pulled from its registry with that registry's login
5. **Start** : the runner starts a fresh container of that image, a pod on Kubernetes, and writes the job on its stdin
6. **Run** : in that container ansible-core runs the playbook, which reaches the managed hosts over ssh, WinRM or their APIs
7. **Output** : the runner reads the job's lines from the container's logs, keeps them in its spool and sends them over the socket; the controller stores each once and acknowledges it
8. **Follow** : the browser follows the job through the controller, and the container is removed once the job ends

The runner never reaches the database, and the controller never talks to the container engine: see [AnsibleForms runner](../rte/runner/).

---

## In this section

Each group of this section covers one of those parts:

| Group | What it covers |
|---|---|
| [Runners](../runners.html) | The types of runner, adding one and approving one that asks to join, and a runner's settings |
| [AnsibleForms runner](../rte/runner/) | AnsibleForms' own runner: its modes and settings, on Docker, Podman or Kubernetes, and several of them |
| [Execution environments](../runtime-environments.html) | What a job's image holds, defining one in the Designer, the builder, the registries |
