---
layout: default
title: Jak przebiega zadanie
nav_order: 1
permalink: /run/
translated_from: 003c147557e6e91d15e4598052ecfc9a0fdffc20
---

# Jak przebiega zadanie
{: .no_toc }

Od formularza do kontenera z obrazu środowiska uruchomieniowego
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla administratorów: gdzie działają zadania AnsibleForms i trzy części tej sekcji, które je tam prowadzą.

---

## Od formularza do kontenera

Uruchomiony formularz staje się zadaniem, a zadanie przechodzi trzy kroki od kontrolera do playbooka, który uruchamia:

1. **Kontroler** : sprawdza formularz, zapisuje zadanie i przekazuje je runnerowi, temu, którego wskazuje formularz, lub domyślnemu dla jego typu
2. **Runner** : własny runner AnsibleForms dla playbooków i workflowów albo AWX, AAP, Ascender, Jenkins, Rundeck lub Semaphore
3. **Kontener** : runner AnsibleForms uruchamia dla zadania kontener z obrazu środowiska uruchomieniowego, usuwany po jego zakończeniu

Kontroler sam nie uruchamia żadnego playbooka. Przestarzały runner Node uruchamia zamiast tego każdy playbook we własnym kontenerze, którego obraz jest wtedy środowiskiem uruchomieniowym, a runner innego produktu uruchamia swoje szablony i zadania tak, jak robi to ten produkt.

---

## Na runnerze AnsibleForms

Zadanie z playbookiem na runnerze AnsibleForms, czyli Runnerze w Go, przechodzi te kroki, ponumerowane jak na diagramie:

