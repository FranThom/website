---
layout: default
title: Strona rejestrów
parent: Rejestry
nav_order: 1
translated_from: 9c00fbb1c2be8ea5d0ad622b2d27a39d0f7d792d
---

# Strona rejestrów
{: .no_toc }

Lista rejestrów, jej kolumny i okno, które dodaje nowy
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Lista

Strona w **Połączenia > Rejestry** wyświetla każdy rejestr z tymi kolumnami:

| Kolumna | Znaczenie |
|---|---|
| Włączone | Czy budowania i zadania mogą go używać, zobacz [Wyłączanie rejestru](../registries.html#turning-a-registry-off) |
| Nazwa | Jak odwołuje się do niego środowisko uruchomieniowe, przez `registry: { name: <name> }` |
| Adres | Jego host, z portem i ścieżką, jeśli je ma |
| Opis | Do czego służy |

**Kolumny** dodaje **Używane przez**, domyślnie wyłączoną: ile środowisk uruchomieniowych go wskazuje (zobacz [Używane przez](registry-page.html#used-by)).
Żadna kolumna nie pokazuje użytkownika ani hasła: login należy do jego poświadczenia, w **Połączenia > Poświadczenia**.

---

## Dodawanie rejestru

**Dodaj rejestr** otwiera okno w trzech krokach, tak jak okno runnera.

| Krok | Pola |
|---|---|
| Rejestr | **Nazwa** i **Opis**. Nazwa jest wymagana i unikalna |
| Połączenie | **Adres**, wymagany: `registry.example.com`, `ghcr.io/myorg`. **Kontrola TLS**, włączona: wyłącz ją dla certyfikatu samopodpisanego |
| Poświadczenia | **Poświadczenie**, opcjonalne: poświadczenie typu **Rejestr kontenerów**. Tylko takie są proponowane; brak dla rejestru publicznego |

W kroku **Poświadczenia** **Dodaj poświadczenie** otwiera okno nowego poświadczenia typu **Rejestr kontenerów** (zobacz
[Strona poświadczeń](../credentials/list.html)) i wybiera je po zapisaniu, więc rejestr i jego login można dodać za jednym razem.
To poświadczenie prosi o użytkownika i jego **Hasło lub token**, bez adresu.

---

## Menu wiersza

Wiersz otwiera własną stronę rejestru, a jego menu oferuje:

| Akcja | Co robi |
|---|---|
| Edytuj | Otwiera jego stronę |
| Testuj połączenie | Loguje się do API v2 rejestru loginem jego poświadczenia i mówi, czy się udało |
| Włącz lub Wyłącz | Włącza go lub wyłącza od razu, zależnie od stanu |
| Usuń | Usuwa rejestr po potwierdzeniu. Odrzucane, dopóki wskazuje go środowisko uruchomieniowe; jego poświadczenie zostaje |
