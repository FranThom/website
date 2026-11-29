---
layout: default
title: Diseñador
nav_order: 1
has_children: true
has_toc: false
permalink: /designer/
translated_from: 15ee9e7ed707905ec0b9c4004cd241952e1afcb9
---

# Diseñador
{: .no_toc }

Edita formularios, playbooks, inventarios y workflows en el navegador
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para autores de formularios: las secciones del diseñador y lo que muestra cada una de sus pestañas.

El diseñador necesita la [opción de rol](../config/roles.html#role-options) `showDesigner`. Edita un elemento cada vez, un
formulario, un playbook o un archivo de workflow, con sus secciones en el menú de la izquierda. Cada tipo de archivo necesita además su propia opción, todas
activadas por defecto: `allowPlaybookDesign` para los **Playbooks**, `allowWorkflowDesign` para los **Flujos de trabajo**,
`allowInventoryDesign` para los **Inventarios** y `allowVarsFileDesign` para los **Archivos de variables**. Sin ella, su sección es
de solo lectura y el servidor se niega a guardar, crear, eliminar o hacer push de sus archivos; los formularios y workflows aún pueden elegirlos. Los
**Formularios**, las **Categorías** y las **Constantes** necesitan `allowFormDesign` del mismo modo: sin ella son de solo lectura, y el servidor
se niega a guardarlos, hacer pull o hacer push de ellos. Solo una persona edita a la vez: consulta [El bloqueo del diseñador](lock.html).
Un rol también puede ocultar los formularios, playbooks y workflows de otros equipos: consulta [Diseñadores limitados](#limited-designers).

---

## Sus secciones

Cada sección edita un tipo de archivo, guardado en local o en un [repositorio](../repositories/):

| Sección | Qué edita |
|---|---|
| **Formularios** | Los archivos de formularios |
| **Categorías** | Las categorías, en un archivo o repartidas en varios (consulta [Roles, categorías y constantes](../repositories/config-as-code.html#roles-categories-and-constants)) |
| **Constantes** | Las constantes, en un archivo o repartidas en varios, como las categorías |
| **Archivos de variables** | Los archivos de variables que cargan los formularios |
| **Playbooks** | Los playbooks que ejecutan los formularios y los workflows: los del primer repositorio de playbooks, y luego cada otro en una carpeta con su nombre |
| **Inventarios** | Los inventarios: `inventory.yaml`, `group_vars` y `host_vars` |
| **Flujos de trabajo** | Los archivos de [workflow](../workflows/) |
| **Entornos de ejecución** | Los [entornos de ejecución](../rte/images.html#build-it-in-the-designer) que compila un builder, desde la 7.9.0 |

Cada sección lista sus archivos en un explorador de archivos junto a su editor y abre el primero; una sección que aún no tiene archivos lo indica.

---

## Los exploradores de archivos

Desde la 7.9.0 el explorador de archivos de cada sección funciona igual, con los mismos botones en su cabecera.

| Botón | Qué hace |
|---|---|
| **>** | Pliega el explorador para dar sitio al editor; el mismo botón lo vuelve a mostrar |
| **Contraer todo** | Pliega todas las carpetas, y las despliega todas de nuevo cuando ya están todas plegadas |
| **Buscar** | La lupa abre un cuadro que filtra los archivos por nombre |
| **Nueva carpeta**, **Nuevo archivo** | Una carpeta o un archivo en la ruta que escribes. En Formularios, Categorías, Constantes, Playbooks, Archivos de variables y Flujos de trabajo |

El archivo en el que se hace clic es el que abre el editor, y un archivo se elimina con la **×** roja de su fila, tras una pregunta que lo nombra. Una
carpeta se conserva cuando se guarda un archivo en ella. Los Inventarios listan cada inventario con sus archivos `group_vars` y `host_vars`, y los
Entornos de ejecución cada definición, con **Nuevo entorno de ejecución** en la cabecera.

El cuadro de búsqueda de la línea del título busca un texto en el YAML abierto: marca cada lugar donde aparece. Funciona en la
pestaña **YAML**, una vez que el bloqueo del diseñador es tuyo.

---

## Sus pestañas

Todas las secciones tienen las mismas tres pestañas, todas sobre el mismo YAML: un cambio en una se ve en las demás, y **Guardar** lo guarda.

- **YAML** es el archivo tal como está escrito.
- **Visual** lo edita con campos. Solo cambian las claves que toca una edición, así que los comentarios y el resto quedan como estaban escritos.
- **Vista previa** muestra lo que hace, y no edita nada.

Lo que muestran las pestañas Visual y Vista previa, sección por sección:

| Sección | Visual | Vista previa |
|---|---|---|
| **Formularios** | La configuración del formulario y sus campos, con listas de los playbooks (y su repositorio), inventarios y workflows del diseñador | El formulario tal como está, cambios sin guardar incluidos; su envío no ejecuta nada |
| **Categorías** | Las categorías como tabla, editables | El menú de la página Formularios, construido a partir de ellas |
| **Constantes** | Las constantes como esquema, editables (una clave se mueve con las flechas del teclado) | Cada constante con su referencia, `$(NAME)`, para copiar, y los formularios que la usan |
| **Archivos de variables** | Las variables, editables | Cada variable con su referencia en un playbook, {% raw %}`{{ name }}`{% endraw %}, para copiar, y los formularios que cargan el archivo |
| **Playbooks** | Los plays: el nombre de cada play, sus hosts, **Become**, **Recoger facts** y roles, y sus tareas, cada una con su módulo y argumentos | El esquema del playbook: sus plays, con sus hosts, roles y tareas, y los playbooks que importa |
| **Inventarios** | Los grupos, sus grupos hijos, sus hosts y las variables que define cada uno | El inventario como árbol, con sus `group_vars` y `host_vars` |
| **Flujos de trabajo** | El grafo del workflow, para [editarlo](../workflows/designer.html) | Una [ejecución de prueba](../workflows/designer.html#trying-it-out): haz clic en un nodo para que falle |

Cuando el YAML no se puede leer, las pestañas Visual y Vista previa dicen por qué, con **Ver en YAML** para abrir el YAML en esa línea.

---

## La barra de herramientas

Desde la 7.9.0 cada sección tiene la misma barra de herramientas: la misma acción tiene el mismo icono, en el mismo sitio, en todas las secciones.

Un botón que tiene una sección se muestra siempre, y se atenúa mientras no puede actuar, como **Push** antes de que haya algo que enviar.

| Botón | Qué hace |
|---|---|
| **Nuevo archivo** | El primero de cada barra: un archivo de formularios nuevo, un archivo de categorías o de constantes, un playbook, un archivo de variables. En Inventarios es **Nuevo inventario**, en Flujos de trabajo **Nuevo workflow**, en Entornos de ejecución **Nuevo entorno de ejecución** |
| **Importar** | Trae contenido de un archivo de tu ordenador, consulta [Importar](#import) |
| **Validar** | Comprueba lo que está abierto. En Formularios, Categorías y Constantes toda la configuración, como antes; en cada archivo YAML (playbooks, archivos de variables, inventarios, workflows, entornos de ejecución) su YAML: `The YAML is valid.`, o por qué no |
| **Guardar** | Escribe las ediciones; **Guardar (local)** en una sección con un repositorio |
| **Push** | Hace commit y push del repositorio, naranja mientras esperan cambios guardados. El contenido que aún no está en ningún repositorio pregunta adónde va, consulta [Enviar contenido local](../repositories/designer.html#pushing-local-content) |
| **Restaurar** | Recupera una versión anterior, consulta [Restaurar una versión anterior](#restore-an-earlier-version) |
| **Añadir** | En la pestaña Visual: un campo, una categoría, una constante, o una variable del archivo de variables abierto |
| **Recargar** | Uno en cada sección. Formularios, Categorías y Constantes hacen antes pull de sus repositorios cuando los hay (**Cargar (repositorio)**), y si no se leen de nuevo; las demás secciones vuelven a leer sus archivos |
| **Revertir** | Vuelve al archivo tal como se guardó por última vez |

La pestaña YAML añade los botones del editor de texto en cada sección, también en Entornos de ejecución: deshacer, rehacer, cortar, copiar, pegar,
formatear, buscar y reemplazar, los cambios desde el último guardado y **Descargar YAML**.

---

## Importar

Desde la 7.9.0 cada sección tiene un botón **Importar**, atenuado mientras la sección no puede escribir.

| Sección | Qué importa |
|---|---|
| **Formularios** | Los formularios de un archivo YAML, marcados en una lista, en el archivo de formularios elegido; un nombre ya ocupado se importa con un nombre nuevo |
| **Categorías**, **Constantes**, **Entornos de ejecución** | Las entradas de un archivo YAML, marcadas en una lista. Las categorías y las constantes van al archivo abierto, un entorno de ejecución se guarda como uno nuevo; un nombre que ya existe se marca como **ya existe** y se omite |
| **Playbooks**, **Archivos de variables**, **Flujos de trabajo** | Un archivo de tu ordenador como archivo nuevo, en la ruta que indiques, comprobada mientras la escribes. Un archivo de variables o de workflow debe ser YAML |
| **Inventarios** | Un archivo YAML o INI como un nuevo [inventario local](#local-inventories): su `inventory.yaml` o `inventory.ini`, con el nombre que indiques, comprobado como lo comprueba **Nuevo inventario** |

---

## Restaurar una versión anterior

Desde la 7.9.0 cada sección puede recuperar una versión anterior de lo que está abierto, en un solo diálogo.

| Sección | Las versiones listadas |
|---|---|
| **Playbooks**, **Archivos de variables**, **Inventarios**, **Flujos de trabajo** | Un archivo de un repositorio: su historial de git, los últimos 30 commits, siguiendo sus renombrados. Un archivo local: una instantánea de cada guardado, el texto que reemplazó el guardado, las últimas 10 por archivo |
| **Entornos de ejecución** | El historial de git del archivo que contiene la definición, y cada versión muestra la entrada de esa definición |
| **Formularios**, **Categorías**, **Constantes** | Las copias de seguridad de la configuración, como antes (solo sin un repositorio de formularios, o con la configuración en la base de datos) |

**Restaurar una versión anterior** lista las versiones, la más reciente primero. Una versión elegida muestra en qué se diferencia del texto abierto, bajo
**Lo que cambia Restaurar**; **Restaurar** la pone en el editor, sin guardar, así que **Guardar** la conserva y **Revertir** la descarta. Una versión del archivo de un
entorno de ejecución sin su entrada muestra el archivo entero, y no se puede restaurar. Las instantáneas locales se guardan en una
carpeta oculta de [`FORMS_BACKUP_PATH`](../customization/paths.html#env_FORMS_BACKUP_PATH).

---

## Inventarios locales

Desde la 7.9.0 **Nuevo inventario** crea el inventario primero en la carpeta de inventarios locales, así que no hace falta ningún repositorio para empezar uno.

Pide primero el nombre del inventario, comprobado mientras se escribe: letras, dígitos, puntos, guiones y guiones bajos, y que no exista ya un inventario con ese
nombre. El inventario es entonces una carpeta de [`INVENTORY_PATH`](../customization/paths.html#env_INVENTORY_PATH) con su
`inventory.yaml` y `group_vars/all.yaml`, y un formulario lo nombra con `inventory:` como cualquier otro.

Su **Push**, naranja una vez guardado, lo guarda en git: cada repositorio de inventarios es un inventario, así que siempre va a un repositorio
nuevo. Se abre el diálogo **Nuevo** de los repositorios, con el nombre del inventario y el uso **Inventarios** marcado; cuando el
repositorio está clonado, el inventario pasa a él y se hace push. Esto necesita `allowInventoryDesign` y acceso a
**Configuración > Conexiones > Repositorios**.

---

## Diseñadores limitados

Desde la 7.5.0 tres opciones de rol limitan qué formularios, playbooks y workflows muestra el diseñador, para que cada equipo diseñe los suyos.
Las tres están activadas por defecto y siempre activadas para los admins:

| Opción | Desactivada, el diseñador muestra solo |
|---|---|
| `designAllForms` (**Editar Todos los Formularios**) | Los formularios cuyos `roles` contienen uno de los roles del usuario, y los subformularios que ningún formulario oculto usa |
| `designAllPlaybooks` (**Editar Todos los Playbooks**) | Los playbooks que ejecutan los formularios del usuario, y los que ningún formulario usa aún |
| `designAllWorkflows` (**Editar Todos los Flujos de trabajo**) | Los archivos de workflow que ejecutan los formularios del usuario, anidados incluidos, y los que ningún formulario usa aún |

Un formulario ejecuta un playbook mediante su `playbook`, sus pasos de ansible y los workflows que ejecuta, contado con el
repositorio que nombra (`playbookRepository`, desde 7.8.0, siendo `__self__` aquel en el que está el formulario): `playbooks/site.yml` de un repositorio no es `site.yml` de otro.
Consulta [Un repositorio con la estructura propia de Ansible](../repositories/ansible-layout.html). Lo que un diseñador limitado no puede hacer:

- **Ver un archivo oculto.** Nunca se lista ni se nombra: abrir uno responde como un archivo que no existe, y un archivo nuevo con su nombre
  como un archivo que ya existe.
- **Apuntar a uno.** Un formulario que nombra un formulario oculto como subformulario no muestra nada de él, y se rechaza un formulario o
  un archivo de workflow que nombra un playbook o un workflow oculto.
- **Cambiar un subformulario compartido.** Un subformulario que también usa un formulario oculto es de solo lectura, y un formulario guardado
  debe conservar uno de los roles del usuario.
- **Tocar los formularios ocultos de un archivo.** Un archivo con varios formularios conserva los ocultos tal como están al guardar, y se
  rechaza restaurar una copia de seguridad de los formularios.
- **Añadir código que ejecuta el servidor.** Un formulario guardado no puede ganar una expresión ni una consulta que ejecute el servidor, y la
  vista previa de un formulario aún no guardado no ejecuta ninguna expresión propia.
- **Leer nombres de archivo en la salida de git.** La salida de un pull o de un push omite las líneas que nombran archivos.

`allowFormDesign`, `allowPlaybookDesign` y `allowWorkflowDesign` siguen decidiendo si los archivos mostrados se pueden cambiar.
Los inventarios, los archivos de variables, las categorías y las constantes siguen visibles para todo diseñador. Un usuario con solo una parte
de la configuración ve solo sus propios formularios y archivos de workflow en las pestañas **Formularios** de las páginas de configuración y en
la pestaña **Usado por** de una credencial.
