---
title: 'Drukarki laserowe kolorowe'
---

# Drukarki laserowe kolorowe – architektura, układ optyczny i proces druku elektrofotograficznego

## Karta pracy
[Karta pracy - pobieranie](karta-pracy-drukarki-laserowe-kolorowe.docx)

## 1. Podstawy druku kolorowego: Przestrzeń barw CMYK i rastryzacja

W przeciwieństwie do wyświetlaczy LCD i OLED (pracujących w addytywnym modelu RGB, gdzie światło jest emitowane), drukarki laserowe operują na białym podłożu odbijającym światło otoczenia. Wymaga to zastosowania **subtraktywnego modelu barw CMYK**, w którym każda warstwa tonera działa jak filtr optyczny pochłaniający określoną składową widma światła białego:

* **C (*Cyan* – błękitny):** pochłania światło czerwone, przepuszcza i odbija składową niebieską oraz zieloną.
* **M (*Magenta* – purpurowy):** pochłania światło zielone, przepuszcza i odbija składową czerwoną oraz niebieską.
* **Y (*Yellow* – żółty):** pochłania światło niebieskie, przepuszcza i odbija składową czerwoną oraz zieloną.
* **K (*Key / Black* – czarny):** dodawany jako czwarty, niezależny składnik z trzech powodów technologicznych:
  1. **Głębia czerni:** Zmieszanie rzeczywistych pigmentów C+M+Y nigdy nie daje idealnej czerni – w praktyce powstaje ciemny, brudny odcień brązu lub grafitu.
  2. **Ostrość tekstu:** Drukowanie drobnych czcionek z czterech osobnych kaset groziłoby kolorowymi obwódkami przy najmniejszym przesunięciu mechanicznym.
  3. **Ekonomia i grubość warstwy:** Zastąpienie trzech drogich tonerów kolorowych jednym czarnym (tzw. technologia **UCR** – *Under Color Removal* oraz **GCR** – *Gray Component Replacement*) drastycznie obniża koszty eksploatacji oraz zapobiega nakładaniu zbyt grubej warstwy proszku, która mogłaby nie stopić się prawidłowo w piecu.

### Rastryzacja i półtony (*Halftoning*)
Pojedynczy punkt lasera w drukarce laserowej ma zazwyczaj charakter binarny (toner jest naniesiony albo go nie ma). Aby uzyskać przejścia tonalne i miliony odcieni, sterownik drukarki (RIP – *Raster Image Processor*) dzieli obraz na komórki rastra (matryce pikseli, np. 8×8 lub 16×16) i reguluje stopień ich wypełnienia. Dodatkowo siatki rastra dla każdego koloru C, M, Y, K są obrócone względem siebie o ściśle określone kąty (tzw. **kąty rastra**, np. C: 15°, M: 75°, Y: 0°, K: 45°), co zapobiega powstawaniu niepożądanego efektu prążków mory (*Moiré pattern*).

---

## 2. Sześć etapów procesu elektrofotograficznego (proces Carlsona)

![6 etapów procesu elektrofotograficznego](proces-elektrofotograficzny-6-etapow.svg)
*Rys. 1. Cykl elektrofotograficzny na powierzchni bębna światłoczułego OPC*

Niezależnie od liczby kolorów, nanoszenie każdego z tonerów opiera się na identycznym cyklu fizycznym zachodzącym na powierzchni światłoczułego bębna **OPC** (*Organic PhotoConductor*). Bęben ten składa się z uziemionego, aluminiowego cylindra pokrytego cienką warstwą organicznego półprzewodnika (warstwa generująca nośniki ładunku CGL oraz warstwa transportująca CTL).

