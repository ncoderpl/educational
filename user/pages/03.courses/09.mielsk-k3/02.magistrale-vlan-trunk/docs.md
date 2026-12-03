---
title: 'Magistrale VLAN (Trunk)'
---

# Magistrale VLAN (Trunk) — kompendium wiedzy

## Karta pracy

[Karta pracy](karta_pracy_trunk_vlan.docx)

## 1. Po co stosuje się porty trunk?

W poprzednim ćwiczeniu każdy VLAN „kończył się” na jednym przełączniku — porty dostępowe
(Access) kierowały ruch tylko do stacji podłączonych bezpośrednio do danego urządzenia. W
praktyce sieci firmowe składają się z wielu przełączników, a użytkownicy tego samego działu
(tego samego VLAN-u) mogą być podłączeni do różnych urządzeń, często na różnych piętrach lub
w różnych pomieszczeniach.

**Port trunk (magistrala VLAN)** to port łączący przełączniki (lub przełącznik z routerem),
który potrafi przenosić ruch **wielu VLAN-ów jednocześnie, jednym kablem fizycznym** —
zamiast prowadzić osobny kabel dla każdego VLAN-u między każdą parą urządzeń.

### Dlaczego nie prowadzić osobnego kabla dla każdego VLAN-u?

| Podejście | Liczba kabli dla 2 przełączników i 5 VLAN-ów | Skalowalność |
|---|---|---|
| Osobny kabel na VLAN | 5 kabli | Słaba — liczba kabli rośnie z liczbą VLAN-ów |
| Jeden port trunk | 1 kabel | Bardzo dobra — dowolna liczba VLAN-ów na jednym łączu |

---

## 2. Przypomnienie: Access vs Trunk

| Cecha | Port Access (Untagged) | Port Trunk (Tagged) |
|---|---|---|
| Do czego podłączony | Stacja końcowa (komputer, drukarka) | Inny przełącznik, router, AP |
| Liczba VLAN-ów na porcie | Dokładnie jeden | Wiele jednocześnie |
| Format ramek | Bez tagu 802.1Q | Z tagiem 802.1Q (VID) |
| Kluczowy parametr | PVID | Lista dozwolonych VLAN-ów (Tagged member) + PVID (VLAN natywny) |

---

## 3. Tagowanie ramek na magistrali

Każda ramka przesyłana przez port trunk niesie w nagłówku 802.1Q informację o tym, do
którego VLAN-u należy (pole **VID**). Dzięki temu przełącznik po drugiej stronie łącza, odbierając
ramkę, dokładnie wie, do którego logicznego segmentu sieci ją skierować — mimo że fizycznie
wszystkie ramki płyną tym samym kablem.

*(Budowę tagu 802.1Q — pola TPID, PCP, DEI, VID — omawia szczegółowo materiał z poprzednich
zajęć: `vlan_8021q_wyjasnienia.md`, punkt 3.)*

Zasada jest zawsze taka sama:

- na porcie **Access** ramka opuszcza przełącznik **bez tagu**;
- na porcie **Trunk** ramka opuszcza przełącznik **z tagiem** — poza jednym wyjątkiem opisanym
  w punkcie 6 (VLAN natywny).

---

## 4. Filtrowanie dozwolonych VLAN-ów na trunku

Port trunk **nie musi** przenosić wszystkich VLAN-ów skonfigurowanych na przełączniku. Można
(i powinno się, ze względów bezpieczeństwa oraz wydajności) ograniczyć go tylko do tych
VLAN-ów, które faktycznie muszą być przesyłane danym łączem.

![Magistrala VLAN z filtrowaniem VID](diagram_trunk_filtrowanie.svg)

### Jak to działa na przełącznikach TP-Link (WebUI)?

Mechanizm filtrowania nie wymaga osobnej, dedykowanej listy „zabronionych VLAN-ów” — opiera
się na tej samej zakładce, co tworzenie VLAN-ów:

```
L2 FEATURES  >  VLAN  >  802.1Q VLAN  >  VLAN Config
```

