---
layout: default
title: Obraz dla zadania
parent: Środowiska uruchomieniowe
nav_order: 5
translated_from: c0c9b445c66d1b042fefb07ae98a0ff416bb8716
---

# Obraz dla zadania
{: .no_toc }

Obraz zadania, obrazy dozwolone przez runner i obrazy prywatne
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla administratorów: od 7.9.0 [Runner](runner/) uruchamia każde zadanie w obrazie środowiska uruchomieniowego, wybieranym dla każdego zadania.

---

## Obraz zadań

Zadanie działa w obrazie wskazanym przez `RTE_IMAGE`, domyślnie `ghcr.io/ansibleforms/ansibleforms-rte-core:7`, chyba że formularz wskazuje inny. Obraz zawiera pythona i ansible-core oraz kolekcje i biblioteki, których używają playbooki. Sam runner nie wnosi żadnego z nich: to jedna mała binarka, bez Node.js i Pythona. Inny z [publikowanych obrazów](images.html) albo Twój własny z pythonem i ansible-core też działa: zbuduj go tak, jak pokazuje [Zbuduj własne RTE](images.html#build-your-own-rte), albo w [Projektancie](designer.html).

---

## Który obraz

Od 7.9.0 zadanie może działać w innym obrazie, który kontroler wysyła z zadaniem, a runner pobiera przed uruchomieniem zadania. Obraz to ten, który formularz wskazuje przez `executionEnvironment`, w przeciwnym razie **Obraz domyślny** runnera na [jego stronie](../runners/runner-page.html#the-settings-tab), a w przeciwnym razie `RTE_IMAGE`. Kontroler oferuje tylko dozwolone obrazy: formularz wskazuje `rte-full`, `rte-core` lub środowisko uruchomieniowe Projektanta z udanym buildem (zobacz [Jego środowisko uruchomieniowe](../forms/ansible.html#its-runtime-environment)).

Runner Node uruchamia każde zadanie we własnym obrazie, więc zadanie, które wskazuje obraz, kończy się na nim błędem z taką informacją.

---

## Dozwolone obrazy

Dwa ustawienia runnera wybierają i ograniczają obrazy, w których działają jego zadania:

| Zmienna | Co robi |
|---|---|
| `RTE_IMAGE` | Obraz zadania, które żadnego nie wskazuje (**Obraz domyślny** strony runnera wygrywa z nim) |
| `RTE_IMAGES_ALLOWED` | Wzorce obrazów, które zadanie może wskazać, oddzielone przecinkami, `*` dla dowolnego tekstu (`ghcr.io/myteam/*`); puste: dowolny |

Runner ufa kontrolerowi co do playbooków, które uruchamia, więc domyślnie przyjmuje każdy obraz, który wysyła kontroler. `RTE_IMAGES_ALLOWED` dodaje sprawdzenie po stronie runnera, dla kontrolera współdzielonego lub mniej zaufanego: wzorzec pasuje do całego obrazu, łącznie z ukośnikami, a runner odrzuca zadanie, którego obraz nie pasuje do żadnego wzorca, podając nazwę obrazu.

---

## Obrazy prywatne

Prywatny obraz jest pobierany loginem swojego [rejestru](../registries.html), wysłanym z zadaniem w zapieczętowanej postaci. Ten login jest użyty do tego jednego pobrania i nigdy nie jest przekazywany zadaniu. Na Kubernetesie pody zadań pobierają zamiast tego z sekretami wskazanymi przez `RTE_IMAGE_PULL_SECRETS` (zobacz [Kubernetes](runner/kubernetes.html)).
