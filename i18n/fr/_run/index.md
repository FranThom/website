---
layout: default
title: Comment s'exécute un job
nav_order: 1
permalink: /run/
translated_from: 003c147557e6e91d15e4598052ecfc9a0fdffc20
---

# Comment s'exécute un job
{: .no_toc }

D'un formulaire lancé au conteneur de l'image d'un environnement d'exécution
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour les administrateurs : où s'exécutent les jobs d'AnsibleForms, et les trois parties de cette section qui les y mènent.

---

## D'un formulaire à un conteneur

Un formulaire lancé devient un job, et le job passe par trois étapes du contrôleur jusqu'au playbook qu'il exécute :

1. **Le contrôleur** : il vérifie le formulaire, enregistre le job et le confie à un runner, celui que nomme le formulaire ou le runner par défaut de son type
2. **Le runner** : le runner propre à AnsibleForms pour les playbooks et workflows, ou AWX, AAP, Ascender, Jenkins, Rundeck ou Semaphore
3. **Le conteneur** : le runner d'AnsibleForms démarre pour le job un conteneur de l'image d'un environnement d'exécution, supprimé à sa fin

Le contrôleur n'exécute lui-même aucun playbook. Le runner Node, déprécié, exécute plutôt chaque playbook dans son propre conteneur, dont l'image est alors l'environnement d'exécution, et un runner d'un autre produit exécute ses modèles et jobs comme le fait ce produit.

---

## Sur le runner AnsibleForms

Un job de playbook sur le runner AnsibleForms, le Runner en Go, passe par ces étapes, numérotées comme dans le schéma :

<div class="af-diagram" markdown="0">
<svg viewBox="0 0 760 510" role="img" aria-labelledby="afg-title afg-desc" xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:100%;height:auto;color:var(--body-text-color);font-family:inherit">
<title id="afg-title">Comment un job s'exécute sur le runner AnsibleForms</title>
<desc id="afg-desc">Navigateur, contrôleur, runner AnsibleForms, conteneur du job, registre et hôtes gérés, avec les étapes 1 à 8 de la liste sous le schéma.</desc>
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
<text class="afg-h" x="181" y="44">Hôte de conteneurs ou cluster Kubernetes</text>
<text class="afg-s" x="181" y="61">géré par vous ; un runner sortant peut être dans un autre réseau</text>
<rect class="afg-box" x="12" y="106" width="118" height="64" rx="10"/>
<text class="afg-t" x="71" y="133" text-anchor="middle">Navigateur</text>
<text class="afg-s" x="71" y="151" text-anchor="middle">formulaires, job</text>
<rect class="afg-main" x="190" y="90" width="140" height="262" rx="12"/>
<text class="afg-h" x="260" y="114" text-anchor="middle">Contrôleur</text>
<text class="afg-s" x="260" y="131" text-anchor="middle">web, API, worker</text>
<rect class="afg-inner" x="202" y="138" width="116" height="40" rx="8"/>
<text class="afg-t" x="260" y="155" text-anchor="middle">Runners</text>
<text class="afg-s" x="260" y="170" text-anchor="middle">scellent les secrets</text>
<rect class="afg-inner" x="202" y="186" width="116" height="44" rx="8"/>
<text class="afg-t" x="260" y="205" text-anchor="middle">Hub runners</text>
<text class="afg-s" x="260" y="221" text-anchor="middle">stocke, puis acquitte</text>
<rect class="afg-main afg-solid" x="390" y="90" width="180" height="130" rx="12"/>
<text class="afg-h" x="480" y="114" text-anchor="middle">Runner AnsibleForms</text>
<text class="afg-s" x="480" y="131" text-anchor="middle">un binaire Go, uid 1000</text>
<text class="afg-s" x="480" y="146" text-anchor="middle">Docker, Podman ou Kubernetes</text>
<rect class="afg-inner" x="402" y="164" width="156" height="42" rx="8"/>
<text class="afg-t" x="480" y="182" text-anchor="middle">Spool</text>
<text class="afg-s" x="480" y="197" text-anchor="middle">gardé jusqu'à l'acquit</text>
<text class="afg-p" x="360" y="252" text-anchor="middle">un</text>
<text class="afg-p" x="360" y="267" text-anchor="middle">Web-</text>
<text class="afg-p" x="360" y="282" text-anchor="middle">Socket</text>
<rect class="afg-main afg-solid afg-back" x="406" y="248" width="164" height="144" rx="12"/>
<rect class="afg-main afg-solid afg-back" x="398" y="256" width="164" height="144" rx="12"/>
<rect class="afg-main afg-solid" x="390" y="264" width="164" height="136" rx="12"/>
<text class="afg-h" x="472" y="287" text-anchor="middle">Conteneur du job</text>
<text class="afg-s" x="472" y="303" text-anchor="middle">ou pod, un par job</text>
<rect class="afg-proc" x="402" y="313" width="140" height="28" rx="6"/>
<text class="afg-p" x="472" y="331" text-anchor="middle">ansible-playbook</text>
<text class="afg-s" x="472" y="358" text-anchor="middle">Python, ansible-core,</text>
<text class="afg-s" x="472" y="372" text-anchor="middle">collections</text>
<text class="afg-s" x="472" y="389" text-anchor="middle">supprimé à la fin</text>
<rect class="afg-box" x="600" y="236" width="152" height="60" rx="10"/>
<text class="afg-t" x="676" y="261" text-anchor="middle">Registre</text>
<text class="afg-s" x="676" y="279" text-anchor="middle">environnements</text>
<rect class="afg-box" x="600" y="326" width="152" height="60" rx="10"/>
<text class="afg-t" x="676" y="351" text-anchor="middle">Hôtes gérés</text>
<text class="afg-s" x="676" y="369" text-anchor="middle">ssh, WinRM, APIs</text>
<rect class="afg-box" x="190" y="440" width="140" height="60" rx="10"/>
<text class="afg-t" x="260" y="465" text-anchor="middle">MySQL / MariaDB</text>
<text class="afg-s" x="260" y="483" text-anchor="middle">réservé au contrôleur</text>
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

