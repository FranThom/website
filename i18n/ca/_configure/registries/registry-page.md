---
layout: default
title: "La pàgina d'un registre"
parent: Registres
nav_order: 2
translated_from: 5f0fddbb6e89419e624a7e39d98c4767d15231af
---

# La pàgina d'un registre
{: .no_toc }

Les pestanyes, els entorns d'execució que el nomenen i la seva prova
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Pestanyes

La pàgina d'un registre mostra els passos del seu diàleg com a pestanyes, més els entorns d'execució que el nomenen:

| Pestanya | Què conté |
|---|---|
| Detalls | El **Nom**, el que dona el `registry` d'un entorn d'execució, la **Descripció**, l'**Adreça** i la **Comprovació TLS**, després **Habilitat** |
| Credencials | La **Credencial** amb què inicia sessió, una credencial de Connexions > Credencials de tipus **Registre de contenidors**, o cap per a un registre públic |
| Usat per | Els entorns d'execució que s'hi pugen, amb el recompte a la pestanya, vegeu [Usat per](#used-by) |

Cada pestanya té la seva pròpia adreça, com ara `/settings/registries/<id>/used-by`, de manera que un enllaç o una adreça d'interès l'obre. La cerca
de la línia del títol filtra totes les pestanyes alhora. Un registre desat en un [repositori git](../repositories/config-as-code.html) mostra aquest
repositori a dalt de la seva pestanya **Detalls**.

**Habilitat** i **Comprovació TLS** són camps com els altres: marquen la pàgina com a canviada i s'escriuen amb **Desa**. A la pestanya
**Credencials**, **Afegeix una credencial** crea una credencial nova de tipus **Registre de contenidors** i la tria. Una contrasenya o un token
no es torna a mostrar mai un cop desat: canvia'l a la credencial.

---

## Usat per

La pestanya **Usat per** llista els entorns d'execució del Dissenyador el `registry` dels quals nomena aquest registre.

Una fila obre aquest entorn d'execució al Dissenyador. Quan no n'hi ha cap, la pestanya diu
**Cap entorn d'execució es puja a aquest registre**. Mentre en llista un, el registre no es pot suprimir.

---

## Prova la connexió i Suprimeix

Els botons de dalt a la dreta actuen sobre el registre tal com està desat.

**Prova la connexió** envia una petició a l'API v2 del registre, `https://<host>/v2/`, amb l'usuari i la contrasenya o el token de la seva credencial.
A un registre que demana un token primer se li demana amb aquest accés. Sense credencial, n'hi ha prou que el registre respongui a la seva API.
El missatge diu **Connexió &lt;name&gt; correcta**, o per què ha fallat: `the registry refused the login`, o
`the registry needs a login: choose its credential`. Amb la **Comprovació TLS** desactivada, el certificat no es comprova.

**Suprimeix** demana confirmació, després suprimeix el registre i torna a la llista. Es rebutja mentre un entorn d'execució el nomena,
i els nomena cadascun. La seva credencial es queda a **Connexions > Credencials**. Al seu costat, **Desa** desa les pestanyes Detalls i Credencials.
