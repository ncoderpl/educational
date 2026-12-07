---
title: 'Projektowanie i dokumentacja okablowania strukturalnego'
---

## Karta Pracy
[Karta Pracy](karta-pracy-projektowanie-okablowania.docx)

## Wprowadzenie

Do tej pory uczyliście się wykonywać poszczególne elementy instalacji: zarabiać wtyki RJ45, zakańczać żyły w modułach Keystone i na panelach krosowniczych, montować osprzęt w szafie rack. Dziś robimy krok wstecz — **do momentu, w którym żaden kabel jeszcze nie leży w korytku**. Zanim ktokolwiek pociągnie pierwszy metr skrętki, ktoś musi odpowiedzieć na pytania: ile gniazd, gdzie, jaką trasą, jakiej kategorii kabel, ile go kupić i jak to wszystko opisać, żeby za pięć lat inny technik w ogóle się w tym połapał.

To właśnie jest **okablowanie strukturalne**: uporządkowany, znormalizowany system przewodów, gniazd i punktów dystrybucyjnych, który obsługuje różne usługi (sieć komputerowa, telefonia, monitoring) w sposób niezależny od konkretnych urządzeń aktywnych. Dobry projekt sprawia, że wymiana switcha na szybszy nie wymaga skuwania ścian. Zły — że każda zmiana to remont.

Na dzisiejszych zajęciach nauczysz się:
- z jakich podsystemów składa się okablowanie strukturalne i jak nazywa się jego elementy,
- jakie ograniczenia długości i zasady trasowania obowiązują w praktyce,
- jak oszacować liczbę gniazd, długość kabla i zapotrzebowanie na osprzęt,
- jak oznaczać i dokumentować instalację,
- jak wygląda kontrola jakości gotowego okablowania (pomiary certyfikacyjne).

> **Uwaga o źródłach:** podręcznik *TCP/IP w 24 godziny* opisuje sieci na poziomie protokołów i architektury; zasady projektowania okablowania pochodzą z norm branżowych (m.in. rodzina **PN-EN 50173**, **PN-EN 50174**, **ISO/IEC 11801**, **ANSI/TIA-568**). Wartości liczbowe podane poniżej to standardowe wartości z tych norm i zasady dobrej praktyki — w rzeczywistym projekcie zawsze weryfikuje się je w aktualnej wersji normy.

---

## 1. Struktura okablowania strukturalnego

Okablowanie strukturalne ma budowę **hierarchicznej gwiazdy**: od jednego punktu centralnego rozchodzą się łącza do kolejnych punktów, a z nich — do gniazd użytkowników. Dzięki temu uszkodzenie jednego odgałęzienia nie wyłącza całej sieci, a rozbudowa polega na dołożeniu kolejnej „gałęzi".

![Struktura okablowania strukturalnego](topologia_okablowania.svg)

### Trzy podsystemy

| Podsystem | Łączy | Typowe medium | Uwagi |
|---|---|---|---|
| **Kampusowy** | punkt dystrybucyjny kampusu (CD) z punktami budynków (BD) | światłowód (czasem miedź) | występuje tylko, gdy obiekt składa się z kilku budynków |
| **Pionowy** (szkieletowy, *backbone*) | punkt dystrybucyjny budynku (BD) z punktami pięter (FD) | światłowód, rzadziej miedź | biegnie w pionach technicznych między piętrami |
| **Poziomy** | punkt dystrybucyjny piętra (FD) z gniazdami abonenckimi (TO) | skrętka miedziana (UTP/FTP) | to ten odcinek, który dotyczy większości Waszych zadań praktycznych |

### Słowniczek skrótów

- **CD** (*Campus Distributor*) — punkt dystrybucyjny kampusu,
- **BD** (*Building Distributor*) — punkt dystrybucyjny budynku, zwykle serwerownia,
- **FD** (*Floor Distributor*) — punkt dystrybucyjny piętra (w literaturze polskiej spotkasz też IDF),
- **CP** (*Consolidation Point*) — opcjonalny punkt konsolidacji, pośredni punkt w okablowaniu poziomym (np. w biurach typu open space),
- **TO** (*Telecommunications Outlet*) — gniazdo abonenckie (telekomunikacyjne).

---

## 2. Tor stały i kanał transmisyjny — ograniczenia długości

Dla okablowania poziomego na skrętce miedzianej obowiązują dwie kluczowe wartości, które musisz znać na pamięć:

![Tor stały i kanał transmisyjny](kanal_transmisyjny.svg)