1. **Lancement** : le navigateur lance un formulaire, et le contrôleur le vérifie avec ses valeurs et enregistre le job
2. **Choix et scellement** : le contrôleur prend le runner que nomme le formulaire, sinon celui par défaut de son type, et scelle pour lui les secrets du job
3. **Remise** : le nœud du contrôleur qui tient le socket du runner lui envoie le job, avec ses fichiers et ses secrets scellés
4. **Pull** : l'image du job, un environnement d'exécution, est tirée de son registre avec l'identifiant de ce registre
5. **Démarrage** : le runner démarre un nouveau conteneur de cette image, un pod sur Kubernetes, et écrit le job sur son stdin
6. **Exécution** : dans ce conteneur, ansible-core exécute le playbook, qui atteint les hôtes gérés par ssh, WinRM ou leurs API
7. **Sortie** : le runner lit les lignes du job dans les logs du conteneur, les garde dans son spool et les envoie par le socket ; le contrôleur enregistre chacune une fois et en accuse réception
8. **Suivi** : le navigateur suit le job par le contrôleur, et le conteneur est supprimé dès la fin du job

Le runner n'atteint jamais la base de données, et le contrôleur ne parle jamais au moteur de conteneurs : voir [Runner AnsibleForms](../rte/runner/).

---

## Dans cette section

Chaque groupe de cette section couvre l'une de ces parties :

| Groupe | Ce qu'il couvre |
|---|---|
| [Runners](../runners.html) | Les types de runner, l'ajout d'un runner et l'approbation de celui qui demande à rejoindre, et les paramètres d'un runner |
| [Runner AnsibleForms](../rte/runner/) | Le runner propre à AnsibleForms : ses modes et paramètres, sur Docker, Podman ou Kubernetes, et plusieurs d'entre eux |
| [Environnements d'exécution](../runtime-environments.html) | Ce que contient l'image d'un job, sa définition dans le concepteur, le builder, les registres |
