# Survival RPG: dokument projektu

Nazwa robocza. Stan ustaleń: 24.12.2026.

## 1. Podstawy

- **Silnik:** Godot
- **Gatunek:** survival RPG, single player; bez multiplayera
- **Platforma i sterowanie:** komputer, klawiatura i mysz
- **Widok:** 2D top-down (zalecany widok 3/4)
- **Grafika:** pixel art
- **Kafelki:** co najmniej 32×32, na start 32×32 (do przetestowania)
- **Rozdzielczość bazowa:** 640×360, skalowana całkowitoliczbowo (do przetestowania)
- **Postać:** np. 32×48 (propozycja)
- **Fabuła:** ewentualnie później

## 2. Rozgrywka

**Pętla:** zbierasz → budujesz → przetrwasz noc → ruszasz po lepsze surowce → rozbudowujesz bazę → ulepszasz ekwipunek.

**Cel główny:** przetrwać jak najdłużej.

**Cele poboczne:** bossowie sezonowi, eksploracja dungeonów.

**Motywacja gracza:** przetrwanie, ulepszanie wszystkiego, bossowie i eksploracja.

**Śmierć:** wybór przed rozpoczęciem rozgrywki: odrodzenie albo permadeath. Po śmierci postać odradza się z pełnym zdrowiem, bez ekwipunku, przy głównym totemie bazy; przed jego postawieniem — w miejscu startu. Ekwipunek zostaje w miejscu śmierci. Każdy przedmiot leżący na ziemi znika po 30 minutach. Permadeath kończy rozgrywkę w całym świecie.

**Czas i zapis:** doba trwa 30 minut czasu rzeczywistego; długość dnia i nocy zależy od sezonu. Świat działa podczas pobytu w dungeonie, a wejście do menu lub opcji włącza pauzę. Gra zapisuje się automatycznie co 5 minut i przy wyjściu; każdy świat ma jeden zapis.

## 3. Świat

- Skończona, losowo generowana wyspa z różnymi biomami. Przejście od krańca do krańca zajmuje najwyżej godzinę, bez walki i omijania trudniejszych przeszkód; rozmiar w jednostkach do ustalenia po testach prędkości ruchu.
- Wszystkie miejsca muszą być osiągalne dla gracza
- Przeciwnicy i surowce odnawiają się po 3 dobach w grze
- Cykl dnia i nocy
- W nocy bez źródła światła nic nie widać; potwory zmieniają się w wersje nocne o innej sile ataku i liczbie punktów życia (wartości do ustalenia)
- Dynamiczna pogoda
- Zmieniające się sezony
- Zwykła zwierzyna łowna dostarcza pożywienia i materiałów do craftingu.
- Przeciwnicy mają wyróżniać się wyglądem i sposobem walki. Pierwszym przeciwnikiem w prototypie jest Pogłos.
- Zagrożenia okresowe
- Wejścia do dungeonów na mapie
- Dungeony generowane losowo dopiero przy wejściu

## 4. Przetrwanie, rozwój i sprzęt

- Głód i pragnienie mają po 100 punktów. Głód spada o 1 punkt co 2 minuty, a pragnienie o 1 punkt co minutę; używanie broni i narzędzi przyspiesza spadek obu wartości (tempo do ustalenia).
- Zdobywanie pożywienia i wody
- Ekwipunek ograniczają liczba pól i waga; ulepszanie sakw zwiększa oba limity. Przedmioty można układać w stosy, z wyjątkiem wyposażenia.
- Receptury określają, czy dany przedmiot można wytworzyć bez stołu warsztatowego.
- Gracz zajmuje teren pod budowę, stawiając główny totem bazy. W jego promieniu zmiany wykonane przez gracza są trwałe. Początkowo dostępny jest jeden totem; rozwój głównego totemu pozwala postawić jeszcze dwa mniejsze dla baz wypadowych.
- Rozbiórka zwraca maksymalnie połowę materiałów, zależnie od aktualnej wytrzymałości budowli. Tylko bossowie mogą atakować budowle i mogą to robić zawsze.
- Unik jest zawsze dostępny pod spacją; blok wymaga tarczy. Używanie broni i narzędzi nie zużywa kondycji.
- Używanie rodzaju broni daje doświadczenie we władaniu nim. Na poziomie 1 dostępny jest podstawowy atak; na poziomach 3, 6, 9, 12 i 15 gracz wybiera jedną z trzech umiejętności. Wybory można zmieniać. Kolejne poziomy wymagają coraz więcej doświadczenia. Obrażenia, szybkość i dodatkowe efekty wynikają z modyfikatorów ulepszeń.
- Zużyta broń i pancerz zachowują co najmniej 30% skuteczności.
- Budowanie bazy, craftowanie i ulepszanie przedmiotów
- **Postać nie ma poziomów.**

