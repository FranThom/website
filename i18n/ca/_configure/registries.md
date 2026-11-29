---
layout: default
title: Registres
nav_order: 10.5
has_children: true
has_toc: false
permalink: /registries.html
translated_from: 70b8bd5400fa60da18f7533caf5fff5635ea1e60
---

# Registres
{: .no_toc }

Els registres de contenidors on es pugen els entorns d'execució
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a administradors: anomena els registres de contenidors on es pugen i d'on es baixen els entorns d'execució del Dissenyador, des de la 7.9.0.

---

## En aquesta secció

| Pàgina | Què hi trobaràs |
|---|---|
| [La pàgina de registres](registries/list.html) | La llista de registres, les seves columnes i el diàleg que n'afegeix un |
| [La pàgina d'un registre](registries/registry-page.html) | Les pestanyes d'un registre, els entorns d'execució que el nomenen, Prova la connexió i Suprimeix |

---

## Com funciona

Des de la 7.9.0 un **registre** és una connexió pròpia, que s'afegeix a **Connexions > Registres**, just a sota de **Repositoris**.
Té aquests camps:

| Camp | Què és |
|---|---|
| Nom | El nom que dona el `registry` d'un entorn d'execució per pujar-s'hi, com ara `ghcr` |
| Descripció | Per a què serveix, opcional |
| Adreça | El host del registre, amb el port i el camí si en té: `ghcr.io/myorg`, `registry.example.com:5000` |
| Comprovació TLS | Activada per defecte: es comprova el certificat del registre. Desactivada per a un registre amb un certificat autosignat |
| Credencial | Opcional: una credencial de [Connexions > Credencials](credentials.html), de tipus **Registre de contenidors**. Cap per a un registre públic |
| Habilitat | Activat per defecte. Desactivat, no s'hi compila res ni se'n baixa res, vegeu [Desactivar un registre](#turning-a-registry-off) |

A un registre sempre s'hi arriba per https. Una adreça escrita amb `https://` es desa sense, i qualsevol altre esquema, inclòs `http://`,
es rebutja. Amb la **Comprovació TLS** desactivada, un [builder](rte/builder.html) puja la imatge i la signa sense comprovar el
certificat del registre, i **Prova la connexió** tampoc no el comprova.

Una credencial **Registre de contenidors** només és un accés: un usuari i la seva contrasenya o token, sense adreça. El registre conserva
l'adreça, de manera que un mateix accés pot servir diversos registres del mateix servei. Un registre no té cap secret propi.

Un [entorn d'execució](rte/images.html#build-it-in-the-designer) nomena el seu registre pel nom, amb el camí de la imatge i la seva etiqueta:

```yaml
runner_rte:
  - name: rte-netapp
    registry:
      name: ghcr               # a registry of Connections > Registries
      path: af/rte-netapp      # the image's path in it, its name when left out
      tag: app                 # the app's release, or a tag of your own
```

Una compilació puja la imatge a l'adreça del registre amb l'accés de la seva credencial, i envia la seva comprovació TLS al builder. Una tasca
d'un formulari que nomena aquest entorn d'execució (`executionEnvironment`) baixa la imatge del mateix registre, amb el mateix accés.

---

## Desactivar un registre

Un registre desactivat es conserva tal com és, però res no l'utilitza fins que es torna a activar.

Es desactiva amb **Desactiva** al menú de la seva fila, a l'instant, o amb l'interruptor **Habilitat** al final de la seva pestanya **Detalls**,
escrit amb **Desa**. Mentre és desactivat, es rebutgen la compilació d'un entorn d'execució que el nomena, una tasca la imatge de la qual se'n
baixa i la seva **Prova la connexió**, cadascuna amb `The registry '<name>' is disabled`. Mai no se'n pren un altre registre al seu lloc.

---

## Credencials en ús

Una credencial amb què inicia sessió un registre està en ús, com la credencial amb què es connecta una base de dades.

No es pot suprimir ni reanomenar mentre un registre la nomena, i la pestanya **Usat per** de la seva pàgina llista els registres (vegeu
[Credencials en ús](credentials.html#credentials-in-use)). Suprimir un registre deixa la seva credencial tal com està.

Un registre mateix no es pot suprimir mentre un entorn d'execució el nomena: el rebuig nomena cadascun. Nomena-hi primer un altre registre.

---

## Qui gestiona els registres

Els registres segueixen les opcions de rol de les altres connexions.

La llista, la pàgina d'un registre i la seva API necessiten l'opció de rol `showSettings` o `showConnectionsSettings`. Una credencial
**Registre de contenidors** només la pot canviar i nomenar un admin, com la d'un runner (vegeu
[Qui pot canviar una credencial](credentials.html#who-may-change-a-credential)): només un admin pot fer que un registre iniciï sessió amb una, o
canviar l'adreça d'un registre que en nomena una, perquè el seu accés aniria llavors a aquesta adreça. Un altre usuari pot tornar a desar un
registre amb la credencial que ja nomena.

Un registre declarat a la [llavor de configuració](seed/) és només de lectura a la seva pàgina: canvia'l al fitxer de la llavor.

---

## La llavor de configuració

Una llavor declara els seus registres en una secció `registries:`, aplicada després de les credencials que nomenen.

Cada element té un `name` i una `url` i, opcionalment, una `description`, una `credential` de tipus registry, `tls_verify` (activat si no es diu
el contrari) i `enabled` (`false` el desactiva). La credencial pot venir de la secció `credentials` de la mateixa llavor o ser una creada a l'aplicació:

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

Vegeu l'[exemple](seed/example.html) complet i [Objectes gestionats](seed/managed-objects.html) per saber com la llavor es fa seu el que declara.

---

## En un repositori git

Un repositori amb l'ús **Registres** (`use_for_registries`) conté els registres, com les altres connexions que pot contenir.

Cada entrada d'una llista `controller_registries:`, en qualsevol fitxer YAML d'aquest repositori, és un element de la secció `registries:` de la llavor.
Una entrada la credencial de la qual encara no hi és espera, i es torna a llegir la propera vegada que es baixen les credencials. Una entrada que
encara nomena un entorn d'execució no es pot treure. Vegeu [Configuració a git](repositories/config-as-code.html#registries).

---

## L'API REST

Els scripts gestionen els registres a través de l'[API REST](api/), sota `/api/v2/registry`, amb les mateixes opcions de rol que la pàgina.

| Crida | Què fa |
|---|---|
| `GET /api/v2/registry` | Llista els registres, cadascun amb quants entorns d'execució el nomenen (`used_by_count`) |
| `GET /api/v2/registry?name=<name>` | Obté el registre d'aquest nom |
| `GET /api/v2/registry/<id>` | Obté un registre, amb els entorns d'execució que el nomenen (`used_by`) |
| `POST /api/v2/registry` | Afegeix un registre: el seu `name` i la seva `url` i, opcionalment, `description`, `credential`, `tls_verify` i `enabled` |
| `PUT /api/v2/registry/<id>` | Canvia un registre |
| `DELETE /api/v2/registry/<id>` | Suprimeix un registre, rebutjat mentre un entorn d'execució el nomena; la seva credencial es queda |
| `POST /api/v2/registry/<id>/check` | El prova: inicia sessió a la seva API v2 amb l'accés de la seva credencial |

```bash
curl -X POST https://forms.example.com/api/v2/registry \
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  -d '{ "name": "ghcr", "url": "ghcr.io/myorg", "credential": "ghcr-login" }'
```

Una adreça que no és vàlida, o una `credential` que no existeix o que no és de tipus registry, es rebutja amb `400`.
