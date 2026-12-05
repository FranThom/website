---
layout: default
title: Cómo funciona
nav_order: 2
translated_from: afe682d33f3cbbc1748917c8a035793e1b6e74fe
---

# Cómo funciona
{: .no_toc }

Las partes de una instalación, qué ocurre en un lanzamiento y dónde se guardan los datos
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Arquitectura

El controlador es un servidor Node.js que sirve la aplicación web y una API REST, respaldado por una base de datos MySQL. Lee los formularios de archivos YAML y no ejecuta nada por sí mismo: entrega cada trabajo a un [runner](runners.html). Un playbook va a un [runner de AnsibleForms](rte/runner/), que ejecuta `ansible-playbook` en un contenedor propio para cada trabajo, a partir de la imagen de un [entorno de ejecución](runtime-environments.html), y una plantilla o un job va a AWX, AAP, Ascender, Semaphore, Rundeck o Jenkins:

<div class="af-diagram" markdown="0">
<svg viewBox="0 0 760 640" role="img" aria-labelledby="afd-title afd-desc" xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:100%;height:auto;color:var(--body-text-color);font-family:inherit">
<title id="afd-title">Arquitectura de AnsibleForms</title>
<desc id="afd-desc">El navegador y un cliente MCP opcional se comunican con el controlador. El controlador guarda sus datos en MySQL y en la carpeta persistente, y se conecta a fuentes de datos, almacenes de secretos, repositorios git, proveedores de inicio de sesión, canales de notificación, servidores syslog y un proveedor de modelos opcional. Entrega cada trabajo a un runner: un playbook a uno de uno o varios runners de AnsibleForms, cada uno a través de un WebSocket, que ejecutan ansible-playbook en un contenedor por trabajo y devuelven la salida, el contenedor a partir de la imagen de un entorno de ejecución, y una plantilla o un job a AWX, AAP, Ascender, Semaphore, Rundeck o Jenkins.</desc>
<style>
.afd-box{fill:var(--af-accent-soft);stroke:currentColor;stroke-opacity:.45;stroke-width:1.2}
.afd-main{fill:none;stroke:var(--link-color);stroke-width:1.8}
.afd-solid{fill:var(--body-background-color)}
.afd-back{stroke-opacity:.45}
.afd-inner{fill:var(--body-background-color);stroke:currentColor;stroke-opacity:.35;stroke-width:1}
.afd-opt{stroke-dasharray:5 4}
.afd-t{fill:currentColor;font-size:13px;font-weight:600}
.afd-s{fill:var(--af-muted);font-size:11px}
.afd-h{fill:var(--link-color);font-size:14px;font-weight:700}
.afd-line{stroke:currentColor;stroke-opacity:.6;stroke-width:1.3;fill:none}
.afd-go{stroke:var(--link-color);stroke-opacity:.85;stroke-width:1.5;fill:none}
</style>
<defs>
<marker id="afd-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="currentColor" fill-opacity=".7"/></marker>
</defs>
<rect class="afd-box" x="20" y="70" width="170" height="70" rx="10"/>
<text class="afd-t" x="105" y="94" text-anchor="middle">Navegador</text>
<text class="afd-s" x="105" y="112" text-anchor="middle">formularios, diseñador,</text>
<text class="afd-s" x="105" y="127" text-anchor="middle">trabajos, chat</text>
<rect class="afd-box afd-opt" x="20" y="190" width="170" height="70" rx="10"/>
<text class="afd-t" x="105" y="219" text-anchor="middle">Cliente MCP</text>
<text class="afd-s" x="105" y="238" text-anchor="middle">opcional</text>
<line class="afd-line" x1="190" y1="105" x2="258" y2="105" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<line class="afd-line afd-opt" x1="190" y1="225" x2="258" y2="225" marker-end="url(#afd-arrow)"/>
<rect class="afd-main" x="260" y="30" width="240" height="300" rx="12"/>
<text class="afd-h" x="380" y="56" text-anchor="middle">Controlador</text>
<text class="afd-s" x="380" y="74" text-anchor="middle">Node.js / Express</text>
<rect class="afd-inner" x="280" y="90" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="117" text-anchor="middle">Aplicación web y API REST</text>
<rect class="afd-inner" x="280" y="148" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="175" text-anchor="middle">Formularios, expresiones</text>
<rect class="afd-inner" x="280" y="206" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="233" text-anchor="middle">Workflows, programaciones</text>
<rect class="afd-inner afd-opt" x="280" y="264" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="291" text-anchor="middle">Servidor MCP (opcional)</text>
<rect class="afd-box" x="570" y="30" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="45" text-anchor="middle">Fuentes de datos</text>
<text class="afd-s" x="655" y="60" text-anchor="middle">bases de datos, APIs, archivos</text>
<rect class="afd-box" x="570" y="73" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="88" text-anchor="middle">Almacenes de secretos</text>
<text class="afd-s" x="655" y="103" text-anchor="middle">HashiCorp Vault, CyberArk</text>
<rect class="afd-box" x="570" y="116" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="131" text-anchor="middle">Repositorios git</text>
<text class="afd-s" x="655" y="146" text-anchor="middle">formularios, playbooks, config</text>
<rect class="afd-box" x="570" y="159" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="174" text-anchor="middle">Proveedores de login</text>
<text class="afd-s" x="655" y="189" text-anchor="middle">LDAP, Entra ID, OIDC</text>
<rect class="afd-box" x="570" y="202" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="217" text-anchor="middle">Notificaciones</text>
<text class="afd-s" x="655" y="232" text-anchor="middle">correo, Slack, Teams, etc.</text>
<rect class="afd-box" x="570" y="245" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="260" text-anchor="middle">Servidores syslog</text>
<text class="afd-s" x="655" y="275" text-anchor="middle">el log, la auditoría</text>
<rect class="afd-box afd-opt" x="570" y="288" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="303" text-anchor="middle">Proveedor de modelos</text>
<text class="afd-s" x="655" y="318" text-anchor="middle">opcional, asistente de chat</text>
<line class="afd-line" x1="500" y1="49" x2="568" y2="49" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="92" x2="568" y2="92" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="135" x2="568" y2="135" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="178" x2="568" y2="178" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="221" x2="568" y2="221" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="264" x2="568" y2="264" marker-end="url(#afd-arrow)"/>
<line class="afd-line afd-opt" x1="500" y1="307" x2="568" y2="307" marker-end="url(#afd-arrow)"/>
<rect class="afd-box" x="20" y="420" width="170" height="60" rx="10"/>
<text class="afd-t" x="105" y="445" text-anchor="middle">Carpeta persistente</text>
<text class="afd-s" x="105" y="463" text-anchor="middle">config, formularios, playbooks</text>
<rect class="afd-box" x="210" y="420" width="150" height="60" rx="10"/>
<text class="afd-t" x="285" y="441" text-anchor="middle">MySQL / MariaDB</text>
<text class="afd-s" x="285" y="458" text-anchor="middle">trabajos, usuarios,</text>
<text class="afd-s" x="285" y="472" text-anchor="middle">credenciales</text>
<polyline class="afd-line" points="260,310 105,310 105,418" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="285" y1="332" x2="285" y2="418" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<rect class="afd-main" x="380" y="375" width="370" height="150" rx="12"/>
<text class="afd-h" x="565" y="398" text-anchor="middle">Runners</text>
<rect class="afd-inner afd-back afd-opt" x="407" y="416" width="150" height="60" rx="8"/>
<rect class="afd-inner afd-back afd-opt" x="401" y="422" width="150" height="60" rx="8"/>
<rect class="afd-inner afd-opt" x="395" y="428" width="150" height="60" rx="8"/>
<text class="afd-t" x="470" y="453" text-anchor="middle">Runner AnsibleForms</text>
<text class="afd-s" x="470" y="471" text-anchor="middle">uno o varios</text>
<rect class="afd-inner afd-opt" x="568" y="418" width="82" height="28" rx="7"/>
<text class="afd-t" x="609" y="437" text-anchor="middle">AWX</text>
<rect class="afd-inner afd-opt" x="656" y="418" width="82" height="28" rx="7"/>
<text class="afd-t" x="697" y="437" text-anchor="middle">AAP</text>
<rect class="afd-inner afd-opt" x="568" y="452" width="82" height="28" rx="7"/>
<text class="afd-t" x="609" y="471" text-anchor="middle">Ascender</text>
<rect class="afd-inner afd-opt" x="656" y="452" width="82" height="28" rx="7"/>
<text class="afd-t" x="697" y="471" text-anchor="middle">Semaphore</text>
<rect class="afd-inner afd-opt" x="568" y="486" width="82" height="28" rx="7"/>
<text class="afd-t" x="609" y="505" text-anchor="middle">Rundeck</text>
<rect class="afd-inner afd-opt" x="656" y="486" width="82" height="28" rx="7"/>
<text class="afd-t" x="697" y="505" text-anchor="middle">Jenkins</text>
<rect class="afd-inner afd-back afd-opt" x="407" y="553" width="150" height="60" rx="10"/>
<rect class="afd-inner afd-back afd-opt" x="401" y="559" width="150" height="60" rx="10"/>
<rect class="afd-inner afd-opt" x="395" y="565" width="150" height="60" rx="10"/>
<text class="afd-t" x="470" y="590" text-anchor="middle">Contenedor</text>
<text class="afd-s" x="470" y="608" text-anchor="middle">de una imagen RTE</text>
<line class="afd-line" x1="470" y1="489" x2="470" y2="551" marker-end="url(#afd-arrow)"/>
<text class="afd-s" x="478" y="538">un contenedor por trabajo</text>
<line class="afd-go" x1="440" y1="332" x2="440" y2="373" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<text class="afd-s" x="448" y="351">trabajos, salida</text>
<text class="afd-s" x="448" y="364">playbooks por un WebSocket</text>
</svg>
</div>