Port trunk **dodaje się jako Tagged member** tylko tych VLAN-ów, które mają być przez niego
przenoszone. Jeśli port NIE jest członkiem (ani Tagged, ani Untagged) danego VLAN-u, ramki
tego VLAN-u:

- **nie zostaną wysłane** przez ten port (filtrowanie na wyjściu/egress);
- **zostaną odrzucone**, jeśli mimo wszystko dotrą do portu z drugiej strony i ma on włączone
  **Ingress Checking** (filtrowanie na wejściu/ingress).

### Dodatkowe parametry portu trunk (Port Config)

```
L2 FEATURES  >  VLAN  >  802.1Q VLAN  >  Port Config
```

| Parametr | Znaczenie |
|---|---|
| **Ingress Checking** | Gdy włączone — port odrzuca ramki VLAN-ów, których nie jest członkiem, nawet jeśli takie ramki do niego dotrą. Dodatkowa warstwa ochrony, niezależna od samej listy członkostwa. |
| **Acceptable Frame Types** | `All` — port przyjmuje zarówno ramki tagowane, jak i nieoznaczone; `Tagged Only` — port odrzuca od razu każdą ramkę bez tagu. Na typowym trunku między przełącznikami zaleca się `Tagged Only`. |
| **PVID** | Na porcie trunk określa **VLAN natywny** — patrz punkt 6. |

---

## 5. Dlaczego filtrowanie VLAN-ów na trunku ma znaczenie?

- **Bezpieczeństwo** — ograniczenie magistrali tylko do niezbędnych VLAN-ów zmniejsza ryzyko,
  że ruch wrażliwego VLAN-u (np. zarządzania) trafi w miejsce, gdzie nie powinien być
  dostępny, oraz utrudnia ataki typu *VLAN hopping* (próbę nieautoryzowanego dostania się do
  innego VLAN-u poprzez manipulację tagami).
- **Ograniczenie ruchu rozgłoszeniowego** — broadcast danego VLAN-u nie jest niepotrzebnie
  powielany na łączach, które i tak nie obsługują stacji z tego VLAN-u.
- **Przejrzystość i łatwiejsze rozwiązywanie problemów** — jawna lista VLAN-ów na każdym
  trunku ułatwia dokumentowanie i audyt sieci.

---

## 6. VLAN natywny (Native VLAN) na trunku

Mimo że trunk z założenia taguje ramki, standard 802.1Q przewiduje dla każdego portu trunk
jeden **VLAN natywny** — jego ruch jest przesyłany **bez tagu**. Na przełącznikach TP-Link rolę
VLAN-u natywnego pełni **PVID** ustawione na porcie trunk.

**Zasady bezpiecznej konfiguracji VLAN-u natywnego:**

- VLAN natywny powinien być **taki sam po obu stronach** łącza trunk — niezgodność prowadzi do
  błędnej klasyfikacji ruchu nieoznaczonego.
- Zaleca się, aby VLAN natywny **nie był VLAN-em 1** (domyślnym) i najlepiej, by nie był
  używany przez żadną rzeczywistą stację — ogranicza to możliwość ataku VLAN hopping metodą
  *double tagging*.
- Jeśli port trunk ma `Acceptable Frame Types = Tagged Only`, ramki nieoznaczone są od razu
  odrzucane — koncepcja VLAN-u natywnego traci wtedy praktyczne znaczenie dla ruchu
  przychodzącego z zewnątrz, choć PVID nadal bywa wymagane jako wartość domyślna portu.

---

## 7. Typowe zastosowania portu trunk

