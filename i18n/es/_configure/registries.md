---
layout: default
title: Registros
nav_order: 10.5
has_children: true
has_toc: false
permalink: /registries.html
translated_from: 70b8bd5400fa60da18f7533caf5fff5635ea1e60
---

# Registros
{: .no_toc }

Los registros de contenedores donde se suben los entornos de ejecución
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: nombra los registros de contenedores a los que se suben y de los que se descargan los entornos de ejecución del Diseñador, desde la 7.9.0.

---

## En esta sección

| Página | Qué trata |
|---|---|
| [La página de registros](registries/list.html) | La lista de registros, sus columnas y el diálogo que añade uno |
| [La página de un registro](registries/registry-page.html) | Las pestañas de un registro, los entornos de ejecución que lo nombran, Probar conexión y Eliminar |

---

## Cómo funciona

Desde la 7.9.0 un **registro** es una conexión propia, que se añade en **Conexiones > Registros**, justo debajo de **Repositorios**.
Tiene estos campos:

| Campo | Qué es |
|---|---|
| Nombre | El nombre que da el `registry` de un entorno de ejecución para subirse a él, como `ghcr` |
| Descripción | Para qué sirve, opcional |
| Dirección | El host del registro, con su puerto y su ruta si los tiene: `ghcr.io/myorg`, `registry.example.com:5000` |
| Comprobación TLS | Activada por defecto: se comprueba el certificado del registro. Desactivada para un registro con un certificado autofirmado |
| Credencial | Opcional: una credencial de [Conexiones > Credenciales](credentials.html), de tipo **Registro de contenedores**. Ninguna para un registro público |
| Habilitado | Activado por defecto. Desactivado, no se construye nada hacia él ni se descarga nada de él, consulta [Desactivar un registro](#turning-a-registry-off) |

A un registro siempre se llega por https. Una dirección escrita con `https://` se guarda sin él, y cualquier otro esquema, incluido
`http://`, se rechaza. Con la **Comprobación TLS** desactivada, un [builder](rte/builder.html) sube la imagen y la firma sin comprobar
el certificado del registro, y **Probar conexión** tampoco lo comprueba.

Una credencial de **Registro de contenedores** es solo un acceso: un usuario y su contraseña o token, sin dirección. El registro guarda la
dirección, así que un mismo acceso puede servir a varios registros del mismo servicio. Un registro no tiene ningún secreto propio.

Un [entorno de ejecución](rte/images.html#build-it-in-the-designer) nombra su registro por su nombre, con la ruta de la imagen en él y su etiqueta:

```yaml
runner_rte:
  - name: rte-netapp
    registry:
      name: ghcr               # a registry of Connections > Registries
      path: af/rte-netapp      # the image's path in it, its name when left out
      tag: app                 # the app's release, or a tag of your own
```

Una compilación sube la imagen a la dirección del registro con el acceso de su credencial, y envía su comprobación TLS al builder. Un trabajo
de un formulario que nombra ese entorno de ejecución (`executionEnvironment`) descarga la imagen del mismo registro, con el mismo acceso.

---

## Desactivar un registro

Un registro desactivado se conserva tal como está, pero nada lo usa hasta que se vuelve a activar.

Desactívalo con **Desactivar** en el menú de su fila, al instante, o con el interruptor **Habilitado** al final de su pestaña **Detalles**, que escribe
**Guardar**. Mientras está desactivado, se rechazan la compilación de un entorno de ejecución que lo nombra, un trabajo cuya imagen se descarga de él
y su **Probar conexión**, cada uno con el mensaje `The registry '<name>' is disabled`. Nunca se toma otro registro en su lugar.

---

## Credenciales en uso

Una credencial con la que inicia sesión un registro está en uso, como una con la que se conecta una base de datos.

No se puede eliminar ni renombrar mientras un registro la nombre, y la pestaña **Usado por** de su página lista los registros (consulta
[Credenciales en uso](credentials.html#credentials-in-use)). Eliminar un registro deja su credencial tal como está.

Un registro no se puede eliminar mientras un entorno de ejecución lo nombre: el rechazo nombra cada uno. Nombra antes otro registro en ellos.

---

## Quién gestiona los registros

Los registros siguen las opciones de rol de las demás conexiones.

La lista, la página de un registro y su API necesitan la opción de rol `showSettings` o `showConnectionsSettings`. Una credencial de
**Registro de contenedores** solo la puede cambiar y nombrar un admin, como la de un runner (consulta
[Quién puede cambiar una credencial](credentials.html#who-may-change-a-credential)): solo un admin puede hacer que un registro inicie sesión
con una, o cambiar la dirección de un registro que nombra una, ya que su acceso iría entonces a esa dirección. Otro usuario puede guardar
de nuevo un registro con la credencial que ya nombra.

Un registro declarado en la [semilla de configuración](seed/) es de solo lectura en su página: cámbialo en el archivo de la semilla.

---

## La semilla de configuración

Una semilla declara sus registros en una sección `registries:`, que se aplica después de las credenciales que nombran.

Cada entrada tiene un `name` y una `url` y, opcionalmente, una `description`, una `credential` de tipo registry, `tls_verify` (activado salvo
que se diga lo contrario) y `enabled` (`false` lo desactiva). La credencial puede venir de la sección `credentials` de la misma semilla o ser
una creada en la aplicación:

```yaml
credentials:
  items:
    - name: ghcr-login
      credential_type: registry   # a user and its password or token, no address
      user: af-bot
      password: ${SEED_GHCR_TOKEN}

registries:
  items:
    - name: ghcr                  # the name a runtime environment's registry gives
      description: The team's images
      url: ghcr.io/myorg
      credential: ghcr-login      # a credential of type registry; none for a public registry
    - name: lab
      url: registry.lab.example.com:5000
      tls_verify: false           # a self-signed certificate
```

Consulta el [ejemplo](seed/example.html) completo y [Objetos gestionados](seed/managed-objects.html) para ver cómo la semilla se adueña de lo que declara.

---

## En un repositorio git

Un repositorio con el uso **Registros** (`use_for_registries`) contiene los registros, como las demás conexiones que puede contener.

Cada entrada de una lista `controller_registries:`, en cualquier archivo YAML de ese repositorio, es una entrada de la sección `registries:` de la
semilla. Una entrada cuya credencial todavía no está espera, y se vuelve a leer la próxima vez que se descargan las credenciales. Una entrada que
todavía nombra un entorno de ejecución no se puede quitar. Consulta [Configuración en git](repositories/config-as-code.html#registries).

---

## La API REST

Los scripts gestionan los registros mediante la [API REST](api/), en `/api/v2/registry`, con las mismas opciones de rol que la página.

| Llamada | Qué hace |
|---|---|
| `GET /api/v2/registry` | Lista los registros, cada uno con cuántos entornos de ejecución lo nombran (`used_by_count`) |
| `GET /api/v2/registry?name=<name>` | Obtiene el registro con ese nombre |
| `GET /api/v2/registry/<id>` | Obtiene un registro, con los entornos de ejecución que lo nombran (`used_by`) |
| `POST /api/v2/registry` | Añade un registro: su `name` y su `url` y, opcionalmente, `description`, `credential`, `tls_verify` y `enabled` |
| `PUT /api/v2/registry/<id>` | Cambia un registro |
| `DELETE /api/v2/registry/<id>` | Elimina un registro, rechazado mientras un entorno de ejecución lo nombre; su credencial se queda |
| `POST /api/v2/registry/<id>/check` | Lo prueba: inicia sesión en su API v2 con el acceso de su credencial |

```bash
curl -X POST https://forms.example.com/api/v2/registry \
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  -d '{ "name": "ghcr", "url": "ghcr.io/myorg", "credential": "ghcr-login" }'
```

Una dirección que no es válida, o una `credential` que no existe o que no es de tipo registry, se rechaza con `400`.