<div class="af-diagram" markdown="0">
<svg viewBox="0 0 760 510" role="img" aria-labelledby="afg-title afg-desc" xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:100%;height:auto;color:var(--body-text-color);font-family:inherit">
<title id="afg-title">Jak przebiega zadanie na runnerze AnsibleForms</title>
<desc id="afg-desc">Przeglądarka, kontroler, runner AnsibleForms, kontener zadania, rejestr i zarządzane hosty, z krokami od 1 do 8 z listy pod diagramem.</desc>
<style>
.afg-box{fill:var(--af-accent-soft);stroke:currentColor;stroke-opacity:.45;stroke-width:1.2}
.afg-main{fill:none;stroke:var(--link-color);stroke-width:1.8}
.afg-solid{fill:var(--body-background-color)}
.afg-back{stroke-opacity:.45}
.afg-zone{fill:none;stroke:currentColor;stroke-opacity:.5;stroke-width:1.3;stroke-dasharray:7 5}
.afg-inner{fill:var(--body-background-color);stroke:currentColor;stroke-opacity:.35;stroke-width:1}
.afg-proc{fill:var(--af-accent-soft);stroke:var(--link-color);stroke-opacity:.6;stroke-width:1}
.afg-opt{stroke-dasharray:5 4}
.afg-t{fill:currentColor;font-size:13px;font-weight:600}
.afg-p{fill:currentColor;font-size:12px;font-weight:600}
.afg-s{fill:var(--af-muted);font-size:11px}
.afg-h{fill:var(--link-color);font-size:14px;font-weight:700}
.afg-line{stroke:currentColor;stroke-opacity:.6;stroke-width:1.3;fill:none}
.afg-ws{stroke:var(--link-color);stroke-width:2;fill:none}
.afg-n{fill:var(--link-color)}
.afg-nt{fill:var(--body-background-color);font-size:11px;font-weight:700}
</style>
<defs>
<marker id="afg-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="currentColor" fill-opacity=".7"/></marker>
</defs>
<rect class="afg-zone" x="165" y="20" width="420" height="390" rx="14"/>
<text class="afg-h" x="181" y="44">Host kontenerów lub klaster Kubernetes</text>
<text class="afg-s" x="181" y="61">zarządzany przez Ciebie; wychodzący runner może być w innej sieci</text>
<rect class="afg-box" x="12" y="106" width="118" height="64" rx="10"/>
<text class="afg-t" x="71" y="133" text-anchor="middle">Przeglądarka</text>
<text class="afg-s" x="71" y="151" text-anchor="middle">formularze, zadanie</text>
<rect class="afg-main" x="190" y="90" width="140" height="262" rx="12"/>
<text class="afg-h" x="260" y="114" text-anchor="middle">Kontroler</text>
<text class="afg-s" x="260" y="131" text-anchor="middle">WWW, API, worker</text>
<rect class="afg-inner" x="202" y="138" width="116" height="40" rx="8"/>
<text class="afg-t" x="260" y="155" text-anchor="middle">Runnery</text>
<text class="afg-s" x="260" y="170" text-anchor="middle">pieczętują sekrety</text>
<rect class="afg-inner" x="202" y="186" width="116" height="44" rx="8"/>
<text class="afg-t" x="260" y="205" text-anchor="middle">Hub runnerów</text>
<text class="afg-s" x="260" y="221" text-anchor="middle">zapisuje, potwierdza</text>
<rect class="afg-main afg-solid" x="390" y="90" width="180" height="130" rx="12"/>
<text class="afg-h" x="480" y="114" text-anchor="middle">Runner AnsibleForms</text>
<text class="afg-s" x="480" y="131" text-anchor="middle">jeden plik binarny Go, uid 1000</text>
<text class="afg-s" x="480" y="146" text-anchor="middle">Docker, Podman lub Kubernetes</text>
<rect class="afg-inner" x="402" y="164" width="156" height="42" rx="8"/>
<text class="afg-t" x="480" y="182" text-anchor="middle">Spool</text>
<text class="afg-s" x="480" y="197" text-anchor="middle">do potwierdzenia</text>
<text class="afg-p" x="360" y="252" text-anchor="middle">jeden</text>
<text class="afg-p" x="360" y="267" text-anchor="middle">Web-</text>
<text class="afg-p" x="360" y="282" text-anchor="middle">Socket</text>
<rect class="afg-main afg-solid afg-back" x="406" y="248" width="164" height="144" rx="12"/>
<rect class="afg-main afg-solid afg-back" x="398" y="256" width="164" height="144" rx="12"/>
<rect class="afg-main afg-solid" x="390" y="264" width="164" height="136" rx="12"/>
<text class="afg-h" x="472" y="287" text-anchor="middle">Kontener zadania</text>
<text class="afg-s" x="472" y="303" text-anchor="middle">lub pod, jeden na zadanie</text>
<rect class="afg-proc" x="402" y="313" width="140" height="28" rx="6"/>
<text class="afg-p" x="472" y="331" text-anchor="middle">ansible-playbook</text>
<text class="afg-s" x="472" y="358" text-anchor="middle">Python, ansible-core,</text>
<text class="afg-s" x="472" y="372" text-anchor="middle">kolekcje</text>
<text class="afg-s" x="472" y="389" text-anchor="middle">usuwany na końcu</text>
<rect class="afg-box" x="600" y="236" width="152" height="60" rx="10"/>
<text class="afg-t" x="676" y="261" text-anchor="middle">Rejestr</text>
<text class="afg-s" x="676" y="279" text-anchor="middle">środowiska</text>
<rect class="afg-box" x="600" y="326" width="152" height="60" rx="10"/>
<text class="afg-t" x="676" y="351" text-anchor="middle">Zarządzane hosty</text>
<text class="afg-s" x="676" y="369" text-anchor="middle">ssh, WinRM, API</text>
<rect class="afg-box" x="190" y="440" width="140" height="60" rx="10"/>
<text class="afg-t" x="260" y="465" text-anchor="middle">MySQL / MariaDB</text>
<text class="afg-s" x="260" y="483" text-anchor="middle">tylko dla kontrolera</text>
<line class="afg-line" x1="130" y1="124" x2="188" y2="124" marker-end="url(#afg-arrow)"/>
<line class="afg-line" x1="188" y1="152" x2="132" y2="152" marker-end="url(#afg-arrow)"/>
<line class="afg-ws" x1="330" y1="158" x2="388" y2="158" marker-end="url(#afg-arrow)"/>
<line class="afg-ws" x1="388" y1="208" x2="332" y2="208" marker-end="url(#afg-arrow)"/>
<line class="afg-line" x1="440" y1="220" x2="440" y2="262" marker-end="url(#afg-arrow)"/>
<line class="afg-line" x1="520" y1="262" x2="520" y2="222" marker-end="url(#afg-arrow)"/>
<line class="afg-line" x1="598" y1="282" x2="572" y2="282" marker-end="url(#afg-arrow)"/>
<line class="afg-line" x1="572" y1="356" x2="598" y2="356" marker-end="url(#afg-arrow)"/>
<line class="afg-line" x1="225" y1="352" x2="225" y2="438" marker-end="url(#afg-arrow)"/>
<line class="afg-line" x1="295" y1="352" x2="295" y2="438" marker-end="url(#afg-arrow)"/>
<circle class="afg-n" cx="148" cy="124" r="9"/><text class="afg-nt" x="148" y="128" text-anchor="middle">1</text>
<circle class="afg-n" cx="225" cy="405" r="9"/><text class="afg-nt" x="225" y="409" text-anchor="middle">2</text>
<circle class="afg-n" cx="359" cy="158" r="9"/><text class="afg-nt" x="359" y="162" text-anchor="middle">3</text>
<circle class="afg-n" cx="586" cy="268" r="9"/><text class="afg-nt" x="586" y="272" text-anchor="middle">4</text>
<circle class="afg-n" cx="440" cy="241" r="9"/><text class="afg-nt" x="440" y="245" text-anchor="middle">5</text>
<circle class="afg-n" cx="586" cy="342" r="9"/><text class="afg-nt" x="586" y="346" text-anchor="middle">6</text>
<circle class="afg-n" cx="520" cy="241" r="9"/><text class="afg-nt" x="520" y="245" text-anchor="middle">7</text>
<circle class="afg-n" cx="359" cy="208" r="9"/><text class="afg-nt" x="359" y="212" text-anchor="middle">7</text>
<circle class="afg-n" cx="295" cy="405" r="9"/><text class="afg-nt" x="295" y="409" text-anchor="middle">7</text>
<circle class="afg-n" cx="148" cy="152" r="9"/><text class="afg-nt" x="148" y="156" text-anchor="middle">8</text>
</svg>
</div>

