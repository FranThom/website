---
layout: default
title: Co jest w środku
parent: Środowiska uruchomieniowe
nav_order: 1
translated_from: e97e3358714823dd97ac7e547031469986014fe8
---

# Co zawiera środowisko uruchomieniowe
{: .no_toc }

Trzy publikowane obrazy, Twój własny i kontrakt, którym mówi runner
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Obrazy RTE

Środowisko uruchomieniowe to obraz, w którym działa zadanie: python, ansible-core oraz kolekcje i biblioteki, których używają playbooki. Trzy są publikowane w warstwach, z których każda jest zbudowana na poprzedniej, z tymi samymi tagami co kontroler (zobacz [Tagi obrazów](../installation/#image-tags)):

| Obraz | Co zawiera | Kiedy go używać |
|---|---|---|
| `ghcr.io/ansibleforms/ansibleforms-rte-base` | Node.js i kontroler ([runner Node](run.html)), git, ssh i sshpass. Bez pythona i ansible, więc sam nie uruchamia żadnego playbooka | Do zbudowania obrazu z własnymi wersjami pythona i ansible |
| `ghcr.io/ansibleforms/ansibleforms-rte-core` | Warstwa bazowa plus python 3.14, ansible-core i kilka popularnych bibliotek (`jmespath`, `netaddr`, `requests`, `paramiko`). Bez kolekcji | Do zbudowania mniejszego obrazu tylko z kolekcjami i bibliotekami, których używają Twoje playbooki |
| `ghcr.io/ansibleforms/ansibleforms-rte-full` | Warstwa core plus pakiet `ansible` na tym samym ansible-core i to, co miał obraz AnsibleForms 6.5: kolekcje NetApp, AWS i community, `pandas`, `pyvmomi`, `boto3`, klient mariadb, ytt i kilka narzędzi systemowych | Uruchamiaj go bez zmian: playbooki z 6.5 znajdą to, czego używały |

[Runner](runner/) uruchamia każde zadanie w kontenerze jednego z nich, `rte-core`, chyba że ustawiono inaczej, a runner Node sam działa w jednym z nich. Każda warstwa działa jako użytkownik `node` (uid 1000) i playbooki też działają jako ten użytkownik.

Od wersji 7.6.0 każda warstwa jest publikowana dla `linux/amd64` i `linux/arm64` pod tym samym tagiem. Obraz, który budujesz na jednej z nich, jest budowany dla architektury maszyny, która go buduje: dla hostów arm64 zbuduj go na takim hoście albo przez `docker buildx build --platform linux/arm64`.

---

## Zbuduj własne RTE

Buduj na `ansibleforms-rte-core` i dodaj kolekcje i biblioteki pythona swoich playbooków, tak jak ten Dockerfile dla NetApp:

```dockerfile
FROM ghcr.io/ansibleforms/ansibleforms-rte-core:7
RUN ansible-galaxy collection install netapp.ontap -p /usr/share/ansible/collections \
 && pip install --no-cache-dir netapp-lib netapp-ontap
```

Środowisko pythona i folder kolekcji należą do `node`, więc te instalacje nie wymagają roota. Warstwa, która instaluje pakiety systemowe, przełącza się na nie na `USER root`, a na końcu z powrotem na `USER node`. Aby użyć własnego pythona i ansible, buduj na `ansibleforms-rte-base`, który nie ma żadnego z nich.

Trzymaj obraz na wydaniu kontrolera: `:7` podąża za `:7` kontrolera. Kolekcje i role można też montować zamiast wbudowywać, w `/etc/ansible/collections` i `/etc/ansible/roles`. Wtedy żadna zmiana nie wymaga przebudowy, ale to, co działa, zależy od tego wolumenu; biblioteki pythona zawsze trafiają do obrazu. Wbudowanie wszystkiego jest powtarzalne i szybko startuje, dlatego to właściwa droga dla produkcji.

Projektant też może zdefiniować taki obraz i zbudować go za Ciebie: zobacz [W Projektancie](designer.html).

---

## Kontrakt

To, co kontroler i runner AnsibleForms muszą mieć wspólne, to ich kontrakt, liczba, którą oba raportują. Runner ze starszego wydania nadal działa z nowszym kontrolerem, dopóki oba mówią tym samym kontraktem; gdy wydanie go zmienia, jego informacje o wydaniu mówią, że runnery trzeba zaktualizować. Każdy tryb ma własny:

| Tryb | Kontrakt | Przy niezgodności |
|---|---|---|
| Wychodzący, przychodzący | 3, nowość w 7.3.0 | Kontroler zamyka gniazdo runnera kodem `4409` i zapisuje w dzienniku *Runner '&lt;name&gt;' speaks contract &lt;n&gt;, this app (&lt;release&gt;) contract 3: refused*. Runner wychodzący zapisuje *the controller speaks another contract (an upgrade in progress?): dialing again in 60 seconds*. Zadanie wysłane z innym kontraktem jest odrzucane |
| Baza danych (przestarzały) | 2, od 7.0.0 | Runner odrzuca zadania kontrolera |

**Testuj połączenie** na runnerze mówi, którym kontraktem mówi, a którego potrzebuje kontroler (zobacz [Testuj połączenie](../runners/runner-page.html#test-connection)), a wiersz **Runnery** na stronie **Stan** wykonuje to samo sprawdzenie.