| Element | Rozwój | Zużycie i naprawa |
|---|---|---|
| Narzędzia | Nowe receptury i lepsze materiały, bez ulepszeń. Wyższa klasa to większa wytrzymałość i szybsza praca | Zużywają się, nie można ich naprawiać, trzeba wytworzyć nowe |
| Broń | Ulepszanie oraz doświadczenie dla rodzaju broni (za trafienia i zabijanie) | Nie znika, traci skuteczność, naprawa przy kowadle |
| Pancerz | Receptury, lepsze materiały, ulepszanie | Nie znika, traci skuteczność, naprawa przy kowadle |
| Sakwy | Ulepszanie | Nie ustalono |
| Stół warsztatowy | Ulepszanie, które pozwala wytwarzać lepsze materiały | Nie ustalono |
| Mury | Nie ustalono | Nie niszczeją same, bossowie mogą je uszkadzać, można je naprawiać |

## 5. Balans długiej rozgrywki (kierunek do dopracowania)

- Siła wszystkich potworów rośnie z każdym rokiem; inne zmiany trudności nie są ustalone. Potwory skalują się do siły gracza co 7 dni w grze, a ich minimalna siła wynosi 90% siły gracza. Siłę gracza określają wyposażenie i odblokowane umiejętności.
- Co sezon w losowym miejscu mapy pojawia się boss; każdy sezon ma kilka możliwych bossów. Niepokonany przed końcem sezonu boss zasypia do kolejnego wystąpienia swojej pory roku lub do obudzenia atakiem. W kolejnym wystąpieniu sezonu może pojawić się następny boss tego samego sezonu.
- Bossowie sezonowi dają materiały potrzebne do dalszego rozwoju; bossowie i dungeony nie są wymagani do samego przetrwania.
- Dungeony dają receptury i rzadkie składniki.
- Jedzenie się psuje.
- Licznik przeżytych dni i pokonanych bossów.

## 6. Plan prac

#### Stan prac

Etap 0 ukończony. Godot 4.7.2 otwiera pusty projekt. Następny punkt to **E1-01**. Pierwsza scena testowa powstanie w tym zadaniu.

Każdy punkt z polem wyboru ma stałe ID i własny wątek. P1 oznacza próbę całej pierwszej grywalnej wersji po przygotowaniu wymaganych mechanik. Przed rozpoczęciem pracy sprawdź [zasady współpracy](AGENTS.md) i wpis pod wybranym ID.

Pod aktywnym punktem utrzymuj krótki wpis według wzoru.

> W toku / zablokowane / gotowe · osoba · gałąź
>
> Decyzje i pliki · wyniki testów · blokada · następny krok

### Pierwsza grywalna wersja
- [ ] **P1** Ruch po mapie, zbieranie podstawowych materiałów, używanie broni i atakowanie przeciwników

#### Sterowanie i wyposażenie startowe

Gracz zaczyna z mieczem, siekierą i kilofem na pasku szybkiego wyboru oraz z założoną drewnianą tarczą. Na czas pierwszych testów zużycie sprzętu jest wyłączone. Przed włączeniem zużycia gracz musi mieć sposób na zdobycie materiałów na nowe narzędzie po zniszczeniu ostatniego egzemplarza.

| Klawisz lub przycisk | Działanie |
|---|---|
| WASD | Ruch w 8 kierunkach |
| Mysz | Obrót postaci i celowanie w stronę kursora |
| Lewy przycisk myszy | Kliknięcie wykonuje jeden atak lub uderzenie wybranym narzędziem. Przytrzymanie powtarza akcję. |
| Prawy przycisk myszy | Blok podczas przytrzymania, jeśli postać ma wyposażoną tarczę |
| Spacja | Unik w kierunku ruchu, a podczas postoju w stronę kursora |
| 1, 2, 3 lub rolka myszy | Ręczny wybór miecza (1), siekiery (2) lub kilofa (3) |
| E | Podniesienie najbliższego przedmiotu w zasięgu ręki lub zebranie rośliny |
| Tab | Otwarcie ekwipunku |
| Esc | Menu i pauza |

Podczas ataku i bloku postać porusza się z połową zwykłej prędkości. Gracz może zaatakować potwora trzymaną siekierą lub przełączyć się na skuteczniejszy miecz.

Blok i unik natychmiast przerywają zamach narzędziem i zatrzymują serię uderzeń. Aby wznowić pracę, gracz musi ponownie nacisnąć lewy przycisk myszy, nawet jeśli trzymał go podczas obrony.

