---
layout: default
title: Constants
parent: Repositoris Git
nav_order: 8
redirect_from:
  - /config/constants.html
translated_from: 67f41310ac3a4099980c597b279e7bfe14483cf2
---

# Constants
{: .no_toc }

Valors que tots els formularis poden reutilitzar, desats sota controller_constants: a git
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a dissenyadors: les constants contenen els valors que comparteixen molts formularis, l'adreça d'un servidor o una llista de centres de dades, escrits una vegada i nomenats a qualsevol formulari.

---

## Les constants en un repositori

Les constants són un sol mapa sota `controller_constants:`, que es llegeix del repositori amb el tipus d'ús **Constants**, com a màxim un repositori.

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

El tipus d'ús **Constants** és sota **Dissenyador** al pas **Ús** d'un repositori (vegeu [Els tipus d'ús](config-as-code.html#the-usage-types)). Qualsevol fitxer YAML del repositori, amb qualsevol nom i a qualsevol carpeta, que dona `controller_constants:` al nivell superior conté constants: un fitxer les pot contenir totes, o es poden repartir en diversos, amb cada constant donada una sola vegada. Un repositori que encara no en conté cap rep les primeres a `constants/constants.yaml`.

El valor d'una constant és lliure: un text, un nombre, un booleà, una llista o un mapa, imbricat tan endins com vulguis. La seva clau és el seu nom, únic entre les claus del mateix nivell.

Sense un repositori per a elles, les constants són fitxers de la carpeta local [`CONSTANTS_PATH`](../customization/#env_CONSTANTS_PATH) des de la 7.9.0, amb el mateix format, i un **Push** al Dissenyador les mou a un repositori (vegeu [Enviar contingut local](designer.html#pushing-local-content)).

---

## Com les fan servir els formularis

Tots els formularis tenen totes les constants, nomenades com es nomena un camp, en un [marcador](../expressions/placeholders.html): `$(SERVERX)`, o una part d'una amb `$(VCENTER.fqdn)`.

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

Un marcador entra dins d'una constant com entra dins d'un camp d'expressió: `$(VCENTER)` dona el mapa sencer, `$(VCENTER.fqdn)` un dels seus valors, `$(DATACENTERS[0])` el primer d'una llista. Un valor dels `varsFiles` del formulari es nomena de la mateixa manera, així que mantén-ne els noms diferents dels de les constants.

Una constant no és una extravar per si mateixa: el playbook rep els camps del formulari, no les seves constants. Per passar-ne una, dona-la a un camp, com fa més amunt el camp `local_out` `vcenter` (vegeu [Expressions locals](../expressions/local.html)). Un nou llançament i una tasca desada no conserven mai una constant, i llegeixen la del moment.

---

## Editar-les al Dissenyador

La secció **Constants** del Dissenyador edita les constants, amb l'[opció de rol](roles.html#role-options) `allowFormDesign`; sense aquesta opció són de només lectura. El seu explorador de fitxers llista els fitxers que donen `controller_constants:`, on **Carpeta nova** i **Fitxer nou** n'afegeixen un i la × vermella d'una fila en suprimeix un. El fitxer obert es mostra en tres pestanyes:

| Pestanya | Què mostra |
|---|---|
| **Visual** | Les constants com un esquema: **Afegeix una constant**, **Afegeix una subclau**, una clau posada sota la clau de dalt o treta de sota la seva clau |
| **YAML** | El fitxer tal com és, amb els comentaris conservats, i només la clau superior `controller_constants:` |
| **Previsualització** | Cada constant amb la seva referència, `$(NAME)`, per copiar-la, i els formularis que la fan servir |

**Desa** escriu el fitxer, i amb un repositori el canvi espera el seu **Push**, com tots els desaments del Dissenyador (vegeu [Dissenyador i push](designer.html)). A la secció Formularis, **Insereix una constant** a la barra d'eines posa la referència d'una constant al cursor del YAML.
