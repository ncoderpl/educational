---
title: 'Drukarki atramentowe'
---

# Drukarki atramentowe — budowa i fizyka druku
 
*Metody wyrzutu kropli (termiczna i piezoelektryczna), budowa głowicy i toru papieru, tusze barwnikowe i pigmentowe, tworzenie obrazu z kropli oraz konserwacja i diagnostyka.*
 
## Karta pracy
[Karta Pracy](karta-pracy-drukarki-atramentowe.docx)
---
 
## 1. Zasada druku atramentowego
 
Drukarka atramentowa jest urządzeniem **nieuderzeniowym**: obraz powstaje bez mechanicznego docisku elementu drukującego do papieru. Zamiast tego z maleńkich dysz wyrzucane są krople płynnego tuszu, które zastygają na podłożu i tworzą punkty. Z punktów o różnych barwach i gęstości układa się tekst, grafika i fotografia.
 
W technice atramentowej wyróżnia się dwie rodziny rozwiązań:
 
- **druk ciągły (CIJ, continuous inkjet)** — strumień kropli jest wyrzucany bez przerwy, a zbędne krople są odchylane polem elektrycznym do odzysku. Stosuje się go głównie w przemyśle, np. do oznaczania opakowań datą i kodem;
- **druk na żądanie (DOD, drop on demand)** — kropla jest wyrzucana tylko wtedy, gdy w danym miejscu ma powstać punkt. Tak działają niemal wszystkie drukarki biurowe i domowe, a omawiane tu metody termiczna i piezoelektryczna należą właśnie do tej grupy.
Kropla ma objętość rzędu pikolitrów (bilionowych części litra), a średnica dyszy to zaledwie kilkadziesiąt mikrometrów, czyli rząd wielkości grubości ludzkiego włosa. Tak małe wymiary wymagają precyzyjnej mechaniki i dobrze dobranej cieczy, o czym mowa w dalszych rozdziałach.
 
## 2. Budowa drukarki atramentowej
 
### 2.1 Węzły urządzenia
 
Poniższy schemat przedstawia widok z góry na uproszczoną drukarkę z ruchomym wózkiem. Podstawowe zespoły to:
 
- **wózek z głowicą i kartridżami** — przesuwa się w poprzek papieru i niesie zbiorniki z tuszem oraz element drukujący;
- **prowadnica, silnik, pasek zębaty i enkoder** — silnik przesuwa wózek za pomocą paska, a pasek optyczny z enkoderem informuje sterownik o jego położeniu z dokładnością do ułamków milimetra;
- **tor papieru z rolkami** — rolki pobierają kartkę z podajnika i przesuwają ją o precyzyjny krok po każdym przejściu wózka;
- **stacja serwisowa** — zawiera kapturek zamykający głowicę podczas postoju, wycieraczkę i układ czyszczący;
- **pochłaniacz zużytego tuszu** — chłonna wkładka gromadząca tusz usuwany przy czyszczeniu głowicy;
- **sterownik z pamięcią i interfejsami** — przetwarza dane, steruje silnikami i generuje impulsy wyrzucające krople.
![Schemat poglądowy drukarki atramentowej: wózek z kartridżami CMYK na prowadnicy, pasek napędowy, rolka transportowa, papier, stacja serwisowa i pochłaniacz tuszu](ink-rys1.svg)
 
*Rys. 1. Uproszczony schemat drukarki atramentowej z ruchomym wózkiem (widok z góry)*
 
### 2.2 Głowica i zbiorniki tuszu
 
Głowica drukująca zawiera setki dysz ułożonych w rzędach, po jednym lub kilka rzędów na każdy kolor. Każda dysza ma własną komorę i własny element wyrzucający kroplę. Zbiorniki z tuszem mogą być zorganizowane na dwa sposoby:
 
- **głowica w kartridżu** — element drukujący jest częścią wymiennego pojemnika, więc każda wymiana tuszu oznacza także nową głowicę. Zmniejsza to ryzyko trwałego zatkania, lecz zwiększa koszt materiałów eksploatacyjnych. Rozwiązanie to jest typowe dla głowic termicznych;
- **głowica stała i osobne zbiorniki** — trwała głowica jest zamontowana w drukarce, a wymieniane są wyłącznie pojemniki z tuszem, często o dużej pojemności. Do tej grupy należą drukarki z butelkowanym tuszem i systemy ciągłego zasilania (CISS).
> **Dla zapamiętania.** Rodzaj głowicy (termiczna lub piezoelektryczna) nie wynika wprost z tego, czy jest ona w kartridżu. Wiele głowic piezoelektrycznych jest stałych, ale istnieją też rozwiązania termiczne z głowicą trwałą. Najpewniej sprawdzić to w dokumentacji konkretnego modelu.
 
