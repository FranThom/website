---
layout: default
title: Come gira un job
nav_order: 1
permalink: /run/
translated_from: 3a457635b2564b97f6c78186139dcc5a43fe303a
---

# Come gira un job
{: .no_toc }

Da un modulo avviato a un container di un ambiente di esecuzione
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per gli amministratori: dove girano i job di AnsibleForms, e le tre parti di questa sezione che li portano lì.

---

## Da un modulo a un container

Un modulo avviato diventa un job, e il job compie tre passi dal controller al playbook che esegue:

1. **Il controller** : controlla il modulo, salva il job e lo consegna a un runner, quello indicato dal modulo o il predefinito del suo tipo
2. **Il runner** : il runner proprio di AnsibleForms per playbook e workflow, oppure AWX, AAP, Ascender, Jenkins, Rundeck o Semaphore
3. **Il container** : il runner di AnsibleForms avvia per il job un container dell'immagine di un ambiente di esecuzione, rimosso alla fine

Il controller non esegue da solo nessun playbook. Il runner Node, deprecato, esegue invece ogni playbook nel proprio container, la cui immagine è allora l'ambiente di esecuzione, e un runner di un altro prodotto esegue i suoi template e job come fa quel prodotto.

---

## Sul runner AnsibleForms

Un job di playbook sul runner AnsibleForms, il Runner in Go, segue questi passi, numerati come nel diagramma:

<div class="af-diagram" markdown="0">
<svg viewBox="0 0 760 510" role="img" aria-labelledby="afg-title afg-desc" xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:100%;height:auto;color:var(--body-text-color);font-family:inherit">
<title id="afg-title">Come gira un job sul runner AnsibleForms</title>
<desc id="afg-desc">Browser, controller, runner AnsibleForms, container del job, registro e host gestiti, con i passi da 1 a 8 dell'elenco sotto il diagramma.</desc>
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
<text class="afg-h" x="181" y="44">Host di container o cluster Kubernetes</text>
<text class="afg-s" x="181" y="61">gestito da te; un runner in uscita può stare in un'altra rete</text>
<rect class="afg-box" x="12" y="106" width="118" height="64" rx="10"/>
<text class="afg-t" x="71" y="133" text-anchor="middle">Browser</text>
<text class="afg-s" x="71" y="151" text-anchor="middle">moduli, pagina job</text>
<rect class="afg-main" x="190" y="90" width="140" height="262" rx="12"/>
<text class="afg-h" x="260" y="114" text-anchor="middle">Controller</text>
<text class="afg-s" x="260" y="131" text-anchor="middle">web, API, worker</text>
<rect class="afg-inner" x="202" y="138" width="116" height="40" rx="8"/>
<text class="afg-t" x="260" y="155" text-anchor="middle">Runner</text>
<text class="afg-s" x="260" y="170" text-anchor="middle">sigillano i segreti</text>
<rect class="afg-inner" x="202" y="186" width="116" height="44" rx="8"/>
<text class="afg-t" x="260" y="205" text-anchor="middle">Hub dei runner</text>
<text class="afg-s" x="260" y="221" text-anchor="middle">salva e conferma</text>
<rect class="afg-main afg-solid" x="390" y="90" width="180" height="130" rx="12"/>
<text class="afg-h" x="480" y="114" text-anchor="middle">Runner AnsibleForms</text>
<text class="afg-s" x="480" y="131" text-anchor="middle">un binario Go, uid 1000</text>
<text class="afg-s" x="480" y="146" text-anchor="middle">Docker, Podman o Kubernetes</text>
<rect class="afg-inner" x="402" y="164" width="156" height="42" rx="8"/>
<text class="afg-t" x="480" y="182" text-anchor="middle">Spool</text>
<text class="afg-s" x="480" y="197" text-anchor="middle">fino alla conferma</text>
<text class="afg-p" x="360" y="252" text-anchor="middle">un</text>
<text class="afg-p" x="360" y="267" text-anchor="middle">Web-</text>
<text class="afg-p" x="360" y="282" text-anchor="middle">Socket</text>
<rect class="afg-main afg-solid afg-back" x="406" y="248" width="164" height="144" rx="12"/>
<rect class="afg-main afg-solid afg-back" x="398" y="256" width="164" height="144" rx="12"/>
<rect class="afg-main afg-solid" x="390" y="264" width="164" height="136" rx="12"/>
<text class="afg-h" x="472" y="287" text-anchor="middle">Container del job</text>
<text class="afg-s" x="472" y="303" text-anchor="middle">o pod, uno per job</text>
<rect class="afg-proc" x="402" y="313" width="140" height="28" rx="6"/>
<text class="afg-p" x="472" y="331" text-anchor="middle">ansible-playbook</text>
<text class="afg-s" x="472" y="358" text-anchor="middle">Python, ansible-core,</text>
<text class="afg-s" x="472" y="372" text-anchor="middle">collection</text>
<text class="afg-s" x="472" y="389" text-anchor="middle">rimosso alla fine</text>
<rect class="afg-box" x="600" y="236" width="152" height="60" rx="10"/>
<text class="afg-t" x="676" y="261" text-anchor="middle">Registro</text>
<text class="afg-s" x="676" y="279" text-anchor="middle">ambienti di esecuzione</text>
<rect class="afg-box" x="600" y="326" width="152" height="60" rx="10"/>
<text class="afg-t" x="676" y="351" text-anchor="middle">Host gestiti</text>
<text class="afg-s" x="676" y="369" text-anchor="middle">ssh, WinRM, APIs</text>
<rect class="afg-box" x="190" y="440" width="140" height="60" rx="10"/>
<text class="afg-t" x="260" y="465" text-anchor="middle">MySQL / MariaDB</text>
<text class="afg-s" x="260" y="483" text-anchor="middle">solo del controller</text>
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

1. **Avvio** : il browser avvia un form, e il controller lo controlla con i suoi valori e salva il job
2. **Scelta e sigillo** : il controller prende il runner che il form nomina, altrimenti il predefinito del suo tipo, e sigilla per lui i segreti del job
3. **Consegna** : il nodo del controller che tiene il socket del runner gli invia il job, con i suoi file e i suoi segreti sigillati
4. **Pull** : l'immagine del job, un ambiente di esecuzione, viene scaricata dal suo registro con il login di quel registro
5. **Partenza** : il runner avvia un nuovo container di quell'immagine, un pod su Kubernetes, e scrive il job sul suo stdin
6. **Esecuzione** : in quel container ansible-core esegue il playbook, che raggiunge gli host gestiti via ssh, WinRM o le loro API
7. **Output** : il runner legge le righe del job dai log del container, le tiene nel suo spool e le invia sul socket; il controller salva ciascuna una volta e ne conferma la ricezione
8. **Seguito** : il browser segue il job attraverso il controller, e il container viene rimosso appena il job finisce

Il runner non raggiunge mai il database, e il controller non parla mai con il motore dei container: vedi [Runner AnsibleForms](../rte/runner/).

---

## In questa sezione

Ogni gruppo di questa sezione tratta una di queste parti:

| Gruppo | Cosa tratta |
|---|---|
| [Runner](../runners.html) | I tipi di runner, aggiungerne uno e approvarne uno che chiede di unirsi, e le impostazioni di un runner |
| [Runner AnsibleForms](../rte/runner/) | Il runner proprio di AnsibleForms: modalità e impostazioni, su Docker, Podman o Kubernetes, e più runner |
| [Ambienti di esecuzione](../runtime-environments.html) | Cosa contiene l'immagine di un job, definirne una nel Designer, il builder, i registri |