Cada componente del diagrama tiene su propio papel:

| Componente | Papel |
|---|---|
| **Navegador** | La aplicación web Vue: los formularios, el [Diseñador](gui/designer-and-git.html), el historial de trabajos y la configuración |
| **Controlador** | Evalúa los formularios, registra los trabajos, ejecuta los workflows y las programaciones, entrega cada trabajo a su runner y lo sigue, y sirve la [API REST](api/) |
| **Runners** | Dónde se ejecutan los trabajos, añadidos en **Conexiones > Runners**: un formulario nombra uno con `runner: <name>`, o usa el runner predeterminado de su tipo (consulta [Runners](runners.html)) |
| **Runner AnsibleForms** | Uno o varios [runners de AnsibleForms](rte/runner/): cada uno ejecuta los [formularios de Ansible](forms/ansible.html) en un contenedor por trabajo, a partir de la imagen de un [entorno de ejecución](runtime-environments.html) con sus librerías de python y sus colecciones, y envía la salida y el estado final al controlador a través de un WebSocket, sin credenciales de base de datos (consulta [Cómo se ejecuta un trabajo](run/)) |
| **AWX / AAP / Ascender, Semaphore, Rundeck, Jenkins** | Runners para plantillas y jobs: los [formularios de AWX](forms/awx.html) lanzan una plantilla de job o de workflow, los formularios de [Semaphore](forms/semaphore.html), [Rundeck](forms/rundeck.html) y [Jenkins](forms/jenkins.html) lanzan uno de sus jobs, y el controlador sigue su salida |
| **MySQL / MariaDB** | Contiene los trabajos y su salida, los usuarios, las credenciales y las conexiones; solo el controlador lee y escribe en ella |
| **Carpeta persistente** | Contiene los roles, las categorías y las constantes que no contiene ningún repositorio, los archivos de formularios, los playbooks, los logs y las copias de seguridad |
| **Fuentes de datos** | Rellenan los campos: [consultas a bases de datos](formfields/enum.html), [APIs REST](expressions/rest-apis.html), archivos y [otras funciones](expressions/remote.html) |
| **Almacenes de secretos** | Proporcionan el usuario y la contraseña de una credencial en el momento de usarla, consulta [Almacenes de secretos](secret-stores/) |
| **Repositorios git** | Mantienen los formularios, los playbooks y los ajustes de la aplicación bajo control de versiones |
| **Proveedores de inicio de sesión** | Inician la sesión de los usuarios: [LDAP, Entra ID y OIDC](authentication/), además de los usuarios locales |
| **Canales de notificación** | Llevan las [notificaciones](forms/notifications.html) y las solicitudes de aprobación: [correo, Slack, Microsoft Teams, Telegram o un webhook](notification-channels.html) |
| **Servidores syslog** | Reciben el log y la pista de auditoría a medida que se escriben, consulta [Syslog](production/logs.html#syslog) |
| **Cliente MCP, chat** | Opcionales, ambos desactivados por defecto: el [servidor MCP](mcp/) y el [asistente de chat](chat/), que necesita un proveedor de modelos |

Por defecto, un contenedor ejecuta el controlador, con la aplicación web y el trabajo en segundo plano, junto a un runner de AnsibleForms. Para varios nodos de aplicación detrás de un balanceador de carga y un worker que ejecuta el trabajo en segundo plano, consulta [Escalado](production/scaling.html), y para más runners, [Varios runners](rte/several.html).

### Construido con

Cada parte se basa en estos componentes:

| Parte | Tecnología |
|---|---|
| **Controlador** | Node.js y Express |
| **Base de datos** | MySQL o MariaDB |
| **Interfaz web** | Vue 3, con Bootstrap 5 y Font Awesome |
| **Runner AnsibleForms** | Go, que ejecuta cada trabajo con Docker, Podman o Kubernetes |

---

## Qué ocurre al lanzar un formulario

Un lanzamiento pasa por los mismos pasos tanto si viene del navegador como de la [API REST](api/jobs.html):

1. **Carga** : el controlador envía solo los formularios que permiten los [roles](repositories/roles.html) del usuario, y evalúa las expresiones del servidor
2. **Envío** : el navegador convierte los valores de los campos en extravars y las envía con `POST /api/v2/job`
3. **Comprobación** : el controlador vuelve a cargar el formulario para los roles del usuario y, con la [validación del lanzamiento](launch-validation/) activada, comprueba los valores
4. **Registro** : el trabajo se guarda con el estado `running`, y lo que AnsibleForms le dice al playbook sobre el trabajo (su id, el formulario, el usuario, la versión) se añade a las extravars como `__ansibleforms__`
5. **Aprobación** : un formulario con un punto de [`approval`](forms/approval.html) espera hasta que un aprobador acepta el trabajo
6. **Credenciales** : para un playbook, el controlador (nunca el runner) lee las credenciales del formulario de la base de datos o de un [almacén de secretos](secret-stores/)
7. **Ejecución** : el trabajo va a su runner, el que el formulario nombra con `runner:` o el predeterminado de su tipo. Para un playbook, el controlador envía el trabajo a su runner de AnsibleForms por el WebSocket del runner, con sus credenciales selladas para él, y el runner ejecuta `ansible-playbook` en un contenedor nuevo (consulta [Cómo se ejecuta un trabajo](run/)), y AWX, AAP, Ascender, Semaphore, Rundeck o Jenkins ejecuta una plantilla o un job. Un [workflow](workflows/) ejecuta sus nodos, cada uno como un trabajo propio en su propio runner
8. **Seguimiento** : el controlador guarda la salida en la base de datos a medida que llega, enviada por el runner a través de su socket en el caso de un playbook, o leída de los demás runners. La página del formulario vuelve a leer el trabajo cada dos segundos, y la página Trabajos lo sigue en directo a medida que el controlador anuncia cada cambio
9. **Fin** : el trabajo recibe su estado final, y sus [`notifications`](forms/notifications.html) se envían por correo y a sus [canales de notificación](notification-channels.html) cuando el formulario las pide

---

## Dónde se guardan las cosas

AnsibleForms guarda su estado en dos sitios: la base de datos MySQL y la carpeta persistente. Haz copia de seguridad de ambos.

### En la base de datos
{: .no_toc }

La base de datos, `AnsibleForms`, se crea en el primer arranque (salvo que `ALLOW_SCHEMA_CREATION` sea `0`) y contiene:

* los trabajos, sus extravars y su salida, las programaciones y los trabajos guardados
* los usuarios locales, los grupos y los tokens de API
* las credenciales, cifradas con `ENCRYPTION_SECRET`, y las conexiones a los almacenes de secretos
* los runners, los canales de notificación (incluido el correo), los servidores syslog, y los ajustes de LDAP, SSO, repositorios y asistente de chat
* el registro de auditoría

### En la carpeta persistente
{: .no_toc }

Es `/app/dist/persistent` en la imagen y `server/persistent` desde el código fuente; cada ruta tiene su propia [variable](customization/paths.html):

| Ruta predeterminada | Variable | Contenido |
|---|---|---|
| Configuración base | [`CONFIG_PATH`](customization/paths.html#env_CONFIG_PATH) | Los roles que no contiene ningún repositorio (consulta [Roles](repositories/roles.html)) |
| `categories/` | [`CATEGORIES_PATH`](customization/#env_CATEGORIES_PATH) | Las categorías que no contiene ningún repositorio (consulta [Categorías](repositories/categories.html)) |
| `constants/` | [`CONSTANTS_PATH`](customization/#env_CONSTANTS_PATH) | Las constantes que no contiene ningún repositorio (consulta [Constantes](repositories/constants.html)) |
| `forms/` | [`FORMS_FOLDER_PATH`](customization/paths.html#env_FORMS_FOLDER_PATH) | Los archivos de formularios, `.yaml` o `.yml`, en subcarpetas si quieres |
| `playbooks/` | [`ANSIBLE_PATH`](customization/paths.html#env_ANSIBLE_PATH) | Los playbooks de los formularios `ansible`, y su directorio de trabajo |
| `repositories/` | [`REPO_PATH`](customization/paths.html#env_REPO_PATH) | Los clones de los repositorios git |
| `forms_backups/` | [`FORMS_BACKUP_PATH`](customization/paths.html#env_FORMS_BACKUP_PATH) | Las copias que hace el Diseñador antes de guardar |
| `backups/` | [`BACKUP_PATH`](customization/paths.html#env_BACKUP_PATH) | Las copias de seguridad de la base de datos |
| `uploads/` | [`UPLOAD_PATH`](customization/paths.html#env_UPLOAD_PATH) | Los archivos subidos mediante campos `file` |
| `logs/` | [`LOG_PATH`](customization/logging.html#env_LOG_PATH) | `ansibleforms.log` y `ansibleforms.errors.log` |
| `certificates/` | [`HTTPS_CERT`](customization/server.html#env_HTTPS_CERT), [`HTTPS_KEY`](customization/server.html#env_HTTPS_KEY) | El certificado y la clave, cuando `HTTPS` es `1` |
| `.env` | | Las variables de entorno guardadas desde las páginas de configuración (salvo que `ALLOW_ENV_EDIT` sea `0`) |

La clave SSH generada está en [`HOME_PATH`](customization/paths.html#env_HOME_PATH), fuera de la carpeta persistente por defecto.
