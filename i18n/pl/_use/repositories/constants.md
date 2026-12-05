---
layout: default
title: Stałe
parent: Repozytoria git
nav_order: 8
redirect_from:
  - /config/constants.html
translated_from: 67f41310ac3a4099980c597b279e7bfe14483cf2
---

# Stałe
{: .no_toc }

Wartości dla każdego formularza, trzymane w git pod controller_constants:
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla projektantów: stałe zawierają wartości wspólne dla wielu formularzy, adres serwera lub listę centrów danych, zapisane raz i podawane w dowolnym formularzu.

---

## Stałe w repozytorium

Stałe są jedną mapą pod `controller_constants:`, odczytywaną z repozytorium z typem zastosowania **Stałe**, najwyżej jednego.

```yaml
# constants/constants.yaml
controller_constants:
  SERVERX: 172.16.0.1          # $(SERVERX)
  VCENTER:
    fqdn: vcenter.demo.local   # $(VCENTER.fqdn)
    ip: 172.16.0.2
  DATACENTERS:
    - Amsterdam
    - Brussels
```

Typ zastosowania **Stałe** jest pod **Projektant** w kroku **Zastosowanie** repozytorium (zobacz [Typy zastosowania](config-as-code.html#the-usage-types)). Każdy plik YAML repozytorium, o dowolnej nazwie i w dowolnym folderze, który podaje `controller_constants:` na najwyższym poziomie, zawiera stałe: jeden plik może zawierać je wszystkie albo mogą być rozłożone na kilka, każda stała podana raz. Repozytorium, które jeszcze żadnych nie zawiera, dostaje pierwsze w `constants/constants.yaml`.

Wartość stałej jest dowolna: tekst, liczba, wartość logiczna, lista lub mapa, zagnieżdżona dowolnie głęboko. Jej klucz jest jej nazwą, unikalną wśród kluczy tego samego poziomu.

Bez repozytorium dla nich stałe są od wersji 7.9.0 plikami lokalnego folderu [`CONSTANTS_PATH`](../customization/#env_CONSTANTS_PATH), w tym samym formacie, a **Push** w projektancie przenosi je do repozytorium (zobacz [Wypychanie treści lokalnej](designer.html#pushing-local-content)).

---

## Jak używają ich formularze

Każdy formularz ma każdą stałą, podawaną tak jak pole, w [symbolu zastępczym](../expressions/placeholders.html): `$(SERVERX)` albo jej część przez `$(VCENTER.fqdn)`.

```yaml
- name: server
  type: expression
  expression: "'$(SERVERX)'"
- name: datacenter
  type: enum
  expression: "$(DATACENTERS)"
- name: vcenter
  type: local_out
  expression: "'$(VCENTER.fqdn)'"
```

Symbol zastępczy sięga do stałej tak, jak sięga do pola wyrażenia: `$(VCENTER)` daje całą mapę, `$(VCENTER.fqdn)` jedną z jej wartości, `$(DATACENTERS[0])` pierwszy element listy. Wartość z `varsFiles` formularza jest podawana tak samo, więc nadawaj im nazwy różne od nazw stałych.

Stała sama w sobie nie jest extravar: playbook dostaje pola formularza, nie jego stałe. Aby ją przekazać, przypisz ją do pola, jak robi to powyżej pole `local_out` `vcenter` (zobacz [Wyrażenia lokalne](../expressions/local.html)). Ponowne uruchomienie i zapisane zadanie nigdy nie zachowują stałej i odczytują jej bieżącą wartość.

---

## Edycja w projektancie

Sekcja **Stałe** projektanta edytuje stałe, z [opcją roli](roles.html#role-options) `allowFormDesign`; bez niej są tylko do odczytu. Jej eksplorator plików wymienia pliki, które podają `controller_constants:`, gdzie **Nowy folder** i **Nowy plik** dodają plik, a czerwony × w wierszu go usuwa. Otwarty plik jest pokazany w trzech kartach:

| Karta | Co pokazuje |
|---|---|
| **Wizualny** | Stałe jako konspekt: **Dodaj stałą**, **Dodaj podklucz**, klucz umieszczany pod kluczem powyżej lub wyjmowany spod swojego klucza |
| **YAML** | Plik taki, jaki jest, z zachowaniem komentarzy, z samym kluczem najwyższego poziomu `controller_constants:` |
| **Podgląd** | Każda stała z odwołaniem do skopiowania, `$(NAME)`, i formularze, które jej używają |

**Zapisz** zapisuje plik, a z repozytorium zmiana czeka na jego **Push**, jak przy każdym zapisie w projektancie (zobacz [Projektant i push](designer.html)). W sekcji Formularze przycisk **Wstaw stałą** na pasku narzędzi wstawia odwołanie do stałej w miejscu kursora w YAML.
