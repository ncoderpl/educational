---
title: 'Diagnostyka i certyfikacja okablowania'
published: true
---

## Karta pracy
[Karta Pracy](karta-pracy-diagnostyka-okablowania.docx)
---

## 1. Po co mierzy się okablowanie

Okablowanie strukturalne pracuje w sieci przez wiele lat, a jego usterki są trudne do wykrycia po zamontowaniu: kabel biegnie w listwach, stropach i ścianach, a objawy przypominają awarie sprzętu aktywnego, na przykład losowe zrywanie połączeń, spadek przepustowości albo błędy transmisji. Dlatego po wykonaniu instalacji wykonuje się pomiary, a w razie problemów także diagnostykę.

Należy rozróżnić dwa poziomy badań:

- **weryfikacja (test podstawowy)** — prosty tester sprawdza **mapę połączeń**, czyli ciągłość żył i poprawność ich kolejności. Odpowiada na pytanie, czy kabel jest dobrze zakończony;
- **certyfikacja** — zaawansowany tester wykonuje pomiary w całym paśmie częstotliwości (m.in. tłumienność, przesłuch i długość) i porównuje je z krzywymi granicznymi wybranej normy. Odpowiada na pytanie, czy tor spełnia wymagania danej kategorii i po zakończeniu daje raport PASS lub FAIL.

Wymagania dla okablowania zawierają m.in. normy ISO/IEC 11801 oraz PN-EN 50173 (projektowanie) i ANSI/TIA-568.2 (parametry kabli i torów miedzianych), a metody pomiarowe opisują między innymi IEC 61935-1 i PN-EN 50346. Tester certyfikujący zawiera te limity w pamięci, a technik wybiera właściwą kategorię i model pomiarowy.

> **Dla zapamiętania.** Test mapy połączeń nie dowodzi, że okablowanie nadaje się do transmisji. Kabel z poprawną mapą może mieć zbyt duży przesłuch lub zbyt dużą tłumienność, a wykryje to dopiero pomiar certyfikujący.

## 2. Model pomiarowy: łącze stałe i kanał

Wynik pomiaru zależy od tego, jaki fragment toru jest badany. Normy opisują dwa modele:

- **łącze stałe (permanent link)** — stała część instalacji od portu panelu krosowego do gniazda abonenckiego, razem z kablem poziomym i złączami na obu końcach. Nie obejmuje kabli krosowych. Maksymalna długość wynosi **90 m**;
- **kanał (channel)** — cały tor między urządzeniami, czyli łącze stałe oraz kable krosowe po obu stronach. Maksymalna długość wynosi **100 m**, w tym do **10 m** kabli krosowych.

Odbiorcze pomiary instalacji wykonuje się zwykle w modelu **łącza stałego**, ponieważ kable krosowe są wymienne i nie są częścią instalacji budowlanej. Tester łączy się wtedy z panelem i gniazdem specjalnymi przewodami pomiarowymi, których wpływ został uwzględniony w limitach. Model **kanału** stosuje się, gdy sprawdza się cały tor wraz z kablami krosowymi, na przykład przy diagnostyce usterki zgłoszonej przez użytkownika.

| Cecha | Łącze stałe | Kanał |
|---|---|---|
| **Zakres** | Panel krosowy – gniazdo | Urządzenie – urządzenie, z kablami krosowymi |
| **Maksymalna długość** | 90 m | 100 m (w tym do 10 m kabli krosowych) |
| **Typowe zastosowanie** | Odbiór instalacji, dokumentacja | Diagnostyka toru użytkownika |
| **Przewody pomiarowe** | Specjalne, uwzględnione w limitach | Kable krosowe użytkownika |

![Schemat toru transmisyjnego: urządzenie aktywne, kabel krosowy, panel krosowy, kabel poziomy, gniazdo, kabel przyłączeniowy i komputer z zaznaczonym łączem stałym do 90 m oraz kanałem do 100 m](kab-rys1.svg)

