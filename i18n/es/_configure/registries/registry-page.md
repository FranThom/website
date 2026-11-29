---
layout: default
title: "La página de un registro"
parent: Registros
nav_order: 2
translated_from: 5f0fddbb6e89419e624a7e39d98c4767d15231af
---

# La página de un registro
{: .no_toc }

Sus pestañas, los entornos de ejecución que lo nombran y su prueba
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Pestañas

La página de un registro muestra los pasos de su diálogo como pestañas, más los entornos de ejecución que lo nombran:

| Pestaña | Qué contiene |
|---|---|
| Detalles | El **Nombre**, el que da el `registry` de un entorno de ejecución, la **Descripción**, la **Dirección** y la **Comprobación TLS**, y luego **Habilitado** |
| Credenciales | La **Credencial** con la que inicia sesión, una credencial de Conexiones > Credenciales de tipo **Registro de contenedores**, o ninguna para un registro público |
| Usado por | Los entornos de ejecución que se suben a él, con el recuento en la pestaña, consulta [Usado por](#used-by) |

Cada pestaña tiene su propia dirección, como `/settings/registries/<id>/used-by`, así que un enlace o un marcador la abre. La búsqueda de
la línea del título filtra todas las pestañas a la vez. Un registro guardado en un [repositorio git](../repositories/config-as-code.html)
muestra ese repositorio arriba de su pestaña **Detalles**.

**Habilitado** y **Comprobación TLS** son campos como los demás: marcan la página como cambiada y los escribe **Guardar**. En la pestaña
**Credenciales**, **Añadir credencial** crea una credencial nueva de tipo **Registro de contenedores** y la elige. Una contraseña o un token
no se vuelve a mostrar una vez guardado: cámbialo en la credencial.

---

## Usado por

La pestaña **Usado por** lista los entornos de ejecución del Diseñador cuyo `registry` nombra este registro.

Una fila abre ese entorno de ejecución en el Diseñador. Cuando no hay ninguno, la pestaña dice
**Ningún entorno de ejecución se sube a este registro**. Mientras liste alguno, el registro no se puede eliminar.

---

## Probar conexión y Eliminar

Los botones de arriba a la derecha actúan sobre el registro tal como está guardado.

**Probar conexión** envía una petición a la API v2 del registro, `https://<host>/v2/`, con el usuario y la contraseña o el token de su credencial.
A un registro que pide un token se le pide uno antes con ese acceso. Sin credencial, basta con un registro que responda en su API.
El mensaje dice **Conexión &lt;name&gt; correcta**, o por qué ha fallado: `the registry refused the login`, o
`the registry needs a login: choose its credential`. Con la **Comprobación TLS** desactivada, el certificado no se comprueba.

**Eliminar** pregunta primero, y después elimina el registro y vuelve a la lista. Se rechaza mientras un entorno de ejecución lo nombre, y el
rechazo nombra cada uno. Su credencial se queda en **Conexiones > Credenciales**. Junto a ellos, **Guardar** guarda las pestañas Detalles y Credenciales.