1. **Ładowanie (*Charging*):** Wałek ładujący **PCR** (*Primary Charge Roller* – zasilany napięciem stałym z nałożoną składową zmienną AC w celu wyrównania potencjału) lub bezdotykowa elektroda koronowa (skorotron) nadaje powierzchni bębna światłoczułego jednolity ładunek elektrostatyczny ujemny (typowo od **-600 V do -900 V**). W ciemności powłoka organiczna bębna zachowuje się jak doskonały izolator i utrzymuje ładunek na swojej powierzchni.
2. **Naświetlanie (*Exposing*):** Sterowana cyfrowo wiązka lasera (lub listwa diod LED w konstrukcjach LED) omiata powierzchnię obracającego się bębna. W miejscach trafionych fotonami światła powłoka OPC gwałtownie zmienia swoją rezystancję i staje się przewodnikiem, odprowadzając ładunek ujemny do uziemionego aluminiowego rdzenia bębna. Na powierzchni powstaje niewidoczny, utajony obraz elektrostatyczny o obniżonym potencjale (ok. **-50 V do -100 V**).
3. **Wywoływanie (*Developing*):** Obrotowy wałek wywołujący (*Developer Roller* / wałek magnetyczny) transportuje ze zbiornika naładowany ujemnie proszek tonera (typowo ok. **-300 V do -400 V**). Ponieważ ładunki jednoimienne się odpychają, cząstki tonera nie przywierają do nienaświetlonych obszarów tła (-600 V), lecz pod wpływem różnicy potencjałów przeskakują wyłącznie w miejsca rozładowane przez laser (-100 V).
4. **Transfer (*Transferring*):** Obraz utworzony z proszku tonera na bębnie OPC zostaje przeniesiony na pośredni pas transmisyjny lub bezpośrednio na papier. Odbywa się to dzięki przyłożeniu od spodu nośnika silnego pola elektrycznego o polaryzacji dodatniej (od **+1000 V do +3500 V**), które przyciąga ujemnie naładowane ziarna tonera.
5. **Utrwalanie (*Fusing*):** Kartka pokryta sypkim tonerem przechodzi przez zespół grzewczy (**Fuser**), składający się z górnego wałka grzewczego (teflonowego lub cienkościennej folii fusera nagrzewanej lampą halogenową lub grzałką ceramiczną do temperatury **180–215 °C**) oraz dolnego, elastycznego wałka dociskowego (*Pressure Roller*). Pod wpływem wysokiej temperatury i docisku mechanicznego żywica polimerowa zawarta w tonerze ulega stopieniu i trwałemu wprasowaniu we włókna celulozowe papieru.
6. **Czyszczenie (*Cleaning*):** Poliuretanowa listwa zbierająca (*Cleaning Blade*), przylegająca pod kątem do bębna OPC, mechanicznie zgarnia resztki nieprzeniesionego tonera do pojemnika na zużyty toner (**WTC** – *Waste Toner Container*). Następnie listwa diod kasujących (LED) oświetla całą szerokość bębna, neutralizując wszelkie pozostałości ładunku elektrostatycznego przed rozpoczęciem kolejnego obrotu.

### Budowa nowoczesnego tonera chemicznego
W drukarkach kolorowych klasyczne tonery mielone mechanicznie zostały niemal całkowicie wyparte przez **tonery polimeryzowane (chemiczne)**. Ich cząstki są wytwarzane w procesie syntezy chemicznej, dzięki czemu mają identyczną średnicę (ok. **5–7 µm**), idealnie kulisty kształt oraz zawierają w swoim wnętrzu kapsułki wosku (eliminuje to konieczność stosowania oleju silikonowego w fuserze i zapewnia jednolity połysk wydruków kolorowych).

---

## 3. Architektura drukarek kolorowych: Jedno- i czteroprzebiegowa

![Porównanie architektur 1-pass i 4-pass](architektura-1pass-vs-4pass.svg)
*Rys. 2. Porównanie konstrukcji karuzelowej (4-Pass) i tandemowej (1-Pass)*

Sposób łączenia czterech warstw tonera (C, M, Y, K) dzieli kolorowe urządzenia laserowe na dwie główne konstrukcje mechaniczne, różniące się wydajnością, budową oraz kosztami serwisu.

### Architektura czteroprzebiegowa (karuzelowa / rewolwerowa – *4-Pass*)
Starsze lub najtańsze kompaktowe konstrukcje posiadają **tylko jeden wspólny bęben światłoczuły OPC** oraz jeden układ laserowy. Kasety z tonerami umieszczone są w obrotowym bębnie (karuzeli) lub dosuwane kolejno do bębna OPC za pomocą krzywek mechanicznych:

