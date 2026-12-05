---
layout: default
title: Categorías
parent: Repositorios git
nav_order: 7
redirect_from:
  - /config/categories.html
translated_from: 8495a7b5c12b07482c40efdc04185e7147fbd5d6
---

# Categorías
{: .no_toc }

Agrupa los formularios de la página Formularios, bajo controller_categories:
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores y diseñadores: las categorías forman el árbol del menú de la página Formularios, cada una con su icono, y un formulario nombra las suyas.

---

## Las categorías en un repositorio

Las categorías son una lista bajo `controller_categories:`, leída del repositorio que tiene el tipo de uso **Categorías**, un repositorio como máximo.

```yaml
# categories/categories.yaml
controller_categories:
  - name: Default          # obligatoria, exactamente así
    icon: bars
  - name: Provisioning
    icon: pencil-alt
  - name: Decommissioning
    icon: trash-alt
    items:                 # subcategorías
      - name: Linux
        icon: star
      - name: Windows
        icon: bullseye
```

El tipo de uso **Categorías** está bajo **Diseñador** en el paso **Uso** de un repositorio (consulta [Los tipos de uso](config-as-code.html#the-usage-types)). Cualquier archivo YAML del repositorio, con cualquier nombre y en cualquier carpeta, que dé `controller_categories:` en su nivel superior contiene categorías: un archivo puede contenerlas todas, o pueden repartirse en varios, dando cada categoría una sola vez. Un repositorio que aún no contiene ninguna recibe las primeras en `categories/categories.yaml`.

Sin un repositorio para ellas, las categorías son archivos de la carpeta local [`CATEGORIES_PATH`](../customization/#env_CATEGORIES_PATH) desde la 7.9.0, en el mismo formato, y un **Push** en el Diseñador las mueve a un repositorio (consulta [Enviar contenido local](designer.html#pushing-local-content)).

---

## Campos de una categoría

Cada entrada de `controller_categories:`, y de los `items` de una categoría, tiene estos campos:

| Campo | Qué contiene |
|---|---|
| `name` | El nombre de la categoría, de 2 a 50 caracteres sin `/`, único entre las categorías del mismo nivel. Obligatorio |
| `icon` | Un icono gratuito de [Font Awesome 6](https://fontawesome.com/search?ic=free), por su nombre: `bars`, `database`, `server`. Obligatorio |
| `items` | Las subcategorías, cada una una categoría con los mismos campos (desde la 3.1.0) |

La categoría `Default` es obligatoria, en el nivel superior y exactamente como `name: Default` con `icon: bars`: no se puede renombrar, cambiar de icono, mover ni darle `items`, o todo guardado falla. Contiene los formularios que no nombran ninguna categoría.

---

## Cómo las usan los formularios

Un formulario lista sus categorías en sus `categories`, cada una por su ruta: una subcategoría es el nombre de su padre, una `/` y luego el suyo.

```yaml
name: Delete virtual machine
categories:
  - Decommissioning/Linux
  - Decommissioning/Windows
```

Un formulario aparece bajo cada categoría que nombra, y siempre bajo **Todos los formularios**. Un formulario sin `categories` aparece bajo **Default**. Mover o renombrar una categoría cambia su ruta y las de sus subcategorías: los formularios que aún nombran la ruta antigua dejan de aparecer bajo ella, y el Diseñador avisa, nombrando esas rutas.

---

## Editarlas en el Diseñador

La sección **Categorías** del Diseñador edita las categorías, con la [opción de rol](roles.html#role-options) `allowFormDesign`; sin ella son de solo lectura. Su explorador de archivos lista los archivos que dan `controller_categories:`, donde **Nueva carpeta** y **Nuevo archivo** añaden uno y la × roja de una fila elimina uno. El archivo abierto se muestra en tres pestañas:

| Pestaña | Qué muestra |
|---|---|
| **Visual** | Las categorías como tabla: **Agregar categoría**, **Agregar subcategoría**, subir o bajar, anidar bajo la categoría de arriba o sacar de su padre |
| **YAML** | El archivo tal cual, con sus comentarios, y solo su clave superior `controller_categories:` |
| **Vista previa** | El menú de la página Formularios, construido con ellas |

**Guardar** escribe el archivo, y con un repositorio el cambio espera su **Push**, como todo guardado del Diseñador (consulta [Diseñador y push](designer.html)). Más sobre las secciones, sus barras de herramientas y sus exploradores en [El diseñador](../designer/).
