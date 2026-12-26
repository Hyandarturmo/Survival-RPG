# Survival RPG

Wspólne zasady dla wszystkich współpracowników i asystentów AI. Rozmawiaj z użytkownikiem po polsku. Plan i ustalenia zapisuj po polsku. Nazwy w kodzie i komentarze pisz po angielsku.

## Jeden punkt planu na wątek

- Każdy punkt zaczynaj w nowym wątku. Źródłem ustaleń jest [plan projektu](survival-rpg-dokument-projektu.md) w repozytorium. Nie szukaj kontekstu w starych rozmowach ani w pamięci konta.
- Zacznij od sekcji „Stan prac”, wskazanego ID, kryterium etapu i powiązanych zasad. Sprawdź bieżącą gałąź, stan Git i właściwe pliki. Jeśli użytkownik wskazał punkt, pracuj nad nim. W razie braku ID sprawdź wpis „Następny punkt”.
- Ogranicz zużycie tokenów nawet kosztem czasu. Wyszukuj konkretne fragmenty, ograniczaj logi do istotnych wyników i zapisuj ustalenia zwięźle. Nie powtarzaj pełnego planu w odpowiedziach. Zachowaj pełną weryfikację jakości i bezpieczeństwa.
- W jednym wątku realizuj jeden punkt. Po zakończeniu zapisz następny krok w planie i zakończ wątek. Przy wznowieniu przerwanego zadania korzystaj z jego wpisu w planie.

## Przekazanie pracy między trzema osobami

- Każda osoba pracuje na własnym klonie i osobnej gałęzi, np. `e1-01/ruch`. Przed rozpoczęciem pobierz aktualny stan wspólnej gałęzi, jeśli skonfigurowano zdalne repozytorium. Chroń lokalne zmiany współpracowników.
- Przed równoległą pracą uzgodnijcie w planie przydział różnych punktów, zależności i wspólne pliki. Zapiszcie przydział we wspólnej gałęzi, żeby był widoczny na wszystkich urządzeniach. Przy konflikcie zakresów najpierw uzgodnijcie właściciela zmiany.
- Aktualizuj plan przy rozpoczęciu, po każdej istotnej decyzji, po testach oraz przed przerwą lub zakończeniem. Przy swoim ID zapisz status, pseudonim osoby, gałąź, decyzje, zmienione ścieżki, wynik sprawdzeń, blokady i najbliższy krok. Pomijaj puste pola. Uzgodnione reguły gry aktualizuj też w odpowiedniej sekcji dokumentu. Oznaczaj propozycje jako propozycje.
- Zamiast dopisywać historię rozmowy, aktualizuj krótki wpis przy zadaniu. Oznacz punkt jako wykonany dopiero po sprawdzeniu kryteriów danego punktu. Przy scalaniu zachowaj wpisy pozostałych osób i uzgodnij następny wolny punkt.
- Zmiany i aktualizację planu oddawaj razem do przeglądu. Przed przekazaniem pracy na inne urządzenie udostępnij gałąź zgodnie z uprawnieniami. Jeśli praca jest tylko lokalna, powiedz o tym użytkownikowi. W repozytorium stosuj ścieżki względne. Dane kont, klucze i ustawienia lokalne trzymaj poza repozytorium.

## Jakość kodu

- Pisz kod produkcyjny. Stosuj czytelne nazwy, małe funkcje o jednej odpowiedzialności, jawne typy tam, gdzie są dostępne, i spójne interfejsy. Oddzielaj logikę gry od prezentacji i zapisu. Wykorzystuj istniejące rozwiązania, unikaj powielania i zbędnych zależności.
- Projektuj z myślą o bezpieczeństwie. Sprawdzaj dane wejściowe, zakresy, ścieżki i format zapisów. Obsługuj błędy odczytu i zapisu tak, aby awaria zachowała ostatni poprawny stan. Nie wykonuj kodu pochodzącego z niezaufanych danych.
- Dbaj o płynność i zużycie pamięci. Ograniczaj wyszukiwanie węzłów, alokacje i operacje dyskowe w każdej klatce. Przy optymalizacji porównaj pomiary przed zmianą i po niej w tym samym scenariuszu.
- Korzystaj z wersji Godota z README i lokalnej ścieżki do edytora. Zachowuj pliki UID Godota. Sprawdź zmieniony scenariusz, istotne przypadki brzegowe i regresje. Przed zakończeniem przejrzyj różnice Git, uruchom `git diff --check` i zapisz w planie wyniki oraz zakres niewykonanych sprawdzeń.
