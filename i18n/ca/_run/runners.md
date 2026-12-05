---
layout: default
title: Runners
nav_order: 2
has_children: true
has_toc: false
permalink: /runners.html
translated_from: 2487fddb0c1cee5151125492380400cb28b678ea
---

# Runners
{: .no_toc }

On s'executen les tasques: el runner d'AnsibleForms, AWX, AAP, Ascender i altres
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a administradors: afegeix els runners on s'executen les teves tasques, tria el predeterminat de cada tipus, aprova els runners que demanen unir-se i prova'ls.

---

## En aquesta secció

| Pàgina | Què hi trobaràs |
|---|---|
| [Tipus de runner](runners/types.html) | Els productes que pot ser un runner, la seva adreça i el seu accés |
| [Afegir un runner](runners/list.html) | Qui en pot afegir un, la llista, el predeterminat de cada tipus, i aprovar un runner que demana unir-se |
| [Configuració d'un runner](runners/runner-page.html) | Les pestanyes d'un runner, la configuració del runner d'AnsibleForms, i Prova la connexió |

---

## Com funciona

Des de la versió 7 l'aplicació no executa res ella mateixa: totes les tasques s'executen en un **runner**, afegit a **Connexions > Runners**. El tipus d'un formulari decideix quin tipus de runner necessita:

| Tipus de formulari | S'executa en un runner de tipus | Què s'executa |
|---|---|---|
| `ansible` | AnsibleForms | Un playbook, en un contenidor d'un entorn d'execució |
| `awx`, `aap`, `ascender` | AWX (les variants AWX, AAP i Ascender) | Una plantilla de tasca o de workflow |
| `semaphore` | Semaphore | Una plantilla de Semaphore UI |
| `rundeck` | Rundeck | Una tasca de Rundeck |
| `jenkins` | Jenkins | Una tasca de Jenkins |

Un formulari `workflow` o `subform` no té runner propi: cada node d'un [workflow](workflows/) tria el seu. Un node amb un `runner:` s'executa en aquell runner (el d'AnsibleForms, o una plantilla o una tasca a AWX, Semaphore, Rundeck o Jenkins), i qualsevol altre al runner d'AnsibleForms predeterminat, de manera que els nodes d'una mateixa tasca es poden executar en runners diferents. El formulari `multistep`, obsolet des de la 7 i substituït pels workflows, funciona igual: cadascun dels seus passos s'executa al runner que necessita el seu propi tipus.

Un formulari tria el seu runner d'una de dues maneres:

- **Pel nom**: `runner: <name>` al formulari, en un node de workflow, o en un pas d'un multistep obsolet (també a la configuració del formulari al dissenyador). El runner ha de ser del tipus que necessita el formulari, o la tasca falla. L'antic `awx: <name>` encara funciona, registra un avís d'obsolescència, i desapareix a la 8.
- **Com a predeterminat**: un formulari que no nomena cap runner s'executa al runner predeterminat del seu tipus. Si no n'hi ha, la tasca falla amb un missatge que indica quin tipus de runner cal afegir.

Un runner desactivat a **Connexions > Runners** no rep cap tasca, ni pel nom ni com a predeterminat: la tasca falla i diu que cal activar-lo o nomenar un altre runner (vegeu [Predeterminat i Activat](runners/list.html#default-and-enabled)).