#### Zbieranie surowców

Liczba uderzeń i uzysk to wartości do pierwszych testów.

| Źródło | Surowiec | Sposób zbierania | Uzysk |
|---|---|---|---|
| Drzewo | Drewno | 4 uderzenia siekierą | 3 szt. |
| Skała | Kamień | 5 uderzeń kilofem | 3 szt. |
| Kępa wysokiej trawy | Włókna roślinne | Jedno użycie E | 2 szt. |
| Krzew jagodowy | Jagody | Jedno użycie E | 3 szt. |

1. Gracz podchodzi do obiektu i wskazuje go kursorem. Obrys wyróżnia cel, a podpowiedź wskazuje wymagane narzędzie lub klawisz.
2. Przy ścinaniu i wydobyciu każde trafienie lekko porusza obiektem i aktualizuje pasek postępu. Po przerwaniu pracy obiekt zachowuje uszkodzenia.
3. Pozyskane drewno lub kamień wypada na ziemię w jednym stosie. Gracz podnosi go klawiszem E. Jeśli brakuje miejsca lub udźwigu, zabiera tyle, ile może pomieścić i unieść. Reszta znika po 30 minutach od pierwotnego upuszczenia stosu.

#### Pierwszy przeciwnik — Pogłos

Pogłos to leśny potwór, który powtarza usłyszane uderzenie w miejscu, gdzie stał gracz. Wygląda jak kilka pękniętych płatów kory zawieszonych wokół pustego środka. Wartości liczbowe służą do pierwszych testów.

1. **Nasłuch.** Pogłos wisi nieruchomo między drzewami. Reaguje na pierwsze trafienie siekierą, kilofem lub bronią w drzewo, skałę lub przeciwnika w promieniu 6 kafelków. Chodzenie, zbieranie jagód i machnięcia w powietrzu są bezpieczne.
2. **Ostrzeżenie.** Pogłos obraca się szczeliną w stronę dźwięku. W miejscu, gdzie stał gracz w chwili uderzenia, pojawia się nieruchomy krąg drgających liści. Przez 0,8 sekundy słychać coraz szybsze stukanie.
3. **Atak.** Pogłos gwałtownie przelatuje do środka kręgu o promieniu 1 kafelka i z trzaskiem zatrzaskuje płaty kory. Obrażenia otrzymuje tylko gracz, który w chwili zatrzaśnięcia znajduje się w kręgu. Gracz może wyjść z kręgu, wykonać unik lub zasłonić się tarczą, obracając się w stronę nadlatującego potwora.
4. **Kontratak gracza.** Pogłos tkwi w ziemi przez 1,5 sekundy. Między rozchylonymi płatami widać jasny rdzeń. Gracz może w tym czasie zadać kilka ciosów.
5. **Powrót do nasłuchu.** Pogłos wyrywa się z ziemi i odsuwa o kilka kafelków. Dopiero wtedy ponownie reaguje na pierwsze usłyszane uderzenie.

Gracz ma 100 punktów zdrowia, a Pogłos 60. Atak Pogłosu zadaje 25 obrażeń. Skuteczny blok ogranicza je do 5. Trafienie w odsłonięty rdzeń zadaje 15 obrażeń mieczem, 10 siekierą lub 8 kilofem. Zamknięta kora zmniejsza otrzymywane obrażenia o połowę.

#### Polana testowa i powtarzanie walki

- Ręcznie przygotowana polana ma 40 × 30 kafelków. W pobliżu miejsca startu gracz może bezpiecznie zebrać wszystkie cztery surowce.
- Na drugim końcu polany, między drzewami i skałami, czeka jeden Pogłos. Wokół miejsca walki jest przestrzeń na unik w każdym kierunku.
- Na czas testów po śmierci gracza gra natychmiast przywraca początkowy stan polany i wyposażenia. Po zwycięstwie gracz może kontynuować zbieranie lub wybrać w menu „Powtórz próbę”, aby rozpocząć od początku.

**Gotowe do oceny, gdy** gracz potrafi zebrać wszystkie cztery surowce, przerwać pracę w odpowiedzi na ostrzeżenie Pogłosu, pokonać go i dokończyć ścinanie tego samego drzewa z zachowaniem postępu.

### Etap 0: Założenia i przygotowanie
- [x] **E0-01** Pętla gry, cele i zasady śmierci
- [x] **E0-02** Instalacja stabilnego Godota 4 (4.7.2)
- [x] **E0-03** Repozytorium Git
- [x] **E0-04** Foldery `scenes`, `scripts`, `resources`, `art`, `audio`