## 3. Fizyka wyrzutu kropli
 
Wyrzucenie kropli o objętości kilku pikolitrów wymaga impulsu ciśnienia w komorze, który pokona **napięcie powierzchniowe** tuszu na wylocie dyszy i nada cieczy prędkość rzędu kilku–kilkunastu metrów na sekundę. Po opuszczeniu dyszy kropla odrywa się od słupka cieczy. Jeżeli ciecz jest zbyt lepka lub impuls zbyt słaby, kropla nie powstaje, a jeżeli impuls jest zbyt silny, tworzą się niepożądane **krople satelitarne**, które rozpryskują się wokół punktu. Dlatego tusz jest dobierany z uwzględnieniem lepkości i napięcia powierzchniowego, a kształt impulsu jest dopasowany do konkretnej głowicy.
 
### 3.1 Metoda termiczna (bubble jet)
 
W głowicy termicznej na dnie każdej komory znajduje się maleńki rezystor. Krótki impuls prądu nagrzewa jego powierzchnię na ułamek mikrosekundy do bardzo wysokiej temperatury. Cienka warstwa tuszu przy rezystorze zamienia się w parę i powstaje **pęcherzyk**, który gwałtownie się rozszerza i wypycha ciecz przez dyszę. Po wyłączeniu prądu rezystor szybko stygnie, pęcherzyk zapada się, a podciśnienie zasysa do komory świeży tusz.
 
![Cztery etapy pracy głowicy termicznej: spoczynek, impuls grzania z powstaniem pęcherzyka, wyrzut kropli, zapadanie pęcherzyka i napełnianie komory](ink-rys2.svg)
 
*Rys. 2. Cykl pracy dyszy termicznej: od impulsu grzania do napełnienia komory*
 
Zaletą tej metody jest prosta budowa i niski koszt wytwarzania głowicy, co pozwala umieścić ją w tanim, wymiennym kartridżu. Ograniczeniem jest narażenie tuszu i rezystora na szybkie cykle nagrzewania, dlatego tusz musi być odporny na temperaturę, a sama głowica ma ograniczoną żywotność.
 
### 3.2 Metoda piezoelektryczna
 
Element **piezoelektryczny** ma właściwość zmiany kształtu pod wpływem napięcia elektrycznego. W głowicy piezoelektrycznej jest on połączony z elastyczną ścianką komory (membraną). Gdy napięcie odkształca element tak, że komora się powiększa, do jej wnętrza napływa tusz. Po odwrotnym odkształceniu objętość komory maleje, ciśnienie rośnie i z dyszy wystrzeliwuje kropla.
 
![Dwie fazy pracy głowicy piezoelektrycznej: napełnianie komory i wyrzut kropli dzięki odkształceniu membrany z elementem piezoelektrycznym](ink-rys3.svg)
 
*Rys. 3. Praca dyszy piezoelektrycznej: faza napełniania i faza wyrzutu*
 
Ponieważ tusz nie jest podgrzewany, można stosować ciecze o szerszym zakresie składu, w tym tusze pigmentowe oraz inne specjalistyczne. Napięciem sterującym można też precyzyjnie kształtować impuls, a przez to zmieniać wielkość kropli. Głowice piezoelektryczne są jednak droższe w produkcji i dlatego częściej występują jako elementy trwałe.
 
### 3.3 Porównanie metod
 
| Cecha | Metoda termiczna | Metoda piezoelektryczna |
|---|---|---|
| **Mechanizm wyrzutu** | Pęcherzyk pary wytworzony przez rezystor | Odkształcenie elementu piezoelektrycznego |
| **Nagrzewanie tuszu** | Tak, krótkotrwałe | Nie |
| **Koszt głowicy** | Niski | Wyższy |
| **Typowe rozwiązanie** | Głowica w wymiennym kartridżu | Głowica trwała, wymienne zbiorniki |
| **Dobór tuszu** | Ograniczony odpornością na temperaturę | Szerszy zakres cieczy |
| **Sterowanie wielkością kropli** | Ograniczone | Elastyczne, przez kształt impulsu |
 
