---
layout: default
title: "Typy formularzy"
nav_order: 3
has_children: true
has_toc: false
permalink: /forms/
translated_from: ad9b243cf80182a71830b693270c28b1b6347d05
---

# Typy formularzy
{: .no_toc }

Definiowanie formularzy, które wypełniają twoi użytkownicy
{: .fs-6 .fw-300 }

---

Dla autorów formularzy: jak formularze zapisuje się w YAML, skąd są ładowane i jakie właściwości ma każdy typ formularza.

Formularze są sercem AnsibleForms. Każdy formularz to interfejs webowy, który zbiera dane od użytkownika i na ich podstawie uruchamia playbook Ansible, szablon AWX, AAP lub Ascender, szablon Semaphore, zadanie Rundeck lub Jenkins albo [workflow](../workflows/).

Formularze definiuje się w plikach YAML w folderze formularzy. Każdy plik YAML zawiera jeden formularz lub listę formularzy, a do ich porządkowania można używać podfolderów.

**WIDEO**: [Utwórz swój pierwszy formularz](https://www.youtube.com/watch?v=lIhYZ9Et5Ic)

---

## Struktura formularza

Każdy formularz w AnsibleForms konfiguruje się zestawem właściwości. **[Wspólne właściwości](common.html)** wymienia właściwości dotyczące wszystkich typów formularzy; strony poszczególnych typów opisują dodatkowe.

---

## Jak ładowane są formularze

AnsibleForms ładuje formularze z następujących miejsc:

1. **Z REPOZYTORIÓW** : wszystkie repozytoria z włączonym przełącznikiem „Używać do formularzy?” (obsługiwanych jest wiele repozytoriów)
   - Formularze ze wszystkich włączonych repozytoriów są scalane automatycznie.
   - W każdym repozytorium najpierw sprawdzany jest podfolder `forms/`.
   - Jeśli podfolder `forms/` nie istnieje, używany jest katalog główny repozytorium.
   - Formularze utworzone w projektancie i jeszcze niewypchnięte są przechowywane w folderze przejściowym ([`FORMS_STAGING_PATH`](../customization/paths.html#env_FORMS_STAGING_PATH)) i ładowane razem z nimi.

2. **Z FOLDERU LOKALNEGO** : lokalny folder `forms/` ([`FORMS_FOLDER_PATH`](../customization/paths.html#env_FORMS_FOLDER_PATH)), gdy żadne repozytorium nie ma włączonego „Używać do formularzy?”

{: .warning }
> **Uwaga:** Gdy „Używać do formularzy?” jest włączone w kilku repozytoriach, wszystkie ich formularze są scalane. Nazwy formularzy muszą być unikalne we wszystkich repozytoriach, aby uniknąć konfliktów.

---

## Formularze dla wybranych wersji

Formularz może wskazać, dla których wersji AnsibleForms jest przeznaczony, za pomocą `appVersion`, zakresu wersji zapisanego jak w npm. Wersja spoza zakresu nie wczytuje formularza: brak kafelka, uruchomienia, ponownego uruchomienia i harmonogramu. Bez niego formularz jest dla każdej wersji. *(dodano w 7.9.0)*

| `appVersion` | dla |
|---|---|
| `>=7.9` | 7.9 i nowszych |
| `<8` | wersji przed 8.0 (formularz wycofywany) |
| `7.9.x` | dowolnej 7.9 |
| `7.9.2` | dokładnie 7.9.2 |
| `>=7.5 <7.9` | od 7.5, przed 7.9 |
| `7.8.x \|\| >=7.10` | jednej lub drugiej |

Release candidate liczy się jako jego wydanie: `7.9.0-rc.12` to `7.9.0`.

### Ten sam formularz, dwa razy

Nazwę formularza można zdefiniować więcej niż raz, gdy każda kopia jest dla innych wersji, dzięki czemu jeden zestaw formularzy obsługuje kilka wersji AnsibleForms. Wczytywana jest kopia dla działającej wersji, pozostałe nie. Kopia z `appVersion` wygrywa z kopią bez niego. Kopie, których zakresy mają wspólną wersję, są duplikatami, jak dotąd: używana jest pierwsza wczytana.

```yaml
# najpierw : wersje przed 7.9 wczytują tę kopię i pomijają drugą
- name: Create VM
  type: ansible
  playbook: create_vm.yaml
  fields: []
# 7.9 i nowsze : ta kopia
- name: Create VM
  type: ansible
  appVersion: ">=7.9"
  playbook: create_vm.yaml
  fields: []
```

Wersje przed 7.9 nie znają `appVersion` i odrzucają formularz, który go ma. Dla nich zachowaj kopię **bez** `appVersion` i umieść ją **pierwszą**, we wcześniejszym pliku lub wyżej w tym samym pliku: wczytują ją i pomijają drugą kopię jako duplikat.

Designer pokazuje każdą kopię z jej zakresem obok nazwy. Kopia, która nie jest dla działającej wersji, nie jest przez nią sprawdzana, bo nie może ona wiedzieć, co akceptuje inna wersja: możesz ją edytować i zapisać, z ostrzeżeniem, że nic jej nie sprawdza.

---

## Gdzie działa formularz

Typ formularza decyduje o rodzaju [runnera](../runners.html), na którym działa jego zadanie: runner AnsibleForms dla `ansible`, runner AWX dla `awx`, `aap` i `ascender` oraz runner własnego typu dla `semaphore`, `rundeck` i `jenkins`.

- `runner: <name>` w formularzu wybiera runner tego typu po nazwie; bez tego zadanie działa na domyślnym runnerze danego typu.
- Runner wyłączony w **Połączenia > Runnery** powoduje błąd zadania, niezależnie od tego, czy formularz go wskazuje, czy jest on domyślny. Zadanie nigdy nie przechodzi na inny runner.
- Gdy jedna z [ról](../repositories/roles.html#role-fields) użytkownika ma listę `runners`, zadanie może działać tylko na runnerze wymienionym przez taką rolę, w przeciwnym razie zostaje odrzucone. Role bez tej listy go nie ograniczają, a administrator nigdy nie jest ograniczony.

---

## W tej sekcji

Na kolejnych stronach szczegółowo opisano właściwości formularzy:

| Strona | Czego dotyczy |
|---|---|
| [Wspólne właściwości](common.html) | Właściwości dotyczące wszystkich typów formularzy (`name`, `description`, `help`, `type`, `fields`) |
| [Formularze Ansible](ansible.html) | Właściwości specyficzne dla `type: ansible` |
| [Formularze AWX](awx.html) | Właściwości specyficzne dla `type: awx` |
| [Formularze Semaphore](semaphore.html) | Właściwości specyficzne dla `type: semaphore`, który uruchamia szablon Semaphore |
| [Formularze Rundeck](rundeck.html) | Właściwości specyficzne dla `type: rundeck`, który uruchamia zadanie Rundeck |
| [Formularze Jenkins](jenkins.html) | Właściwości specyficzne dla `type: jenkins`, który buduje zadanie Jenkins |
| [Formularze wieloetapowe](multistep.html) | Właściwości specyficzne dla `type: multistep`, przestarzałego na rzecz `workflow` |
| [Formularze workflow](workflow.html) | Właściwości specyficzne dla `type: workflow`, który uruchamia [workflow](../workflows/) |
| [Kreator](wizard.html) | Podział danych formularza na kilka stron (działa z każdym wykonywalnym typem formularza) |
| [Podformularz](subform.html) | Podformularze używają tylko wspólnych właściwości |
| [Punkty zatwierdzenia](approval.html) | Wstrzymanie zadania do czasu zatwierdzenia (`approval`) |
| [Powiadomienia](notifications.html) | Wysyłanie e-maili i wiadomości na kanały przy stanie zadania lub zdarzeniach (`notifications`) |
| [Akcje stanu zadania](job-status-action.html) | Działania na formularzu, gdy zadanie zmienia stan (`onSubmit`, `onSuccess`, ...) |