*Rys. 1. Łącze stałe (do 90 m) i kanał (do 100 m) w okablowaniu strukturalnym*

## 3. Mapa połączeń i ciągłość żył

### 3.1 Zasada badania

Kabel miedziany w standardzie Ethernet ma osiem żył skręconych w cztery pary. Przy zakończeniu w układzie T568B kolejne styki wtyku RJ-45 zajmują żyły: 1 — biało-pomarańczowa, 2 — pomarańczowa, 3 — biało-zielona, 4 — niebieska, 5 — biało-niebieska, 6 — zielona, 7 — biało-brązowa, 8 — brązowa. Pary tworzą styki **1-2, 3-6, 4-5 i 7-8**.

Tester składa się z dwóch części: jednostki głównej i zakończenia zdalnego. Jednostka główna kolejno wysyła słaby sygnał prądu stałego do każdej żyły, a zakończenie zdalne identyfikuje, do którego styku on dotarł. Wynik porównuje się z zapisem wzorcowym, w którym styk pierwszy łączy się z pierwszym, drugi z drugim itd. (okablowanie proste, pin-to-pin). Odchylenie od wzorca oznacza błąd.

> **Uwaga praktyczna.** Testera kabli nie wolno podłączać do aktywnego portu przełącznika ani do gniazda pod napięciem, zwłaszcza w sieci z zasilaniem PoE. Napięcie obecne w porcie może uszkodzić tester, więc kabel należy najpierw odłączyć od urządzeń aktywnych.

### 3.2 Typowe błędy mapy połączeń

![Sześć schematów połączeń ośmiu żył: poprawne, przerwa, zwarcie, para odwrócona, pary skrzyżowane i para rozdzielona](kab-rys2.svg)

*Rys. 2. Typowe błędy mapy połączeń: A — poprawne, B–F — usterki*

- **przerwa (open)** — żyła nie ma ciągłości, bo jest przerwana albo nie dotyka styku. Częsta przyczyna to źle zaciśnięty wtyk, niedociśnięta żyła w gnieździe lub uszkodzony kabel;
- **zwarcie (short)** — dwie żyły stykają się ze sobą. Powstaje po uszkodzeniu izolacji lub gdy w złączu dotkną się odsłonięte końce żył;
- **para odwrócona (reversed pair)** — dwie żyły tej samej pary są zamienione miejscami, na przykład 1 z 2. Zwykle wynika z pomyłki przy zakończeniu jednego końca;
- **pary skrzyżowane (crossed pairs)** — całe pary są zamienione, na przykład 1-2 z 3-6. Tak jest zbudowany kabel krosowy typu crossover, ale w instalacji stałej jest to błąd, bo oba końce muszą mieć ten sam układ (T568A lub T568B);
- **para rozdzielona (split pair)** — każdy styk jest połączony poprawnie, więc prosty test ciągłości pokazuje wynik poprawny, lecz żyły pary 3-6 są skręcone z żyłami innych par. Tak zakończony tor ma zbyt duży przesłuch.

> **Błąd, którego nie widać w teście ciągłości.** Para rozdzielona to klasyczny przykład usterki, którą wykrywa dopiero pomiar przesłuchu (rozdział 4). Dlatego sama poprawna mapa połączeń nie wystarcza do uznania okablowania za sprawne.

| Usterka | Typowa przyczyna | Działanie |
|---|---|---|
| **Przerwa** | Niedociśnięta żyła, uszkodzenie kabla | Zakończyć kabel ponownie lub wymienić odcinek |
| **Zwarcie** | Uszkodzona izolacja, błąd zaciskania | Obciąć koniec i wykonać nowe zakończenie |
| **Para odwrócona** | Zamienione żyły w jednym złączu | Poprawić kolejność żył według jednego układu |
| **Pary skrzyżowane** | Różne układy (A/B) na końcach | Ujednolicić układ na obu końcach |
| **Para rozdzielona** | Żyły z różnych par w jednej parze | Zakończyć ponownie, zachowując skręt par |

## 4. Przesłuch: NEXT i FEXT