**Gotowe, gdy:** jest opis gry i pusty projekt w repozytorium.

### Etap 1: Fundamenty
- [ ] **E1-01** Ruch w 8 kierunkach, kamera, kolizje, Y-sort
- [ ] **E1-02** Interakcja z obiektami
- [ ] **E1-03** Przedmioty jako `Resource`
- [ ] **E1-04** Menu nowej gry: seed i tryb śmierci

**Gotowe, gdy:** postać chodzi po testowej mapie i podnosi przedmioty.

### Etap 2: Świat i zapis
- [ ] **E2-01** Biomy z `FastNoiseLite` (na start las, łąka, woda)
- [ ] **E2-02** Chunki ładowane wokół gracza
- [ ] **E2-03** Drzewa, skały, krzewy
- [ ] **E2-04** Zapis seeda, gracza, ekwipunku i zmian w świecie

**Gotowe, gdy:** po wczytaniu świat wygląda tak samo i gra nie przycina.

### Etap 3: Pętla przetrwania
- [ ] **E3-01** Ekwipunek, sakwy, pasek szybkiego wyboru
- [ ] **E3-02** Zbieranie surowców i wytrzymałość narzędzi
- [ ] **E3-03** Crafting z recepturami
- [ ] **E3-04** Zdrowie, głód, pragnienie
- [ ] **E3-05** Odrodzenie i permadeath

**Gotowe, gdy:** oba tryby śmierci działają i da się przeżyć dzięki zbieraniu.

### Etap 4: Walka, dzień i noc
- [ ] **E4-01** Walka wręcz, później dystansowa
- [ ] **E4-02** Doświadczenie dla rodzajów broni
- [ ] **E4-03** 2–3 typy przeciwników z AI i omijaniem przeszkód
- [ ] **E4-04** Cykl doby, pochodnie, groźniejsze noce

**Gotowe, gdy:** noc wymaga przygotowania.

### Etap 5: Baza i ulepszenia
- [ ] **E5-01** Budowanie i rozbiórka na siatce
- [ ] **E5-02** Mury, drzwi, skrzynie, ognisko, łóżko
- [ ] **E5-03** Stół warsztatowy z poziomami
- [ ] **E5-04** Kowadło i naprawa broni oraz pancerza
- [ ] **E5-05** Ulepszanie sakw, pancerza i broni

**Gotowe, gdy:** testerzy sami chcą rozbudowywać bazę.

### Etap 6: Dungeony
- [ ] **E6-01** Wejścia na mapie
- [ ] **E6-02** Generowanie przy pierwszym wejściu (z seeda)
- [ ] **E6-03** Pokoje i korytarze, łupy, pułapki, boss

**Gotowe, gdy:** każdy dungeon da się przejść i zachowuje swój układ.

### Etap 7: Żywy świat
- [ ] **E7-01** Sezony i pogoda wpływające na rozgrywkę
- [ ] **E7-02** Zagrożenia okresowe z ostrzeżeniem
- [ ] **E7-03** Bossowie sezonowi i uszkadzanie oraz naprawa murów
- [ ] **E7-04** Nowe biomy, wrogowie, przedmioty

**Gotowe, gdy:** każda pora roku wymaga innej strategii.

### Etap 8: Szlif i wydanie
- [ ] **E8-01** Docelowa grafika, animacje, dźwięk, muzyka
- [ ] **E8-02** Samouczek i ustawienia
- [ ] **E8-03** Balans, optymalizacja, testy zapisów
- [ ] **E8-04** Strona na Steam i demo

**Gotowe, gdy:** nowa osoba gra bez podpowiedzi i nie trafia na poważne błędy.

> Do etapu 5 wystarczy prosta grafika zastępcza.

## 7. Propozycje do decyzji

- Na start trzy rodzaje broni: miecz, włócznia, łuk.
- Ostrzeżenie o zużyciu narzędzia i szybkie wytworzenie kolejnego.
- Co dzieje się po wyczerpaniu głodu lub pragnienia?
- Jak szybko używanie broni i narzędzi przyspiesza spadek głodu i pragnienia?
- Jak obliczana jest siła gracza i potworów oraz jak łączy się skalowanie co 7 dni ze wzrostem siły co rok?
- Jak zmienia się wybrane umiejętności broni?
- Jakie są zasięg i zasady przenoszenia totemów oraz czy mniejsze totemy są punktami odrodzenia?
- Jak długo trwają poszczególne sezony i jakie są proporcje dnia do nocy?
- Jakie dokładnie miejsca i sposoby dotarcia do nich zapewniają ich osiągalność?