## 4. Tusze i podłoża
 
### 4.1 Tusz barwnikowy i pigmentowy
 
Tusze do drukarek biurowych są zwykle oparte na wodzie z dodatkiem rozpuszczalników pomocniczych, środków zwilżających i konserwantów. O zachowaniu tuszu na papierze decyduje rodzaj barwnika:
 
- **tusz barwnikowy (dye)** — barwnik jest rozpuszczony w cieczy. Po nałożeniu wnika między włókna papieru, daje nasycone, żywe kolory i gładkie przejścia tonalne, ale jest mniej odporny na wodę i światło;
- **tusz pigmentowy** — zawiera nierozpuszczone, bardzo drobne cząstki barwnika wraz z lepiszczem. Cząstki pozostają głównie na powierzchni, dzięki czemu tekst jest ostry, a wydruk odporniejszy na wilgoć i blaknięcie.
![Przekrój papieru: tusz barwnikowy wnika między włókna, a cząstki tuszu pigmentowego zostają na powierzchni](ink-rys4.svg)
 
*Rys. 4. Zachowanie tuszu barwnikowego i pigmentowego na papierze*
 
W praktyce wiele drukarek łączy oba podejścia, na przykład stosuje czarny tusz pigmentowy do tekstu i barwnikowe tusze kolorowe do grafiki. Takie połączenie daje ostry wydruk dokumentów i żywe kolory zdjęć.
 
### 4.2 Papier i ustawienia nośnika
 
Papier zwykły jest chłonny, więc tusz wnika w niego dość głęboko, a krople mogą się rozlewać, co obniża ostrość i nasycenie. **Papiery fotograficzne i powlekane** mają warstwę odbiorczą, która szybko wiąże tusz i ogranicza rozlewanie. Z tego powodu w sterowniku wybiera się **rodzaj nośnika**: zmienia on ilość nakładanego tuszu, liczbę przejść głowicy i czas schnięcia. Niewłaściwe ustawienie jest częstą przyczyną zaplamień lub zbyt jasnego wydruku.
 
## 5. Tworzenie obrazu z kropli
 
### 5.1 Mieszanie barw i rastrowanie
 
Drukarka atramentowa pracuje w modelu **CMYK**: cyjan, magenta i żółty są barwami podstawowymi, a czarny (K) jest osobnym tuszem poprawiającym kontrast i ułatwiającym druk tekstu. Barwy mieszają się **subtraktywnie**: nałożone na siebie krople pochłaniają coraz więcej światła, więc cyjan z żółtym daje zieleń, a magenta z żółtym czerwień. Modele fotograficzne dodają często dodatkowe tusze, takie jak jasny cyjan i jasna magenta, szary lub czerwony, aby poszerzyć gamę i wygładzić przejścia.
 
Drukarka nie potrafi nałożyć „połowy kropli”, więc jasność tonu uzyskuje się przez zmianę **gęstości kropli**. Proces ten nazywa się rastrowaniem (halftoningiem). Sterownik zamienia obraz o wielu poziomach jasności na wzór punktów, który oko z odpowiedniej odległości odbiera jako ton ciągły.
 
![Po lewej mieszanie barw cyjan, magenta i żółty, po prawej cztery kwadraty z kroplami o rosnącej gęstości: 12, 32, 56 i 88 procent](ink-rys5.svg)
 
*Rys. 5. Mieszanie subtraktywne CMY oraz rastrowanie: im gęstsze krople, tym ciemniejszy ton*
 
### 5.2 Rozdzielczość i przebiegi głowicy
 
Rozdzielczość drukarki podaje się w **dpi** (dots per inch), czyli liczbie punktów na cal. Producenci często podają wartości dla obu osi, na przykład 4800 × 1200 dpi. Wartości te opisują możliwe położenia kropli, a nie ostrość wydruku, na którą wpływają również wielkość kropli, jakość tuszu i papier. Rozdzielczość w kierunku ruchu wózka zależy od częstotliwości impulsów, a w kierunku przesuwu papieru od odległości między dyszami i kroku podajnika.
 