- **Tor stały** (*Permanent Link*) — kabel stały od panelu krosowniczego w FD do gniazda TO, wraz ze złączami na obu końcach. Maksymalna długość: **90 m**. To właśnie ten odcinek jest przedmiotem pomiarów odbiorczych.
- **Kanał transmisyjny** (*Channel*) — pełna ścieżka od urządzenia aktywnego do urządzenia końcowego: tor stały **plus** oba patchcordy (przy switchu i przy komputerze). Maksymalna długość: **100 m**, z czego na patchcordy przypada łącznie do **10 m**.

> **Dlaczego 90 + 10?** Patchcordy wykonane z linki mają większą tłumienność niż kabel z drutu, dlatego norma rezerwuje dla nich ograniczoną część budżetu długości. Dłuższe patchcordy skracają dopuszczalną długość toru stałego.

### Dobór kategorii kabla

| Kategoria | Typowe zastosowanie w projekcie |
|---|---|
| Cat 5e | instalacje podstawowe, 1 Gb/s, obecnie rzadko wybierana w nowych projektach |
| Cat 6 | standard biurowy, zapas na przyszłość |
| Cat 6a | instalacje wymagające 10 Gb/s na pełnej długości kanału |
| Cat 7/7a | środowiska z silnymi zakłóceniami, instalacje ekranowane |

Wybór kategorii to decyzja **projektowa i kosztowa**: kabel w ścianie wymienia się najtrudniej, więc rozsądnie jest dobrać go z zapasem względem aktualnych potrzeb.

---

## 3. Planowanie liczby i rozmieszczenia gniazd

Punkt wyjścia to analiza potrzeb użytkowników. Praktyczne zasady projektowe:

- **minimum dwa gniazda na stanowisko pracy** (np. dane + zapas lub dane + telefon IP), a w nowych projektach często zakłada się więcej,
- gniazda planuje się z uwzględnieniem **układu mebli**, a nie tylko ścian — gniazdo ukryte za szafą jest bezużyteczne,
- osobno uwzględnia się urządzenia „nietypowe": punkty dostępowe Wi-Fi (zwykle pod sufitem, zasilane przez PoE), kamery IP, drukarki sieciowe, kasy, czytniki kontroli dostępu,
- zawsze zostawia się **rezerwę** — zwyczajowo kilkanaście do kilkudziesięciu procent dodatkowych portów w stosunku do aktualnych potrzeb.

### Przykład szacowania

Biuro: 12 stanowisk × 2 gniazda = 24 gniazda. Dodatkowo: 2 punkty dostępowe Wi-Fi, 1 drukarka sieciowa, 1 kamera → 4 gniazda. Razem 28. Rezerwa 20% → 28 × 1,2 ≈ 34 → zaokrąglamy do **36 portów** (czyli 1,5 × panel 24-portowy, więc w praktyce **dwa panele 24p**, z zapasem na rozbudowę).

---

## 4. Trasowanie i zasady prowadzenia kabli

Plan trasy kablowej to nie tylko linia na rysunku — to zestaw decyzji o koryciach, listwach, przepustach i odległościach.

![Plan piętra z trasami i oznaczeniami](plan_pietra.svg)

### Zasady dobrej praktyki

- **Promień gięcia:** kabel skrętkowy nie może być zaginany ostrzej niż określa producent — typowo **około 4-krotności średnicy kabla** (UTP) i więcej dla ekranowanych. Ostre załamania psują geometrię skrętu i pogarszają parametry transmisyjne.
- **Odstęp od kabli energetycznych:** kable teleinformatyczne prowadzi się z zachowaniem odstępu od instalacji zasilającej, zgodnie z **PN-EN 50174-2**; zasada praktyczna — im dłuższy odcinek biegu równoległego i im wyższe napięcie, tym większy odstęp (lub przegroda metalowa). Skrzyżowania wykonuje się pod kątem prostym.
- **Wypełnienie koryt i rur:** nie zapełnia się ich „pod korek" — przyjmuje się rezerwę (typowo wypełnienie nie większe niż około połowy przekroju), by dało się dołożyć kable w przyszłości.
- **Siła naciągu:** kabla nie ciągnie się „na siłę" — nadmierny naciąg rozciąga skręt i może uszkodzić kabel w sposób niewidoczny gołym okiem (ujawni się dopiero w pomiarach).
- **Zapas kabla:** zostawia się zapas na końcach — w szafie FD (zwykle kilka metrów, by dało się później ponownie zakończyć lub przenieść panel) i przy gnieździe (kilkanaście–kilkadziesiąt centymetrów).
- **Jeden kabel — jedno gniazdo:** nie rozgałęzia się kabla poziomego na dwa gniazda.