### 4.1 Skąd bierze się przesłuch

Prąd płynący w jednej parze wytwarza pole elektromagnetyczne, które indukuje niechciany sygnał w parach sąsiednich. Zjawisko to nazywa się **przesłuchem** (crosstalk). Skręcenie żył w pary powoduje, że pola sąsiednich zwojów częściowo się znoszą, dlatego skręt jest podstawowym sposobem ograniczania przesłuchu.

W transmisji dwukierunkowej w kilku parach równocześnie przesłuch zakłóca właściwy sygnał i zwiększa ryzyko błędów odbioru. Im wyższa częstotliwość, tym zjawisko jest silniejsze, dlatego wymagania są ostrzejsze dla wyższych kategorii.

### 4.2 NEXT i FEXT

![Dwie sąsiednie pary: w jednej płynie sygnał od końca bliskiego do dalekiego, a sprzężenie wywołuje przesłuch zbliżny NEXT na końcu bliskim i zdalny FEXT na końcu dalekim](kab-rys3.svg)

*Rys. 3. Przesłuch zbliżny (NEXT) i zdalny (FEXT) między sąsiednimi parami*

- **NEXT (near-end crosstalk, przesłuch zbliżny)** — sygnał przeniesiony do sąsiedniej pary i odbierany na tym samym końcu, z którego nadawany jest sygnał zakłócający. Jest zwykle najgroźniejszy, bo w tym miejscu sygnał nadawany jest najsilniejszy;
- **FEXT (far-end crosstalk, przesłuch zdalny)** — sygnał zakłócający odbierany na przeciwnym końcu kabla. Zdążył on osłabnąć w czasie przejścia przez tor, więc jest mniejszy, jednak sygnał użyteczny też jest tam słabszy;
- **PSNEXT** (power sum NEXT) — suma mocy przesłuchu od wszystkich pozostałych par na jedną parę. Jest istotna, bo przy transmisji w czterech parach równocześnie zakłócają ją wszystkie sąsiednie pary.

Wartości przesłuchu podaje się w **decybelach (dB)** jako tłumienie sygnału zakłócającego względem nadawanego, więc **większa wartość jest lepsza**. Różnica 10 dB oznacza dziesięciokrotną różnicę mocy, a 3 dB to w przybliżeniu dwukrotną.

Z przesłuchu i tłumienności wylicza się także stosunki sygnału do zakłóceń: **ACR-N** to różnica między NEXT a tłumiennością, a **ACR-F** (dawniej ELFEXT) — różnica między FEXT a tłumiennością. Pokazują one, ile zapasu ma sygnał użyteczny względem zakłóceń.

Tester mierzy przesłuch dla wszystkich kombinacji par (przy czterech parach jest ich sześć) z obu końców toru, ponieważ pomiar z jednej strony nie musi ujawnić usterki znajdującej się przy drugim końcu.

### 4.3 Co zwiększa przesłuch w praktyce

- rozkręcenie par przy zakończeniu — im dłuższy nieskręcony odcinek przy wtyku lub gnieździe, tym gorszy przesłuch, dlatego zakończenia wykonuje się, zachowując skręt niemal do samego styku;
- pary rozdzielone (rozdział 3.2) oraz niskiej jakości lub niedopasowane wtyki i kable krosowe;
- zbyt ciasne zagięcia, zgniecenia opaskami lub zszywkami, które zmieniają geometrię par;
- w instalacjach wyższych kategorii także sąsiednie kable w wiązce (przesłuch międzykablowy, alien crosstalk).

## 5. Tłumienność i długość toru

### 5.1 Tłumienność

**Tłumienność** (insertion loss) opisuje, o ile osłabia się sygnał na drodze od nadajnika do odbiornika. Podaje się ją w decybelach, a **mniejsza wartość jest lepsza**. Rośnie ona z długością kabla oraz z częstotliwością, dlatego dla długich torów i wysokich pasm zapas bywa niewielki. Dodatkowe straty wprowadzają złącza, a także zbyt ciasne zagięcia i niewłaściwe zakończenie.

