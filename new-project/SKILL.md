---
name: new-project
description: Tworzy nowy projekt w systemie Projekt Zycie - katalog projects/<slug>/status.md z szablonu, wpis w projects/README.md i odswiezenie index.html. Uzyj, gdy uzytkownik chce zalozyc nowy projekt, dodac nowy temat do projects/ albo "zrobic z tego projekt".
---

# Nowy projekt

Tworzy projekt zgodnie z `templates/project-template.md` i konwencjami z `projects/README.md`.

## Krok 1: zbierz informacje

Potrzebny jest tylko tytul projektu. Jesli wiadomo z rozmowy, dopytaj/wypelnij rowniez:
- po co (cel projektu)
- wynik (kiedy projekt jest skonczony)
- stan (domyslnie: in-progress)
- priorytet (domyslnie: sredni)
- deadline (domyslnie: brak)

Nie zadawaj pytan o pola, ktorych nie da sie ustalic z kontekstu - lepiej zostawic placeholder do uzupelnienia przez uzytkownika.

## Krok 2: uruchom skrypt

```bash
python3 scripts/new_project.py "Nazwa projektu" \
  --po-co "..." \
  --wynik "..." \
  --stan in-progress \
  --priorytet sredni \
  --deadline brak
```

Skrypt:
- tworzy `projects/<slug>/status.md` na bazie `templates/project-template.md`
- dodaje wpis do `projects/README.md` w sekcji "Aktywne projekty"
- uruchamia `scripts/generate_dashboard.py` (odswieza `index.html`)

## Krok 3: dopracuj kartę projektu

Jesli uzytkownik podal "Nastepne kroki" albo "Backlog", dopisz je recznie do `projects/<slug>/status.md` - skrypt tworzy te sekcje puste.
