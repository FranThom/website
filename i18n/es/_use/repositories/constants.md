---
layout: default
title: Constantes
parent: Repositorios git
nav_order: 8
redirect_from:
  - /config/constants.html
translated_from: 67f41310ac3a4099980c597b279e7bfe14483cf2
---

# Constantes
{: .no_toc }

Valores que todo formulario reutiliza, bajo controller_constants: en git
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para diseñadores: las constantes guardan los valores que comparten muchos formularios, la dirección de un servidor o una lista de centros de datos, escritos una vez y nombrados en cualquier formulario.

---

## Las constantes en un repositorio

Las constantes son un mapa bajo `controller_constants:`, leído del repositorio que tiene el tipo de uso **Constantes**, un repositorio como máximo.

```yaml
# constants/constants.yaml
controller_constants:
  SERVERX: 172.16.0.1          # $(SERVERX)
  VCENTER:
    fqdn: vcenter.demo.local   # $(VCENTER.fqdn)
    ip: 172.16.0.2
  DATACENTERS:
    - Amsterdam
    - Brussels
```

El tipo de uso **Constantes** está bajo **Diseñador** en el paso **Uso** de un repositorio (consulta [Los tipos de uso](config-as-code.html#the-usage-types)). Cualquier archivo YAML del repositorio, con cualquier nombre y en cualquier carpeta, que dé `controller_constants:` en su nivel superior contiene constantes: un archivo puede contenerlas todas, o pueden repartirse en varios, dando cada constante una sola vez. Un repositorio que aún no contiene ninguna recibe las primeras en `constants/constants.yaml`.

El valor de una constante es libre: un texto, un número, un booleano, una lista o un mapa, anidado a la profundidad que quieras. Su clave es su nombre, única entre las claves del mismo nivel.

Sin un repositorio para ellas, las constantes son archivos de la carpeta local [`CONSTANTS_PATH`](../customization/#env_CONSTANTS_PATH) desde la 7.9.0, en el mismo formato, y un **Push** en el Diseñador las mueve a un repositorio (consulta [Enviar contenido local](designer.html#pushing-local-content)).

---

## Cómo las usan los formularios

Todo formulario tiene todas las constantes, nombradas como se nombra un campo, en un [marcador](../expressions/placeholders.html): `$(SERVERX)`, o una parte de una con `$(VCENTER.fqdn)`.

```yaml
- name: server
  type: expression
  expression: "'$(SERVERX)'"
- name: datacenter
  type: enum
  expression: "$(DATACENTERS)"
- name: vcenter
  type: local_out
  expression: "'$(VCENTER.fqdn)'"
```

Un marcador entra en una constante como entra en un campo de expresión: `$(VCENTER)` da el mapa entero, `$(VCENTER.fqdn)` uno de sus valores, `$(DATACENTERS[0])` el primero de una lista. Un valor de los `varsFiles` del formulario se nombra igual, así que mantén sus nombres distintos de los de las constantes.

Una constante no es por sí misma una extravar: el playbook recibe los campos del formulario, no sus constantes. Para pasar una, dásela a un campo, como hace arriba el campo `local_out` `vcenter` (consulta [Expresiones locales](../expressions/local.html)). Un relanzamiento y un trabajo guardado nunca conservan una constante, y leen la del momento.

---

## Editarlas en el Diseñador

La sección **Constantes** del Diseñador edita las constantes, con la [opción de rol](roles.html#role-options) `allowFormDesign`; sin ella son de solo lectura. Su explorador de archivos lista los archivos que dan `controller_constants:`, donde **Nueva carpeta** y **Nuevo archivo** añaden uno y la × roja de una fila elimina uno. El archivo abierto se muestra en tres pestañas:

| Pestaña | Qué muestra |
|---|---|
| **Visual** | Las constantes como esquema: **Agregar constante**, **Agregar subclave**, una clave puesta bajo la clave de arriba o sacada de bajo su clave |
| **YAML** | El archivo tal cual, con sus comentarios, y solo su clave superior `controller_constants:` |
| **Vista previa** | Cada constante con su referencia, `$(NAME)`, para copiarla, y los formularios que la usan |

**Guardar** escribe el archivo, y con un repositorio el cambio espera su **Push**, como todo guardado del Diseñador (consulta [Diseñador y push](designer.html)). En la sección Formularios, **Insertar constante** en la barra de herramientas pone la referencia de una constante en el cursor del YAML.
