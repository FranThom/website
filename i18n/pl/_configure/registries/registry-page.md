---
layout: default
title: "Strona rejestru"
parent: Rejestry
nav_order: 2
translated_from: 5f0fddbb6e89419e624a7e39d98c4767d15231af
---

# Strona rejestru
{: .no_toc }

Karty rejestru, wskazujące go środowiska i jego test
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Karty

Strona rejestru pokazuje kroki jego okna jako karty, a do tego środowiska uruchomieniowe, które go wskazują:

| Karta | Co zawiera |
|---|---|
| Szczegóły | **Nazwę**, tę, którą podaje `registry` środowiska uruchomieniowego, **Opis**, **Adres** i **Kontrolę TLS**, a potem **Włączone** |
| Poświadczenia | **Poświadczenie**, którym się loguje, czyli poświadczenie z Połączenia > Poświadczenia typu **Rejestr kontenerów**, albo brak dla rejestru publicznego |
| Używane przez | Środowiska uruchomieniowe do niego wypychane, z liczbą na karcie, zobacz [Używane przez](#used-by) |

Każda karta ma własny adres, np. `/settings/registries/<id>/used-by`, więc link lub zakładka ją otwiera. Wyszukiwanie w wierszu tytułu
zawęża wszystkie karty naraz. Rejestr przechowywany w [repozytorium git](../repositories/config-as-code.html) pokazuje to repozytorium
na górze karty **Szczegóły**.

**Włączone** i **Kontrola TLS** są polami jak pozostałe: oznaczają stronę jako zmienioną i są zapisywane przez **Zapisz**. Na karcie
**Poświadczenia** **Dodaj poświadczenie** tworzy nowe poświadczenie typu **Rejestr kontenerów** i je wybiera. Hasło lub token po zapisaniu
nigdy nie jest już pokazywane: zmień je na poświadczeniu.

---

## Używane przez

Karta **Używane przez** wymienia środowiska uruchomieniowe Projektanta, których `registry` wskazuje ten rejestr.

Wiersz otwiera to środowisko uruchomieniowe w Projektancie. Gdy nie ma żadnego, karta mówi
**Żadne środowisko uruchomieniowe nie jest wypychane do tego rejestru**. Dopóki wymienia choć jedno, rejestru nie można usunąć.

---

## Testuj połączenie i Usuń

Przyciski w prawym górnym rogu działają na rejestrze w zapisanej postaci.

**Testuj połączenie** wysyła żądanie do API v2 rejestru, `https://<host>/v2/`, z użytkownikiem i hasłem lub tokenem jego poświadczenia.
Od rejestru, który prosi o token, najpierw pobierany jest token tym loginem. Bez poświadczenia wystarczy, że rejestr
odpowiada na swoim API. Komunikat mówi **&lt;name&gt;: połączenie działa poprawnie** albo podaje, dlaczego się nie udało: `the registry refused the login`
lub `the registry needs a login: choose its credential`. Gdy **Kontrola TLS** jest wyłączona, certyfikat nie jest sprawdzany.

**Usuń** najpierw pyta, potem usuwa rejestr i wraca do listy. Jest odrzucane, dopóki wskazuje go środowisko uruchomieniowe, i wymienia
każde z nich. Jego poświadczenie zostaje w **Połączenia > Poświadczenia**. Obok nich **Zapisz** zapisuje karty Szczegóły i Poświadczenia.