### Szacowanie długości kabla

Długość kabla do jednego gniazda szacuje się jako:

> **dł. = odcinek poziomy trasy + odcinek pionowy (w górę/w dół) + zapas w FD + zapas przy TO**

oraz dodaje margines na błędy pomiaru (typowo 10%). Sumę dla wszystkich gniazd zaokrągla się w górę do pełnych kartonów/szpul (najczęściej 305 m).

**Przykład:** gniazdo 1.05-2: poziomo 28 m + pionowo 2,5 m (z sufitu do gniazda) + 3 m zapasu w FD + 0,5 m przy TO = 34 m. Z marginesem 10% ≈ **37,4 m ≈ 38 m**. Kontrola: 34 m < 90 m → warunek długości toru stałego spełniony.

---

## 5. Oznaczanie elementów instalacji

Okablowanie, którego nie da się zidentyfikować, jest okablowaniem, które nie działa — bo nikt nie wie, co z czym jest połączone. Oznaczenia są częścią projektu, nie dodatkiem.

### Zasady

1. **Jednolity, logiczny schemat** w całym obiekcie (np. `piętro.pomieszczenie-numer gniazda`, jak na planie: `1.05-2` = piętro 1, pomieszczenie 05, gniazdo 2).
2. **Ta sama etykieta w trzech miejscach:** na gnieździe TO, na porcie panelu krosowniczego i w dokumentacji.
3. **Etykiety na obu końcach kabla**, wydrukowane (nie pisane flamastrem), odporne na ścieranie i wyblakłe po czasie.
4. **Oznaczenie samych szaf, paneli i patchcordów** — każda szafa i każdy panel mają własny identyfikator (np. `FD1`, `FD1-PP1`).
5. Schemat jest ustalany **raz** i stosowany konsekwentnie — nie zmienia się go w trakcie instalacji.

### Fragment tabeli krosowania (przykład)

| Etykieta gniazda (TO) | Pomieszczenie | Panel | Port panelu | Długość toru [m] | Uwagi |
|---|---|---|---|---|---|
| 1.01-1 | Pokój 1.01 | FD1-PP1 | 1 | 24 | stanowisko pracy |
| 1.01-2 | Pokój 1.01 | FD1-PP1 | 2 | 24 | stanowisko pracy |
| 1.04-1 | Biuro 1.04 | FD1-PP1 | 3 | 31 | drukarka sieciowa |
| 1.05-2 | Biuro 1.05 | FD1-PP1 | 4 | 34 | punkt dostępowy Wi-Fi (PoE) |

---

## 6. Dokumentacja projektowa i powykonawcza

Dokumentacja pojawia się w dwóch momentach życia instalacji.

### Dokumentacja projektowa (przed wykonaniem)

- **opis techniczny** — założenia, zastosowane normy, kategoria kabli, rodzaj osprzętu,
- **rzuty kondygnacji** z naniesionymi gniazdami, trasami koryt i lokalizacją szaf FD/BD,
- **schemat strukturalny** (jak na pierwszej ilustracji), pokazujący podsystemy i punkty dystrybucyjne,
- **zestawienie materiałów (BOM)** — kable, gniazda, panele, szafy, osprzęt, z ilościami,
- **kosztorys** i harmonogram prac.

### Dokumentacja powykonawcza (po wykonaniu)

To dokumentacja **stanu faktycznego**, który może różnić się od projektu (bo na budowie zawsze coś się zmienia):

- rzuty z **rzeczywistymi** trasami i lokalizacją gniazd,
- **tabele krosowania** (gniazdo ↔ port panelu),
- **raporty z pomiarów** każdego toru,
- schematy szaf (rozmieszczenie jednostek U),
- protokół odbioru.

> **Zasada:** po zakończeniu prac dokumentacja powykonawcza musi odzwierciedlać to, co faktycznie jest w budynku. Dokumentacja, która opisuje stan „sprzed zmiany", jest gorsza niż jej brak — wprowadza w błąd.

---

## 7. Kontrola jakości — pomiary odbiorcze

Tester mapy połączeń, którego używaliście na wcześniejszych zajęciach, odpowiada na pytanie *„czy kable są połączone właściwie?"*. **Miernik certyfikujący** odpowiada na ważniejsze: *„czy tor spełnia parametry wymagane przez normę dla danej kategorii?"*.

