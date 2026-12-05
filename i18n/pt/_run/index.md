---
layout: default
title: Como corre uma tarefa
nav_order: 1
permalink: /run/
translated_from: 003c147557e6e91d15e4598052ecfc9a0fdffc20
---

# Como corre uma tarefa
{: .no_toc }

De um formulário lançado ao contentor de um ambiente de execução
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: onde correm as tarefas do AnsibleForms, e as três partes desta secção que as levam até lá.

---

## De um formulário a um contentor

Um formulário lançado torna-se uma tarefa, e a tarefa percorre três passos do controlador até ao playbook que corre:

1. **O controlador** : verifica o formulário, guarda a tarefa e entrega-a a um runner, o que o formulário nomeia ou o predefinido do seu tipo
2. **O runner** : o runner próprio do AnsibleForms para playbooks e workflows, ou AWX, AAP, Ascender, Jenkins, Rundeck ou Semaphore
3. **O contentor** : o runner do AnsibleForms inicia para a tarefa um contentor da imagem de um ambiente de execução, removido no fim

O controlador não corre nenhum playbook ele próprio. O runner Node, obsoleto, corre cada playbook no seu próprio contentor, cuja imagem é então o ambiente de execução, e um runner de outro produto corre os seus templates e jobs como esse produto o faz.

---

## No runner AnsibleForms

Uma tarefa de playbook no runner AnsibleForms, o Runner em Go, segue estes passos, numerados como no diagrama:

<div class="af-diagram" markdown="0">
<svg viewBox="0 0 760 510" role="img" aria-labelledby="afg-title afg-desc" xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:100%;height:auto;color:var(--body-text-color);font-family:inherit">
<title id="afg-title">Como corre uma tarefa no runner AnsibleForms</title>
<desc id="afg-desc">Navegador, controlador, runner AnsibleForms, contentor da tarefa, registo e hosts geridos, com os passos 1 a 8 da lista sob o diagrama.</desc>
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
<text class="afg-h" x="181" y="44">Host de contentores ou cluster Kubernetes</text>
<text class="afg-s" x="181" y="61">gerido por si; um runner de saída pode estar noutra rede</text>
<rect class="afg-box" x="12" y="106" width="118" height="64" rx="10"/>
<text class="afg-t" x="71" y="133" text-anchor="middle">Navegador</text>
<text class="afg-s" x="71" y="151" text-anchor="middle">formulários, tarefa</text>
<rect class="afg-main" x="190" y="90" width="140" height="262" rx="12"/>
<text class="afg-h" x="260" y="114" text-anchor="middle">Controlador</text>
<text class="afg-s" x="260" y="131" text-anchor="middle">web, API, worker</text>
<rect class="afg-inner" x="202" y="138" width="116" height="40" rx="8"/>
<text class="afg-t" x="260" y="155" text-anchor="middle">Runners</text>
<text class="afg-s" x="260" y="170" text-anchor="middle">selam os segredos</text>
<rect class="afg-inner" x="202" y="186" width="116" height="44" rx="8"/>
<text class="afg-t" x="260" y="205" text-anchor="middle">Hub de runners</text>
<text class="afg-s" x="260" y="221" text-anchor="middle">guarda e confirma</text>
<rect class="afg-main afg-solid" x="390" y="90" width="180" height="130" rx="12"/>
<text class="afg-h" x="480" y="114" text-anchor="middle">Runner AnsibleForms</text>
<text class="afg-s" x="480" y="131" text-anchor="middle">um binário Go, uid 1000</text>
<text class="afg-s" x="480" y="146" text-anchor="middle">Docker, Podman ou Kubernetes</text>
<rect class="afg-inner" x="402" y="164" width="156" height="42" rx="8"/>
<text class="afg-t" x="480" y="182" text-anchor="middle">Spool</text>
<text class="afg-s" x="480" y="197" text-anchor="middle">até à confirmação</text>
<text class="afg-p" x="360" y="252" text-anchor="middle">um</text>
<text class="afg-p" x="360" y="267" text-anchor="middle">Web-</text>
<text class="afg-p" x="360" y="282" text-anchor="middle">Socket</text>
<rect class="afg-main afg-solid afg-back" x="406" y="248" width="164" height="144" rx="12"/>
<rect class="afg-main afg-solid afg-back" x="398" y="256" width="164" height="144" rx="12"/>
<rect class="afg-main afg-solid" x="390" y="264" width="164" height="136" rx="12"/>
<text class="afg-h" x="472" y="287" text-anchor="middle">Contentor</text>
<text class="afg-s" x="472" y="303" text-anchor="middle">ou pod, um por tarefa</text>
<rect class="afg-proc" x="402" y="313" width="140" height="28" rx="6"/>
<text class="afg-p" x="472" y="331" text-anchor="middle">ansible-playbook</text>
<text class="afg-s" x="472" y="358" text-anchor="middle">Python, ansible-core,</text>
<text class="afg-s" x="472" y="372" text-anchor="middle">coleções</text>
<text class="afg-s" x="472" y="389" text-anchor="middle">removido no fim</text>
<rect class="afg-box" x="600" y="236" width="152" height="60" rx="10"/>
<text class="afg-t" x="676" y="261" text-anchor="middle">Registo</text>
<text class="afg-s" x="676" y="279" text-anchor="middle">ambientes de execução</text>
<rect class="afg-box" x="600" y="326" width="152" height="60" rx="10"/>
<text class="afg-t" x="676" y="351" text-anchor="middle">Hosts geridos</text>
<text class="afg-s" x="676" y="369" text-anchor="middle">ssh, WinRM, APIs</text>
<rect class="afg-box" x="190" y="440" width="140" height="60" rx="10"/>
<text class="afg-t" x="260" y="465" text-anchor="middle">MySQL / MariaDB</text>
<text class="afg-s" x="260" y="483" text-anchor="middle">só do controlador</text>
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

