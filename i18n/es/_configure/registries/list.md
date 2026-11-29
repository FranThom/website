---
layout: default
title: La página de registros
parent: Registros
nav_order: 1
translated_from: 9c00fbb1c2be8ea5d0ad622b2d27a39d0f7d792d
---

# La página de registros
{: .no_toc }

La lista de registros, sus columnas y el diálogo que añade uno
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## La lista

La página de **Conexiones > Registros** lista todos los registros con estas columnas:

| Columna | Significado |
|---|---|
| Habilitado | Si las compilaciones y los trabajos pueden usarlo, consulta [Desactivar un registro](../registries.html#turning-a-registry-off) |
| Nombre | Cómo lo nombra un entorno de ejecución, con `registry: { name: <name> }` |
| Dirección | Su host, con su puerto y su ruta si los tiene |
| Descripción | Para qué sirve |

**Columnas** añade **Usado por**, oculta por defecto: cuántos entornos de ejecución lo nombran (consulta [Usado por](registry-page.html#used-by)).
Ninguna columna muestra un usuario ni una contraseña: el acceso es el de su credencial, en **Conexiones > Credenciales**.

---

## Añadir un registro

**Añadir registro** abre un diálogo en tres pasos, como el de un runner.

| Paso | Campos |
|---|---|
| Registro | **Nombre** y **Descripción**. El nombre es obligatorio y único |
| Conexión | **Dirección**, obligatoria: `registry.example.com`, `ghcr.io/myorg`. **Comprobación TLS**, activada: desactívala para un certificado autofirmado |
| Credenciales | **Credencial**, opcional: una credencial de tipo **Registro de contenedores**. Solo se ofrecen esas; ninguna para un registro público |

En el paso **Credenciales**, **Añadir credencial** abre el diálogo de una credencial nueva de tipo **Registro de contenedores** (consulta
[La página de credenciales](../credentials/list.html)) y la elige una vez guardada, así que un registro y su acceso se pueden añadir de una vez.
Esa credencial pide un usuario y su **Contraseña o token**, y ninguna dirección.

---

## El menú de la fila

Una fila abre la página propia del registro, y su menú ofrece:

| Acción | Qué hace |
|---|---|
| Editar | Abre su página |
| Probar conexión | Inicia sesión en la API v2 del registro con el acceso de su credencial, y dice si ha funcionado |
| Activar o Desactivar | Lo activa o lo desactiva al instante, según corresponda |
| Eliminar | Elimina el registro, tras una confirmación. Se rechaza mientras un entorno de ejecución lo nombre; su credencial se queda |
