---
layout: default
title: Zmienne środowiskowe
nav_order: 9
has_children: true
has_toc: false
permalink: /customization/
translated_from: f27a6846287ad4a2e9f169c31296c0764166f9d2
---

# Zmienne środowiskowe
{: .no_toc }

Konfiguruj AnsibleForms za pomocą zmiennych środowiskowych
{: .fs-6 .fw-300 }

---

Dla administratorów, którzy wdrażają AnsibleForms: zmienne środowiskowe odczytywane przez serwer, pogrupowane tematycznie.

AnsibleForms dostraja się zmiennymi środowiskowymi, niezależnie od tego, czy działa z Docker Compose, na Kubernetes, czy ze źródeł.

---

## Skąd pochodzą wartości

Serwer odczytuje każdą zmienną z pierwszego z tych źródeł, które ją ustawia, więc wartość wyżej na liście zawsze wygrywa:

1. **Środowisko procesu**: `environment:` i `env_file:` w docker-compose (tak przekazywany jest `.env` projektu), `env` i `envFrom` na Kubernetes albo powłoka, która uruchamia `node`.
2. **`persistent/.env`**, plik zapisywany przez strony ustawień (`data/.env` w projekcie docker-compose, inna ścieżka przy `MANAGED_ENV_PATH`). Jest odczytywany przy każdym uruchomieniu, także w produkcji, i nigdy nie nadpisuje zmiennej, która jest już ustawiona.
3. **`server/.env.<NODE_ENV>`**, np. `.env.development`. Odczytywany tylko wtedy, gdy `NODE_ENV` nie jest `production` (lub z `FORCE_DOTENV=1`), w praktyce przy uruchamianiu [ze źródeł](../installation/from-source.html) w trybie deweloperskim.
4. **Wbudowana wartość domyślna**, pokazana w tabelach każdej grupy.

Strony ustawień, w **Ustawienia > Ogólne**, pokazują obowiązującą wartość i zapisują zmiany w `persistent/.env`. Wiele zmiennych działa od razu po zapisaniu; pozostałe są zapisywane, ale wymagają restartu, a strona wymienia je po zapisie. Zmiennej ustawionej w środowisku procesu nie można tam zmienić: strona pokazuje ją jako *Ustawione w środowisku, więc nie można tego tutaj zmienić.* Kilku zmiennych, takich jak `ENCRYPTION_SECRET` i `ACCESS_TOKEN_SECRET`, nigdy nie można zmienić ze strony.

Zmiennych odczytywanych przez [runner](../rte/runner/settings.html), takich jak `RTE_MODE`, `CONTROLLER_URL` czy `RTE_MAX_JOBS`, oraz `AF_ROLE` dla runnera Node, w ogóle nie ma na stronach ustawień: kontroler ich nie używa, więc ustaw je w środowisku, w którym działa runner. Wyjątkiem są zmienne `RTE_*` odczytywane przez sam kontroler, `RTE_QUEUE_MINUTES` i `RTE_FILES_MAX_MB`, które zostają na stronach. Cztery zmienne runnera, `RTE_MAX_JOBS`, `RTE_CACHE_MB`, `RTE_FILES` i `RTE_DRAIN_SECONDS`, można zamiast tego ustawić dla każdego runnera na jego stronie, gdzie wartość wygrywa ze zmienną (zobacz [Karta Ustawienia](../runners/runner-page.html#the-settings-tab)).

Przy [`ALLOW_ENV_EDIT`](configuration.html#env_ALLOW_ENV_EDIT)`=0` strony tylko pokazują wartości, a zapis jest odrzucany. Używaj tego, gdy środowisko jest zadeklarowane w manifeście, jak opisano w [Edycja i audyt](../seed/environment-and-audit.html).

[Config seed](../seed/) nie ustawia żadnych zmiennych środowiskowych. Deklaruje obiekty przechowywane w bazie danych, a odwołania `${ENV_VAR}` w nim są rozwiązywane ze środowiska działającego serwera.

Kilka zmiennych jest odczytywanych tylko ze środowiska i nie ma ich w tabelach: `MANAGED_ENV_PATH` i `FORCE_DOTENV`, opisane wyżej, oraz systemowe zmienne proxy `HTTPS_PROXY` i `NO_PROXY` (odczytywane też małymi literami). Runner w trybie wychodzącym łączy się z kontrolerem przez `HTTPS_PROXY`, a runner w trybie przychodzącym wysyła przez nie swoje wywołanie rejestracji, chyba że host kontrolera jest w `NO_PROXY` (nazwy hostów, sufiksy `.domain` lub `*` dla każdego hosta).

Zmienne oznaczone <span class="af-badge af-badge-secret">Sekret</span> zawierają hasło, token lub klucz: trzymaj je poza systemem kontroli wersji, np. w Secret Kubernetes lub w pliku `.env`, który nie jest commitowany.

---

## W tej sekcji

Zmienne są pogrupowane tematycznie, z jedną stroną na grupę:

| Strona | Czego dotyczy |
|---|---|
{% for g in site.data.env_groups %}| [{{ g.title }}]({{ g.slug }}.html) | {{ g.lead | slice: 0 | upcase }}{{ g.lead | slice: 1, 500 }} |
{% endfor %}
{% capture other %}{% include env_vars_table.html rest=true %}{% endcapture %}
{% if other contains "<tr>" %}
---

## Inne zmienne

Poniższe zmienne nie są jeszcze przypisane do żadnej grupy:

{{ other }}
{% endif %}
