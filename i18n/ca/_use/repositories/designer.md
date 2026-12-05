---
layout: default
title: Dissenyador i push
parent: Repositoris Git
nav_order: 4
translated_from: 13e22a4a1089dcf2c81788749b175343b8c4b932
---

# Dissenyador i push
{: .no_toc }

Edita formularis al dissenyador i fes-ne push al repositori
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Editar i fer push des del dissenyador

Amb un repositori que es fa servir per a formularis, el dissenyador edita els fitxers de la seva còpia de treball i els torna a enviar al remot.

| Botó | Què fa |
|---|---|
| **Desa (local)** | Escriu els formularis, les categories i les constants a les còpies de treball, sense fer commit |
| **Desa (repositori)** | Fa commit i push dels canvis desats; s'activa quan hi ha canvis sense enviar |
| **Carrega (repositori)** | Fa pull dels repositoris de formularis i recarrega el dissenyador, després d'una confirmació si hi ha edicions sense desar |

Els formularis es queden al seu repositori; els nous esperen, ja utilitzables, a [`FORMS_STAGING_PATH`](../customization/paths.html#env_FORMS_STAGING_PATH) fins que en facis push. Un formulari desat en una subcarpeta conserva el seu camí relatiu: `team/deploy.yaml` s'envia a `team/deploy.yaml` dins de la carpeta de formularis del repositori. Un formulari nou el camí del qual ja hi existeix no se sobreescriu; es queda a la carpeta de preparació, així que reanomena'l. Amb diversos repositoris de formularis, **Desa (repositori)** i **Carrega (repositori)** pregunten quin, i per defecte proposen el que conté el fitxer de configuració combinat d'abans, i si no el primer; des de la 7.9.0 el push pregunta al diàleg d'[Enviar contingut local](#pushing-local-content), amb **Push de tots** al costat de **Push**.

Un push prepara tots els canvis, en fa commit com a `AnsibleForms` amb el missatge `Forms sync by <user>`, després fa fetch, rebase sobre el remot i push, i ho reintenta fins a cinc vegades. Un conflicte de rebase s'avorta i es llisten els fitxers en conflicte; corregeix-los al remot, o fes servir **Restableix** a la pàgina Repositoris. **Push** a la pàgina Repositoris fa el mateix.

Quan un únic repositori de formularis es clona buit, AnsibleForms copia la configuració base i els formularis a la seva còpia de treball, de manera que un push (**Desa (repositori)**, o **Push** a la pàgina Repositoris) els publica. Trobaràs més informació sobre el dissenyador a [Dissenyador i git](../gui/designer-and-git.html).

---

## Enviar contingut local

Des de la 7.9.0 el contingut que encara no és en cap repositori també té un **Push**, que pregunta on va, al mateix diàleg a totes les seccions. El contingut local és un formulari en mode local (sense repositori de formularis), les categories o les constants que cap repositori no té, un playbook, fitxer de variables o fitxer de workflow de les carpetes locals, i un [inventari local](../designer/#local-inventories). Un cop desat, el seu **Push**, titulat **Envia a un repositori**, es posa en taronja. Obre un diàleg: els repositoris de la secció en un desplegable, i **Repositori nou** en una línia pròpia a sota, que obre el diàleg **Nou** dels repositoris amb l'ús de la secció marcat i tria el nou un cop clonat. **Envia** mou llavors el contingut al repositori triat i en fa push:

| Secció | Què fa Push |
|---|---|
| **Formularis** | Un repositori de formularis nou agafa els formularis locals en el seu primer clonatge; després es fa commit i push del repositori de formularis |
| **Categories**, **Constants** | Els seus fitxers locals es mouen al repositori, als mateixos fitxers, i després se'n fa push |
| **Playbooks**, **Fitxers de variables** | Cada fitxer local es mou al mateix camí del repositori, i després se'n fa push |
| **Fluxos de treball** | El fitxer obert es mou al mateix camí del repositori, i després se'n fa push |
| **Inventaris** | Només un repositori nou: cada repositori d'inventaris és un inventari. Es nomena com l'inventari, que s'hi mou un cop clonat, i se'n fa push a l'instant |

Un fitxer conserva el seu camí al repositori. Quan el repositori ja té un fitxer en un camí que s'ha de moure, el moviment es rebutja i no es mou res.

**Repositori nou** necessita accés a **Configuració > Repositoris**; sense, el desplegable ofereix els repositoris que hi ha, i si no n'hi ha cap el diàleg diu `No repository yet: an admin adds one in Settings > Repositories.` El contingut que ja és en un repositori conserva el seu **Push** d'un sol clic, que no pregunta res.