Certyfikacja polega na pomiarze wartości w całym zakresie częstotliwości (do 100 MHz dla kategorii 5e, do 250 MHz dla 6 i do 500 MHz dla 6A) i porównaniu z krzywą graniczną normy. Tłumienność powinna leżeć pod granicą, a przesłuch nad nią. Wystarczy jeden punkt poza granicą, aby wynik całego toru był negatywny.

![Dwa wykresy poglądowe: tłumienność z krzywą pomiaru poniżej granicy normy oraz przesłuch NEXT, w którym pomiar w jednym zakresie częstotliwości spada poniżej granicy, co daje wynik FAIL](kab-rys4.svg)

*Rys. 4. Porównanie pomiaru z krzywą graniczną: wynik PASS (tłumienność) i FAIL (NEXT)*

Tester pokazuje zwykle także **margines**, czyli najmniejszy zapas między pomiarem a granicą. Wyniki o bardzo małym zapasie mieszczącym się w niedokładności przyrządu niektóre testery oznaczają gwiazdką, a przy takim wyniku warto przeanalizować zakończenia i powtórzyć pomiar.

### 5.2 Pomiar długości metodą TDR

Długość mierzy się metodą **reflektometryczną (TDR, time domain reflectometry)**. Tester wysyła w kabel krótki impuls elektryczny. Impuls biegnie wzdłuż pary, a na końcu kabla albo w miejscu uszkodzenia (przerwy, zwarcia, zmiany impedancji) część energii odbija się i wraca do testera. Przyrząd mierzy czas **Δt** między impulsem wysłanym a odbiciem.

![Schemat reflektometru: tester wysyła impuls w kabel, odbicie od końca lub uszkodzenia wraca po czasie Δt, a długość oblicza się ze wzoru L równa się NVP razy c razy Δt podzielone przez 2](kab-rys5.svg)

*Rys. 5. Zasada pomiaru długości i miejsca uszkodzenia metodą TDR*

Prędkość impulsu w kablu jest mniejsza niż prędkość światła w próżni **c** i wynosi **NVP · c**, gdzie **NVP** (nominal velocity of propagation) to względna prędkość propagacji, zwykle około 0,6–0,8 zależnie od konstrukcji kabla. Ponieważ impuls pokonuje drogę tam i z powrotem, długość wynosi:

**L = NVP · c · Δt / 2**

> **Przykład.** Tester zmierzył czas odbicia Δt = 880 ns. NVP kabla wynosi 0,69. Prędkość c przyjmujemy jako 3 · 10^8 m/s. Wtedy L = 0,69 · 3 · 10^8 m/s · 880 · 10^-9 s / 2 ≈ **91 m**. Taka wartość przekracza limit 90 m dla łącza stałego, więc tor nie spełnia wymagań długości.

Zła wartość NVP powoduje proporcjonalny błąd długości. Dlatego NVP kabla ustawia się według danych producenta, a przy wątpliwościach kalibruje na odcinku o znanej długości, na przykład na kilkudziesięciometrowym fragmencie z bębna. Pomiar TDR pozwala też wskazać **odległość do uszkodzenia**: jeśli tor ma 60 m, a odbicie wskazuje 35 m, przerwa lub zwarcie znajduje się około 35 m od testera.

Z czasu propagacji tester wyznacza także **opóźnienie** (propagation delay) oraz **różnicę opóźnień** między parami (delay skew). Pary mają różny skok skrętu, więc sygnały w nich docierają z lekkim przesunięciem. Zbyt duża różnica utrudnia odbiór, gdy dane są przesyłane równolegle czterema parami.

## 6. Certyfikacja krok po kroku