| Scenariusz | Opis |
|---|---|
| Połączenie dwóch przełączników access | Umożliwia stacjom tego samego VLAN-u, podłączonym do różnych przełączników, komunikację ze sobą. |
| Uplink do przełącznika rdzeniowego / routera | Przenosi ruch wielu VLAN-ów do urządzenia centralnego, które np. realizuje routing między VLAN-ami (*inter-VLAN routing*) lub dalszą dystrybucję w sieci. |
| Port do access pointa (AP) obsługującego wiele SSID | Każde SSID może być mapowane na osobny VLAN, przenoszony tym samym portem trunk do AP. |
| Port serwera z wirtualizacją (hypervisor) | Maszyny wirtualne w różnych VLAN-ach na jednym serwerze fizycznym komunikują się przez jeden port trunk skonfigurowany na przełączniku. |

---

## 8. Najczęstsze błędy konfiguracyjne

- **Port trunk nie jest Tagged member VLAN-u**, który powinien być przez niego przenoszony —
  ruch tego VLAN-u nie dotrze na drugą stronę łącza, mimo że VLAN istnieje na obu
  przełącznikach.
- **Niespójna lista dozwolonych VLAN-ów** po dwóch stronach tego samego trunku.
- **Różne wartości PVID (VLAN natywny)** po obu stronach łącza trunk.
- **Pozostawienie zbędnych VLAN-ów na trunku** „na wszelki wypadek” — zwiększa to powierzchnię
  ataku i ilość niepotrzebnego ruchu rozgłoszeniowego na łączu.
- **Pomylenie portu Access z portem Trunk** przy podłączaniu zwykłej stacji końcowej do portu
  skonfigurowanego jako trunk — stacja nie rozumiejąca tagów 802.1Q nie nawiąże poprawnie
  komunikacji (przy `Acceptable Frame Types = Tagged Only` ruch zostanie odrzucony).
- **Brak zapisania konfiguracji** na którymkolwiek z dwóch przełączników po obu stronach
  magistrali.

---

## 9. Słowniczek pojęć (uzupełnienie)

| Pojęcie | Definicja |
|---|---|
| **Trunk** | Port przenoszący oznaczony (tagowany) ruch wielu VLAN-ów jednym łączem fizycznym. |
| **Tagged member** | Status portu w danym VLAN-ie oznaczający, że ramki tego VLAN-u są na tym porcie wysyłane/odbierane z tagiem 802.1Q. |
| **Ingress Checking** | Mechanizm odrzucający na wejściu porty ramki VLAN-ów, których dany port nie jest członkiem. |
| **Acceptable Frame Types** | Ustawienie determinujące, czy port przyjmuje tylko ramki tagowane, czy również nieoznaczone. |
| **VLAN natywny (Native VLAN)** | VLAN, którego ruch na porcie trunk jest przesyłany bez tagu; odpowiada PVID portu trunk. |
| **VLAN hopping** | Technika ataku polegająca na nieautoryzowanym uzyskaniu dostępu do ruchu innego VLAN-u niż ten, do którego atakujący faktycznie należy. |
| **VLAN pruning / filtrowanie VLAN** | Ograniczenie listy VLAN-ów faktycznie przenoszonych przez dany port trunk do zbioru rzeczywiście potrzebnego. |

---

## 10. Podsumowanie

Port trunk jest fundamentem budowy sieci wielo-przełącznikowych opartych na VLAN-ach — pozwala
jednym fizycznym łączem przenosić ruch wielu logicznie odrębnych sieci, zachowując pełną
separację między nimi dzięki tagowaniu 802.1Q. Świadome **filtrowanie dozwolonych VLAN-ów**
na każdej magistrali — poprzez dodawanie portu trunk jako Tagged member tylko niezbędnych
VLAN-ów oraz włączenie Ingress Checking — jest podstawową praktyką bezpieczeństwa,
ograniczającą zarówno ryzyko nieautoryzowanego dostępu, jak i niepotrzebny ruch rozgłoszeniowy
w sieci.

**Powiązane materiały:**
- Materiał teoretyczny o VLAN 802.1Q (Access/Untagged): `vlan_8021q_wyjasnienia.md`
- Karta pracy: `karta_pracy_trunk_vlan.docx`
- Diagram magistrali z filtrowaniem VID: `images/diagram_trunk_filtrowanie.svg`
