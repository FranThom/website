---
layout: default
title: Conceptos
nav_order: 4
translated_from: c26a34732c013100ca19a6f009ead19630bce9c8
---

# Conceptos
{: .no_toc }

Los términos que se usan en esta documentación, cada uno enlazado a su página
{: .fs-6 .fw-300 }

---

## Glosario

Los términos que se usan en esta documentación:

| Término | Significado |
|---|---|
| **[Formulario](forms/)** | Una definición YAML que recoge datos y ejecuta un playbook, una plantilla o un workflow |
| **[Campo de formulario](formfields/)** | Una entrada de un formulario, como `text`, `enum` o `checkbox`; su valor se convierte en una extravar |
| **[Categoría](repositories/categories.html)** | Un grupo del árbol de formularios que se muestra en la página Formularios, guardado bajo `controller_categories:` |
| **[Rol](repositories/roles.html)** | Un conjunto de usuarios y grupos; un formulario lista los roles que pueden verlo y ejecutarlo, `default` para todos |
| **[Expresión](expressions/)** | JavaScript que calcula el valor de un campo, en el navegador (`runLocal: true`) o en el servidor |
| **[Extravars](formfields/)** | Las variables que se envían al playbook o a la plantilla, construidas a partir de los valores de los campos |
| **[Credencial](expressions/credentials.html)** | Un login guardado, cifrado con `ENCRYPTION_SECRET`: un usuario y una contraseña (y host, puerto, base de datos) o, desde la 7.3.0, la dirección y los secretos de un directorio LDAP, un proveedor de SSO, un runner o un HashiCorp Vault |
| **[Almacén de secretos](secret-stores/)** | Una conexión a HashiCorp Vault o CyberArk que proporciona el usuario y la contraseña de una credencial |
| **[Trabajo](gui/forms-and-jobs.html)** | Una ejecución de un formulario, con su estado, sus extravars y su salida, que se conserva en el historial de trabajos |
| **[Runner](runners.html)** | Dónde se ejecuta un trabajo, añadido en **Conexiones > Runners**: un runner de AnsibleForms (tipo `rte`) para playbooks, `awx` (AWX, o la variante `aap` o `ascender`), `semaphore`, `rundeck` o `jenkins` para plantillas y jobs. Un formulario elige uno con `runner:`, o se ejecuta en el runner predeterminado de su tipo |
| **[Runner de AnsibleForms](rte/runner/)** | El runner propio de AnsibleForms, de tipo `rte` (**AnsibleForms** en la aplicación): el Runner, un programa en Go que ejecuta cada trabajo en un contenedor o pod propio |
| **[Runner de Node](rte/run.html)** | El primer runner de AnsibleForms, el servidor arrancado con `AF_ROLE=rte`, que ejecuta cada playbook dentro de su propio contenedor; obsoleto, se elimina en la 8.0 |
| **[Entorno de ejecución](runtime-environments.html)** | RTE, para abreviar: la imagen en la que se ejecuta un trabajo, con python, ansible-core y las colecciones (`ansibleforms-rte-full` o una propia) |
| **[Punto de aprobación](forms/approval.html)** | Una pausa en un trabajo hasta que un usuario con un rol de aprobación lo aprueba o lo rechaza |
| **[Workflow](workflows/)** | Un grafo de playbooks, aprobaciones y otros workflows enlazados en caso de éxito, de fallo o siempre, con la sintaxis de AWX |
| **[Formulario de varios pasos](forms/multistep.html)** | Obsoleto desde la 7: un formulario que ejecuta varios playbooks o plantillas en secuencia; lo sustituye un workflow |
| **[Canal de notificación](notification-channels.html)** | Un servidor de correo, un webhook de Slack o Teams, un chat de Telegram o un webhook al que van las notificaciones y las solicitudes de aprobación |
| **[Diseñador](designer/)** | El editor del navegador para formularios, playbooks, inventories y workflows, que usa una sola persona a la vez |
| **[Subform](forms/subform.html)** | Un conjunto reutilizable de campos que describe las filas de un campo `list` o el objeto de un campo `yaml` |
| **[Constante](repositories/constants.html)** | Un valor que todo formulario puede nombrar en un marcador, `$(NAME)`, guardado bajo `controller_constants:` |
| **[Configuración en git](repositories/config-as-code.html)** | Los ajustes, los roles, las categorías y las constantes guardados en un repositorio git, leídos y escritos en ambos sentidos |
| **[Semilla de configuración](seed/)** | Un archivo YAML (`CONFIG_SEED_PATH`) que declara los objetos de administración, como runners y credenciales |
| **[Carpeta persistente](customization/paths.html)** | La carpeta que contiene los archivos que AnsibleForms debe conservar entre reinicios y actualizaciones |