- **przygotowanie** — sprawdzić, czy kabel nie jest podłączony do urządzeń aktywnych, i naładować tester oraz zakończenie zdalne;
- **ustawienia** — wybrać normę i kategorię (np. 5e, 6, 6A), model pomiarowy (łącze stałe lub kanał), typ kabla i jego NVP;
- **odniesienie** — wykonać procedurę ustawienia odniesienia, aby przyrząd skompensował wpływ własnych przewodów pomiarowych;
- **pomiar automatyczny** — podłączyć jednostkę główną i zdalną na końcach toru i uruchomić test. Obejmuje on mapę połączeń, długość, opóźnienie, tłumienność, przesłuchy, tłumienność odbicia i inne parametry;
- **ocena** — odczytać wynik PASS lub FAIL oraz parametr, który zawiódł, i miejsce usterki;
- **naprawa i ponowny pomiar** — poprawić zakończenia lub wymienić element, a następnie powtórzyć cały test;
- **dokumentacja** — zapisać wyniki, oznaczyć tor etykietą zgodną z dokumentacją i wygenerować raport.

Zestawienie najważniejszych parametrów raportu:

| Parametr | Co opisuje | Lepszy wynik |
|---|---|---|
| **Mapa połączeń** | Ciągłość i kolejność żył | Zgodna ze wzorcem |
| **Długość** | Fizyczna długość toru (TDR) | W granicy modelu (90 m / 100 m) |
| **Tłumienność** | Osłabienie sygnału wzdłuż toru | Mniejsza |
| **NEXT, PSNEXT** | Przesłuch zbliżny między parami | Większy (dB) |
| **ACR-F, PSACR-F** | Przesłuch zdalny względem tłumienności | Większy (dB) |
| **Tłumienność odbicia** | Odbicia wywołane niedopasowaniem impedancji | Większa (dB) |
| **Opóźnienie, różnica opóźnień** | Czas propagacji i rozrzut między parami | Mniejsze |
| **Rezystancja pętli** | Opór stały pary żył | Mniejsza |

## 7. Diagnostyka błędów na podstawie wyniku

| Wynik testu | Prawdopodobna przyczyna | Pierwsze działanie |
|---|---|---|
| **Długość powyżej limitu** | Zbyt długi kabel poziomy lub błędny NVP | Sprawdzić NVP; skrócić trasę lub dodać punkt dystrybucyjny |
| **Przerwa na jednej żyle** | Złe zaciśnięcie lub uszkodzony kabel | Odczytać odległość do przerwy, poprawić zakończenie |
| **Para rozdzielona, mapa poprawna, NEXT negatywny** | Żyły zakończone w złej kolejności | Zakończyć ponownie w jednym układzie |
| **NEXT negatywny blisko jednego końca** | Rozkręcone pary lub zły wtyk | Skrócić nieskręcony odcinek, wymienić wtyk lub gniazdo |
| **Tłumienność powyżej granicy** | Za długi tor, złącza, niska kategoria elementu | Sprawdzić kategorie komponentów i jakość złączy |
| **Tłumienność odbicia negatywna** | Niedopasowana impedancja, zagięcia, kable krosowe | Wymienić kable krosowe, poprawić prowadzenie kabla |

> **Wskazówka praktyczna.** Wiele wyników FAIL ma jedną przyczynę w złączu, a nie w kablu. Zanim wymieni się cały odcinek, należy poprawić zakończenia na obu końcach i powtórzyć pomiar, bo to najtańsze działanie i najczęściej skuteczne.

## 8. Podsumowanie

Diagnostyka okablowania zaczyna się od mapy połączeń, która wykrywa przerwy, zwarcia, pary odwrócone i skrzyżowane. Nie wystarcza jednak do oceny jakości toru. Pełną odpowiedź daje certyfikacja: pomiar tłumienności, przesłuchów NEXT i FEXT, długości metodą TDR oraz opóźnień i porównanie ich z krzywymi granicznymi normy dla wybranej kategorii i modelu pomiarowego.

Największy wpływ na wynik ma jakość zakończeń: zachowany skręt par, jeden układ żył na obu końcach i poprawnie dobrane elementy. Właściwie wykonana dokumentacja pomiarowa potwierdza, że instalacja nadaje się do pracy, i ułatwia późniejszą diagnostykę.

