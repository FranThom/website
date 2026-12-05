---
layout: default
title: Añadir un repositorio
parent: Repositorios git
nav_order: 1
translated_from: 1a9675b7d6f448fc564170d122cedda1da002d71
---

# Añadir un repositorio
{: .no_toc }

La página Repositorios, cada campo de un repositorio y cómo declarar uno en el config seed
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## La página Repositorios

Los repositorios se gestionan en **Configuración > Conexiones > Repositorios**, que necesita la [opción de rol](../repositories/roles.html#role-options) `showSettings` o, desde 7.3.0, `showConnectionsSettings`. Algunos cambios son solo para un administrador, consulta [más abajo](#who-may-change-a-repository).

![Repositorios](../assets/screenshots/git.jpg)

La lista muestra **Habilitado** (desde la 7.9.0), **Nombre**, **Rama**, **Cabeza** (el hash corto del commit en el que está), **Descripción**, **Pull** y **Push**. La pestaña **Detalles** de un repositorio muestra las mismas insignias de Pull y Push sobre su cabeza:

| Columna | Qué indica |
|---|---|
| **Pull** | El último clone, pull o reset: **En ejecución** mientras git trabaja, luego **Correcto** o **Fallido**; un guion antes del primero |
| **Push** | **Fallido** cuando el último push falló; **Cambios pendientes** cuando los cambios guardados aquí, por el diseñador, aún no se han enviado al remoto; **Correcto** cuando no hay nada pendiente; un guion antes del primer push |

**Correcto** en la columna Push solo significa que no hay nada pendiente de enviar: el remoto puede tener aún commits más recientes que trae un pull. El menú de cada fila contiene estas acciones:

| Acción | Qué hace |
|---|---|
| **Editar** | Cambiar los campos de abajo |
| **Pull** | Clonar el repositorio, o hacer pull cuando el árbol de trabajo ya existe |
| **Push** | Hacer commit y push del árbol de trabajo; solo en repositorios con algún tipo de uso marcado, y activo solo mientras haya cambios aún sin enviar |
| **Restablecer** | Borrar el árbol de trabajo y volver a clonarlo, lo que descarta los cambios locales |
| **Cambiar credenciales** | Abrir la pestaña **Credenciales** del repositorio, para elegir la credencial que usa git |
| **Activar** o **Desactivar** | La activa o la desactiva al instante, según corresponda (desde la 7.9.0), consulta [Desactivar un repositorio](#turning-a-repository-off) |
| **Mostrar salida del último pull** | Mostrar la salida de git del último clone, pull o reset, con la contraseña enmascarada |
| **Mostrar salida del último push** | Mostrar la salida de git del último push, con la contraseña enmascarada |
| **Eliminar** | Quitar el registro y su árbol de trabajo bajo `REPO_PATH`; solo un administrador |

**Pull de todos**, encima de la lista, hace pull de todos los repositorios a la vez, salvo los desactivados. Desde la 7.9.0 cada fila tiene una casilla: las filas marcadas se eliminan juntas, salvo un repositorio que contiene objetos de la aplicación, cuya eliminación hace su propia pregunta desde su fila.

Solo se ejecuta una operación de git a la vez en un repositorio. Una segunda se rechaza con `Repository '<name>' not found or already running, try again later`.

---

## Añadir un repositorio

Haz clic en **Añadir repositorio**: un asistente pide los campos en cuatro pasos (**Repositorio**, **Credenciales**, **Uso**, **Programación del pull**), y AnsibleForms inicia el clone en segundo plano en cuanto guardas.

![Editar repositorio](../assets/screenshots/git-edit.jpg)

| Campo | Obligatorio | Significado |
|---|---|---|
| **Nombre** | sí | El nombre de la carpeta bajo `REPO_PATH`; letras, dígitos, guion, guion bajo y punto |
| **Rama** | sí | La rama que se clona, de la que se hace pull y a la que se hace push, por ejemplo `main`; obligatoria desde 7.3.0. Solo un repositorio del config seed puede omitirla, para clonar la rama predeterminada del remoto |
| **Carpeta** | no | Desde 7.10.0, por ejemplo `prod`. Todo se lee desde esta carpeta hacia abajo. Vacía: todo el repositorio. Ver [Una carpeta como raíz](#one-folder-as-the-root) |
| **Credencial** | no | Una credencial de [Conexiones > Credenciales](../credentials.html) con la contraseña o el token que usa git, con el usuario opcional; **Añadir credencial** crea una |
| **Uri** | sí | El remoto, `https://...` o SSH (`git@git.example.com:team/forms.git`, `ssh://...`) |
| **Activar el pull programado** | no | Hacer pull del repositorio según una programación |
| **Programación del pull** | no | Cuándo hacer pull, como expresión cron; se muestra una vez activado el pull programado |
| **Descripción** | sí | Una descripción de texto libre |
| **Uso** | no | Los tipos de uso, lo que contiene el repositorio: una casilla cada uno, bajo seis encabezados, consulta [Configuración en git](config-as-code.html#the-usage-types) |
| **Hacer pull al iniciar la aplicación** | no | Clonar el repositorio, o hacer pull, cada vez que AnsibleForms se inicia |
| **Habilitado** | no | Desde la 7.9.0, al final de los **Detalles** de su página, activado por defecto: consulta [Desactivar un repositorio](#turning-a-repository-off) |

Renombrar un repositorio mueve su árbol de trabajo a la nueva carpeta y mueve también su programación de pull. Un repositorio de antes de la 7 que aún tiene su propio usuario lo indica en su pestaña **Credenciales**: elige una credencial para sustituirlo.

---

## Una carpeta como raíz

Desde 7.10.0 un repositorio puede leer una de sus carpetas como si fuera el repositorio entero: su campo **Carpeta** (`path` en el seed).

Así varias instancias comparten un repositorio de configuración y una rama, y cada una lee su propia carpeta. Por ejemplo una instancia de dev y otra de prod, cada una con su runner, sus credenciales, su proveedor SSO, su etiqueta y sus programaciones:

```
dev/
  forms/…
  roles/admin.yaml …
  credentials/controller.yaml     # controller_credentials: the dev controller's URL
  sso/entraid.yaml                # controller_sso: the dev app registration
  labels/env.yaml                 # controller_labels: DEV
  schedules/                      # empty: dev runs no schedules
prod/
  forms/…
  roles/admin.yaml …
  credentials/controller.yaml     # controller_credentials: the prod controller's URL
  sso/entraid.yaml                # controller_sso: the prod app registration
  labels/env.yaml                 # controller_labels: PRODUCTION
  schedules/patching.yaml         # controller_schedules: the recurring jobs
```

El repositorio de la instancia de dev tiene la carpeta `dev`, el de la instancia de prod `prod`. Una promoción es entonces una simple pull request que copia un cambio de `dev/` a `prod/`, sin una rama por entorno. Con una carpeta:

| Qué | Cómo funciona |
|---|---|
| **Lectura** | Los formularios, playbooks, inventarios, workflows, roles, categorías, constantes y los objetos de cada tipo de uso se leen solo de la carpeta; los archivos de fuera se ignoran, así que dos carpetas pueden tener un objeto del mismo nombre |
| **Escritura** | Lo que la aplicación vuelve a escribir va a la carpeta: los guardados del diseñador, los objetos creados o editados en la aplicación y los archivos que muestran los [exploradores del diseñador](designer.html), todos relativos a ella |
| **Push** | Prepara y hace commit solo de la carpeta: la aplicación nunca hace commit de otra carpeta del repositorio |
| **Git** | El clone, el pull, el restablecimiento y el historial de un archivo siguen trabajando sobre el repositorio entero, cuyo árbol de trabajo sigue en `REPO_PATH/<name>` |
| **Carpeta ausente** | Un pull de una rama sin la carpeta falla, y lo dice en su salida; no se lee nada y los objetos que contiene quedan como estaban |
| **Cambiarla** | Vuelve a leer el repositorio desde la nueva carpeta, como un restablecimiento: un objeto que da la nueva carpeta se retoma, uno que le falta se desvincula y se conserva en la aplicación. Se rechaza mientras el repositorio tenga cambios sin enviar |

La carpeta es relativa al repositorio: `dev` o `envs/prod`, letras, dígitos, puntos, guiones y guiones bajos, sin `/` inicial, `..`, `//` ni carpetas ocultas. Una `/` final se quita. Como la **Uri** y la **Rama**, solo un admin la cambia.

La carpeta ya debe existir en la rama: la app no la crea, así que haga primero su commit en git.

---

## Desactivar un repositorio

Desde la 7.9.0 un repositorio desactivado conserva sus ajustes y su árbol de trabajo, pero la aplicación ni hace pull de él ni lo lee.

Desactívalo con **Desactivar** en el menú de su fila, al instante, o con el interruptor **Habilitado** al final de su pestaña **Detalles**, que escribe **Guardar**. Mientras está desactivado:

- no se hace pull de él: ni en su programación, ni al iniciar, ni con **Pull de todos**, y un **Pull**, **Push** o **Restablecer** suyo se rechaza, con el mensaje `The repository '<name>' is disabled`;
- no se lee nada de él: sus formularios, playbooks, inventarios, workflows, roles, categorías, constantes, entornos de ejecución y los objetos de sus tipos de uso se dejan fuera, como si no estuviera;
- no se guarda nada en él: se rechaza un guardado del diseñador o de un objeto que contiene, y lo dice.

Al volver a activarlo, se hace pull de él al instante en segundo plano, o se clona si nunca lo estuvo. Un repositorio añadido desactivado no se clona hasta que se activa.

---

## Quién puede cambiar un repositorio

El contenido de un repositorio pasa a ser lo que AnsibleForms carga y ejecuta, así que desde 7.3.0 un usuario sin el rol `admin` ya no puede:

- añadir ni eliminar un repositorio;
- cambiar su **Uri**, su **Rama** ni, desde 7.10.0, su **Carpeta**;
- marcar ni desmarcar ninguno de sus tipos de uso.

Sí puede cambiar su descripción, su programación de pull y su credencial, y hacer pull, push o reset. No puede elegir una credencial que use un runner, una conexión o un inicio de sesión; el rechazo la nombra, y no dice nada de lo que contiene.

---

## Declarar repositorios en el config seed

Los repositorios también se pueden declarar en el [config seed](../seed/), para que una instancia nueva los clone en su primer inicio.

```yaml
repositories:
  items:
    - name: forms
      description: Forms and configuration
      uri: https://git.example.com/team/forms.git
      branch: main
      credential: git-bot
      use_for_forms: true
      use_for_roles: true
      use_for_categories: true
      use_for_constants: true
      rebase_on_start: true
      cron: "*/15 * * * *"
```

Los campos son los de la página, incluidos `credential` (una credencial del seed o de la aplicación), `rebase_on_start` (**Hacer pull al iniciar la aplicación**) y `cron` (la programación del pull); `user` y `password` se siguen aceptando en lugar de una credencial. Un repositorio del seed es de solo lectura en la interfaz, y se vuelve a clonar al iniciar cuando falta su árbol de trabajo; consulta [Objetos gestionados](../seed/managed-objects.html).

Desde 7.10.0 `path` es la **Carpeta**. Con una carpeta, el seed es todo lo que una instancia guarda fuera del repositorio. La instancia de prod del ejemplo de arriba declara:

```yaml
repositories:
  items:
    - name: casc
      uri: https://git.example.com/org/forms-config.git
      branch: main
      path: prod            # dev on the dev instance
      credential: git
      use_for_forms: true
      use_for_roles: true
      use_for_categories: true
      use_for_constants: true
      use_for_schedules: true
      use_for_credentials: true
      use_for_sso: true
      use_for_labels: true
      cron: "*/5 * * * *"
```

Un repositorio con `enabled: false` está desactivado, y la entrada `controller_repositories:` de un repositorio lo escribe cuando lo está. Cada tipo de uso es un indicador `use_for_<type>`, como `use_for_credentials`. Desde 7.8.0 `use_for_config` es un alias obsoleto de `use_for_roles`, `use_for_categories` y `use_for_constants`, que aún se lee con un aviso y se elimina en 8.0.