1. **Uruchomienie** : przeglądarka uruchamia formularz, a kontroler sprawdza go wraz z wartościami i zapisuje zadanie
2. **Wybór i pieczęć** : kontroler bierze runner wskazany w formularzu, inaczej domyślny dla jego typu, i pieczętuje dla niego sekrety zadania
3. **Przekazanie** : węzeł kontrolera, który trzyma socket runnera, wysyła mu zadanie z jego plikami i zapieczętowanymi sekretami
4. **Pobranie** : obraz zadania, środowisko uruchomieniowe, jest pobierany z jego rejestru z loginem tego rejestru
5. **Start** : runner uruchamia nowy kontener z tego obrazu, w Kubernetes pod, i zapisuje zadanie na jego stdin
6. **Wykonanie** : w tym kontenerze ansible-core wykonuje playbook, który łączy się z zarządzanymi hostami przez ssh, WinRM lub ich API
7. **Wyjście** : runner czyta wiersze zadania z logów kontenera, trzyma je w swoim spoolu i wysyła przez socket; kontroler zapisuje każdy raz i go potwierdza
8. **Śledzenie** : przeglądarka śledzi zadanie przez kontroler, a kontener jest usuwany, gdy tylko zadanie się skończy

Runner nigdy nie łączy się z bazą danych, a kontroler nigdy nie rozmawia z silnikiem kontenerów: zobacz [Runner AnsibleForms](../rte/runner/).

---

## W tej sekcji

Każda grupa tej sekcji omawia jedną z tych części:

| Grupa | Czego dotyczy |
|---|---|
| [Runnery](../runners.html) | Typy runnerów, dodawanie runnera i zatwierdzanie takiego, który prosi o dołączenie, oraz ustawienia runnera |
| [Runner AnsibleForms](../rte/runner/) | Własny runner AnsibleForms: jego tryby i ustawienia, na Dockerze, Podmanie lub Kubernetesie, i kilka takich runnerów |
| [Środowiska uruchomieniowe](../runtime-environments.html) | Co zawiera obraz zadania, definiowanie go w Projektancie, builder, rejestry |
