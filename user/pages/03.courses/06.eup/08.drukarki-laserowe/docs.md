---
title: 'Drukarki laserowe'
---

# Drukarki laserowe monochromatyczne — proces elektrofotograficzny

## Karta Pracy

[Karta Pracy](karta-pracy-drukarki-laserowe.docx)



## 1. Wprowadzenie

Drukarka laserowa jest urządzeniem **nieuderzeniowym**, które tworzy obraz metodą **elektrofotograficzną** (kserograficzną). Zamiast nanosić ciecz, jak drukarka atramentowa, wykorzystuje ona **siły elektrostatyczne**: światłoczuły bęben jest ładowany, a następnie rozładowywany światłem lasera tam, gdzie ma powstać obraz. Naładowany toner (drobny proszek) przylega do wybranych miejsc bębna, jest przenoszony na papier i na końcu trwale związany z nim ciepłem i naciskiem.

Zasadę elektrofotografii opracowano w latach 30. XX wieku. Pierwsze drukarki z laserem jako źródłem światła powstały w latach 70., a masowo upowszechniły się w połowie lat 80. Technologię tę wyróżnia duża prędkość, ostrość tekstu i niski koszt wydruku jednej strony, dlatego jest podstawą drukarek biurowych.

Celem opracowania jest opis budowy drukarki monochromatycznej oraz kolejnych sześciu faz procesu, a także wskazanie najczęstszych usterek i sposobu ich rozpoznawania.

## 2. Przegląd procesu: sześć faz

Proces elektrofotograficzny przebiega wokół obracającego się **bębna światłoczułego**. Każdy fragment powierzchni bębna przechodzi kolejno przez sześć stref, a papier styka się z bębnem tylko w jednej z nich (transfer) i dalej trafia do utrwalacza.

![Przekrój drukarki laserowej: bęben OPC otoczony wałkiem ładującym, wiązką lasera, zasobnikiem toneru z wałkiem wywołującym, wałkiem transferu i ostrzem czyszczącym, a dalej utrwalacz na ścieżce papieru](las-rys1.svg)

*Rys. 1. Sześć faz procesu elektrofotograficznego wokół bębna OPC*

| Faza | Element wykonawczy | Efekt |
|---|---|---|
| **1. Ładowanie** | Wałek ładujący (lub korona) | Równomierny ładunek ujemny na bębnie |
| **2. Naświetlanie** | Laser i zwierciadło wielokątne | Obraz utajony (rozkład potencjału) |
| **3. Wywoływanie** | Wałek wywołujący, toner | Toner na obszarach obrazu |
| **4. Transfer** | Wałek transferu | Toner przeniesiony na papier |
| **5. Utrwalanie** | Gorący wałek i wałek dociskowy | Toner stopiony i związany z papierem |
| **6. Czyszczenie** | Ostrze czyszczące, pojemnik | Bęben gotowy do kolejnego obrotu |

W opisach spotyka się też dodatkową fazę **rozładowania** bębna (lampą rozładowującą lub w ramach czyszczenia), która usuwa ładunki resztkowe przed kolejnym ładowaniem. W tym opracowaniu jest ona traktowana jako część fazy czyszczenia.

## 3. Elementy budowy

### 3.1 Bęben światłoczuły

Bęben (**OPC**, organic photoconductor) to aluminiowy cylinder pokryty cienkimi warstwami organicznego fotoprzewodnika. W ciemności warstwa ta jest izolatorem i może utrzymywać ładunek, a pod wpływem światła staje się przewodnikiem i ładunek spływa do uziemionego podłoża. Ta zmienność przewodnictwa jest podstawą całego procesu. Bęben zużywa się mechanicznie (ścieranie powierzchni), dlatego ma ograniczoną żywotność i w wielu drukarkach jest elementem wymiennym.

### 3.2 Toner

**Toner** to bardzo drobny proszek (zwykle kilka–kilkanaście mikrometrów) składający się głównie z żywicy termoplastycznej, barwnika (w drukarce monochromatycznej — sadzy węglowej) oraz dodatków regulujących ładunek i właściwości topnienia. Żywica pozwala stopić toner w utrwalaczu, a dodatki sprawiają, że cząstki łatwo uzyskują ładunek elektryczny przez tarcie.

### 3.3 Zespół laserowy

Zespół laserowy zawiera **diodę laserową** (w drukarkach monochromatycznych zwykle bliska podczerwień), układ soczewek oraz **obracające się zwierciadło wielokątne**. Wiązka jest włączana i wyłączana zgodnie z bitmapą obrazu, a obracające się zwierciadło zamiata nią powierzchnię bębna wzdłuż jego osi. Soczewka korygująca zapewnia stałą prędkość ruchu plamki, a czujnik synchronizacji wyznacza początek każdej linii. Po każdej linii bęben obraca się o niewielki kąt, więc strona powstaje linia po linii.

### 3.4 Sterowanie

