---
layout: default
title: Qué contiene
parent: Entornos de ejecución
nav_order: 1
translated_from: 6686272f7c16252d1a155a5af656b522f5c77a71
---

# Qué contiene un entorno de ejecución
{: .no_toc }

Las tres imágenes publicadas, la tuya, y el contrato que habla un runner
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Las imágenes del RTE

Un entorno de ejecución es la imagen en la que se ejecuta un trabajo: python, ansible-core, y las colecciones y librerías que usan los playbooks. Se publican tres en capas, cada una construida sobre la anterior, con las mismas etiquetas que el controlador (consulta [Etiquetas de imagen](../installation/#image-tags)):

| Imagen | Qué contiene | Cuándo usarla |
|---|---|---|
| `ghcr.io/ansibleforms/ansibleforms-rte-base` | Node.js y el controlador (el [runner de Node](run.html)), git, ssh y sshpass. Sin python ni ansible, así que por sí sola no ejecuta ningún playbook | Para construir una imagen con tus propias versiones de python y ansible |
| `ghcr.io/ansibleforms/ansibleforms-rte-core` | La base, más python 3.14, ansible-core y algunas librerías comunes (`jmespath`, `netaddr`, `requests`, `paramiko`). Sin colecciones | Para construir una imagen más pequeña solo con las colecciones y librerías que usan tus playbooks |
| `ghcr.io/ansibleforms/ansibleforms-rte-full` | La core, más el paquete `ansible` sobre el mismo ansible-core, y lo que tenía la imagen de AnsibleForms 6.5: las colecciones de NetApp, AWS y community, `pandas`, `pyvmomi`, `boto3`, el cliente de mariadb, ytt y algunas herramientas del sistema | Úsala tal cual: los playbooks de la 6.5 encuentran lo que usaban |

El [Runner](runner/) ejecuta cada trabajo en un contenedor de una de ellas, `rte-core` salvo que se indique otra, y el runner de Node se ejecuta él mismo en una de ellas. Todas las capas se ejecutan como el usuario `node` (uid 1000), y los playbooks también se ejecutan como ese usuario.

Desde la 7.6.0 cada capa se publica para `linux/amd64` y `linux/arm64` con la misma etiqueta. Una imagen que construyes sobre una de ellas sale para la arquitectura de la máquina que la construye: para hosts arm64, constrúyela en uno o con `docker buildx build --platform linux/arm64`.

---

## Construir tu propio RTE

Construye sobre `ansibleforms-rte-core` y añade las colecciones y librerías de python de tus playbooks, como este Dockerfile de NetApp:

```dockerfile
FROM ghcr.io/ansibleforms/ansibleforms-rte-core:7
RUN ansible-galaxy collection install netapp.ontap -p /usr/share/ansible/collections \
 && pip install --no-cache-dir netapp-lib netapp-ontap
```

El entorno de python y la carpeta de colecciones pertenecen a `node`, así que estas instalaciones no necesitan root. Una capa que instala paquetes del sistema cambia a `USER root` para ellos y vuelve a `USER node` al final. Para usar tu propio python y ansible, construye sobre `ansibleforms-rte-base`, que no tiene ninguno de los dos.

Mantén la imagen en la versión del controlador: `:7` sigue al `:7` del controlador. Las colecciones y los roles también se pueden montar en lugar de incluirlos, en `/etc/ansible/collections` y `/etc/ansible/roles`. Así no hace falta reconstruir con cada cambio, pero lo que se ejecuta depende de ese volumen; las librerías de python van siempre en la imagen. Incluirlo todo en la imagen es reproducible y arranca rápido, por eso es la opción para producción.

El Diseñador también puede definir una imagen así y construirla por ti: consulta [En el Diseñador](designer.html).

---

## El contrato

Lo que el controlador y un runner AnsibleForms deben compartir es su contrato, un número del que informan ambos. Un runner de una versión anterior sigue funcionando con un controlador más reciente mientras ambos hablen el mismo contrato; cuando una versión lo cambia, sus notas de versión indican que hay que actualizar los runners. Cada modo tiene el suyo:

| Modo | Contrato | Si no coinciden |
|---|---|---|
| Saliente, Entrante | 3, nuevo en la 7.3.0 | El controlador cierra el socket del runner con el código `4409` y escribe en el log *Runner '&lt;name&gt;' speaks contract &lt;n&gt;, this app (&lt;release&gt;) contract 3: refused*. Un runner saliente escribe *the controller speaks another contract (an upgrade in progress?): dialing again in 60 seconds*. Un trabajo enviado con otro contrato se rechaza |
| Base de datos (obsoleto) | 2, desde la 7.0.0 | El runner rechaza los trabajos del controlador |

**Probar conexión** en el runner indica qué contrato habla y cuál necesita el controlador (consulta [Probar conexión](../runners/runner-page.html#test-connection)), y la fila **Runners** de la página **Estado** hace la misma comprobación.
