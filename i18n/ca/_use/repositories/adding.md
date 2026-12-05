---
layout: default
title: Afegir un repositori
parent: Repositoris Git
nav_order: 1
translated_from: 1a9675b7d6f448fc564170d122cedda1da002d71
---

# Afegir un repositori
{: .no_toc }

La pàgina Repositoris, cada camp d'un repositori i com declarar-ne un al config seed
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## La pàgina Repositoris

Els repositoris es gestionen a **Configuració > Connexions > Repositoris**, que necessita l'[opció de rol](../repositories/roles.html#role-options) `showSettings` o, a partir de la 7.3.0, `showConnectionsSettings`. Alguns canvis només els pot fer un administrador, vegeu [més avall](#who-may-change-a-repository).

![Repositoris](../assets/screenshots/git.jpg)

La llista mostra **Activat** (des de la 7.9.0), el **Nom**, la **Branca**, el **Head** (el hash curt del commit que hi ha descarregat), la **Descripció**, **Pull** i **Push**. La pestanya **Detalls** d'un repositori mostra les mateixes insígnies de Pull i Push a sobre del seu head:

| Columna | Què indica |
|---|---|
| **Pull** | L'últim clonatge, pull o restabliment: **En execució** mentre git treballa, i després **Correcte** o **Fallit**; un guió abans del primer |
| **Push** | **Fallit** quan l'últim push ha fallat; **Canvis pendents** quan hi ha canvis desats aquí, pel dissenyador, que encara no s'han enviat al remot; **Correcte** quan no hi ha res pendent; un guió abans del primer push |

**Correcte** a la columna Push només vol dir que no hi ha res pendent d'enviar: el remot encara pot tenir commits més nous que un pull portarà. El menú de cada fila conté aquestes accions:

| Acció | Què fa |
|---|---|
| **Edita** | Canvia els camps de més avall |
| **Pull** | Clona el repositori, o en fa pull quan la còpia de treball ja existeix |
| **Push** | Fa commit i push de la còpia de treball; només en els repositoris amb algun tipus d'ús marcat, i només està activat quan hi ha canvis que encara no s'han enviat |
| **Restableix** | Esborra la còpia de treball i la torna a clonar, cosa que descarta els canvis locals |
| **Canvia les credencials** | Obre la pestanya **Credencials** del repositori, per triar la credencial que fa servir git |
| **Activa** o **Desactiva** | L'activa o la desactiva a l'instant, segons el cas (des de la 7.9.0), vegeu [Desactivar un repositori](#turning-a-repository-off) |
| **Mostra la sortida de l'últim pull** | Mostra la sortida de git de l'últim clonatge, pull o restabliment, amb la contrasenya emmascarada |
| **Mostra la sortida de l'últim push** | Mostra la sortida de git de l'últim push, amb la contrasenya emmascarada |
| **Suprimeix** | Elimina el registre i la seva còpia de treball dins de `REPO_PATH`; només un administrador |

**Pull de tots**, a sobre de la llista, fa pull de tots els repositoris alhora, sense els desactivats. Des de la 7.9.0 cada fila té una casella: les files marcades se suprimeixen juntes, tret d'un repositori que conté objectes de l'aplicació, el suprimir del qual fa la seva pròpia pregunta des de la seva fila.

En un repositori només s'executa una operació git alhora. Una segona es rebutja amb `Repository '<name>' not found or already running, try again later`.

---

## Afegir un repositori

Fes clic a **Afegeix un repositori**: un assistent demana els camps en quatre passos (**Repositori**, **Credencials**, **Ús**, **Programació del pull**), i AnsibleForms comença el clonatge en segon pla tan bon punt deses.

![Edita el repositori](../assets/screenshots/git-edit.jpg)

| Camp | Obligatori | Significat |
|---|---|---|
| **Nom** | sí | El nom de la carpeta dins de `REPO_PATH`; lletres, dígits, guió, guió baix i punt |
| **Branca** | sí | La branca que es clona, de la qual es fa pull i a la qual es fa push, per exemple `main`; obligatòria a partir de la 7.3.0. Només un repositori del config seed la pot ometre, per clonar la branca per defecte del remot |
| **Carpeta** | no | A partir de la 7.10.0, per exemple `prod`. Tot es llegeix des d’aquesta carpeta cap avall. Buida: tot el repositori. Vegeu [Una carpeta com a arrel](#one-folder-as-the-root) |
| **Credencial** | no | Una credencial de [Connexions > Credencials](../credentials.html) amb la contrasenya o el token que fa servir git, l'usuari opcional; **Afegeix una credencial** en crea una |
| **URI** | sí | El remot, `https://...` o SSH (`git@git.example.com:team/forms.git`, `ssh://...`) |
| **Activa el pull programat** | no | Fa pull del repositori segons una programació |
| **Programació del pull** | no | Quan es fa el pull, com a expressió cron; es mostra un cop activat el pull programat |
| **Descripció** | sí | Una descripció en text lliure |
| **Ús** | no | Els tipus d'ús, el que conté el repositori: una casella cadascun, sota sis encapçalaments, vegeu [Configuració a git](config-as-code.html#the-usage-types) |
| **Fes pull en iniciar l'aplicació** | no | Clona el repositori, o en fa pull, cada vegada que s'inicia AnsibleForms |
| **Activat** | no | Des de la 7.9.0, al final dels **Detalls** de la seva pàgina, activat per defecte: vegeu [Desactivar un repositori](#turning-a-repository-off) |

Reanomenar un repositori mou la seva còpia de treball a la carpeta nova i també hi mou la seva programació de pull. Un repositori d'abans de la 7 que encara té el seu propi usuari ho indica a la seva pestanya **Credencials**: tria una credencial per substituir-lo.

---

## Una carpeta com a arrel

A partir de la 7.10.0 un repositori pot llegir una de les seves carpetes com si fos tot el repositori: el seu camp **Carpeta** (`path` al seed). Així diverses instàncies comparteixen un repositori de configuració i una branca, i cadascuna llegeix la seva carpeta. Per exemple una instància de dev i una de prod, cadascuna amb el seu runner, les seves credencials, el seu proveïdor SSO, la seva etiqueta i les seves programacions:

```
dev/
  forms/…
  roles/admin.yaml …
  credentials/controller.yaml     # controller_credentials: the dev controller's URL
  sso/entraid.yaml                # controller_sso: the dev app registration
  labels/env.yaml                 # controller_labels: DEV
  schedules/                      # empty: dev runs no schedules
prod/
  forms/…
  roles/admin.yaml …
  credentials/controller.yaml     # controller_credentials: the prod controller's URL
  sso/entraid.yaml                # controller_sso: the prod app registration
  labels/env.yaml                 # controller_labels: PRODUCTION
  schedules/patching.yaml         # controller_schedules: the recurring jobs
```

El repositori de la instància de dev té la carpeta `dev`, el de la instància de prod `prod`. Una promoció és llavors una simple pull request que copia un canvi de `dev/` a `prod/`, sense una branca per entorn. Amb una carpeta:

| Què | Com funciona |
|---|---|
| **Lectura** | Els formularis, playbooks, inventaris, workflows, rols, categories, constants i els objectes de cada tipus d'ús es llegeixen només de la carpeta; els fitxers de fora s'ignoren, així que dues carpetes poden tenir un objecte amb el mateix nom |
| **Escriptura** | El que l'aplicació torna a escriure va a la carpeta: els desats del Dissenyador, els objectes creats o editats a l'aplicació i els fitxers que mostren els [exploradors del Dissenyador](designer.html), tots relatius a ella |
| **Push** | Prepara i fa commit només de la carpeta: l'aplicació mai no fa commit d'una altra carpeta del repositori |
| **Git** | El clonatge, el pull, el restabliment i l'historial d'un fitxer continuen treballant sobre tot el repositori, la còpia de treball del qual resta a `REPO_PATH/<name>` |
| **Carpeta absent** | Un pull d'una branca sense la carpeta falla, i ho diu a la seva sortida; no es llegeix res i els objectes que conté queden com estaven |
| **Canviar-la** | Torna a llegir el repositori des de la carpeta nova, com un restabliment: un objecte que dona la carpeta nova es reprèn, un que hi falta es desvincula i es conserva a l'aplicació. Es rebutja mentre el repositori tingui canvis sense enviar |

La carpeta és relativa al repositori: `dev` o `envs/prod`, lletres, xifres, punts, guions i guions baixos, sense `/` inicial, `..`, `//` ni carpetes ocultes. Una `/` final es treu. Com l'**URI** i la **Branca**, només un admin la canvia.

La carpeta ja ha d'existir a la branca: l'app no la crea, així que primer feu-ne commit a git.

---

## Desactivar un repositori

Des de la 7.9.0 un repositori desactivat conserva els seus ajustos i la seva còpia de treball, però l'aplicació ni en fa pull ni el llegeix. Es desactiva amb **Desactiva** al menú de la seva fila, a l'instant, o amb l'interruptor **Activat** al final de la seva pestanya **Detalls**, escrit amb **Desa**. Mentre és desactivat:

- no se'n fa pull: ni segons la seva programació, ni en arrencar, ni amb **Pull de tots**, i un **Pull**, **Push** o **Restableix** seu es rebutja, amb `The repository '<name>' is disabled`;
- no se'n llegeix res: els seus formularis, playbooks, inventaris, workflows, rols, categories, constants, entorns d'execució i els objectes dels seus tipus d'ús queden fora, com si no hi fos;
- no s'hi desa res: un desat del Dissenyador o d'un objecte que conté es rebutja, i ho diu.

Quan es torna a activar, se'n fa pull a l'instant en segon pla, o es clona si no s'havia clonat mai. Un repositori afegit desactivat no es clona fins que s'activa.

---

## Qui pot canviar un repositori

El contingut d'un repositori es converteix en el que AnsibleForms carrega i executa, així que a partir de la 7.3.0 un usuari sense el rol `admin` ja no pot:

- afegir o suprimir un repositori;
- canviar-ne l'**URI**, la **Branca** o, a partir de la 7.10.0, la **Carpeta**;
- marcar o desmarcar cap dels seus tipus d'ús.

Encara en pot canviar la descripció, la programació del pull i la credencial, i en pot fer pull, push o restablir-lo. Una credencial que fa servir un runner, una connexió o un inici de sessió no la pot triar; el rebuig l'anomena, i no diu res del que conté.

---

## Declarar repositoris al config seed

Els repositoris també es poden declarar al [config seed](../seed/), de manera que una instància nova els clona en la seva primera arrencada.

```yaml
repositories:
  items:
    - name: forms
      description: Forms and configuration
      uri: https://git.example.com/team/forms.git
      branch: main
      credential: git-bot
      use_for_forms: true
      use_for_roles: true
      use_for_categories: true
      use_for_constants: true
      rebase_on_start: true
      cron: "*/15 * * * *"
```

Els camps són els de la pàgina, inclosos `credential` (una credencial del seed o de l'aplicació), `rebase_on_start` (**Fes pull en iniciar l'aplicació**) i `cron` (la programació del pull); `user` i `password` encara s'accepten en lloc d'una credencial. Un repositori del seed és de només lectura a la interfície, i es torna a clonar en arrencar quan falta la seva còpia de treball; vegeu [Objectes gestionats](../seed/managed-objects.html).

A partir de la 7.10.0 `path` és la **Carpeta**. Amb una carpeta, el seed és tot el que una instància guarda fora del repositori. La instància de prod de l'exemple de dalt declara:

```yaml
repositories:
  items:
    - name: casc
      uri: https://git.example.com/org/forms-config.git
      branch: main
      path: prod            # dev on the dev instance
      credential: git
      use_for_forms: true
      use_for_roles: true
      use_for_categories: true
      use_for_constants: true
      use_for_schedules: true
      use_for_credentials: true
      use_for_sso: true
      use_for_labels: true
      cron: "*/5 * * * *"
```

Un repositori amb `enabled: false` és desactivat, i l'entrada `controller_repositories:` d'un repositori l'escriu quan és desactivat. Cada tipus d'ús és un indicador `use_for_<type>`, com ara `use_for_credentials`. Des de la 7.8.0 `use_for_config` és un àlies obsolet de `use_for_roles`, `use_for_categories` i `use_for_constants`, que encara es llegeix amb un avís i s'elimina a la 8.0.