* **Przebieg procesu:** Bęben OPC jest ładowany, naświetlany dla składowej żółtej (Y) i transferowany na pas pośredni (lub bezpośrednio na kartkę papieru owiniętą na dużym bębnie transferowym). Następnie karuzela obraca się o 90°, podstawia wywoływaczkę z tonerem purpurowym (M), bęben przechodzi kolejny pełny cykl dla koloru M, potem dla C, a na końcu dla K. Dopiero po 4 pełnych obrotach gotowy obraz trafia do fusera.
* **Wada krytyczna:** Wydruk kolorowy wymaga **czterokrotnego** przejścia cyklu elektrofotograficznego przez ten sam bęben, przez co prędkość druku w kolorze jest dokładnie **4 razy niższa** niż w trybie monochromatycznym (np. 20 str./min w czerni i zaledwie 5 str./min w kolorze). Ponadto bęben OPC zużywa się czterokrotnie szybciej przy wydrukach kolorowych.

### Architektura jednoprzebiegowa (rzędowa / tandemowa – *1-Pass / In-Line*)
Obecny standard w biurowych, sieciowych i produkcyjnych drukarkach laserowych. Urządzenie posiada **cztery całkowicie niezależne zespoły obrazowania** (4 bębny OPC i 4 wywoływaczki dla C, M, Y, K) ustawione w jednej linii (w układzie poziomym pod pasem lub pionowym wzdłuż pasa) wzdłuż ścieżki papieru:

* **Przebieg procesu:** W trakcie jednego, ciągłego ruchu pasa transmisyjnego wszystkie cztery moduły jednocześnie tworzą swoje składowe obrazu i nakładają je kolejno jedna na drugą w ułamku sekundy.
* **Zaleta główna:** Prędkość druku w pełnym kolorze jest **identyczna** jak w trybie czarno-białym (np. 35 str./min dla mono i 35 str./min dla koloru).
* **Wada:** Wyższy koszt zakupu urządzenia, większe gabaryty obudowy, konieczność precyzyjnej synchronizacji optycznej wszystkich czterech kolorów oraz wyższy koszt okresowej wymiany czterech bębnów światłoczułych.

### Porównanie architektur druku laserowego kolorowego

| Cecha / Parametr | Architektura 4-przebiegowa (Karuzelowa) | Architektura 1-przebiegowa (Tandem / In-Line) |
| :--- | :--- | :--- |
| **Liczba bębnów światłoczułych (OPC)** | 1 wspólny bęben dla wszystkich kolorów | 4 niezależne bębny (po jednym dla C, M, Y, K) |
| **Prędkość druku w kolorze** | 4× wolniejsza niż w trybie monochromatycznym | Identyczna jak w trybie monochromatycznym |
| **Złożoność mechaniki tonerów** | Ruchoma karuzela obracająca kasety | Nieruchome kasety ułożone w szeregu |
| **Głośność i drgania pracy** | Wysoka (ciągłe obracanie ciężkiej karuzeli) | Niska i płynna (brak ciężkich elementów ruchomych) |
| **Koszt materiałów eksploatacyjnych** | Niższy (tylko 1 bęben do wymiany) | Wyższy (4 bębny + pas transmisyjny ITB) |
| **Zastosowanie** | Starsze drukarki domowe i małe biura SOHO | Współczesne drukarki biurowe, sieciowe i produkcyjne |

---

## 4. Pas transmisyjny (*Transfer Belt* – ITB) i pasowanie kolorów

![Pośredni pas transmisyjny ITB](pas-transmisyjny-itb-kalibracja.svg)
*Rys. 3. Pierwszy i drugi transfer obrazu w układzie z pasem pośrednim ITB oraz czujnikiem CTD*

W drukarkach tandemowych toner nie jest przenoszony bezpośrednio z czterech bębnów na papier (tzw. system ETB – *Electrostatic Transfer Belt*, w którym pas transportuje samą kartkę pod bębnami, jest dziś rzadziej spotykany ze względu na wrażliwość na wilgotność i gramaturę papieru). Zdecydowana większość konstrukcji wykorzystuje **pośredni pas transmisyjny** (**ITB** – *Intermediate Transfer Belt*). Jest to bezszwowa taśma wykonana z półprzewodnikowego polimeru (najczęściej poliimidu o ściśle dobranej rezystywności powierzchniowej), napięta na rolkach napędowych, napinających i prowadzących.

