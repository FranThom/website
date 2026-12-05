---
layout: default
title: Projektant i push
parent: Repozytoria git
nav_order: 4
translated_from: 13e22a4a1089dcf2c81788749b175343b8c4b932
---

# Projektant i push
{: .no_toc }

Edycja formularzy w projektancie i wypychanie ich do repozytorium
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Edycja i push z projektanta

Przy repozytorium używanym do formularzy projektant edytuje pliki w jego kopii roboczej i wypycha je z powrotem do repozytorium zdalnego.

| Przycisk | Co robi |
|---|---|
| **Zapisz (lokalnie)** | Zapisuje formularze, kategorie i stałe w kopiach roboczych, bez commitowania |
| **Zapisz (repozytorium)** | Commituje i wypycha zapisane zmiany; aktywny, gdy są niewypchnięte zmiany |
| **Wczytaj (repozytorium)** | Wykonuje pull repozytoriów formularzy i przeładowuje projektant, po potwierdzeniu, jeśli są niezapisane zmiany |

Formularze pozostają w swoim repozytorium; nowe czekają, już gotowe do użycia, w [`FORMS_STAGING_PATH`](../customization/paths.html#env_FORMS_STAGING_PATH), aż wykonasz push. Formularz zapisany w podfolderze zachowuje swoją ścieżkę względną: `team/deploy.yaml` jest wypychany do `team/deploy.yaml` w folderze formularzy repozytorium. Nowy formularz, którego ścieżka już tam istnieje, nie jest nadpisywany; pozostaje w folderze przejściowym, więc zmień jego nazwę. Przy kilku repozytoriach formularzy **Zapisz (repozytorium)** i **Wczytaj (repozytorium)** pytają, którego użyć, domyślnie tego z dawnym połączonym plikiem konfiguracji, a w przeciwnym razie pierwszego; od wersji 7.9.0 push pyta w oknie [Wypychania treści lokalnej](#pushing-local-content), z **Push wszystkich** obok **Push**.

Push dodaje wszystkie zmiany do stage, commituje je jako `AnsibleForms` z komunikatem `Forms sync by <user>`, a następnie wykonuje fetch, rebase na repozytorium zdalnym i push, ponawiając do pięciu razy. Konflikt rebase jest przerywany, a pliki z konfliktem są wymieniane; napraw je w repozytorium zdalnym lub użyj **Resetuj** na stronie Repozytoria. **Push** na stronie Repozytoria robi to samo.

Gdy jedyne repozytorium formularzy zostanie sklonowane jako puste, AnsibleForms kopiuje konfigurację bazową i formularze do jego kopii roboczej, więc push (**Zapisz (repozytorium)** lub **Push** na stronie Repozytoria) je publikuje. Więcej o projektancie w [Projektant i git](../gui/designer-and-git.html).

---

## Wypychanie treści lokalnej

Od wersji 7.9.0 treść, której nie ma jeszcze w żadnym repozytorium, też ma **Push**, który pyta, dokąd trafi, w tym samym oknie w każdej sekcji.

Treść lokalna to formularz w trybie lokalnym (bez repozytorium formularzy), kategorie lub stałe, których nie zawiera żadne repozytorium, playbook, plik zmiennych lub plik workflow z folderów lokalnych oraz [inwentarz lokalny](../designer/#local-inventories). Po zapisie jej **Push**, zatytułowany **Wypchnij do repozytorium**, robi się pomarańczowy. Otwiera jedno okno: repozytoria sekcji na liście rozwijanej, a pod nią w osobnym wierszu **Nowe repozytorium**, które otwiera okno **Nowe** repozytoriów z zaznaczonym zastosowaniem sekcji i wybiera nowe po jego sklonowaniu. **Wypchnij** przenosi wtedy treść do wybranego repozytorium i ją wypycha:

| Sekcja | Co robi Push |
|---|---|
| **Formularze** | Nowe repozytorium formularzy przejmuje lokalne formularze przy pierwszym klonowaniu; potem repozytorium formularzy jest commitowane i wypychane |
| **Kategorie**, **Stałe** | Ich pliki lokalne przechodzą do repozytorium, w tych samych plikach, a potem jest wypychane |
| **Playbooki**, **Pliki zmiennych** | Każdy plik lokalny przechodzi pod tę samą ścieżkę w repozytorium, a potem jest ono wypychane |
| **Przepływy pracy** | Otwarty plik przechodzi pod tę samą ścieżkę w repozytorium, a potem jest ono wypychane |
| **Inwentarze** | Tylko nowe repozytorium: każde repozytorium inwentarzy to jeden inwentarz. Nosi nazwę inwentarza, który przechodzi do niego po sklonowaniu, i jest od razu wypychane |

Plik zachowuje swoją ścieżkę w repozytorium. Gdy repozytorium ma już plik pod przenoszoną ścieżką, przeniesienie jest odrzucane i nic się nie przenosi.

**Nowe repozytorium** wymaga dostępu do **Ustawienia > Repozytoria**; bez niego lista oferuje istniejące repozytoria, a gdy nie ma żadnego, okno pisze `No repository yet: an admin adds one in Settings > Repositories.` Treść już w repozytorium zachowuje swój **Push** jednym kliknięciem, który o nic nie pyta.