Obraz jest drukowany w pasach. Głowica może pracować **dwukierunkowo** (w obu kierunkach ruchu wózka), co skraca czas, a w trybie jakościowym wykonuje kilka przejść i uzupełnia punkty pomiędzy poprzednimi. Zbyt mała dokładność przesuwu papieru lub zatkane dysze ujawniają się jako poziome pasy (banding).
 
## 6. Konserwacja i diagnostyka
 
### 6.1 Dlaczego dysze się zatykają
 
Najczęstszą usterką drukarek atramentowych jest zatkanie dysz. Tusz w otworze o średnicy kilkudziesięciu mikrometrów schnie, a pozostała po nim warstwa osadu blokuje przepływ. Sprzyja temu rzadkie drukowanie, niska wilgotność, wyłączanie drukarki wtyczką zamiast przyciskiem (głowica nie zdąży wrócić pod kapturek) oraz powietrze, które dostało się do komory po wymianie zbiornika.
 
Drukarka chroni się przed tym sama: kapturek zamyka głowicę w spoczynku, wycieraczka usuwa nadmiar tuszu, a **cykl czyszczenia** wymusza przepływ tuszu przez dysze. Każde czyszczenie zużywa tusz i odkłada go w pochłaniaczu. Gdy licznik zużytego tuszu osiągnie limit, drukarka może zablokować pracę i zgłosić potrzebę serwisu.
 
### 6.2 Typowe objawy i działania
 
| Objaw | Prawdopodobna przyczyna | Pierwsze działanie |
|---|---|---|
| **Poziome białe pasy lub brakujące linie** | Częściowo zatkane dysze | Wydrukować test dysz, uruchomić czyszczenie głowicy |
| **Brak jednego koloru lub zła barwa** | Pusty zbiornik lub zatkane dysze tego koloru | Sprawdzić poziom tuszu i test dysz |
| **Rozmazany tusz** | Zły rodzaj papieru w ustawieniach, zbyt krótki czas schnięcia | Wybrać właściwy typ nośnika |
| **Przesunięte krawędzie, podwójne kontury** | Rozjechane ustawienie głowicy | Uruchomić kalibrację (wyrównanie) głowicy |
| **Papier nie jest pobierany lub się zacina** | Zabrudzone lub zużyte rolki, zła ilość papieru | Oczyścić rolki, poprawić ułożenie kartek |
| **Komunikat o pochłaniaczu tuszu** | Przepełniony licznik zużytego tuszu | Skontaktować się z serwisem |
 
> **Wskazówka praktyczna.** Czyszczenie głowicy należy uruchamiać oszczędnie: po każdej próbie sprawdza się test dysz. Jeśli po dwóch lub trzech cyklach braki nie ustępują, dalsze czyszczenie głównie zużywa tusz i napełnia pochłaniacz.
 
## 7. Podłączanie i konfiguracja
 
Drukarki atramentowe łączy się z komputerem przez **USB** albo przez sieć (**Ethernet** lub **Wi-Fi**). Po podłączeniu instaluje się sterownik producenta, w którym ustawia się rodzaj papieru, jakość druku i tryb barwny. Drukarki sieciowe są zwykle dostępne dla wielu komputerów po adresie IP i mogą pracować bez dedykowanego komputera.
 
Po instalacji warto wykonać trzy czynności: wydrukować **test dysz**, wykonać **wyrównanie głowicy** oraz sprawdzić **poziomy tuszu** w oprogramowaniu producenta. Dzięki temu późniejsze problemy z jakością można porównać ze stanem wyjściowym.
 
## 8. Podsumowanie
 
Drukarka atramentowa buduje obraz z kropli płynnego tuszu, wyrzucanych z dysz o średnicy kilkudziesięciu mikrometrów. Krople powstają dzięki pęcherzykowi pary (metoda termiczna) albo odkształceniu elementu piezoelektrycznego. Wygląd wydruku zależy od zgrania wielu elementów: precyzyjnego przesuwu wózka i papieru, składu tuszu, rodzaju papieru oraz sposobu rastrowania.
 
Największą słabością tej technologii jest wysychanie tuszu w dyszach, dlatego regularne drukowanie, prawidłowe wyłączanie i rozsądne czyszczenie głowicy są najlepszą profilaktyką. Znajomość zasad działania pozwala szybko odróżnić usterkę dysz od problemów wynikających z ustawień lub papieru.
 
 
