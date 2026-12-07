---
layout: default
title: Cómo se ejecuta un trabajo
nav_order: 1
permalink: /run/
translated_from: 3a457635b2564b97f6c78186139dcc5a43fe303a
---

# Cómo se ejecuta un trabajo
{: .no_toc }

De un formulario lanzado a un contenedor con un entorno de ejecución
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: dónde se ejecutan los trabajos de AnsibleForms, y las tres partes de esta sección que los llevan hasta allí.

---

## De un formulario a un contenedor

Un formulario lanzado se convierte en un trabajo, y el trabajo da tres pasos desde el controlador hasta el playbook que ejecuta:

1. **El controlador** : comprueba el formulario, guarda el trabajo y lo entrega a un runner, el que nombra el formulario o el predeterminado de su tipo
2. **El runner** : el runner propio de AnsibleForms para playbooks y workflows, o AWX, AAP, Ascender, Jenkins, Rundeck o Semaphore
3. **El contenedor** : el runner de AnsibleForms arranca para el trabajo un contenedor de la imagen de un entorno de ejecución, que se elimina al terminar

El controlador no ejecuta ningún playbook por sí mismo. El runner de Node, obsoleto, ejecuta en cambio cada playbook en su propio contenedor, cuya imagen es entonces el entorno de ejecución, y un runner de otro producto ejecuta sus plantillas y sus jobs como lo hace ese producto.

---

## En el runner de AnsibleForms

Un trabajo de playbook en el runner de AnsibleForms, el Runner en Go, sigue estos pasos, numerados como en el diagrama:

<div class="af-diagram" markdown="0">
<svg viewBox="0 0 760 510" role="img" aria-labelledby="afg-title afg-desc" xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:100%;height:auto;color:var(--body-text-color);font-family:inherit">
<title id="afg-title">Cómo se ejecuta un trabajo en el runner de AnsibleForms</title>
<desc id="afg-desc">Navegador, controlador, runner de AnsibleForms, contenedor del trabajo, registro y hosts gestionados, con los pasos 1 a 8 de la lista bajo el diagrama.</desc>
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
<text class="afg-h" x="181" y="44">Host de contenedores o clúster de Kubernetes</text>
<text class="afg-s" x="181" y="61">gestionado por ti; un runner saliente puede estar en otra red</text>
<rect class="afg-box" x="12" y="106" width="118" height="64" rx="10"/>
<text class="afg-t" x="71" y="133" text-anchor="middle">Navegador</text>
<text class="afg-s" x="71" y="151" text-anchor="middle">formularios, trabajo</text>
<rect class="afg-main" x="190" y="90" width="140" height="262" rx="12"/>
<text class="afg-h" x="260" y="114" text-anchor="middle">Controlador</text>
<text class="afg-s" x="260" y="131" text-anchor="middle">web, API, worker</text>
<rect class="afg-inner" x="202" y="138" width="116" height="40" rx="8"/>
<text class="afg-t" x="260" y="155" text-anchor="middle">Runners</text>
<text class="afg-s" x="260" y="170" text-anchor="middle">sellan los secretos</text>
<rect class="afg-inner" x="202" y="186" width="116" height="44" rx="8"/>
<text class="afg-t" x="260" y="205" text-anchor="middle">Hub de runners</text>
<text class="afg-s" x="260" y="221" text-anchor="middle">guarda y confirma</text>
<rect class="afg-main afg-solid" x="390" y="90" width="180" height="130" rx="12"/>
<text class="afg-h" x="480" y="114" text-anchor="middle">Runner de AnsibleForms</text>
<text class="afg-s" x="480" y="131" text-anchor="middle">un binario Go, uid 1000</text>
<text class="afg-s" x="480" y="146" text-anchor="middle">Docker, Podman o Kubernetes</text>
<rect class="afg-inner" x="402" y="164" width="156" height="42" rx="8"/>
<text class="afg-t" x="480" y="182" text-anchor="middle">Spool</text>
<text class="afg-s" x="480" y="197" text-anchor="middle">hasta la confirmación</text>
<text class="afg-p" x="360" y="252" text-anchor="middle">un</text>
<text class="afg-p" x="360" y="267" text-anchor="middle">Web-</text>
<text class="afg-p" x="360" y="282" text-anchor="middle">Socket</text>
<rect class="afg-main afg-solid afg-back" x="406" y="248" width="164" height="144" rx="12"/>
<rect class="afg-main afg-solid afg-back" x="398" y="256" width="164" height="144" rx="12"/>
<rect class="afg-main afg-solid" x="390" y="264" width="164" height="136" rx="12"/>
<text class="afg-h" x="472" y="287" text-anchor="middle">Contenedor</text>
<text class="afg-s" x="472" y="303" text-anchor="middle">o pod, uno por trabajo</text>
<rect class="afg-proc" x="402" y="313" width="140" height="28" rx="6"/>
<text class="afg-p" x="472" y="331" text-anchor="middle">ansible-playbook</text>
<text class="afg-s" x="472" y="358" text-anchor="middle">Python, ansible-core,</text>
<text class="afg-s" x="472" y="372" text-anchor="middle">colecciones</text>
<text class="afg-s" x="472" y="389" text-anchor="middle">se elimina al terminar</text>
<rect class="afg-box" x="600" y="236" width="152" height="60" rx="10"/>
<text class="afg-t" x="676" y="261" text-anchor="middle">Registro</text>
<text class="afg-s" x="676" y="279" text-anchor="middle">entornos de ejecución</text>
<rect class="afg-box" x="600" y="326" width="152" height="60" rx="10"/>
<text class="afg-t" x="676" y="351" text-anchor="middle">Hosts gestionados</text>
<text class="afg-s" x="676" y="369" text-anchor="middle">ssh, WinRM, APIs</text>
<rect class="afg-box" x="190" y="440" width="140" height="60" rx="10"/>
<text class="afg-t" x="260" y="465" text-anchor="middle">MySQL / MariaDB</text>
<text class="afg-s" x="260" y="483" text-anchor="middle">solo del controlador</text>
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