Dane z komputera trafiają przez interfejs do **formattera**, który interpretuje język opisu strony (np. PCL lub PostScript), rasteryzuje stronę do bitmapy i przechowuje ją w pamięci. **Sterownik silnika** zamienia bitmapę na impulsy lasera, steruje napędami, zasilaczem wysokiego napięcia i grzaniem utrwalacza oraz odczytuje czujniki papieru i temperatury.

![Schemat blokowy: komputer, interfejs, formatter, sterownik silnika, a dalej zespół laserowy, zasilacz wysokiego napięcia, napędy i utrwalacz, ze sprzężeniem zwrotnym od czujników](las-rys2.svg)

*Rys. 2. Architektura sterowania drukarki laserowej*

## 4. Fazy procesu

### 4.1 Faza 1: ładowanie

Powierzchnia bębna jest równomiernie ładowana, zwykle do potencjału ujemnego rzędu kilkuset woltów (typowo około −600 V). Najczęściej robi to **wałek ładujący** (PCR, primary charge roller) dotykający bębna i zasilany napięciem stałym, często z dodatkiem składowej zmiennej. Starsze konstrukcje stosowały **koronę** (cienki drut pod wysokim napięciem), która jonizuje powietrze. Wałek wytwarza mniej ozonu, dlatego jest dziś rozwiązaniem powszechnym. Jednorodność ładunku jest warunkiem czystego tła wydruku.

### 4.2 Faza 2: naświetlanie laserem

Wiązka lasera pada na naładowany bęben tylko w miejscach, które mają zostać pokryte tonerem. W oświetlonych punktach fotoprzewodnik przewodzi, ładunek spływa i potencjał spada do wartości bliskiej zera, zwykle do około −100 V. W ten sposób powstaje **obraz utajony**, czyli niewidoczny rozkład potencjału odwzorowujący stronę.

![Wykres potencjału powierzchni bębna: tło około minus 600 woltów, obszar naświetlony około minus 100 woltów, napięcie wałka wywołującego około minus 400 woltów oraz ruch toneru do obszaru naświetlonego](las-rys3.svg)

*Rys. 3. Obraz utajony: potencjał tła, obszaru naświetlonego i wałka wywołującego*

W większości drukarek stosuje się metodę, w której laser rozładowuje miejsca, gdzie ma być czerń, a toner przylega do obszarów rozładowanych. Nazywa się ją czasem „write-black”. Istnieją też silniki, w których laser naświetla tło i toner osiada na obszarach naładowanych („write-white”). Różnica dotyczy polaryzacji toneru i napięć, ale zasada pozostaje taka sama.

### 4.3 Faza 3: wywoływanie

Toner jest podawany na **wałek wywołujący**, który obraca się tuż przy bębnie. Ostrze dozujące wyrównuje warstwę toneru na wałku i nadaje mu ładunek elektryczny przez tarcie, zazwyczaj ujemny. Wałek wywołujący ma napięcie pośrednie, na przykład około −400 V, czyli **mniej ujemne od tła bębna (−600 V), a bardziej ujemne od miejsc naświetlonych (−100 V)**.

W efekcie ujemnie naładowany toner jest odpychany od tła, które ma bardziej ujemny potencjał, a przyciągany do miejsc naświetlonych, gdzie potencjał jest mniej ujemny. Tak obraz utajony staje się widoczny.

![Przekrój zespołu wywołującego: zasobnik toneru z mieszadłem, wałek zasilający, wałek wywołujący i ostrze dozujące obok bębna, a także wałek ładujący, ostrze czyszczące, pojemnik na zużyty toner i wałek transferu](las-rys4.svg)

*Rys. 4. Zespół wywołujący i pozostałe elementy kartridża wokół bębna*

Wiele drukarek zawiera bęben, toner i elementy wywołujące w jednym wymiennym **kartridżu**. Inne mają osobny moduł bębna i osobny pojemnik z tonerem, co obniża koszt wymiany tonera, lecz wymaga okresowej wymiany samego bębna.

### 4.4 Faza 4: transfer

Papier jest podawany synchronicznie z obrazem tak, aby jego początek dotarł do strefy transferu w chwili, gdy dojdzie do niej początek obrazu na bębnie. Za papierem znajduje się **wałek transferu**, zasilany wysokim napięciem o biegunowości przeciwnej do ładunku toneru. Powstające pole elektryczne przyciąga toner z bębna na papier. Po transferze obraz z tonerem jest nadal luźny i można go łatwo zetrzeć. Specjalna elektroda lub krzywizna toru ułatwia oddzielenie papieru od bębna.

### 4.5 Faza 5: utrwalanie w fuserze

**Utrwalacz (fuser)** składa się z gorącego wałka (lub folii grzejnej) oraz wałka dociskowego. Papier z tonerem przechodzi przez szczelinę między nimi. Temperatura rzędu 180–200 °C topi żywicę tonera, a docisk wciska ją między włókna papieru. Po ostygnięciu toner jest trwale związany z papierem. Temperaturę mierzy **termistor**, a obwód sterujący utrzymuje ją w wąskim zakresie; dodatkowo stosuje się bezpiecznik termiczny, który odcina zasilanie przy przegrzaniu.

