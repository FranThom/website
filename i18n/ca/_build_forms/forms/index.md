---
layout: default
title: "Tipus de formulari"
nav_order: 3
has_children: true
has_toc: false
permalink: /forms/
translated_from: ad9b243cf80182a71830b693270c28b1b6347d05
---

# Tipus de formulari
{: .no_toc }

Defineix els formularis que omplen els teus usuaris
{: .fs-6 .fw-300 }

---

Per als autors de formularis: com s'escriuen els formularis en YAML, d'on es carreguen i les propietats de cada tipus de formulari.

Els formularis són el nucli d'AnsibleForms. Cada formulari és una interfície web que recull les dades de l'usuari i, amb aquestes dades, executa un playbook d'Ansible, una plantilla d'AWX, AAP o Ascender, una plantilla de Semaphore, un job de Rundeck o de Jenkins, o un [workflow](../workflows/).

Els formularis es defineixen en fitxers YAML a la carpeta de formularis. Cada fitxer YAML conté un sol formulari o una llista de formularis, i es poden fer servir subcarpetes per organitzar-los.

**VÍDEO**: [Crea el teu primer formulari](https://www.youtube.com/watch?v=lIhYZ9Et5Ic)

---

## Entendre l'estructura d'un formulari

Cada formulari d'AnsibleForms es configura amb un conjunt de propietats. **[Propietats comunes](common.html)** recull les propietats que s'apliquen a tots els tipus de formulari; les pàgines específiques de cada tipus descriuen les addicionals.

---

## Com es carreguen els formularis

AnsibleForms carrega els formularis des de les ubicacions següents:

1. **DES DELS REPOSITORIS**: tots els repositoris amb l'interruptor "Utilitzar per als formularis" activat (s'admeten diversos repositoris)
   - Els formularis de tots els repositoris activats es fusionen automàticament.
   - Primer es comprova si cada repositori té una subcarpeta `forms/`.
   - Si no hi ha cap subcarpeta `forms/`, es fa servir l'arrel del repositori.
   - Els formularis creats al dissenyador que encara no s'han enviat amb push es guarden en una carpeta de preparació ([`FORMS_STAGING_PATH`](../customization/paths.html#env_FORMS_STAGING_PATH)) i es carreguen juntament amb els altres.

2. **DES DE LA CARPETA LOCAL**: la carpeta local `forms/` ([`FORMS_FOLDER_PATH`](../customization/paths.html#env_FORMS_FOLDER_PATH)), quan cap repositori no té activat "Utilitzar per als formularis"

{: .warning }
> **Nota:** quan "Utilitzar per als formularis" està activat en diversos repositoris, se'n fusionen tots els formularis. Els noms dels formularis han de ser únics entre repositoris per evitar conflictes.

---

## Formularis per a algunes versions

Un formulari pot dir per a quines versions d'AnsibleForms és, amb `appVersion`, un interval de versions escrit com a npm. Una versió fora de l'interval no carrega el formulari: ni mosaic, ni llançament, ni rellançament ni programació. Sense, un formulari és per a totes les versions. *(afegit a la 7.9.0)*

| `appVersion` | per a |
|---|---|
| `>=7.9` | 7.9 i posteriors |
| `<8` | versions anteriors a la 8.0 (un formulari que es retira) |
| `7.9.x` | qualsevol 7.9 |
| `7.9.2` | exactament 7.9.2 |
| `>=7.5 <7.9` | des de la 7.5, abans de la 7.9 |
| `7.8.x \|\| >=7.10` | l'una o l'altra |

Una release candidate compta com la seva versió: `7.9.0-rc.12` és `7.9.0`.

### El mateix formulari, dues vegades

Un nom de formulari es pot definir més d'una vegada quan cada còpia és per a altres versions, així un mateix conjunt de formularis serveix diverses versions d'AnsibleForms. Es carrega la còpia per a la versió en execució, les altres no. Una còpia amb `appVersion` guanya una sense. Les còpies els intervals de les quals comparteixen una versió són duplicats, com abans: s'utilitza la primera llegida.

```yaml
# primer : les versions anteriors a la 7.9 carreguen aquesta còpia i ometen l'altra
- name: Create VM
  type: ansible
  playbook: create_vm.yaml
  fields: []
# 7.9 i posteriors : aquesta còpia
- name: Create VM
  type: ansible
  appVersion: ">=7.9"
  playbook: create_vm.yaml
  fields: []
```

Les versions anteriors a la 7.9 no coneixen `appVersion` i rebutgen un formulari que el tingui. Per a elles, mantingueu una còpia **sense** `appVersion` i poseu-la **primer**, en un fitxer anterior o més amunt al mateix fitxer: la carreguen i ometen l'altra còpia com a duplicat.

El Designer mostra cada còpia, amb el seu interval al costat del nom. Una còpia que no és per a la versió en execució no la valida aquesta, que no pot saber què accepta una altra versió: la podeu editar i desar, amb un avís que res no la comprova.

---

## On s'executa un formulari

El tipus d'un formulari decideix el tipus de [runner](../runners.html) on s'executa la seva tasca: un runner d'AnsibleForms per a `ansible`, un runner d'AWX per a `awx`, `aap` i `ascender`, i un runner del seu mateix tipus per a `semaphore`, `rundeck` i `jenkins`.

- `runner: <name>` al formulari tria pel nom un runner d'aquest tipus; sense això, la tasca s'executa al runner per defecte del tipus.
- Un runner desactivat a **Connexions > Runners** fa fallar la tasca, tant si el formulari l'anomena com si és el per defecte. La tasca no recorre mai a un altre runner.
- Quan un dels [rols](../repositories/roles.html#role-fields) de l'usuari inclou `runners`, la tasca només es pot executar en un runner que aquest rol inclogui, o es rebutja. Els rols sense la llista no la limiten, i un administrador no està mai limitat.

---

## En aquesta secció

Les pàgines següents descriuen en detall les propietats dels formularis:

| Pàgina | Què tracta |
|---|---|
| [Propietats comunes](common.html) | Propietats que s'apliquen a tots els tipus de formulari (`name`, `description`, `help`, `type`, `fields`) |
| [Formularis d'Ansible](ansible.html) | Propietats específiques de `type: ansible` |
| [Formularis d'AWX](awx.html) | Propietats específiques de `type: awx` |
| [Formularis de Semaphore](semaphore.html) | Propietats específiques de `type: semaphore`, que executa una plantilla de Semaphore |
| [Formularis de Rundeck](rundeck.html) | Propietats específiques de `type: rundeck`, que executa un job de Rundeck |
| [Formularis de Jenkins](jenkins.html) | Propietats específiques de `type: jenkins`, que fa un build d'un job de Jenkins |
| [Formularis multipas](multistep.html) | Propietats específiques de `type: multistep`, obsolet en favor de `workflow` |
| [Formularis de workflow](workflow.html) | Propietats específiques de `type: workflow`, que executa un [workflow](../workflows/) |
| [Assistent](wizard.html) | Repartir les dades d'un formulari en diverses pàgines (funciona sobre qualsevol tipus de formulari executable) |
| [Subformulari](subform.html) | Els subformularis només fan servir les propietats comunes |
| [Punts d'aprovació](approval.html) | Aturar una tasca fins que s'aprovi (`approval`) |
| [Notificacions](notifications.html) | Enviar correus i missatges a canals segons l'estat o els esdeveniments d'una tasca (`notifications`) |
| [Accions segons l'estat de la tasca](job-status-action.html) | Actuar sobre el formulari quan una tasca canvia d'estat (`onSubmit`, `onSuccess`, ...) |
