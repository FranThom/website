---
layout: default
title: El runner de Node
parent: Runner de AnsibleForms
nav_order: 7
translated_from: 09d7d9e2404cf1f24fd7a8d4ca61ba71a7ad3260
---

# El runner de Node
{: .no_toc }

Runner en Node.js: obsoleto, se elimina en la 8.0 con el modo base de datos
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: el runner de Node funciona durante toda la 7.x, pero un runner nuevo es el [Runner](runner/) en Go, cada trabajo en un contenedor.

---

## Qué es

El runner de Node es el controlador arrancado con `AF_ROLE=rte`, junto a python y ansible, sin interfaz web. Es el primer runner de AnsibleForms 7, y el único que habla el modo base de datos, obsoleto. Su imagen es el propio entorno de ejecución: una de las [imágenes publicadas](images.html), `ansibleforms-rte-base`, `-core` o `-full`, o una construida sobre ellas, y cada playbook se ejecuta dentro de su contenedor como proceso hijo. Está obsoleto, y se elimina en la 8.0 junto con el modo base de datos.

---

## Cómo ejecuta un trabajo

El runner de Node es un contenedor que ejecutas tú, junto al controlador o en otra red: AnsibleForms nunca crea ninguno. Aquí se recorre qué comparte con el controlador y qué ocurre dentro de él desde que se lanza un formulario hasta que el proceso del playbook desaparece:

<div class="af-diagram" markdown="0">
<svg viewBox="0 0 760 500" role="img" aria-labelledby="afr-title afr-desc" xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:100%;height:auto;color:var(--body-text-color);font-family:inherit">
<title id="afr-title">Cómo ejecuta el runner de Node un playbook</title>
<desc id="afr-desc">En un host de contenedores o en un clúster de Kubernetes, ambos gestionados por el operador, el contenedor del controlador y uno o más contenedores del runner de Node mantienen cada uno un WebSocket entre ellos, abierto por el controlador (entrante) o por el runner (saliente). Solo el controlador habla con la base de datos. 1: el navegador lanza un formulario en el controlador. 2: el controlador guarda el trabajo en la base de datos, elige el runner y sella para él los secretos del trabajo. 3: el controlador envía el trabajo por el socket. 4: el runner lo reclama y obtiene los archivos del trabajo, de su caché o del controlador. 5: el runner arranca ansible-playbook como proceso hijo, uno por trabajo, hasta RTE_MAX_JOBS. 6: el playbook llega a los hosts gestionados. 7: el runner escribe la salida, los eventos y el final en su spool y los envía por el socket; el controlador los guarda en la base de datos y confirma su recepción. 8: el navegador sigue el trabajo a través del controlador. El volumen del controlador solo se monta en el runner con RTE_FILES=local.</desc>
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
<text class="afr-h" x="181" y="44">Host de contenedores o clúster de Kubernetes</text>
<text class="afr-s" x="181" y="61">gestionado por ti; un runner saliente puede estar en otra red</text>
<rect class="afr-box" x="12" y="106" width="118" height="64" rx="10"/>
<text class="afr-t" x="71" y="133" text-anchor="middle">Navegador</text>
<text class="afr-s" x="71" y="151" text-anchor="middle">formularios, trabajo</text>
<rect class="afr-main" x="190" y="90" width="140" height="262" rx="12"/>
<text class="afr-h" x="260" y="114" text-anchor="middle">Controlador</text>
<text class="afr-s" x="260" y="131" text-anchor="middle">web, API, worker</text>
<rect class="afr-inner" x="202" y="142" width="116" height="44" rx="8"/>
<text class="afr-t" x="260" y="161" text-anchor="middle">Runners</text>
<text class="afr-s" x="260" y="177" text-anchor="middle">sellan los secretos</text>
<rect class="afr-inner" x="202" y="296" width="116" height="44" rx="8"/>
<text class="afr-t" x="260" y="315" text-anchor="middle">Hub de runners</text>
<text class="afr-s" x="260" y="331" text-anchor="middle">guarda y confirma</text>
<rect class="afr-main afr-solid afr-back" x="411" y="74" width="165" height="278" rx="12"/>
<rect class="afr-main afr-solid afr-back" x="403" y="82" width="165" height="278" rx="12"/>
<rect class="afr-main afr-solid" x="395" y="90" width="165" height="278" rx="12"/>
<text class="afr-h" x="477" y="114" text-anchor="middle">Runner de Node</text>
<text class="afr-s" x="477" y="131" text-anchor="middle">AF_ROLE=rte, uid 1000</text>
<rect class="afr-inner" x="407" y="142" width="141" height="38" rx="8"/>
<text class="afr-t" x="477" y="160" text-anchor="middle">Archivos del trabajo</text>
<text class="afr-s" x="477" y="174" text-anchor="middle">en caché por hash</text>
<rect class="afr-proc" x="407" y="206" width="141" height="28" rx="6"/>
<text class="afr-p" x="477" y="224" text-anchor="middle">ansible-playbook</text>
<rect class="afr-proc" x="407" y="242" width="141" height="28" rx="6"/>
<text class="afr-p" x="477" y="260" text-anchor="middle">ansible-playbook</text>
<rect class="afr-proc afr-opt" x="407" y="278" width="141" height="28" rx="6"/>
<text class="afr-s" x="477" y="296" text-anchor="middle">hasta RTE_MAX_JOBS</text>
<rect class="afr-inner" x="407" y="318" width="141" height="40" rx="8"/>
<text class="afr-t" x="477" y="336" text-anchor="middle">Spool</text>
<text class="afr-s" x="477" y="351" text-anchor="middle">hasta la confirmación</text>
<text class="afr-p" x="362" y="245" text-anchor="middle">un</text>
<text class="afr-p" x="362" y="260" text-anchor="middle">Web-</text>
<text class="afr-p" x="362" y="275" text-anchor="middle">Socket</text>
<rect class="afr-box" x="616" y="190" width="136" height="60" rx="10"/>
<text class="afr-t" x="684" y="215" text-anchor="middle">Hosts gestionados</text>
<text class="afr-s" x="684" y="233" text-anchor="middle">ssh, WinRM, APIs</text>
<rect class="afr-box afr-opt" x="616" y="276" width="136" height="74" rx="10"/>
<text class="afr-t" x="684" y="300" text-anchor="middle">Volumen de la app</text>
<text class="afr-s" x="684" y="318" text-anchor="middle">playbooks, inventarios</text>
<text class="afr-s" x="684" y="334" text-anchor="middle">solo RTE_FILES=local</text>
<rect class="afr-box" x="190" y="430" width="140" height="60" rx="10"/>
<text class="afr-t" x="260" y="455" text-anchor="middle">MySQL / MariaDB</text>
<text class="afr-s" x="260" y="473" text-anchor="middle">solo del controlador</text>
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

El diagrama muestra un socket por runner, lo abra quien lo abra: el controlador llama a un runner entrante, un runner saliente llama al controlador (consulta [Modos](modes.html)). Una vez abierto, los mismos mensajes van en ambos sentidos, y solo el controlador lee y escribe en la base de datos.

**Qué hay dentro.** Un contenedor, con lo necesario para ejecutar un playbook y nada más:

* **El servidor** : el mismo servidor Node.js que el controlador, arrancado con `AF_ROLE=rte` (definido en la imagen) bajo `tini`
* **Lo que se deja fuera** : la interfaz web, el inicio de sesión, el programador, el worker y todos los módulos de base de datos, que este rol no carga
* **En qué escucha** : en su `PORT` (`8000`): `/live` y `/ready` para las sondas y `/metrics` para Prometheus, y en modo entrante el socket al que llama el controlador, `/rte/v1/socket`. Un runner saliente no acepta ninguna conexión del controlador
* **Python y ansible** : los aporta la capa de imagen que elijas (consulta [Las imágenes del runner](images.html#the-rte-images))
* **El usuario** : el servidor y todos los playbooks se ejecutan como `node` (uid 1000), nunca como root

**Qué comparte con el controlador.** Su token, y con `RTE_FILES=local` los archivos del controlador. Con `RTE_FILES=transfer`, el predeterminado, los playbooks y los inventarios llegan con cada trabajo, y el runner no necesita ningún disco compartido:

| Compartido con el controlador | Qué hace el runner con ello |
|---|---|
| `RTE_TOKEN` | Lo presenta cuando llama al controlador (saliente), o lo comprueba cuando el controlador le llama (entrante). El controlador guarda el mismo valor en la credencial AnsibleForms del runner, y los secretos del trabajo se sellan con él |
| El volumen persistente, `/app/dist/persistent`, solo con `RTE_FILES=local` | La carpeta de playbooks ([`ANSIBLE_PATH`](../customization/paths.html#env_ANSIBLE_PATH)), o el repositorio de playbooks que el worker clonó en [`REPO_PATH`](../customization/paths.html#env_REPO_PATH), los inventarios ([`INVENTORY_PATH`](../customization/paths.html#env_INVENTORY_PATH) y los repositorios de inventario) y los archivos subidos. El runner escribe los archivos de extravars del trabajo en la carpeta del playbook, así que móntala en lectura y escritura |
| La carpeta ssh, `/home/node/.ssh` | La clave privada y el `known_hosts` que usan las conexiones ssh del playbook: monta la del controlador, gestionada en sus páginas de ajustes, o dale al runner la suya propia |

El runner no clona nada: un repositorio le llega en los archivos de un trabajo, o en el volumen que comparte con el controlador. Las colecciones, los roles y `ansible.cfg` vienen de la imagen, de las carpetas `/etc/ansible/collections`, `/etc/ansible/roles` y `/etc/ansible/ansible.cfg` cuando las montas ahí (el proyecto de Docker Compose lo hace), o de un `ansible.cfg` junto a los playbooks.

**La vida de un trabajo.** Los números de abajo son los del diagrama, para un formulario de playbook lanzado desde el navegador o la API:

1. **Lanzamiento** : el controlador comprueba el formulario y sus valores, construye las extravars y guarda el trabajo con estado `running`. Un formulario con [aprobación](../forms/approval.html) se detiene aquí hasta que un aprobador lo acepta, y no llega a ningún runner antes de eso
2. **Elección del runner** : el controlador toma el runner que el formulario nombra con `runner: <name>`, o si no el runner AnsibleForms predeterminado, y guarda su nombre en el trabajo. Resuelve las credenciales del trabajo desde la base de datos o un [almacén de secretos](../secret-stores/), su login de ansible y su contraseña de vault, y las sella con AES-256-GCM con una clave derivada del token de ese runner y del id del trabajo
3. **Entrega** : el nodo del controlador que tiene el socket del runner le envía el trabajo: las extravars, las opciones del formulario, los secretos sellados y los hashes de los archivos del trabajo. Cualquier nodo del controlador puede lanzar el trabajo; el que tiene el socket lo envía en dos segundos. Un runner lleno, o uno no conectado, hace esperar al trabajo, hasta [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES)
4. **Reclamación** : el runner responde `claimed`, o `refused` cuando está lleno, se está deteniendo, no puede abrir los secretos o el trabajo llega con otro [contrato](images.html#the-contract) que el suyo. Con `RTE_FILES=transfer` toma los playbooks y los inventarios de su caché por su hash, pide al controlador un hash que no tiene y los desempaqueta en una carpeta propia del trabajo
5. **Arranque** : en la carpeta del playbook (más el `playbookSubPath` del formulario, que debe existir) escribe dos archivos: `extravars_<id>.json` con los valores del formulario y las credenciales, y uno oculto con el login de ansible. Luego arranca `ansible-playbook` como proceso hijo propio, sin shell, en un grupo de procesos propio, con `-e @` esos archivos, un `-i` por inventario, y los tags, el limit, el check, el diff y la verbosidad del formulario. La contraseña de vault entra por stdin, nunca en un archivo ni en la línea de comandos, y el proceso se ejecuta como `node` con un entorno filtrado (consulta más abajo)
6. **Ejecución** : el playbook se conecta a los hosts gestionados desde el contenedor del runner, por ssh con la clave y el `known_hosts` de `/home/node/.ssh`, con `sshpass` para un login con contraseña, o por las APIs a las que llaman sus módulos. Es el runner, no el controlador, quien necesita llegar a ellos
7. **Salida y final** : el runner agrupa stdout y stderr cada medio segundo o cada 64 KB, con las credenciales enmascaradas, y numera cada lote. Escribe cada elemento en el spool del trabajo en su disco antes de enviarlo: la salida, los eventos, el log del trabajo de `.joblogs/job_log_<id>.log` (cada 2 segundos), el inicio y el final con el estado final (`success`, `failed` o `aborted`). El controlador guarda cada elemento una vez y confirma su recepción, y el runner descarta el spool una vez guardado el final. Pasados [`PROCESS_MAX_BUFFER`](../customization/server.html#env_PROCESS_MAX_BUFFER) bytes en un flujo (50 MB por defecto) no envía nada más, y el playbook continúa. Después el controlador envía las [notificaciones](../forms/notifications.html) del formulario
8. **Seguimiento** : el navegador nunca habla con el runner: la página del formulario vuelve a leer el trabajo a través del controlador cada 2 segundos, y la página Trabajos lo sigue en directo a medida que el controlador guarda cada elemento

**Un socket caído.** El playbook continúa. El runner vuelve a llamar (saliente), o un nodo del controlador vuelve a llamarle (entrante), y reenvía lo que el controlador no había confirmado: el controlador se salta lo que ya guardó, así que ninguna línea se pierde ni se guarda dos veces. Esto vale mientras el socket vuelva dentro de [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES), 60 por defecto: el controlador escribe el heartbeat del runner solo mientras su socket está abierto, y cuando ese heartbeat es más antiguo el worker da por abandonados los trabajos en ejecución del runner, aunque sus playbooks sigan corriendo, y pausa los que guardaron [checkpoints](../jobs/pausing.html#resuming-after-a-runner-restart). Mantén el spool ([`RTE_SPOOL_PATH`](../customization/server.html#env_RTE_SPOOL_PATH)) en un volumen, para que un runner reiniciado siga enviando lo que había guardado. Un playbook que estaba en ejecución cuando su runner se reinició no puede continuar: el controlador da su trabajo por abandonado cuando el runner vuelve sin él.

**Abortar.** Abortar activa el indicador de aborto del trabajo, y el nodo del controlador que tiene el socket del runner envía `cancel` en dos segundos. El runner envía `SIGTERM` al grupo de procesos del playbook, de modo que `ansible-playbook` y todos los forks que arrancó se detienen juntos, y el trabajo termina `aborted`. Un cancel que llega antes que su trabajo se conserva durante un minuto, y el trabajo arranca entonces ya abortado.

**Limpieza.** En cuanto el proceso termina, sea cual sea el resultado, el runner elimina ambos archivos de extravars (un formulario con `keepExtravars` conserva el visible, nunca el oculto), el archivo de artifacts en `/tmp`, el archivo de log del trabajo y la carpeta de archivos propia del trabajo. El final se guarda una sola vez: un segundo escritor, como el controlador marcando como fallido un trabajo que el runner ya terminó, no cambia nada.

**Un proceso por trabajo, no un contenedor por trabajo.** AWX y AAP arrancan un pod o contenedor nuevo a partir de una imagen de execution environment para cada trabajo. El runner de Node no arranca nada: su contenedor ya está en marcha, y cada trabajo es un proceso hijo dentro de él. Un trabajo arranca sin descargar una imagen ni programar un pod, y AnsibleForms no necesita permisos sobre tu motor de contenedores ni tu clúster. A cambio, los playbooks que se ejecutan en un mismo runner de Node comparten su CPU, su memoria, `/tmp`, su carpeta personal y su python: dale al contenedor recursos suficientes para `RTE_MAX_JOBS` playbooks con sus forks. Para cambiar lo que un playbook puede usar, cambia la imagen, no el trabajo.

---

## Ajustes

Lo que necesita un runner depende de su modo (consulta [Modos](modes.html)). Todos los runners leen estas variables:

| Variable | Significado |
|---|---|
| [`RTE_MODE`](../customization/server.html#env_RTE_MODE) | Desde 7.3.0: `outbound` (llama al controlador), `inbound` (el controlador le llama) o `database` (obsoleto, el predeterminado durante toda la 7.x) |
| [`RTE_TOKEN`](../customization/server.html#env_RTE_TOKEN) | El token entre el controlador y el runner, de al menos 16 caracteres; sin él, el runner se niega a arrancar |
| [`RTE_MAX_JOBS`](../customization/server.html#env_RTE_MAX_JOBS) | Cuántos playbooks ejecuta a la vez, `10` por defecto (`0` no pone límite). Un trabajo para un runner lleno espera hasta que termine un playbook |
| [`RTE_DRAIN_SECONDS`](../customization/server.html#env_RTE_DRAIN_SECONDS) | Al detenerse, cuánto espera a sus playbooks en ejecución, `25` por defecto; los que siguen en ejecución terminan entonces como abandonados |
| [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES) | La leen los nodos del controlador y el worker, no el runner: cuánto espera un trabajo a un runner lleno o que se está deteniendo, `60` por defecto |
| [`ANSIBLE_PATH`](../customization/paths.html#env_ANSIBLE_PATH), `PROCESS_MAX_BUFFER` | La carpeta de playbooks y el límite de salida: las lee el runner, así que defínelas en su entorno |
| `LISTEN_HOST` | Desde 7.3.0: la dirección en la que escuchan sus listeners, todas las interfaces por defecto; `127.0.0.1` cuando nada le llama desde fuera (un runner saliente) |

Un runner en un modo de socket, `outbound` o `inbound`, lee además estas, y ninguna `DB_*` ni `ENCRYPTION_SECRET`:

| Variable | Significado |
|---|---|
| [`CONTROLLER_URL`](../customization/server.html#env_CONTROLLER_URL) | La dirección del controlador tal como la abren los usuarios, como `https://forms.example.com`. Saliente: la dirección a la que llama. Entrante: la dirección de su única llamada de registro |
| [`CONTROLLER_TLS_VERIFY`](../customization/server.html#env_CONTROLLER_TLS_VERIFY) | `1` (predeterminado): el certificado del controlador debe ser válido. `0` acepta cualquiera, solo dentro de una red de confianza |
| [`RTE_NAME`](../customization/server.html#env_RTE_NAME) | El nombre de su runner, que los formularios usan con `runner:`. Sin definir: su id de nodo, `rte-<hostname>-<port>`, que cambia con el contenedor: defínelo en producción |
| [`RTE_JOIN_TOKEN`](../customization/server.html#env_RTE_JOIN_TOKEN) | Opcional, solo la primera vez: un token de unión, creado a través de la API, que aprueba su runner al momento en lugar de esperar a un admin (consulta [Tokens de unión](../runners/list.html#join-tokens)) |
| [`RTE_URL`](../customization/server.html#env_RTE_URL) | Entrante, cuando pide unirse: la dirección a la que llama el controlador, como `http://rte-dmz.example.com:8000` |
| [`RTE_FILES`](../customization/server.html#env_RTE_FILES) | `transfer` (predeterminado): el controlador envía los playbooks y los inventarios con el trabajo. `local`: se ejecuta desde sus propias carpetas montadas |
| [`RTE_SPOOL_PATH`](../customization/server.html#env_RTE_SPOOL_PATH) | Dónde esperan la salida, los eventos y el final de cada trabajo hasta que el controlador los guarda, `<persistent>/rte-spool` por defecto: mantenlo en un volumen |
| [`RTE_CACHE_PATH`](../customization/server.html#env_RTE_CACHE_PATH) | Con `transfer`: dónde se guardan las carpetas que envió el controlador, `<persistent>/rte-files` por defecto |
| [`RTE_CACHE_MB`](../customization/server.html#env_RTE_CACHE_MB) | Con `transfer`: cuánto pueden ocupar esas carpetas, `1024` por defecto; primero se van las usadas hace más tiempo, y `0` no conserva ninguna |
| [`RTE_FILES_MAX_MB`](../customization/server.html#env_RTE_FILES_MAX_MB) | La lee el controlador, no el runner: la carpeta más grande que envía con `transfer`, `512` por defecto |

`CONTROLLER_URL` y `CONTROLLER_TLS_VERIFY` son nuevas en la 7.8.0: un runner de una versión anterior lee `APP_URL` y `APP_TLS_VERIFY`. Los nombres antiguos están obsoletos desde la 7.8.0 y se eliminan en la 8.0. Un runner aún lee uno cuando su nombre nuevo no está definido, con un aviso al arrancar, y el nombre nuevo gana cuando están definidos los dos.

En un runner en un modo de socket, `RTE_MAX_JOBS`, `RTE_DRAIN_SECONDS`, `RTE_FILES` y `RTE_CACHE_MB` también se pueden definir en su página de runner, en la pestaña Configuración: un valor ahí prevalece sobre la variable, que entonces solo rellena un campo vacío (consulta [La pestaña Configuración](../runners/runner-page.html#the-settings-tab)). Un valor fuera de rango se lleva a su límite, y el runner lo indica al arrancar.

Un runner en modo base de datos (obsoleto) lee en su lugar los ajustes de la base de datos, y se registra a sí mismo:

| Variable | Significado |
|---|---|
| `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD` | Los mismos valores que el controlador: el runner lee sus trabajos de la base de datos y escribe ahí su salida |
| [`RTE_URL`](../customization/server.html#env_RTE_URL) | La dirección en la que el controlador llama al runner, como `http://rte:8000`. El runner toma el nombre de su host (`rte`), así que los formularios pueden usar `runner: rte` |
| [`RTE_REGISTER`](../customization/server.html#env_RTE_REGISTER) | Obsoleta en 7.3.0, junto con el modo base de datos: un runner en modo de socket se une con un token de unión. `1` (predeterminado): el runner se añade a sí mismo en **Conexiones > Runners** al arrancar, y el primero se convierte en el runner predeterminado. `0`: añádelo tú ahí, o en la [semilla de configuración](../seed/) |
| [`ENCRYPTION_SECRET`](../customization/security.html#env_ENCRYPTION_SECRET) | El mismo valor que el controlador, necesario solo para registrarse (el token del runner se guarda cifrado); omítela con `RTE_REGISTER=0` |

En modo base de datos, sin `RTE_URL` el runner registra su dirección IP y su puerto con el nombre `rte-<hostname>-<port>`, que cambian cuando se recrea el contenedor: define `RTE_URL` en producción. El worker elimina un runner que registró él mismo 10 minutos después de su último heartbeat.

---

## Arrancarlo

El runner ejecuta los playbooks, así que necesita su carpeta ssh, con la clave privada y el `known_hosts` que usan los playbooks, y una carpeta persistente para su spool y los archivos que envía el controlador. Elige el modo:

<div class="af-tabs" data-tab-group="rtemode">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="outbound" aria-selected="true">Saliente</button>
<button type="button" role="tab" class="af-tab" data-tab="inbound" aria-selected="false">Entrante</button>
<button type="button" role="tab" class="af-tab" data-tab="database" aria-selected="false">Base de datos (obsoleto)</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="outbound" markdown="1">

Arranca el runner en cualquier host que llegue al controlador, con su propio token y el nombre con el que aparece en la lista:

```bash
docker run -d --name rte-dmz --restart unless-stopped --stop-timeout 40 \
  -e RTE_MODE=outbound -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=rte-dmz -e RTE_TOKEN=<at least 16 characters> -e HTTPS=0 \
  -v /srv/apps/rte/persistent:/app/dist/persistent \
  -v /srv/apps/rte/ssh:/home/node/.ssh \
  ghcr.io/ansibleforms/ansibleforms-rte-full:7
```

Llama al controlador y pide unirse: **Conexiones > Runners** muestra el runner `rte-dmz` como pendiente de aprobación, y su log muestra la huella de su token. Comprueba que su revisión muestra la misma huella y luego pulsa **Aprobar** (consulta [Aprobar un runner](../runners/list.html#approving-a-runner)): a partir de ahí recibe trabajos, e inicia sesión con su propio `RTE_TOKEN`. Para un arranque desatendido, añade `-e RTE_JOIN_TOKEN=<a join token, afj_...>`, que lo aprueba al momento. Nada necesita llegar a este host: no publiques ningún puerto. En su `PORT` solo escuchan `/live`, `/ready` y `/metrics`, para las sondas.

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="inbound" markdown="1" hidden>

Arranca el runner donde el controlador llegue a él. Este se ejecuta junto al controlador y ejecuta los playbooks desde sus carpetas (`RTE_FILES=local`):

```bash
docker run -d --name rte --network ansibleforms --restart unless-stopped --stop-timeout 40 \
  -e RTE_MODE=inbound -e RTE_TOKEN=<at least 16 characters> \
  -e RTE_FILES=local -e PORT=8000 -e HTTPS=0 \
  -v /srv/apps/ansibleforms/persistent:/app/dist/persistent \
  -v /srv/apps/ansibleforms/ssh:/home/node/.ssh \
  ghcr.io/ansibleforms/ansibleforms-rte-full:7
```

Después dale al controlador su runner: en la [semilla de configuración](../seed/), una credencial AnsibleForms y un runner entrante que inicia sesión con ella:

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

O añade esos dos a mano: la credencial en **Conexiones > Credenciales**, tipo AnsibleForms, y el runner en **Conexiones > Runners**, tipo AnsibleForms, modo **Entrante**, con esa credencial. Para que el runner pida unirse en su lugar, arráncalo con `CONTROLLER_URL` y `RTE_URL`, y apruébalo en **Conexiones > Runners** (consulta [Entrante](modes.html#inbound)).

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="database" markdown="1" hidden>

Obsoleto desde 7.3.0 y eliminado en 8.0.0. El runner ejecuta los playbooks desde su propio disco, así que monta también en él el volumen persistente del controlador (playbooks, repositorios, archivos subidos) y su carpeta ssh. Un ejemplo con Docker, con el controlador accesible como `ansibleforms` en la misma red:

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

Mantén un runner entrante fuera de la red pública: su socket responde a cualquiera que tenga el token. `docker stop` solo espera 10 segundos antes de matar un contenedor, así que dale al runner un tiempo de parada más largo (`--stop-timeout`, o `stop_grace_period` en compose) o reduce `RTE_DRAIN_SECONDS`. Kubernetes espera 30 segundos por defecto.

El [instalador](../installation/installer.html) configura un runner en un servidor propio, el [Runner](runner/) con Docker o Podman, o un runner de Node [sin contenedores](../installation/native.html), y muestra la huella con la que aprobarlo. Para montar a mano un runner en otro centro de datos, sigue [Otro centro de datos](another-datacenter.html).

---

## Modo base de datos (obsoleto)

El runner de Node de 7.0 a 7.2, sin `RTE_MODE`, funciona durante toda la 7.x y se elimina en 8.0.0. Difiere de los pasos anteriores en cuatro aspectos:

* **Tiene acceso a la base de datos** : sus ajustes `DB_*`, y `ENCRYPTION_SECRET` cuando se registra a sí mismo ([`RTE_REGISTER`](../customization/server.html#env_RTE_REGISTER))
* **La entrega es una llamada HTTP** : el controlador llama a `POST <address>/rte/v1/jobs` con el token y los secretos sellados, y el runner reclama el trabajo escribiendo su nombre en él en la base de datos (pasos 3 y 4)
* **Escribe la salida él mismo** : en la base de datos, por lotes, sin spool (paso 7). Un aborto le llega por el indicador de aborto del trabajo, que lee cada 2 segundos, y por una llamada a `/cancel`
* **Lee los archivos del volumen del controlador** : necesita el mismo disco que el controlador, como con `RTE_FILES=local`

Su página no tiene ninguno de los campos de la [pestaña Configuración](../runners/runner-page.html#the-settings-tab): lee sus propias variables. Para pasarlo a un modo de socket, consulta [Modos](modes.html#database-deprecated).
