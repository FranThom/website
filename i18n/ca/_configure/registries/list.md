---
layout: default
title: La pàgina de registres
parent: Registres
nav_order: 1
translated_from: 9c00fbb1c2be8ea5d0ad622b2d27a39d0f7d792d
---

# La pàgina de registres
{: .no_toc }

La llista de registres, les columnes i el diàleg per afegir-ne
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## La llista

La pàgina de **Connexions > Registres** llista tots els registres amb aquestes columnes:

| Columna | Significat |
|---|---|
| Activat | Si les compilacions i les tasques el poden utilitzar, vegeu [Desactivar un registre](../registries.html#turning-a-registry-off) |
| Nom | Com hi fa referència un entorn d'execució, amb `registry: { name: <name> }` |
| Adreça | El seu host, amb el port i el camí si en té |
| Descripció | Per a què serveix |

**Columnes** hi afegeix **Usat per**, desactivada per defecte: quants entorns d'execució el nomenen (vegeu [Usat per](registry-page.html#used-by)).
Cap columna no mostra un usuari ni una contrasenya: l'accés és el de la seva credencial, a **Connexions > Credencials**.

---

## Afegir un registre

**Afegeix un registre** obre un diàleg en tres passos, com el d'un runner.

| Pas | Camps |
|---|---|
| Registre | **Nom** i **Descripció**. El nom és obligatori i únic |
| Connexió | **Adreça**, obligatòria: `registry.example.com`, `ghcr.io/myorg`. **Comprovació TLS**, activada: desactiva-la per a un certificat autosignat |
| Credencials | **Credencial**, opcional: una credencial de tipus **Registre de contenidors**. Només s'ofereixen aquestes; cap per a un registre públic |

Al pas **Credencials**, **Afegeix una credencial** obre el diàleg d'una credencial nova de tipus **Registre de contenidors** (vegeu
[La pàgina de credencials](../credentials/list.html)) i la tria un cop desada, de manera que un registre i el seu accés es poden afegir d'una vegada.
Aquesta credencial demana un usuari i la seva **Contrasenya o token**, i cap adreça.

---

## El menú de la fila

Una fila obre la pàgina pròpia del registre, i el seu menú ofereix:

| Acció | Què fa |
|---|---|
| Edita | Obre la seva pàgina |
| Prova la connexió | Inicia sessió a l'API v2 del registre amb l'accés de la seva credencial, i diu si ha funcionat |
| Activa o Desactiva | L'activa o el desactiva a l'instant, segons el cas |
| Suprimeix | Suprimeix el registre, després d'una confirmació. Es rebutja mentre un entorn d'execució el nomena; la seva credencial es queda |