1. **Lanzamiento** : el navegador lanza un formulario, y el controlador lo comprueba con sus valores y guarda el trabajo
2. **Elección y sellado** : el controlador toma el runner que nombra el formulario, si no el predeterminado de su tipo, y sella para él los secretos del trabajo
3. **Entrega** : el nodo del controlador que tiene el socket del runner le envía el trabajo, con sus archivos y sus secretos sellados
4. **Pull** : la imagen del trabajo, un entorno de ejecución, se descarga de su registro con el inicio de sesión de ese registro
5. **Arranque** : el runner arranca un contenedor nuevo de esa imagen, un pod en Kubernetes, y escribe el trabajo en su stdin
6. **Ejecución** : en ese contenedor ansible-core ejecuta el playbook, que llega a los hosts gestionados por ssh, WinRM o sus API
7. **Salida** : el runner lee las líneas del trabajo de los logs del contenedor, las guarda en su spool y las envía por el socket; el controlador guarda cada una una vez y la confirma
8. **Seguimiento** : el navegador sigue el trabajo a través del controlador, y el contenedor se elimina en cuanto el trabajo termina

El runner nunca llega a la base de datos, y el controlador nunca habla con el motor de contenedores: consulta [Runner de AnsibleForms](../rte/runner/).

---

## En esta sección

Cada grupo de esta sección trata una de esas partes:

| Grupo | Qué trata |
|---|---|
| [Runners](../runners.html) | Los tipos de runner, añadir uno y aprobar uno que pide unirse, y los ajustes de un runner |
| [Runner de AnsibleForms](../rte/runner/) | El runner propio de AnsibleForms: sus modos y ajustes, en Docker, Podman o Kubernetes, y varios de ellos |
| [Entornos de ejecución](../runtime-environments.html) | Qué contiene la imagen de un trabajo, definir una en el Diseñador, el builder, los registros |