### Rola i działanie układu ITB:
1. **Pierwszy transfer (bębny OPC -> pas ITB):** Nad lub pod każdym z czterech bębnów OPC znajduje się rolka pierwszego transferu (*Primary Transfer Roller*) zasilana dodatnim napięciem (ok. +500 V do +1500 V). Ściąga ona kolejno warstwy tonera (najczęściej w kolejności Y -> M -> C -> K) bezpośrednio na gładką powierzchnię pasa. Na pasie powstaje kompletny, czterokolorowy obraz odwrócony lustrzanie.
2. **Automatyczne pasowanie kolorów (*Color Registration*):** Nawet minimalne przesunięcie mechaniczne między bębnami (rzędu 0,1 mm) lub rozszerzalność cieplna obudowy podczas nagrzewania powoduje widoczne rozjechanie konturów. Aby temu zapobiec, drukarka cyklicznie (po włączeniu, po otwarciu klapy lub co kilkaset stron) nanosi na boczne krawędzie pasa specjalne wzorce kalibracyjne (*Registration Marks* – ukośne paski w kolorach C, M, Y, K). Optyczne czujniki **CTD** (*Color Toner Density* / *Registration Sensors*) mierzą dokładny czas przelotu znaczników i na tej podstawie formater koryguje opóźnienie wyzwalania wiązek laserowych (z dokładnością do ułamków piksela) oraz balans gęstości tonera.
3. **Drugi transfer (pas ITB -> papier):** Na końcu pasa znajduje się rolka drugiego transferu (*Secondary Transfer Roller*), która pod wpływem wysokiego napięcia dodatniego (ok. +2000 V do +3500 V) przenosi cały złożony, czterobarwny obraz naraz z pasa ITB na przechodzącą kartkę papieru.
4. **Czyszczenie pasa ITB:** Resztki tonera oraz pył papierowy pozostałe po drugim transferze są usuwane z pasa przez dedykowaną listwę czyszczącą ITB do pojemnika na zużyty toner (WTC), zanim pas powróci pod pierwszy bęben.

> **Ważna uwaga serwisowa:** Powierzchnia pasa ITB jest niezwykle wrażliwa na tłuszcz (odciski palców tworzą warstwę izolacyjną powodującą lokalne braki w transferze tonera) oraz zarysowania mechaniczne. Nigdy nie wolno dotykać taśmy gołymi dłońmi ani czyścić jej alkoholem izopropylowym czy rozpuszczalnikami – powoduje to degradację warstwy półprzewodnikowej. Do czyszczenia używa się wyłącznie suchej, bezpyłowej ściereczki z mikrofibry.

---

## 5. Laserowy układ optyczny (LSU) i zwierciadło wielokątne

![Laserowy układ optyczny LSU](uklad-optyczny-lsu-f-theta.svg)
*Rys. 4. Tor optyczny modułu LSU ze zwierciadłem wielokątnym i soczewką f-theta*

Za precyzyjne przeniesienie cyfrowego obrazu z formatera (płyty głównej drukarki) na powierzchnię bębna OPC odpowiada szczelnie zamknięty (pyłoszczelny) moduł **LSU** (*Laser Scanner Unit*).

### Budowa i tor optyczny LSU:
1. **Dioda laserowa (*Laser Diode*):** Półprzewodnikowe źródło światła podczerwonego (długość fali ok. **780 nm**), kluczowane (włączane i wyłączane) z częstotliwością dziesiątek megaherców zgodnie ze strumieniem bitów obrazu. Moc wiązki jest stale kontrolowana przez wbudowaną fotodiodę monitorującą (APC – *Automatic Power Control*).
2. **Soczewka kolimująca i cylindryczna:** Skupia silnie rozbieżną wiązkę wychodzącą z diody laserowej w wąski, równoległy promień światła i formuje go na płaszczyźnie zwierciadła.
3. **Zwierciadło wielokątne (*Polygonal Mirror*):** Wieloboczny (zazwyczaj 4-, 6- lub 8-ścienny) graniastosłup wykonany z polerowanego aluminium o lustrzanych ściankach bocznych, osadzony na bezszczotkowym silniku wysokoobrotowym (prędkość od **15 000 do ponad 45 000 obr./min**, często z łożyskami hydrodynamicznymi/powietrznymi). Obrót lustra powoduje kątowe odchylanie promienia lasera i skanowanie bębna wzdłuż linii poziomej (oś X).
4. **Soczewka f-theta (f-θ):** Specjalistyczny układ soczewek asferycznych umieszczony między zwierciadłem wielokątnym a bębnem OPC. Ponieważ zwierciadło obraca się ze stałą prędkością kątową, bez korekcji optycznej plamka lasera poruszałaby się znacznie szybciej na skrajach bębna niż na jego środku (zgodnie z funkcją tangensa kąta), a jej średnica ulegałaby rozogniskowaniu z powodu większej drogi optycznej. Soczewka f-theta przekształca stałą prędkość kątową w stałą prędkość liniową plamki na całej szerokości kartki A4/A3 oraz utrzymuje jednakową średnicę ogniska od lewej do prawej krawędzi bębna.
5. **Czujnik synchronizacji poziomej (**BD** – *Beam Detect*):** Szybka fotodioda umieszczona na samym początku toru skanowania, tuż przed obszarem roboczym bębna. Każde uderzenie promienia lasera w czujnik BD generuje impuls elektryczny (sygnał HSYNC) dla formatera, informujący o dokładnym momencie rozpoczęcia nowej linii obrazu. Zapobiega to falowaniu i postrzępieniu pionowych krawędzi wydruku.