![Przekrój utrwalacza: gorący wałek z lampą i termistorem oraz wałek dociskowy, między którymi przechodzi papier z luźnym tonerem, a za szczeliną toner jest stopiony](las-rys5.svg)

*Rys. 5. Utrwalacz: gorący wałek, wałek dociskowy i szczelina utrwalania*

> **Uwaga praktyczna.** Utrwalacz pozostaje bardzo gorący jeszcze długo po zakończeniu druku. Przy usuwaniu zacięcia papieru lub wymianie elementów należy odłączyć urządzenie od zasilania i poczekać, aż ostygnie.

### 4.6 Faza 6: czyszczenie bębna

Po transferze na bębnie pozostaje niewielka ilość toneru, która nie przeszła na papier. **Ostrze czyszczące** (gumowa listwa dociśnięta do bębna) zgarnia ją do pojemnika na zużyty toner. Następnie ładunek resztkowy jest usuwany (lampą lub w procesie ładowania), a oczyszczona powierzchnia wraca do fazy ładowania i bęben jest gotowy na kolejny obraz. Zużyty toner nie nadaje się do ponownego użycia w większości konstrukcji, więc pojemnik na niego może się przepełnić.

## 5. Parametry drukarki

- **rozdzielczość** — podawana w dpi, zwykle 600 lub 1200 dpi; zależy od średnicy plamki lasera i dokładności ruchu bębna;
- **prędkość** — liczba stron na minutę (ppm), zależna od prędkości posuwu papieru i szybkości utrwalacza;
- **wydajność toneru** — liczba stron z jednego kartridża, mierzona według normy **ISO/IEC 19752** przy typowym pokryciu strony;
- **obciążenie miesięczne (duty cycle)** — maksymalna liczba stron na miesiąc, przy której urządzenie nie jest nadmiernie eksploatowane;
- **czas wydruku pierwszej strony** — zależy od nagrzewania utrwalacza; w konstrukcjach z folią grzejną jest krótszy.

## 6. Diagnostyka i konserwacja

Usterki wydruku często wskazują, w której fazie występuje problem. Przydatna jest wskazówka dotycząca **powtarzających się znaków**: jeśli plamka lub smuga powtarza się na stronie w stałych odstępach, to odstęp jest równy obwodowi elementu, który ją powoduje (wałka lub bębna). Obwód wynosi **π · d**, więc dla wałka o średnicy 30 mm odstęp wyniesie około 94 mm.

| Objaw | Prawdopodobna przyczyna | Faza |
|---|---|---|
| **Jasny, wyblakły wydruk** | Mało toneru, zużyty wałek transferu | 3, 4 |
| **Szare tło całej strony** | Zużyty bęben, słabe ładowanie, zła polaryzacja wywołania | 1, 3 |
| **Czarna pionowa smuga** | Zarysowany bęben lub uszkodzone ostrze czyszczące | 6 |
| **Toner rozmazuje się pod palcem** | Zbyt niska temperatura utrwalacza, zużyty wałek | 5 |
| **Powtarzające się plamki** | Zabrudzony lub uszkodzony wałek lub bęben | zależnie od elementu |
| **Biała pionowa smuga** | Zabrudzone okienko lasera lub zatkany zasobnik toneru | 2, 3 |
| **Pognieciony papier** | Wałki utrwalacza, wilgotny papier | 5 |

> **Wskazówka praktyczna.** Rozsypanego toneru nie wolno odkurzać zwykłym odkurzaczem, ponieważ drobny pył może przeniknąć przez filtr i ulec naelektryzowaniu. Usuwa się go wilgotną ściereczką, a rozlany toner nie powinien się zetknąć z gorącymi elementami.

Konserwacja użytkownika ogranicza się do wymiany kartridża lub bębna zgodnie z zaleceniem producenta, delikatnego czyszczenia wnętrza z kurzu, sprawdzania stanu rolek podających papier oraz stosowania papieru o właściwej gramaturze i wilgotności.

## 7. Podsumowanie

Druk laserowy łączy elektrostatykę, optykę i cieplną obróbkę toneru w jednym cyklu: bęben jest ładowany, naświetlany laserem, pokrywany tonerem, oddaje go papierowi, a potem jest czyszczony. Kluczowe jest zrozumienie relacji napięć: tło (około −600 V), obszar naświetlony (około −100 V) i napięcie wałka wywołującego (pomiędzy nimi) decydują o tym, gdzie osiądzie toner.

Znajomość kolejności faz pozwala powiązać objaw usterki z konkretnym elementem: jasny wydruk wskazuje na wywoływanie lub transfer, rozmazany toner na utrwalacz, a stałe pionowe smugi na bęben lub ostrze czyszczące.
