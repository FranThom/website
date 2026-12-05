---
layout: default
title: Roles
parent: Repositorios git
nav_order: 6
redirect_from:
  - /config/roles.html
translated_from: b6a5c3fe7f0d92a2a145b917f721929c9c38f34c
---

# Roles
{: .no_toc }

Asigna usuarios y grupos a roles, guardados bajo controller_roles: en git
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: los roles dicen quién puede iniciar sesión, qué formularios ve y ejecuta cada usuario y qué más puede hacer en la aplicación.

---

## Los roles en un repositorio

Los roles son una lista bajo `controller_roles:`, leída del repositorio que tiene el tipo de uso **Roles**, un repositorio como máximo.

```yaml
# roles.yaml
controller_roles:
  - name: admin
    groups:
      - local/admins
      - ldap/Domain Admins
  - name: operators
    description: Run the daily forms
    groups:
      - local/operators
      - entraid/6f1c2a4e-0b7d-4c55-9a1e-3d2f8b7c9e10
    users:
      - ldap/jdoe
    runners:
      - rte-main
    options:
      allowJobRelaunch: true
  - name: default
    groups: []
    options:
      showDebugButtons: false
```

El tipo de uso **Roles** está bajo **Acceso** en el paso **Uso** de un repositorio (consulta [Los tipos de uso](config-as-code.html#the-usage-types)). Cualquier archivo YAML del repositorio, con cualquier nombre y en cualquier carpeta, que dé `controller_roles:` en su nivel superior contiene roles: un archivo puede contenerlos todos, o pueden repartirse en varios, servidos en el orden de sus archivos. Un rol se identifica por su nombre, así que se da una sola vez, en un solo archivo.

Cada rol se comprueba por separado: uno que no es válido se rechaza solo, se sirve mientras tanto la última versión leída, y los demás se sirven. Un rol que nombra un grupo o usuario local, un runner o un almacén de secretos que no existe se sirve tal cual, y el nombre se indica en la página del repositorio y en la salida de su pull, para que una errata no pase desapercibida. Los roles `admin` y `default` existen siempre: uno que un pull ya no da conserva su última versión, y si no, `admin` contiene `local/admins` y `default` nada más que los valores predeterminados de la aplicación.

Sin un repositorio para ellos, los roles son los de la configuración base: su copia en la base de datos, o el archivo de [`CONFIG_PATH`](../customization/paths.html#env_CONFIG_PATH) (consulta [Dónde se lee la configuración base](../customization/configuration.html#where-the-base-configuration-is-read-from)). Activar **Roles** para un repositorio los escribe en él, a la espera de su **Push** (consulta [Activar o desactivar un uso](config-as-code.html#turning-a-usage-on-or-off)).

---

## Campos de un rol

Cada entrada de `controller_roles:` tiene estos campos; un rol nombra al menos un grupo o un usuario, salvo el rol `default`.

| Campo | Qué contiene |
|---|---|
| `name` | El nombre del rol, único entre los roles; un formulario lo lista en sus `roles` |
| `description` | Para qué sirve el rol, mostrado en la lista de roles |
| `groups` | Los grupos cuyos miembros reciben el rol, cada uno con su prefijo: `local/operators`, `ldap/Domain Admins` |
| `users` | Los usuarios que reciben el rol, cada uno con su prefijo: `local/jane`, `ldap/jdoe`, `entraid/jane@example.com` |
| `options` | Lo que pueden hacer los usuarios del rol, consulta [Opciones de rol](#role-options) |
| `credentials` | Las credenciales que pueden usar los usuarios del rol, como expresiones regulares que cubren el nombre entero (desde la 7.0.0) |
| `secretStores` | Los almacenes de secretos que los usuarios del rol pueden leer en línea, por nombre (desde la 7.0.0) |
| `runners` | Los runners en los que pueden ejecutarse los trabajos del rol, por nombre (desde la 7.0.0) |

Un usuario sin ningún rol que liste `credentials` puede usar todas las credenciales. En cuanto uno de sus roles las lista, puede usar lo que permita cualquiera de los roles que las listan, y el rol `admin` nunca está limitado; `__self__` es la propia base de datos de AnsibleForms. Un lanzamiento que necesita una credencial que los roles no permiten se rechaza antes de crear el trabajo. `secretStores` y `runners` se combinan entre roles de la misma forma: `runners` limita el `runner` del formulario, o el runner predeterminado cuando no nombra ninguno.

---

## Quién recibe un rol

Un rol nombra a sus miembros por su origen y su nombre, y un usuario recibe cada rol que lo nombra a él o a uno de sus grupos.

| Prefijo | Nombra | Asignación |
|---|---|---|
| `local/` | Un usuario o grupo local | [Cuentas locales](../authentication/local.html#mapping-to-roles) |
| `ldap/` | Un usuario LDAP por su nombre de usuario, un grupo por su CN, ambos distinguiendo mayúsculas | [LDAP](../authentication/ldap.html#mapping-to-roles) |
| `entraid/` | Un usuario de Microsoft Entra ID por su UPN, un grupo por su object id (preferido) o su nombre visible | [Microsoft Entra ID](../authentication/entra-id.html#mapping-to-roles) |
| `oidc/` | Un usuario OIDC por su `preferred_username`, un grupo tal como lo da el claim de grupos del proveedor | [OpenID Connect](../authentication/oidc.html#mapping-to-roles) |

`azuread/`, el prefijo de Entra ID de antes de la 7.3, sigue funcionando igual que `entraid/`, obsoleto y eliminado en la 8.0; la aplicación escribe `entraid/`. Un token bearer [JWT](../authentication/jwt.html) se trata como un inicio de sesión OIDC. Cómo encuentra un inicio de sesión los grupos de un usuario se describe en [Del usuario a los roles](../authentication/#from-user-to-roles), y las vistas [Cuenta](../profile/account.html) y [Permisos](../profile/permissions.html) del perfil muestran a cada usuario lo que ha recibido.

---

## Los roles admin y default

Todo conjunto de roles tiene un rol `admin` y un rol `default`, y la página de roles muestra ambos como **Requerido**: se rechaza un guardado sin alguno de los dos. Los miembros de `admin` son administradores: todos los formularios, el diseñador, la configuración y los usuarios. Un rol con otro nombre hace también administradores a sus miembros con la [opción `admin`](#role-options), así un equipo conserva su propia nomenclatura (`platformAdmins`, `infra_admins`). Cuando los roles no se pueden leer en absoluto, los miembros de `local/admins` siguen recibiendo el rol `admin`, para que puedan iniciar sesión y corregirlos.

Todo usuario con sesión iniciada tiene el rol `default`, así que un formulario con `roles: [default]` está abierto a todos los que pueden iniciar sesión. No hay acceso anónimo: nadie recibe este rol sin iniciar sesión. No nombra grupos ni usuarios, ya que se aplica a todos, y sus `options` son los valores predeterminados de todos, como se describe en [Opciones de rol](#role-options).

`default` se llamaba `public` antes de la 7.0.0, y el nombre antiguo sigue funcionando:

- **En un formulario**, `roles: [public]` sigue coincidiendo con todos los usuarios, así que tus formularios no necesitan cambios.
- **En la configuración base**, un rol llamado `public` se renombra a `default` al cargarse, tras una copia de seguridad.
- **En una plantilla ytt**, el rol se renombra solo en lo que produce, con un aviso; la 8.0 rechaza ahí `public`.

Un conjunto de roles con un rol `default` y un rol `public` a la vez se rechaza, porque son el mismo rol.

---

## Editar los roles en la aplicación

Los roles también se editan en **Configuración > Acceso > Roles**, y un guardado los escribe de vuelta allí de donde se leen. **Agregar rol** abre el asistente **Nuevo rol**, en cuatro pasos desde la 7.8.0:

| Paso | Qué pide |
|---|---|
| **Detalles** | El nombre, único entre los roles, y la descripción. **Siguiente** espera un nombre que no tenga ningún otro rol |
| **Permisos** | Las [opciones de rol](#role-options), en sus cuatro grupos, partiendo de los valores predeterminados de todos |
| **Usuarios** | Los usuarios que nombra el rol, cada uno elegido con **Agregar usuario** |
| **Grupos** | Los grupos que nombra el rol, cada uno elegido con **Agregar grupo** |

**Guardar**, en el último paso, añade el rol y guarda los roles; cuando se rechaza el guardado, el asistente sigue abierto y no se añade nada. Una fila de la lista abre la página del rol, con sus pestañas **Detalles** (nombre, descripción y permisos), **Usuarios**, **Grupos** y **Formularios**. **Agregar rol** está desactivado mientras los roles no se pueden guardar desde la página, por ejemplo cuando vienen de una plantilla ytt.

Un usuario con acceso a la configuración cambia los roles, pero solo un administrador cambia a quién hace administrador el rol `admin`, y ningún guardado puede quitar la administración al administrador que guarda. Un guardado se rechaza mientras alguien tiene el [bloqueo del diseñador](../designer/lock.html).

Con un repositorio para los roles, un guardado escribe solo los roles que cambió, cada uno en su propio archivo, conservando los comentarios y las demás entradas, y el cambio espera el **Push** del repositorio. Se rechaza mientras el repositorio no está clonado, mientras sus roles son una plantilla ytt, o mientras git contiene un rol que la aplicación rechaza: corrígelo primero en git.

---

## Opciones de rol

Las `options` de un rol activan o desactivan funciones para sus miembros. La página del rol las muestra en cuatro grupos, cada opción con una (i) que dice lo que da, el mismo texto que muestra la vista **Permisos** del perfil:

| Opción | Permite al usuario | Predeterminado |
|---|---|---|
| **Configuración** | | |
| `showSettings` | Ver y cambiar todas las páginas de configuración; el registro del servidor y las copias de seguridad tienen sus propias opciones | Solo admins |
| `showAppearanceSettings` | Cambiar la configuración de apariencia, sin el resto de la configuración (desde la 7.3.0) | Desactivado |
| `showConnectionsSettings` | Gestionar la configuración de conexiones (credenciales, runners y más), sin el resto de la configuración (desde la 7.3.0) | Desactivado |
| `showLogs` | Ver el registro del servidor | Solo admins |
| `showAuditLog` | Ver el registro de auditoría, sin el resto de la configuración (desde la 7.3.0) | Solo admins |
| `allowBackupOps` | Hacer copias de seguridad de la base de datos y restaurarla | Solo admins |
| **Diseñador** | | |
| `showDesigner` | Ver y usar el diseñador | Solo admins |
| `allowFormDesign` | Editar los formularios, las categorías y las constantes en el diseñador. Sin ella, solo lectura (desde la 7.3.0) | Activado |
| `designAllForms` | Ver y editar todos los formularios en el diseñador. Sin ella, solo los formularios de los roles del usuario (desde la 7.5.0) | Activado |
| `allowPlaybookDesign` | Editar los playbooks en el diseñador: guardarlos, crearlos, quitarlos y hacer push. Sin ella, solo lectura | Activado |
| `designAllPlaybooks` | Ver y editar todos los playbooks en el diseñador. Sin ella, solo los que usan los formularios del usuario o que ningún formulario usa aún (desde la 7.5.0) | Activado |
| `allowWorkflowDesign` | Editar los workflows en el diseñador: guardarlos, crearlos, quitarlos y hacer push. Sin ella, solo lectura | Activado |
| `designAllWorkflows` | Ver y editar todos los workflows en el diseñador. Sin ella, solo los que usan los formularios del usuario o que ningún formulario usa aún (desde la 7.5.0) | Activado |
| `allowInventoryDesign` | Editar los inventarios en el diseñador: guardarlos, crearlos, quitarlos y hacer push. Sin ella, solo lectura | Activado |
| `allowVarsFileDesign` | Editar los archivos de variables en el diseñador: guardarlos, crearlos, quitarlos y hacer push. Sin ella, solo lectura | Activado |
| `allowRteDesign` | Editar los [entornos de ejecución](../rte/designer.html) en el diseñador. Sin ella, solo lectura (desde la 7.8.0) | Activado |
| `allowRteBuild` | Construir los entornos de ejecución en un [builder](../rte/builder.html) (desde la 7.8.0) | Solo admins |
| `manageBuilders` | Añadir, aprobar, rechazar y quitar los builders (desde la 7.8.0) | Solo admins |
| **Trabajos** | | |
| `showJobs` | Ver la página de trabajos | Activado |
| `showAllJobLogs` | Ver los trabajos de todos los usuarios, no solo los suyos | Solo admins |
| `manageAllJobs` | Abortar, eliminar y relanzar los trabajos de todos los usuarios; eliminar y relanzar también necesitan las dos opciones siguientes (desde la 7.3.0) | Solo admins |
| `showExtravars` | Ver las extravars de un formulario y de un trabajo | Activado |
| `showDebugButtons` | Ver los botones de depuración de un formulario | Activado |
| `showArtifacts` | Ver los artefactos de un trabajo: lo que devuelve un trabajo en AWX, o lo que un playbook recogió con `set_stats` | Activado |
| `allowVerboseMode` | Ejecutar trabajos en modo detallado | Activado |
| `allowJobRelaunch` | Relanzar un trabajo con los datos del formulario de una ejecución anterior | Solo admins |
| `allowJobDeletion` | Eliminar trabajos: los suyos, o los de todos los usuarios con `manageAllJobs`. Sin ella, el historial de trabajos se conserva completo (desde la 7.3.0) | Activado |
| `allowScheduledJobs` | Crear y gestionar programaciones recurrentes y puntuales, en la página **Programaciones** (consulta el aviso más abajo) | Solo admins |
| `allowPlannedJobs` | Planificar un trabajo para que se ejecute una vez a una hora fijada (**Ejecutar más tarde**) | Activado |
| `allowStoredJobs` | Guardar los datos de un formulario y volver a cargarlos más tarde | Activado |
| `allowStoredJobsShare` | Compartir un [trabajo guardado](../jobs/stored-jobs.html) con otros usuarios, que lo cargan desde el formulario; sigue siendo suyo (desde la 7.5.0) | Solo admins |
| `allowStoredJobsViewAll` | Ver y cargar los trabajos guardados que compartieron otros usuarios (desde la 7.5.0) | Solo admins |
| `allowFileUploads` | Subir archivos mediante los campos de archivo de un formulario (desde la 7.3.0) | Activado |
| **Acceso e integraciones** | | |
| `admin` | Ser administrador, como los miembros del rol `admin`: todos los formularios, el diseñador, la configuración y los usuarios (desde la 7.6.0) | Desactivado; siempre activado para `admin`, nunca para `default` |
| `allowLogin` | Iniciar sesión en AnsibleForms | Activado |
| `allowChat` | Usar el [asistente de chat](../chat/), cuando está habilitado | Activado |
| `allowMcp` | Usar el [servidor MCP](../mcp/) desde un agente de IA, cuando está habilitado | El `allowChat` del rol |
| `allowApiTokens` | Crear [tokens de API](../profile/api-token.html) para scripts, hasta la duración máxima que permite la instancia (desde la 7.3.0) | Solo admins |
| `extendedTokenExpiration` | Crear también tokens de API que no caducan nunca; necesita `allowApiTokens` | Desactivado |

Algunas opciones incluyen otras, y la página del rol muestra las incluidas activadas y en gris:

- **`showSettings`** da también `showAppearanceSettings`, `showConnectionsSettings` y `showAuditLog`.
- **`manageAllJobs`** da también `showAllJobLogs`, ya que actuar sobre los trabajos de todos implica verlos.
- **Las opciones de diseño** solo cuentan con `showDesigner`, y `extendedTokenExpiration` solo con `allowApiTokens`.

Hasta la 7.2.0, `showAllJobLogs` también permitía al usuario abortar y eliminar los trabajos que mostraba; desde la 7.3.0 eso requiere `manageAllJobs`. Un rol de antes de la 7.3.0 con `extendedTokenExpiration` y sin `allowApiTokens` recibe `allowApiTokens`, así que conserva sus tokens.

`designAllForms`, `designAllPlaybooks` y `designAllWorkflows` están siempre activadas para los admins, y lo que el diseñador muestra a un usuario sin ellas se describe en [Diseñadores limitados](../designer/#limited-designers).

`admin` hace administradores a los usuarios de un rol se llame como se llame: reciben el rol `admin` al iniciar sesión, con sus valores predeterminados. Solo un administrador lo activa en un rol que tiene miembros, o añade miembros a un rol así, y se rechaza guardar unos roles que quitarían la administración al administrador que los guarda.

**Solo admins** significa activado para los usuarios que tienen el rol `admin`, y desactivado para todos los demás. Cuando un usuario coincide con varios roles, las opciones se combinan así:

- **Entre los roles del usuario**, una opción solo está activada cuando todos los roles que la definen coinciden: gana un `false` explícito.
- **El rol `default`** completa las opciones que no define ningún otro rol del usuario, así que puede dar valores para todos.
- **Las opciones que no se definen en ningún sitio** toman el valor predeterminado de la tabla.

`showExtraVars`, con V mayúscula, se acepta como otra forma de escribir `showExtravars`; cuando cualquiera de las dos es `false`, la opción está desactivada.

{: .warning }
> Trata `allowScheduledJobs` como una opción de nivel de admin. Las programaciones no pertenecen al usuario que las creó: todo usuario con la opción ve y puede cambiar todas las programaciones. Una programación además se ejecuta con derechos de admin, para cualquier formulario, sea cual sea el acceso del creador. Concédela solo a roles en los que confiarías como admins.

{: .warning }
> `allowLogin: false` en el rol `default` deja fuera a todo usuario cuyos otros roles no definan `allowLogin: true`, incluidos los admins. Vuelve a concederla en los roles que deben iniciar sesión antes de guardar.