Do typowych mierzonych parametrów należą:

| Parametr | Co mówi |
|---|---|
| **Mapa połączeń (wire map)** | poprawność, brak przerw, zwarć i zamian par |
| **Długość** | czy tor mieści się w limicie 90 m |
| **Tłumienie (insertion loss)** | o ile sygnał słabnie na drodze przez tor |
| **NEXT / PS NEXT** | przesłuch zbliżny — wpływ jednej pary na drugą na początku toru |
| **Straty odbiciowe (return loss)** | ile sygnału odbija się od niejednorodności toru |
| **Opóźnienie i różnica opóźnień (delay skew)** | czy sygnały w różnych parach docierają w podobnym czasie |

Wynik każdego pomiaru to **PASS** lub **FAIL**. Raport z pomiaru wchodzi do dokumentacji powykonawczej i jest podstawą odbioru instalacji oraz ewentualnej gwarancji systemowej producenta.

---

## 8. Najczęstsze błędy projektowe i dokumentacyjne

- **Brak rezerwy** — liczba gniazd i portów „na styk", pierwsza rozbudowa wymaga przebudowy.
- **Gniazda zaplanowane bez analizy układu pomieszczenia** — gniazdo za szafą lub w miejscu, gdzie nikt nie siedzi.
- **Przekroczenie długości toru stałego** (> 90 m) — sieć „jakoś działa", ale nie przechodzi pomiarów i generuje błędy pod obciążeniem.
- **Prowadzenie kabli równolegle do instalacji siłowej** bez zachowania odstępu — zakłócenia, przesłuchy.
- **Niespójne oznaczenia** — inna etykieta na gnieździe, inna na panelu, jeszcze inna w dokumentacji.
- **Dokumentacja nieaktualna** — nie uwzględnia zmian wprowadzonych na budowie.
- **Brak pomiarów odbiorczych** — instalacja „działa", ale nikt nie wie, z jakim zapasem.

---

## 9. Podsumowanie

Okablowanie strukturalne to system, którego sukces w dużej mierze rozstrzyga się na papierze, zanim ruszy jakakolwiek instalacja. Hierarchiczna gwiazda, limit 90 + 10 metrów, zasady trasowania, spójne oznaczenia i rzetelna dokumentacja powykonawcza sprawiają, że sieć jest przewidywalna: da się ją rozbudować, zdiagnozować i przekazać następnemu technikowi bez „archeologii". Wcześniejsze umiejętności montażowe — wtyki, moduły, panele, szafy — są dopiero ostatnim ogniwem łańcucha, który zaczyna się od przemyślanego projektu.

---

## Pytania kontrolne

1. Z jakich trzech podsystemów składa się okablowanie strukturalne i jakie punkty dystrybucyjne je łączą?
2. Co oznaczają skróty CD, BD, FD i TO?
3. Jaka jest maksymalna długość toru stałego (Permanent Link) i kanału transmisyjnego (Channel) dla skrętki miedzianej i z czego wynika różnica między nimi?
4. Dlaczego patchcordy wlicza się do budżetu długości i dlaczego dłuższe patchcordy mogą wymagać skrócenia toru stałego?
5. Ile gniazd należy zaplanować dla biura z 15 stanowiskami (po 2 gniazda), 3 punktami dostępowymi Wi-Fi i 20% rezerwą? Pokaż obliczenia.
6. Podaj trzy zasady trasowania kabli skrętkowych, których przestrzeganie chroni parametry transmisyjne.
7. Oblicz szacunkową długość kabla do gniazda, jeśli trasa pozioma wynosi 22 m, odcinek pionowy 3 m, zapas w FD 3 m, zapas przy TO 0,5 m, a margines błędu 10%. Czy tor spełnia warunek maksymalnej długości?
8. Dlaczego ta sama etykieta powinna znajdować się na gnieździe, na porcie panelu i w dokumentacji?
9. Czym różni się dokumentacja projektowa od powykonawczej i dlaczego ta druga jest ważniejsza w eksploatacji?
10. Czym różni się pomiar testerem mapy połączeń od pomiaru miernikiem certyfikującym i jakie przykładowe parametry mierzy ten drugi?

---

## Materiały uzupełniające

Karta pracy do samodzielnego wykonania w trakcie zajęć: **`karta-pracy-projektowanie-okablowania.docx`** (zawiera zadania projektowe — szacowanie gniazd i długości kabla, schemat oznaczeń i tabelę krosowania — oraz miejsce na odpowiedzi na powyższe 10 pytań kontrolnych).
