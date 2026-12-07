---
layout: default
title: Registres
parent: Entorns d'execució
nav_order: 4
permalink: /registries.html
redirect_from:
  - /registries/list.html
  - /registries/registry-page.html
translated_from: 969aeb901b8b1a6bb5ae029a5ae8e653d4d9a048
---

# Registres
{: .no_toc }

On es pugen i d'on es baixen les imatges dels entorns d'execució
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a administradors: anomena els registres de contenidors on es pugen i d'on es baixen els entorns d'execució del Dissenyador, des de la 7.9.0.

---

## Com funciona

Des de la 7.9.0 un **registre** és una connexió pròpia, que s'afegeix a **Connexions > Registres**, just a sota de **Repositoris**. Té aquests camps:

| Camp | Què és |
|---|---|
| Nom | El nom que dona el `registry` d'un entorn d'execució per pujar-s'hi, com ara `ghcr` |
| Descripció | Per a què serveix, opcional |
| Adreça | El host del registre, amb el port i el camí si en té: `ghcr.io/myorg`, `registry.example.com:5000` |
| Comprovació TLS | Activada per defecte: es comprova el certificat del registre. Desactivada per a un registre amb un certificat autosignat |
| Credencial | Opcional: una credencial de [Connexions > Credencials](credentials.html), de tipus **Registre de contenidors**. Cap per a un registre públic |
| Activat | Sí per defecte. Desactivat, no s'hi compila res ni se'n baixa res, vegeu [Desactivar un registre](#turning-a-registry-off) |

A un registre sempre s'hi arriba per https. Una adreça escrita amb `https://` es desa sense, i qualsevol altre esquema, inclòs `http://`, es rebutja. Amb la **Comprovació TLS** desactivada, un [builder](rte/builder.html) puja la imatge i la signa sense comprovar el certificat del registre, i **Prova la connexió** tampoc no el comprova.

Una credencial **Registre de contenidors** només és un accés: un usuari i la seva contrasenya o token, sense adreça. El registre conserva l'adreça, de manera que un mateix accés pot servir diversos registres del mateix servei. Un registre no té cap secret propi.

Un [entorn d'execució](rte/designer.html) nomena el seu registre pel nom, amb el camí de la imatge i la seva etiqueta:

```yaml
runner_execution_environments:
  - name: rte-netapp
    registry:
      name: ghcr               # a registry of Connections > Registries
      path: af/rte-netapp      # the image's path in it, its name when left out
      tag: app                 # the app's release, or a tag of your own
```

Una compilació puja la imatge a l'adreça del registre amb l'accés de la seva credencial, i envia la seva comprovació TLS al builder. Una tasca d'un formulari que nomena aquest entorn d'execució (`executionEnvironment`) baixa la imatge del mateix registre, amb el mateix accés.

---

## La llista

La pàgina de **Connexions > Registres** llista tots els registres amb aquestes columnes:

| Columna | Significat |
|---|---|
| Activat | Si les compilacions i les tasques el poden utilitzar, vegeu [Desactivar un registre](#turning-a-registry-off) |
| Nom | Com hi fa referència un entorn d'execució, amb `registry: { name: <name> }` |
| Adreça | El seu host, amb el port i el camí si en té |
| Descripció | Per a què serveix |

**Columnes** hi afegeix **Usat per**, desactivada per defecte: quants entorns d'execució el nomenen (vegeu [Usat per](#used-by)). Cap columna no mostra un usuari ni una contrasenya: l'accés és el de la seva credencial, a **Connexions > Credencials**.

---

## Afegir un registre

**Afegeix un registre** obre un diàleg en tres passos, com el d'un runner.

| Pas | Camps |
|---|---|
| Registre | **Nom** i **Descripció**. El nom és obligatori i únic |
| Connexió | **Adreça**, obligatòria: `registry.example.com`, `ghcr.io/myorg`. **Comprovació TLS**, activada: desactiva-la per a un certificat autosignat |
| Credencials | **Credencial**, opcional: una credencial de tipus **Registre de contenidors**. Només s'ofereixen aquestes; cap per a un registre públic |

Al pas **Credencials**, **Afegeix una credencial** obre el diàleg d'una credencial nova de tipus **Registre de contenidors** (vegeu [La pàgina de credencials](credentials/list.html)) i la tria un cop desada, de manera que un registre i el seu accés es poden afegir d'una vegada. Aquesta credencial demana un usuari i la seva **Contrasenya o token**, i cap adreça.

---

## El menú de la fila

Una fila obre la pàgina pròpia del registre, i el seu menú ofereix:

| Acció | Què fa |
|---|---|
| Edita | Obre la seva pàgina |
| Prova la connexió | Inicia sessió a l'API v2 del registre amb l'accés de la seva credencial, i diu si ha funcionat |
| Activa o Desactiva | L'activa o el desactiva a l'instant, segons el cas |
| Suprimeix | Suprimeix el registre, després d'una confirmació. Es rebutja mentre un entorn d'execució el nomena; la seva credencial es queda |

---

## La pàgina d'un registre

La pàgina d'un registre mostra els passos del seu diàleg com a pestanyes, més els entorns d'execució que el nomenen:

| Pestanya | Què conté |
|---|---|
| Detalls | El **Nom**, el que dona el `registry` d'un entorn d'execució, la **Descripció**, l'**Adreça** i la **Comprovació TLS**, després **Activat** |
| Credencials | La **Credencial** amb què inicia sessió, una credencial de Connexions > Credencials de tipus **Registre de contenidors**, o cap per a un registre públic |
| Usat per | Els entorns d'execució que s'hi pugen, amb el recompte a la pestanya, vegeu [Usat per](#used-by) |

Cada pestanya té la seva pròpia adreça, com ara `/settings/registries/<id>/used-by`, de manera que un enllaç o una adreça d'interès l'obre. La cerca de la línia del títol filtra totes les pestanyes alhora. Un registre desat en un [repositori git](repositories/config-as-code.html) mostra aquest repositori a dalt de la seva pestanya **Detalls**.

**Activat** i **Comprovació TLS** són camps com els altres: marquen la pàgina com a canviada i s'escriuen amb **Desa**. A la pestanya **Credencials**, **Afegeix una credencial** crea una credencial nova de tipus **Registre de contenidors** i la tria. Una contrasenya o un token no es torna a mostrar mai un cop desat: canvia'l a la credencial.

---

## Usat per

La pestanya **Usat per** llista els entorns d'execució del Dissenyador el `registry` dels quals nomena aquest registre. Una fila obre aquest entorn d'execució al Dissenyador. Quan no n'hi ha cap, la pestanya diu **Cap entorn d'execució es puja a aquest registre**. Mentre en llista un, el registre no es pot suprimir.

---

## Prova la connexió i Suprimeix

Els botons de dalt a la dreta actuen sobre el registre tal com està desat. **Prova la connexió** envia una petició a l'API v2 del registre, `https://<host>/v2/`, amb l'usuari i la contrasenya o el token de la seva credencial. A un registre que demana un token primer se li demana amb aquest accés. Sense credencial, n'hi ha prou que el registre respongui a la seva API. El missatge diu **Connexió &lt;name&gt; correcta**, o per què ha fallat: `the registry refused the login`, o `the registry needs a login: choose its credential`. Amb la **Comprovació TLS** desactivada, el certificat no es comprova.

**Suprimeix** demana confirmació, després suprimeix el registre i torna a la llista. Es rebutja mentre un entorn d'execució el nomena, i els nomena cadascun. La seva credencial es queda a **Connexions > Credencials**. Al seu costat, **Desa** desa les pestanyes Detalls i Credencials.

---

## Desactivar un registre

Un registre desactivat es conserva tal com és, però res no l'utilitza fins que es torna a activar. Es desactiva amb **Desactiva** al menú de la seva fila, a l'instant, o amb l'interruptor **Activat** al final de la seva pestanya **Detalls**, escrit amb **Desa**. Mentre és desactivat, es rebutgen la compilació d'un entorn d'execució que el nomena, una tasca la imatge de la qual se'n baixa i la seva **Prova la connexió**, cadascuna amb `The registry '<name>' is disabled`. Mai no se'n pren un altre registre al seu lloc.

---

## Credencials en ús

Una credencial amb què inicia sessió un registre està en ús, com la credencial amb què es connecta una base de dades. No es pot suprimir ni reanomenar mentre un registre la nomena, i la pestanya **Usat per** de la seva pàgina llista els registres (vegeu [Credencials en ús](credentials.html#credentials-in-use)). Suprimir un registre deixa la seva credencial tal com està.

Un registre mateix no es pot suprimir mentre un entorn d'execució el nomena: el rebuig nomena cadascun. Nomena-hi primer un altre registre.

---

## Qui gestiona els registres

Els registres segueixen les opcions de rol de les altres connexions. La llista, la pàgina d'un registre i la seva API necessiten l'opció de rol `showSettings` o `showConnectionsSettings`. Una credencial **Registre de contenidors** només la pot canviar i nomenar un admin, com la d'un runner (vegeu [Qui pot canviar una credencial](credentials.html#who-may-change-a-credential)): només un admin pot fer que un registre iniciï sessió amb una, o canviar l'adreça d'un registre que en nomena una, perquè el seu accés aniria llavors a aquesta adreça. Un altre usuari pot tornar a desar un registre amb la credencial que ja nomena.

Un registre declarat a la [llavor de configuració](seed/) és només de lectura a la seva pàgina: canvia'l al fitxer de la llavor.

---

## La llavor de configuració

Una llavor declara els seus registres en una secció `registries:`, aplicada després de les credencials que nomenen. Cada element té un `name` i una `url` i, opcionalment, una `description`, una `credential` de tipus registry, `tls_verify` (activat si no es diu el contrari) i `enabled` (`false` el desactiva). La credencial pot venir de la secció `credentials` de la mateixa llavor o ser una creada a l'aplicació:

```yaml
credentials:
  items:
    - name: ghcr-login
      credential_type: registry   # a user and its password or token, no address
      user: af-bot
      password: ${SEED_GHCR_TOKEN}

registries:
  items:
    - name: ghcr                  # the name an execution environment's registry gives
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

Un repositori amb l'ús **Registres** (`use_for_registries`) conté els registres, com les altres connexions que pot contenir. Cada entrada d'una llista `controller_registries:`, en qualsevol fitxer YAML d'aquest repositori, és un element de la secció `registries:` de la llavor. Una entrada la credencial de la qual encara no hi és espera, i es torna a llegir la propera vegada que es baixen les credencials. Una entrada que encara nomena un entorn d'execució no es pot treure. Vegeu [Configuració a git](repositories/config-as-code.html#registries).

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
