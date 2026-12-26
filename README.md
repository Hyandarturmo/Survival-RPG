# Survival RPG

Jednoosobowa gra survival RPG na PC z widokiem z góry i grafiką pixel art. Gracz zbiera surowce, buduje bazę i przygotowuje się do przetrwania kolejnych nocy na wyspie.

Projekt jest na etapie przygotowań. Pierwszy prototyp obejmie ruch, zbieranie czterech surowców i walkę z Pogłosem na leśnej polanie. Potwór nasłuchuje uderzeń narzędzi i atakuje miejsce, w którym usłyszał gracza.

Szczegóły rozgrywki, sterowanie i plan prac zawiera [dokument projektu](survival-rpg-dokument-projektu.md).

## Praca zespołowa

Każdy punkt planu rozpoczynamy w osobnym wątku. Przeczytaj [wspólne zasady](AGENTS.md) i sprawdź stan prac w sekcji 6 dokumentu projektu. W nowym wątku możesz użyć polecenia „Przeczytaj AGENTS.md i rozpocznij E1-01”, podając ID swojego zadania.

## Otwarcie projektu

1. Sklonuj repozytorium lub rozpakuj pobrane archiwum.
2. W menedżerze projektów Godota 4.7.2 wybierz „Importuj” i wskaż plik `project.godot` z głównego katalogu.
3. Otwórz projekt w edytorze. Pierwsza scena gry powstanie w ramach prototypu.

## Struktura projektu

| Katalog | Zawartość |
|---|---|
| `scenes/` | Sceny świata, postaci i interfejsu |
| `scripts/` | Skrypty gry |
| `resources/` | Dane przedmiotów, receptur i przeciwników |
| `art/` | Grafika i animacje |
| `audio/` | Pliki dźwiękowe |