1. **Lançamento** : o navegador lança um formulário, e o controlador verifica-o com os seus valores e guarda a tarefa
2. **Escolha e selo** : o controlador toma o runner que o formulário nomeia, senão o predefinido do seu tipo, e sela para ele os segredos da tarefa
3. **Entrega** : o nó do controlador que tem o socket do runner envia-lhe a tarefa, com os seus ficheiros e os seus segredos selados
4. **Pull** : a imagem da tarefa, um ambiente de execução, é obtida do seu registo com o login desse registo
5. **Arranque** : o runner arranca um contentor novo dessa imagem, um pod no Kubernetes, e escreve a tarefa no seu stdin
6. **Execução** : nesse contentor o ansible-core corre o playbook, que chega aos hosts geridos por ssh, WinRM ou as suas APIs
7. **Saída** : o runner lê as linhas da tarefa dos logs do contentor, guarda-as no seu spool e envia-as pelo socket; o controlador guarda cada uma uma vez e confirma-a
8. **Acompanhamento** : o navegador acompanha a tarefa através do controlador, e o contentor é removido assim que a tarefa termina

O runner nunca chega à base de dados, e o controlador nunca fala com o motor de contentores: veja [Runner AnsibleForms](../rte/runner/).

---

## Nesta secção

Cada grupo desta secção trata de uma dessas partes:

| Grupo | O que abrange |
|---|---|
| [Runners](../runners.html) | Os tipos de runner, adicionar um e aprovar um que pede para aderir, e as definições de um runner |
| [Runner AnsibleForms](../rte/runner/) | O runner próprio do AnsibleForms: os seus modos e definições, em Docker, Podman ou Kubernetes, e vários deles |
| [Ambientes de execução](../runtime-environments.html) | O que contém a imagem de uma tarefa, defini-la no Designer, o builder, os registos |
