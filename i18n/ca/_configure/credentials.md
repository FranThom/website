---
layout: default
title: Credencials
nav_order: 6
has_children: true
has_toc: false
permalink: /credentials.html
translated_from: a2187495ec68bb4d080559de264ab3deaf3b6427
---

# Credencials
{: .no_toc }

Desa els accessos amb què es connecten els formularis, els repositoris, els magatzems de secrets i els canals de notificació
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a administradors: afegeix els usuaris, les contrasenyes i els tokens amb què es connecta AnsibleForms, desats xifrats o llegits d'un magatzem de secrets.

---

## En aquesta secció

| Pàgina | Què hi trobaràs |
|---|---|
| [Tipus de credencial](credentials/types.html) | Què conté cada tipus i on es pot triar |
| [La pàgina de credencials](credentials/list.html) | La llista de credencials i el diàleg que n'afegeix una |
| [La pàgina d'una credencial](credentials/credential-page.html) | Les pestanyes d'una credencial i què la utilitza |

---

## Com funciona

Una **credencial** és un accés amb nom, que s'afegeix a **Connexions > Credencials**. Els formularis i els altres objectes d'administració
s'hi refereixen pel seu nom, de manera que la contrasenya mai no apareix en un formulari. El seu usuari i la seva contrasenya o bé es desen a la
base de dades d'AnsibleForms, xifrats amb `ENCRYPTION_SECRET`, o bé es llegeixen d'un [magatzem de secrets](secret-stores/) cada vegada que
s'utilitza la credencial.

Des de la 7.5.0 els formularis consulten una [base de dades](databases.html) de **Connexions > Bases de dades**, que nomena la credencial de tipus
**Base de dades** amb què es connecta; un formulari que nomena la mateixa credencial al `dbConfig` encara funciona, com abans.

---

## Qui pot canviar una credencial

Des de la 7.3.0, una credencial de la qual depèn una connexió o un inici de sessió només la pot afegir, canviar o suprimir un admin:

| Credencials | Per què |
|---|---|
| Tipus de connexió: `rte`, `awx`, `aap`, `ascender`, `semaphore`, `rundeck`, `jenkins`, `vault` i `cyberark` | Un runner o un magatzem de secrets en pren l'adreça i el secret |
| Tipus d'inici de sessió: `oidc`, `entraid` i `ldap` | Un proveïdor SSO o un directori LDAP hi inicia la sessió dels usuaris |
| `registry`, des de la 7.9.0 | Un [registre](registries.html) li envia: qui la nomena tria on va l'inici de sessió |
| `signing_key`, des de la 7.9.0 | Un builder signa amb ella les imatges dels entorns d'execució, com a equip |
| Qualsevol credencial que nomeni un runner | El runner hi inicia sessió, i un canvi del mateix runner també necessita un admin |

Els altres usuaris amb accés a les credencials les veuen només de lectura. Un usuari que pogués apuntar una credencial d'aquest tipus a un altre
servidor rebria tots els secrets que s'hi envien, i per això la regla segueix la dels runners. Tres regles més
mantenen aquests usuaris lluny de secrets que d'una altra manera no podrien llegir:

- **Nomenar una credencial protegida**: només un admin pot nomenar una d'aquestes credencials en un altre lloc, com ara en un repositori,
  un canal de notificació o la configuració de l'assistent de xat. Una credencial que llegeix la seva contrasenya d'un magatzem de secrets està
  protegida de la mateixa manera, sigui quin sigui el seu tipus.
- **Triar un magatzem de secrets**: només un admin pot apuntar una credencial a un [magatzem de secrets](secret-stores/), o canviar el
  magatzem o la referència que llegeix; un altre usuari encara els pot tornar a enviar sense canvis, o buidar-los tots.
- **Moure una credencial**: quan un altre usuari canvia on inicia sessió una credencial (el seu host, port, emissor, tenant o
  adreça del servidor) sense tornar a escriure'n la contrasenya, la contrasenya desada s'esborra, i també la referència del magatzem de secrets
  que llegeix, de manera que el secret antic mai no va al nou destí.

---

## Credencials en ús

Una credencial que encara nomenen altres registres, entre ells una [base de dades](databases.html) des de la 7.5.0, no es pot suprimir ni
reanomenar, perquè quedarien apuntant a res.
El rebuig indica quants registres la utilitzen; la pestanya **Usat per** de [la seva pàgina](credentials/credential-page.html) els llista.
Apunta'ls primer a una altra credencial, i després suprimeix-la o reanomena-la.

---

## Desactivar una credencial

Des de la 7.9.0 una credencial té un interruptor **Activat**, activat per defecte: desactivada, es conserva tal com és, però res hi inicia sessió ni s'hi connecta.

Es desactiva amb **Desactiva** al menú de la seva fila, a l'instant, o amb l'interruptor **Activat** al final de la seva pestanya **Detalls**, escrit amb
**Desa**. Mentre és desactivada, tot ús es rebutja amb `The credential '<name>' is disabled`: una tasca o un formulari que la nomena, una
consulta d'una base de dades que s'hi connecta, un inici de sessió, el pull d'un repositori, un runner, un registre i un magatzem de secrets que hi
inicien sessió. Res no en pren d'amagat una altra en el seu lloc. Torna-la a activar i els seus usos funcionen com abans.

La [llavor de configuració](seed/) i les entrades `controller_credentials:` d'un repositori accepten `enabled: false` per a una de desactivada.
