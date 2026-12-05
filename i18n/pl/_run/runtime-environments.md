---
layout: default
title: Środowiska uruchomieniowe
nav_order: 4
has_children: true
has_toc: false
permalink: /runtime-environments.html
translated_from: 354ee79a0dee885108798c20af3037bb81f6530c
---

# Środowiska uruchomieniowe
{: .no_toc }

Obrazy, w których działają zadania: python, ansible-core i Twoje kolekcje
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla administratorów i autorów formularzy: co zawiera obraz zadania, jak zrobić własny i gdzie jest przechowywany.

---

## W tej sekcji

Każda strona omawia jedną część życia środowiska uruchomieniowego, od jego zawartości po zadanie, które w nim działa:

| Strona | Czego dotyczy |
|---|---|
| [Co jest w środku](rte/images.html) | Trzy publikowane obrazy, budowanie własnego i kontrakt, którym mówi runner |
| [W Projektancie](rte/designer.html) | Definiowanie środowiska uruchomieniowego w Projektancie, trzymanego w git, i jego budowanie |
| [Builder](rte/builder.html) | Builder, który buduje, wypycha i podpisuje środowiska uruchomieniowe Projektanta |
| [Rejestry](registries.html) | Rejestry kontenerów, do których obrazy są wypychane i z których są pobierane |
| [Obraz dla zadania](rte/job-image.html) | W jakim obrazie działa zadanie, obrazy dozwolone przez runner i obrazy prywatne |

---

## Jak to działa

Środowisko uruchomieniowe to tylko zawartość obrazu, w którym działa zadanie, nigdy runner, który je uruchamia.

| Krok | Co się dzieje |
|---|---|
| Definicja | Publikowane przez AnsibleForms (`rte-base`, `rte-core`, `rte-full`), budowane przez Ciebie lub opisane w Projektancie |
| Budowanie | [Builder](rte/builder.html) buduje środowisko uruchomieniowe Projektanta, wypycha je do [rejestru](registries.html) i podpisuje |
| Wskazanie | Formularz wskazuje je przez `executionEnvironment`, w przeciwnym razie obowiązuje **Obraz domyślny** jego runnera lub `RTE_IMAGE` |
| Pobranie | [Runner](rte/runner/) pobiera obraz dla zadania i uruchamia zadanie w jego kontenerze, usuwanym po zakończeniu |

Przestarzały runner Node nie ma obrazu dla zadania: jego własny obraz jest środowiskiem uruchomieniowym każdego zadania, które uruchamia.