### Konfiguracje modułów LSU w drukarkach kolorowych:
* **Cztery oddzielne moduły LSU** (po jednym dla każdego bębna C, M, Y, K) – prostsza konstrukcja optyczna, łatwiejsza wymiana pojedynczego modułu w razie awarii silnika.
* **Jeden wspólny moduł LSU z podwójnym zwierciadłem wielokątnym** i układem luster kierujących (4 diody laserowe odbijające wiązki od przeciwnych ścianek tego samego wirującego wielokąta) – znacznie niższe zużycie energii, mniejsza emisja hałasu oraz brak różnic prędkości obrotowej i dryftu termicznego między poszczególnymi kanałami barwnymi.

---

## 6. Karta pracy ucznia: Diagnostyka i architektura drukarek kolorowych

### Zadanie 1: Identyfikacja podzespołów i ich funkcji
Uzupełnij tabelę, przypisując właściwą funkcję oraz konsekwencje uszkodzenia podanego elementu drukarki laserowej kolorowej:

| Podzespół drukarki | Główna funkcja w procesie druku | Typowy objaw uszkodzenia na wydruku |
| :--- | :--- | :--- |
| **Zwierciadło wielokątne (*Polygon Mirror*)** | .....................................................................<br>..................................................................... | .....................................................................<br>..................................................................... |
| **Pas transmisyjny (*Transfer Belt* – ITB)** | .....................................................................<br>..................................................................... | .....................................................................<br>..................................................................... |
| **Czujniki kalibracji kolorów (*CTD / Registration*)** | .....................................................................<br>..................................................................... | .....................................................................<br>..................................................................... |
| **Soczewka f-theta** | .....................................................................<br>..................................................................... | .....................................................................<br>..................................................................... |
| **Zespół grzewczy (*Fuser*)** | .....................................................................<br>..................................................................... | .....................................................................<br>..................................................................... |

---

### Zadanie 2: Analiza przypadku – Dobór urządzenia dla biura projektowego
Dział marketingu i DTP w firmie poligraficznej zgłosił zapotrzebowanie na sieciową kolorową drukarkę laserową A4. Wymagania:
* Drukowanie ok. 5000 stron miesięcznie (w 85% materiały w pełnym kolorze).
* Wymagana rzeczywista prędkość druku w kolorze: minimum 28 stron/min.
* Brak czasu na przestoje przy długich seriach wydruków ulotek i ofert.

1. **Wskaż wymaganą architekturę mechaniczną urządzenia (1-przebiegowa czy 4-przebiegowa) i uzasadnij wybór:**
   ......................................................................................................................................................
   ......................................................................................................................................................
2. **Wyjaśnij, w jaki sposób w wybranej architekturze łączone są 4 warstwy tonera przed utrwaleniem ich w zespole grzewczym (Fuser):**
   ......................................................................................................................................................
   ......................................................................................................................................................
3. **Dlaczego w specyfikacji tonerów występują 4 wkłady (C, M, Y, K), skoro teoretycznie czerń można uzyskać poprzez zmieszanie trzech barw podstawowych C+M+Y?**
   ......................................................................................................................................................
   ......................................................................................................................................................

---

### Zadanie 3: Diagnostyka usterek serwisowych
Jako technik serwisu urządzeń biurowych zdiagnozuj przyczynę poniższych usterek zgłoszonych przez użytkowników drukarek tandemowych:

* **Przypadek A:** Na kolorowych wydrukach tekstowych oraz wykresach widać wyraźne przesunięcie konturów – kolor purpurowy (Magenta) wystaje o ok. 1,5 mm poza obrys koloru niebieskiego (Cyan), tworząc efekt "rozmytego cienia". Wydruki monochromatyczne (tylko czarny toner) są idealnie ostre.
  * **Prawdopodobna przyczyna:** ......................................................................................................
  * **Czynność serwisowa:** ...............................................................................................................

* **Przypadek B:** Po włączeniu drukarki słychać głośny, wysoki pisk narastający przez kilka sekund, po czym na wyświetlaczu pojawia się błąd krytyczny układu optycznego (**Error 52.0 / Polygon Motor Error**), a wydruk nie startuje.
  * **Uszkodzony element:** .............................................................................................................
  * **Wyjaśnienie roli tego elementu:** .............................................................................................

* **Przypadek C:** Na każdym wydruku, niezależnie od drukowanego dokumentu, w dokładnie tym samym miejscu na środku strony pojawia się owalna, pusta (niezadrukowana) plama o średnicy ok. 1,5 cm. Użytkownik przyznał, że samodzielnie wyciągał pas transmisyjny podczas usuwania zacięcia papieru.
  * **Przyczyna usterki:** ..................................................................................................................
  * **Sposób postępowania:** ..............................................................................................................

---

## 7. Pytania kontrolne i sprawdzające

1. Wymień w odpowiedniej kolejności 6 etapów procesu elektrofotograficznego (procesu Carlsona) i wskaż, w którym momencie następuje zmiana polaryzacji ładunku z ujemnego na dodatni.
2. Dlaczego prędkość druku w kolorze w drukarkach karuzelowych (4-przebiegowych) jest czterokrotnie niższa od prędkości druku czarno-białego?
3. Jaką rolę pełni fotodioda **BD (*Beam Detect*)** w laserowym układzie optycznym (LSU) oraz jaki objaw wywoła jej zabrudzenie?
4. Wyjaśnij zasadę działania i cel stosowania **soczewki f-theta** w torze optycznym drukarki laserowej.
5. W jaki sposób drukarka laserowa tandemowa realizuje automatyczną kalibrację pasowania kolorów (*Color Registration*)?

---

## 8. Klucz odpowiedzi i schemat oceniania zadań

### Zadanie 1 (Karta pracy)
* **Zwierciadło wielokątne:** Odchyla promień lasera w osi poziomej, umożliwiając skanowanie całej szerokości obracającego się bębna OPC linia po linii. *Objaw uszkodzenia:* Brak wydruku (błąd silnika lasera), pionowe pasy lub całkowite zniekształcenie obrazu w poziomie.
* **Pas transmisyjny (ITB):** Zbiera kolejno wszystkie cztery warstwy tonera (C, M, Y, K) z bębnów OPC, tworzy kompletny obraz kolorowy i przenosi go w jednym przejściu na kartkę papieru. *Objaw uszkodzenia:* Powtarzające się rysy/pasy na wydruku, braki tonera w miejscach zatłuszczenia lub uszkodzenia taśmy.
* **Czujniki kalibracji kolorów (CTD):** Odczytują znaczniki testowe nanoszone na pas ITB i korygują przesunięcia czasowe lasera między poszczególnymi kolorami. *Objaw uszkodzenia:* Rozjechanie kolorów (brak pasowania barw, kolorowe obwódki wokół obiektów).
* **Soczewka f-theta:** Wyrównuje prędkość liniową plamki lasera na całej szerokości bębna (kompensuje stałą prędkość kątową zwierciadła) oraz ogniskuje wiązkę. *Objaw uszkodzenia:* Rozciągnięcie lub ściśnięcie wydruku przy krawędziach kartki, utrata ostrości na brzegach.
* **Zespół grzewczy (Fuser):** Trwale stapia i wprasowuje żywicę tonera we włókna papieru za pomocą wysokiej temperatury (ok. 180–215 °C) i docisku. *Objaw uszkodzenia:* Rozmazujący się pod palcem proszek tonera, zabrudzenia powtarzające się co obwód wałka grzewczego, zacięcia papieru na wyjściu.

