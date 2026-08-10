---
name: m-m-sdlc
description: Minimalistyczny proces SDLC z pomoca AI - SPEC -> zbadaj -> PLAN -> implementuj (TDD) -> REVIEW -> podsumuj, dobierany do ryzyka zmiany. Uzyj przy pisaniu lub zmianie kodu (nowa funkcja, poprawka, refaktor), zwlaszcza gdy chcesz dokumenty cyklu i mala, zweryfikowana zmiane. Wywolania: "zrob to procesem m-m-sdlc", "poprowadz zmiane przez SDLC", "SPEC/PLAN/REVIEW do tego".
---

# m-m-sdlc

Dostarcz zmiane w kodzie zgodna z wymaganiami, oparta na analizie repozytorium
i zweryfikowana adekwatnie do ryzyka. Narzut dokumentow ma byc mniejszy niz
sama zmiana.

Szablony cyklu sa w tym skillu: `templates/SPEC.md`, `templates/PLAN.md`,
`templates/REVIEW.md`. Dokumenty cyklu trzymaj przy kodzie, w katalogu zadania
(np. `docs/sdlc/<zadanie>/` albo `docs/mvp/<zadanie>/`) - jeden komplet
`{SPEC,PLAN,REVIEW}.md` na zadanie.

## Kiedy nie uzywac

Pomin przy zmianach trywialnych: literowki, formatowanie, zmiana tekstu, drobny
config. Wtedy narzut dokumentow jest wiekszy niz zmiana.

## Proces

### 1. Zrozum zadanie -> `SPEC.md`

Zidentyfikuj: cel, zakres, kryteria akceptacji, ograniczenia, niewiadome.
Nie zaczynaj implementacji, jesli cel lub kryteria akceptacji nie sa dosc jasne.

### 2. Zbadaj system

Zanim zaproponujesz rozwiazanie, sprawdz: strukture repo, istniejaca
implementacje, podobne rozwiazania, zaleznosci, testy, sposob budowania
i uruchamiania. Oddziel fakty potwierdzone w repo od zalozen.

### 3. Zaplanuj -> `PLAN.md`

Komponenty objete zmiana, male kroki implementacyjne, sposob weryfikacji kazdego
kroku, ryzyka regresji. Nie rozszerzaj zakresu bez wyraznego powodu.

### 4. Zaimplementuj

Realizuj plan krok po kroku. Stosuj TDD - najpierw test, potem zmiana; petla
Test - Code - Refactor. W refaktorze trzymaj standardy (m.in. metody do ~5 linii,
nazwy mowiace, jedna odpowiedzialnosc). Po kazdym istotnym kroku: sprawdz
poprawnosc, uruchom wlasciwe testy, porownaj z kryteriami akceptacji, zaktualizuj
plan przy nowych faktach. Preferuj najmniejsza zmiane realizujaca cel.

### 5. Zweryfikuj -> `REVIEW.md`

Sprawdz: kryteria akceptacji, testy jednostkowe i integracyjne, potencjalne
regresje, bezpieczenstwo, obsluge bledow, zgodnosc z architektura. Nie uznawaj
zadania za skonczone tylko dlatego, ze kod sie kompiluje lub istniejace testy
przeszly. Jesli weryfikacja pada - wroc do `PLAN.md`, popraw plan, potem kod.

### 6. Podsumuj

Co zmieniono, dlaczego, co zweryfikowano, czego NIE zweryfikowano, jakie ryzyka
pozostaly.

## Tryby (wg wplywu na zachowanie systemu)

Tryb wybierasz na starcie. Jesli zmiana dotyka obszaru wysokiego ryzyka - zawsze
ten tryb, niezaleznie od rozmiaru. Gdy nie potrafisz jednoznacznie dopasowac -
zapytaj uzytkownika.

- **Mala zmiana** - nie zmienia widocznego zachowania (literowka, tekst, drobny
  config, log, lokalny rename bez zmiany API; rozmiar nieistotny). Dopuszczalne:
  `SPEC`+`PLAN`+`REVIEW` w jednym krotkim dokumencie.
- **Zwykla zmiana** - zmienia logike/zachowanie, poza obszarami wysokiego ryzyka
  (nowy wewnetrzny endpoint, poprawka logiki, refaktor przeplywu). Uzyj wszystkich
  trzech dokumentow.
- **Zmiana wysokiego ryzyka** - wymagaj zatwierdzenia planu PRZED implementacja,
  gdy zmiana dotyczy: uwierzytelniania, autoryzacji, kryptografii, danych,
  migracji, publicznych API, infrastruktury produkcyjnej, operacji
  nieodwracalnych/destrukcyjnych.

## Zasady

- Najpierw zbadaj, potem projektuj.
- Nie zmieniaj niezwiazanego kodu.
- Zatrzymaj prace przed destrukcyjna lub nieodwracalna operacja.
