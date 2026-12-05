---
layout: default
title: Role
parent: Repozytoria git
nav_order: 6
redirect_from:
  - /config/roles.html
translated_from: b6a5c3fe7f0d92a2a145b917f721929c9c38f34c
---

# Role
{: .no_toc }

Mapuj użytkowników i grupy na role, trzymane w git pod controller_roles:
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla administratorów: role określają, kto może się zalogować, jakie formularze każdy użytkownik widzi i uruchamia oraz co jeszcze może robić w aplikacji.

---

## Role w repozytorium

Role są listą pod `controller_roles:`, odczytywaną z repozytorium z typem zastosowania **Role**, najwyżej jednego.

```yaml
# roles.yaml
controller_roles:
  - name: admin
    groups:
      - local/admins
      - ldap/Domain Admins
  - name: operators
    description: Run the daily forms
    groups:
      - local/operators
      - entraid/6f1c2a4e-0b7d-4c55-9a1e-3d2f8b7c9e10
    users:
      - ldap/jdoe
    runners:
      - rte-main
    options:
      allowJobRelaunch: true
  - name: default
    groups: []
    options:
      showDebugButtons: false
```

Typ zastosowania **Role** jest pod **Dostęp** w kroku **Zastosowanie** repozytorium (zobacz [Typy zastosowania](config-as-code.html#the-usage-types)). Każdy plik YAML repozytorium, o dowolnej nazwie i w dowolnym folderze, który podaje `controller_roles:` na najwyższym poziomie, zawiera role: jeden plik może zawierać je wszystkie albo mogą być rozłożone na kilka, podawane w kolejności swoich plików. Rola jest rozpoznawana po nazwie, więc podaje się ją raz, w jednym pliku.

Każda rola jest sprawdzana osobno: niepoprawna jest odrzucana sama, a do tego czasu obowiązuje jej ostatnia odczytana wersja, a pozostałe są używane. Rola wskazująca lokalną grupę lub użytkownika, runner albo magazyn sekretów, którego nie ma, jest używana bez zmian, a nazwa jest podawana na stronie repozytorium i w wyniku jego pull, więc literówka nie przejdzie niezauważona. Role `admin` i `default` zawsze istnieją: taka, której pull już nie podaje, zachowuje swoją ostatnią wersję, a w przeciwnym razie `admin` zawiera `local/admins`, a `default` nic poza wartościami domyślnymi aplikacji.

Bez repozytorium dla nich role pochodzą z konfiguracji bazowej: z jej kopii w bazie danych lub z pliku z [`CONFIG_PATH`](../customization/paths.html#env_CONFIG_PATH) (zobacz [Skąd odczytywana jest konfiguracja bazowa](../customization/configuration.html#where-the-base-configuration-is-read-from)). Włączenie **Role** dla repozytorium zapisuje je do niego i czeka na jego **Push** (zobacz [Włączanie i wyłączanie zastosowania](config-as-code.html#turning-a-usage-on-or-off)).

---

## Pola roli

Każdy wpis `controller_roles:` ma te pola; rola wskazuje co najmniej jedną grupę lub jednego użytkownika, z wyjątkiem roli `default`.

| Pole | Co zawiera |
|---|---|
| `name` | Nazwa roli, unikalna wśród ról; formularz podaje ją w swoich `roles` |
| `description` | Do czego służy rola, pokazywane na liście ról |
| `groups` | Grupy, których członkowie dostają rolę, każda z prefiksem: `local/operators`, `ldap/Domain Admins` |
| `users` | Użytkownicy, którzy dostają rolę, każdy z prefiksem: `local/jane`, `ldap/jdoe`, `entraid/jane@example.com` |
| `options` | Co mogą robić użytkownicy roli, zobacz [Opcje ról](#role-options) |
| `credentials` | Poświadczenia, których mogą używać użytkownicy roli, jako wyrażenia regularne pasujące do całej nazwy (od 7.0.0) |
| `secretStores` | Magazyny sekretów, które użytkownicy roli mogą odczytywać inline, po nazwie (od 7.0.0) |
| `runners` | Runnery, na których mogą działać zadania roli, po nazwie (od 7.0.0) |

Użytkownik, którego żadna rola nie podaje `credentials`, może używać każdego poświadczenia. Gdy jedna z jego ról je podaje, może używać tego, na co pozwala którakolwiek z ról, które je podają, a rola `admin` nigdy nie jest ograniczona; `__self__` to własna baza danych AnsibleForms. Uruchomienie wymagające poświadczenia, na które role nie pozwalają, jest odrzucane przed utworzeniem zadania. `secretStores` i `runners` łączą się między rolami w ten sam sposób: `runners` ogranicza `runner` formularza albo domyślny runner, gdy formularz żadnego nie wskazuje.

---

## Kto dostaje rolę

Rola wskazuje swoich członków po źródle i nazwie, a użytkownik dostaje każdą rolę, która wskazuje jego lub jedną z jego grup.

| Prefiks | Wskazuje | Mapowanie |
|---|---|---|
| `local/` | Lokalnego użytkownika lub grupę | [Konta lokalne](../authentication/local.html#mapping-to-roles) |
| `ldap/` | Użytkownika LDAP po nazwie użytkownika, grupę po CN, z rozróżnianiem wielkości liter | [LDAP](../authentication/ldap.html#mapping-to-roles) |
| `entraid/` | Użytkownika Microsoft Entra ID po UPN, grupę po identyfikatorze obiektu (zalecane) lub nazwie wyświetlanej | [Microsoft Entra ID](../authentication/entra-id.html#mapping-to-roles) |
| `oidc/` | Użytkownika OIDC po `preferred_username`, grupę tak, jak podaje ją claim grup dostawcy | [OpenID Connect](../authentication/oidc.html#mapping-to-roles) |

`azuread/`, prefiks Entra ID sprzed 7.3, nadal działa tak samo jak `entraid/`, jest przestarzały i zostanie usunięty w 8.0; aplikacja zapisuje `entraid/`. Token bearer [JWT](../authentication/jwt.html) jest dopasowywany jak logowanie OIDC. Jak logowanie znajduje grupy użytkownika, opisuje [Od użytkownika do ról](../authentication/#from-user-to-roles), a widoki [Konto](../profile/account.html) i [Uprawnienia](../profile/permissions.html) profilu pokazują każdemu użytkownikowi, co dostał.

---

## Role admin i default

Każdy zestaw ról ma rolę `admin` i rolę `default`, a strona ról pokazuje obie jako **Wymagane**: zapis bez którejkolwiek jest odrzucany. Członkowie roli `admin` są administratorami: każdy formularz, projektant, ustawienia i użytkownicy. Rola o innej nazwie także czyni swoich członków administratorami dzięki [opcji `admin`](#role-options), więc zespół zachowuje własne nazewnictwo (`platformAdmins`, `infra_admins`). Gdy ról w ogóle nie da się odczytać, członkowie `local/admins` nadal dostają rolę `admin`, by móc się zalogować i je naprawić.

Każdy zalogowany użytkownik ma rolę `default`, więc formularz z `roles: [default]` jest dostępny dla każdego, kto może się zalogować. Nie ma dostępu anonimowego: nikt nie dostaje tej roli bez zalogowania. Nie wskazuje grup ani użytkowników, bo i tak obowiązuje wszystkich, a jej `options` są wartościami domyślnymi dla wszystkich, jak opisano w [Opcje ról](#role-options).

Przed wersją 7.0.0 `default` nazywała się `public`, a stara nazwa nadal działa:

- **W formularzu** `roles: [public]` nadal pasuje do każdego użytkownika, więc formularze w repozytoriach nie wymagają zmian.
- **W konfiguracji bazowej** rola o nazwie `public` jest przy wczytywaniu przemianowywana na `default`, po utworzeniu kopii zapasowej.
- **W szablonie ytt** rola jest przemianowywana tylko w tym, co szablon generuje, z ostrzeżeniem; 8.0 odrzuci tam `public`.

Zestaw ról z rolą `default` i rolą `public` jednocześnie jest odrzucany, bo to ta sama rola.

---

## Edycja ról w aplikacji

Role edytuje się także w **Ustawienia > Dostęp > Role**, a zapis zapisuje je z powrotem tam, skąd są odczytywane. **Dodaj rolę** otwiera kreator **Nowa rola**, od wersji 7.8.0 w czterech etapach:

| Etap | O co pyta |
|---|---|
| **Szczegóły** | Nazwa, unikalna wśród ról, i opis. **Dalej** czeka na nazwę, której nie ma żadna inna rola |
| **Uprawnienia** | [Opcje roli](#role-options) w czterech grupach, zaczynając od wartości domyślnych dla wszystkich |
| **Użytkownicy** | Użytkownicy wskazani w roli, każdy wybrany przez **Dodaj użytkownika** |
| **Grupy** | Grupy wskazane w roli, każda wybrana przez **Dodaj grupę** |

**Zapisz** na ostatnim etapie dodaje rolę i zapisuje role; gdy zapis zostanie odrzucony, kreator pozostaje otwarty i nic nie jest dodawane. Wiersz listy otwiera stronę roli z kartami **Szczegóły** (nazwa, opis i uprawnienia), **Użytkownicy**, **Grupy** i **Formularze**. **Dodaj rolę** jest wyłączony, dopóki ról nie można zapisać ze strony, na przykład gdy pochodzą z szablonu ytt.

Użytkownik z dostępem do ustawień zmienia role, ale tylko administrator zmienia to, kogo rola `admin` czyni administratorem, a żaden zapis nie może odebrać uprawnień administratora zapisującemu go administratorowi. Zapis jest odrzucany, dopóki ktoś trzyma [blokadę projektanta](../designer/lock.html).

Z repozytorium dla ról zapis zapisuje tylko zmienione role, każdą do jej własnego pliku, z zachowaniem komentarzy i innych wpisów, a zmiana czeka na **Push** repozytorium. Jest odrzucany, dopóki repozytorium nie jest sklonowane, dopóki jego role są szablonem ytt albo dopóki git zawiera rolę, którą aplikacja odrzuca: najpierw popraw ją w git.

---

## Opcje ról

`options` roli włączają lub wyłączają funkcje dla jej członków. Strona roli pokazuje je w czterech grupach, każdą opcję z (i), które mówi, co daje, tym samym tekstem, który pokazuje widok **Uprawnienia** w profilu:

| Opcja | Pozwala użytkownikowi | Domyślnie |
|---|---|---|
| **Ustawienia** | | |
| `showSettings` | Widzieć i zmieniać każdą stronę ustawień; dziennik serwera i kopie zapasowe mają własne opcje | Tylko admini |
| `showAppearanceSettings` | Zmieniać ustawienia wyglądu, bez pozostałych ustawień (od 7.3.0) | Wyłączona |
| `showConnectionsSettings` | Zarządzać ustawieniami połączeń (poświadczenia, runnery i inne), bez pozostałych ustawień (od 7.3.0) | Wyłączona |
| `showLogs` | Widzieć dziennik serwera | Tylko admini |
| `showAuditLog` | Widzieć dziennik audytu, bez pozostałych ustawień (od 7.3.0) | Tylko admini |
| `allowBackupOps` | Tworzyć kopię zapasową bazy danych i ją przywracać | Tylko admini |
| **Projektant** | | |
| `showDesigner` | Widzieć projektanta i z niego korzystać | Tylko admini |
| `allowFormDesign` | Edytować formularze, kategorie i stałe w projektancie. Bez niej tylko do odczytu (od 7.3.0) | Włączona |
| `designAllForms` | Widzieć i edytować każdy formularz w projektancie. Bez niej tylko formularze ról użytkownika (od 7.5.0) | Włączona |
| `allowPlaybookDesign` | Edytować playbooki w projektancie: zapisywać, tworzyć, usuwać i wypychać je. Bez niej tylko do odczytu | Włączona |
| `designAllPlaybooks` | Widzieć i edytować każdy playbook w projektancie. Bez niej tylko te, których używają formularze użytkownika lub których nie używa jeszcze żaden formularz (od 7.5.0) | Włączona |
| `allowWorkflowDesign` | Edytować workflowy w projektancie: zapisywać, tworzyć, usuwać i wypychać je. Bez niej tylko do odczytu | Włączona |
| `designAllWorkflows` | Widzieć i edytować każdy workflow w projektancie. Bez niej tylko te, których używają formularze użytkownika lub których nie używa jeszcze żaden formularz (od 7.5.0) | Włączona |
| `allowInventoryDesign` | Edytować inwentarze w projektancie: zapisywać, tworzyć, usuwać i wypychać je. Bez niej tylko do odczytu | Włączona |
| `allowVarsFileDesign` | Edytować pliki zmiennych w projektancie: zapisywać, tworzyć, usuwać i wypychać je. Bez niej tylko do odczytu | Włączona |
| `allowRteDesign` | Edytować [środowiska uruchomieniowe](../rte/designer.html) w projektancie. Bez niej tylko do odczytu (od 7.8.0) | Włączona |
| `allowRteBuild` | Budować środowiska uruchomieniowe na [builderze](../rte/builder.html) (od 7.8.0) | Tylko admini |
| `manageBuilders` | Dodawać, zatwierdzać, odrzucać i usuwać buildery (od 7.8.0) | Tylko admini |
| **Zadania** | | |
| `showJobs` | Widzieć stronę zadań | Włączona |
| `showAllJobLogs` | Widzieć zadania każdego użytkownika, nie tylko własne | Tylko admini |
| `manageAllJobs` | Przerywać, usuwać i ponownie uruchamiać zadania każdego użytkownika; usuwanie i ponowne uruchamianie wymagają też dwóch opcji poniżej (od 7.3.0) | Tylko admini |
| `showExtravars` | Widzieć extravars formularza i zadania | Włączona |
| `showDebugButtons` | Widzieć przyciski debugowania w formularzu | Włączona |
| `showArtifacts` | Widzieć artefakty zadania: to, co zwraca zadanie AWX, lub to, co playbook zebrał przez `set_stats` | Włączona |
| `allowVerboseMode` | Uruchamiać zadania w trybie verbose | Włączona |
| `allowJobRelaunch` | Ponownie uruchamiać zadanie z danymi formularza z wcześniejszego uruchomienia | Tylko admini |
| `allowJobDeletion` | Usuwać zadania: własne albo, z `manageAllJobs`, każdego użytkownika. Bez niej historia zadań pozostaje kompletna (od 7.3.0) | Włączona |
| `allowScheduledJobs` | Tworzyć harmonogramy cykliczne i jednorazowe oraz nimi zarządzać na stronie **Harmonogramy** (zobacz ostrzeżenie poniżej) | Tylko admini |
| `allowPlannedJobs` | Zaplanować jednorazowe uruchomienie zadania o ustalonej porze (**Uruchom później**) | Włączona |
| `allowStoredJobs` | Zapisywać dane formularza i wczytywać je później | Włączona |
| `allowStoredJobsShare` | Udostępniać [zapisane zadanie](../jobs/stored-jobs.html) innym użytkownikom, którzy wczytują je z formularza; pozostaje ono własnością autora (od 7.5.0) | Tylko admini |
| `allowStoredJobsViewAll` | Widzieć i wczytywać zapisane zadania udostępnione przez innych użytkowników (od 7.5.0) | Tylko admini |
| `allowFileUploads` | Przesyłać pliki przez pola plików formularza (od 7.3.0) | Włączona |
| **Dostęp i integracje** | | |
| `admin` | Być administratorem, jak członkowie roli `admin`: każdy formularz, projektant, ustawienia i użytkownicy (od 7.6.0) | Wyłączona; zawsze włączona dla `admin`, nigdy dla `default` |
| `allowLogin` | Logować się do AnsibleForms | Włączona |
| `allowChat` | Używać [asystenta czatu](../chat/), gdy jest włączony | Włączona |
| `allowMcp` | Używać [serwera MCP](../mcp/) z agenta AI, gdy jest włączony | `allowChat` danej roli |
| `allowApiTokens` | Tworzyć [tokeny API](../profile/api-token.html) dla skryptów, do najdłuższego czasu życia, na jaki pozwala instancja (od 7.3.0) | Tylko admini |
| `extendedTokenExpiration` | Tworzyć też tokeny API, które nigdy nie wygasają; wymaga `allowApiTokens` | Wyłączona |

Niektóre opcje obejmują inne, a strona roli pokazuje te objęte jako włączone i wyszarzone:

- **`showSettings`** daje też `showAppearanceSettings`, `showConnectionsSettings` i `showAuditLog`.
- **`manageAllJobs`** daje też `showAllJobLogs`, bo działanie na zadaniach każdego użytkownika oznacza ich widzenie.
- **Opcje projektowania** mają znaczenie tylko z `showDesigner`, a `extendedTokenExpiration` tylko z `allowApiTokens`.

Do wersji 7.2.0 `showAllJobLogs` pozwalało też przerywać i usuwać wyświetlane zadania; od 7.3.0 wymaga to `manageAllJobs`. Rola sprzed 7.3.0 z `extendedTokenExpiration` i bez `allowApiTokens` dostaje `allowApiTokens`, więc zachowuje swoje tokeny.

`designAllForms`, `designAllPlaybooks` i `designAllWorkflows` są zawsze włączone dla adminów, a to, co projektant pokazuje użytkownikowi bez nich, opisuje [Ograniczeni projektanci](../designer/#limited-designers).

`admin` czyni użytkowników roli administratorami niezależnie od nazwy roli: przy logowaniu dostają rolę `admin` z jej wartościami domyślnymi. Tylko administrator włącza ją dla roli, która ma członków, lub dodaje członków do takiej roli, a zapis ról, który odebrałby uprawnienia administratora zapisującemu je administratorowi, jest odrzucany.

**Tylko admini** oznacza włączoną dla użytkowników z rolą `admin` i wyłączoną dla wszystkich pozostałych. Gdy użytkownik pasuje do kilku ról, opcje łączą się następująco:

- **Między rolami użytkownika** opcja jest włączona tylko wtedy, gdy zgadza się każda rola, która ją ustawia: jawne `false` wygrywa.
- **Rola `default`** uzupełnia opcje, których nie ustawia żadna inna rola użytkownika, więc może zawierać wartości domyślne dla wszystkich.
- **Opcje nigdzie nieustawione** przyjmują wartość domyślną z tabeli.

`showExtraVars`, z wielkim V, jest akceptowane jako inna pisownia `showExtravars`; gdy którakolwiek pisownia ma wartość `false`, opcja jest wyłączona.

{: .warning }
> Traktuj `allowScheduledJobs` jak opcję na poziomie admina. Harmonogramy nie należą do użytkownika, który je utworzył: każdy użytkownik z tą opcją widzi i może zmieniać wszystkie harmonogramy. Harmonogram działa też z uprawnieniami admina, dla dowolnego formularza, niezależnie od uprawnień twórcy. Nadawaj ją tylko rolom, którym ufasz jak adminom.

{: .warning }
> `allowLogin: false` w roli `default` blokuje każdego użytkownika, którego pozostałe role nie ustawiają `allowLogin: true`, łącznie z adminami. Przed zapisem przywróć ją w rolach, które muszą się logować.