### Zadanie 2 (Karta pracy)
1. **Architektura jednoprzebiegowa (tandemowa / 1-Pass):** Tylko ona zapewnia identyczną prędkość druku w kolorze i w trybie monochromatycznym (powyżej 28 str./min), ponieważ wszystkie 4 kolory nanoszone są jednocześnie w jednym przejściu papieru. Drukarka 4-przebiegowa przy takich parametrach osiągnęłaby zaledwie 7–8 str./min w kolorze.
2. Cztery ułożone w szeregu zespoły obrazowania (bęben OPC + wywoływaczka dla C, M, Y, K) nakładają swoje warstwy tonera kolejno na powierzchnię pośredniego pasa transmisyjnego (ITB). Gotowy, czterobarwny obraz jest następnie przenoszony w całości w jednym kroku (drugi transfer) na papier i kierowany do utwardzenia w fuserze.
3. Połączenie trzech tonerów C+M+Y nie daje czystej, głębokiej czerni (powstaje ciemny brąz), powoduje nadmierne zużycie trzech drogich tonerów kolorowych oraz nakłada zbyt grubą warstwę proszku (problemy z utrwaleniem w fuserze i falowanie papieru). Osobny czarny toner (K) zapewnia idealną ostrość tekstu i ekonomię druku.

### Zadanie 3 (Karta pracy)
* **Przypadek A:** Brak kalibracji pasowania kolorów (*Color Registration*) lub zabrudzenie czujników optycznych CTD odczytujących pas transmisyjny. *Czynność:* Uruchomienie z menu drukarki procedury kalibracji kolorów (*Color Calibration / Registration*) oraz oczyszczenie czujników optycznych przy pasie ITB.
* **Przypadek B:** Zatarcie łożyska lub uszkodzenie silnika zwierciadła wielokątnego (*Polygon Mirror Motor*) w module LSU. *Wyjaśnienie:* Silnik nie osiąga wymaganej prędkości obrotowej (kilkudziesięciu tysięcy obr./min), przez co wiązka lasera nie jest odchylana w poziomie i czujnik BD nie odbiera impulsów synchronizacji.
* **Przypadek C:** Zatłuszczenie powierzchni pasa transmisyjnego (odcisk palca użytkownika). *Postępowanie:* Warstwa tłuszczu izoluje ładunek elektrostatyczny i uniemożliwia przyciągnięcie tonera podczas pierwszego transferu. Należy delikatnie przetrzeć pas miękką, suchą ściereczką z mikrofibry (bez użycia alkoholu ani rozpuszczalników) lub wymienić moduł ITB.

### Pytania kontrolne
1. Kolejność etapów: 1. Ładowanie (ujemne, ok. -600 V), 2. Naświetlanie (rozładowanie do ok. -100 V), 3. Wywoływanie (przyciągnięcie ujemnego tonera), 4. Transfer (przyłożenie ładunku dodatniego +1000 V do +3500 V), 5. Utrwalanie (temperatura i docisk), 6. Czyszczenie. Zmiana polaryzacji na dodatnią następuje na etapie **transferu**.
2. Ponieważ drukarka 4-przebiegowa ma tylko jeden bęben OPC, każdy z czterech kolorów (C, M, Y, K) musi przejść osobny, pełny cykl ładowania, naświetlania, wywoływania i transferu na pas pośredni – wydłuża to czas przygotowania strony dokładnie czterokrotnie.
3. Fotodioda BD (*Beam Detect*) wykrywa moment wejścia promienia lasera w obszar roboczy na początku każdej linii skanowania i wysyła sygnał synchronizujący do formatera, co gwarantuje idealne wyrównanie lewego marginesu wszystkich wierszy. Jej zabrudzenie skutkuje brakiem sygnału synchronizacji i zgłoszeniem błędu lasera przez drukarkę.
4. Soczewka f-theta przekształca stałą prędkość kątową obracającego się zwierciadła wielokątnego w stałą prędkość liniową plamki lasera na płaskiej linii bębna oraz utrzymuje stałą średnicę ogniska od środka aż po same krawędzie kartki.
5. Drukarka co określoną liczbę stron nanosi na pas transmisyjny (ITB) wzorce kalibracyjne (znaczniki wszystkich 4 kolorów), mierzy ich wzajemne przesunięcie za pomocą czujników optycznych CTD i programowo koryguje opóźnienie włączania laserów dla poszczególnych kanałów.
