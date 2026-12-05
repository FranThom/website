---
layout: default
title: Què hi ha dins
parent: Entorns d'execució
nav_order: 1
translated_from: e97e3358714823dd97ac7e547031469986014fe8
---

# Què hi ha dins d'un entorn d'execució
{: .no_toc }

Les tres imatges publicades, les teves, i el contracte que parla un runner
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Les imatges de l'RTE

Un entorn d'execució és la imatge en què s'executa una tasca: python, ansible-core, i les col·leccions i biblioteques que fan servir els playbooks. Se'n publiquen tres en capes, cadascuna construïda sobre l'anterior, amb les mateixes etiquetes que el controlador (vegeu [Etiquetes d'imatge](../installation/#image-tags)):

| Imatge | Què conté | Fes-la servir |
|---|---|---|
| `ghcr.io/ansibleforms/ansibleforms-rte-base` | Node.js i el controlador (el [runner de Node](run.html)), git, ssh i sshpass. Sense python ni ansible, així que tota sola no executa cap playbook | Per construir una imatge amb les teves pròpies versions de python i ansible |
| `ghcr.io/ansibleforms/ansibleforms-rte-core` | La base, més python 3.14, ansible-core i unes quantes biblioteques habituals (`jmespath`, `netaddr`, `requests`, `paramiko`). Sense col·leccions | Per construir una imatge més petita només amb les col·leccions i les biblioteques que fan servir els teus playbooks |
| `ghcr.io/ansibleforms/ansibleforms-rte-full` | La core, més el paquet `ansible` sobre el mateix ansible-core, i el que tenia la imatge d'AnsibleForms 6.5: les col·leccions de NetApp, AWS i community, `pandas`, `pyvmomi`, `boto3`, el client de mariadb, ytt i unes quantes eines del sistema | Executa-la tal com és: els playbooks de la 6.5 hi troben el que feien servir |

El [Runner](runner/) executa cada tasca en un contenidor d'una d'elles, `rte-core` tret que s'indiqui una altra cosa, i el runner de Node s'executa ell mateix en una d'elles. Totes les capes s'executen amb l'usuari `node` (uid 1000), i els playbooks també s'executen amb aquest usuari.

Des de la 7.6.0 cada capa es publica per a `linux/amd64` i `linux/arm64` amb la mateixa etiqueta. Una imatge que construeixes a partir d'una d'elles es construeix per a l'arquitectura de la màquina que la construeix: per a amfitrions arm64, construeix-la en un d'ells, o amb `docker buildx build --platform linux/arm64`.

---

## Construir el teu propi RTE

Construeix sobre `ansibleforms-rte-core` i afegeix les col·leccions i biblioteques de python dels teus playbooks, com aquest de NetApp:

```dockerfile
FROM ghcr.io/ansibleforms/ansibleforms-rte-core:7
RUN ansible-galaxy collection install netapp.ontap -p /usr/share/ansible/collections \
 && pip install --no-cache-dir netapp-lib netapp-ontap
```

L'entorn de python i la carpeta de col·leccions pertanyen a `node`, així que aquestes instal·lacions no necessiten root. Una capa que instal·la paquets del sistema canvia a `USER root` per fer-ho i torna a `USER node` al final. Per portar el teu propi python i ansible, construeix sobre `ansibleforms-rte-base`, que no té cap dels dos.

Mantén la imatge a la versió del controlador: `:7` segueix el `:7` del controlador. Les col·leccions i els rols també es poden muntar en lloc d'incloure'ls a la imatge, a `/etc/ansible/collections` i `/etc/ansible/roles`. Llavors no cal reconstruir la imatge per a cada canvi, però el que s'executa depèn d'aquell volum; les biblioteques de python sempre van a la imatge. Incloure-ho tot a la imatge és reproduïble i arrenca de pressa, i per això és la manera de fer-ho en producció.

El Dissenyador també pot definir una imatge així i construir-la per tu: vegeu [Al Dissenyador](designer.html).

---

## El contracte

El que han de compartir el controlador i un runner d'AnsibleForms és el seu contracte, un número que tots dos indiquen. Un runner d'una versió més antiga continua funcionant amb un controlador més nou mentre tots dos parlin el mateix contracte; quan una versió el canvia, les seves notes de versió diuen que cal actualitzar els runners. Cada mode té el seu:

| Mode | Contracte | Si no coincideix |
|---|---|---|
| Sortint, Entrant | 3, nou a la 7.3.0 | El controlador tanca el sòcol del runner amb el codi `4409` i registra *Runner '&lt;name&gt;' speaks contract &lt;n&gt;, this app (&lt;release&gt;) contract 3: refused*. Un runner sortint registra *the controller speaks another contract (an upgrade in progress?): dialing again in 60 seconds*. Una tasca enviada amb un altre contracte es rebutja |
| Base de dades (obsolet) | 2, des de la 7.0.0 | El runner rebutja les tasques del controlador |

**Prova la connexió** al runner indica quin contracte parla i quin necessita el controlador (vegeu [Prova la connexió](../runners/runner-page.html#test-connection)), i la fila **Runners** de la pàgina **Estat** fa la mateixa comprovació.
