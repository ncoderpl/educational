---
title: 'Wiązanie adresów fizycznych i logicznych'
---

# Wiązanie adresów logicznych i fizycznych: protokoły ARP i NDP

## 1. Wprowadzenie: dwa rodzaje adresów w jednej sieci

Każde urządzenie w sieci komputerowej ma co najmniej dwa adresy, które pełnią różne role:

| Cecha | Adres logiczny (IP) | Adres fizyczny (MAC) |
|---|---|---|
| Warstwa modelu OSI | 3 (sieciowa) | 2 (łącza danych) |
| Długość | IPv4: 32 bity, IPv6: 128 bitów | 48 bitów |
| Nadawanie | administrator lub DHCP, zależy od sieci | producent karty (ale można zmienić) |
| Zakres znaczenia | cała sieć, także przez routery | tylko jedno łącze (segment sieci) |
| Zmienność | zmienia się po przeniesieniu do innej sieci | zwykle stały dla karty |
| Przykład | `192.168.1.20` | `00:1A:2B:00:00:0B` |

Adres IP mówi, **gdzie** w sieci znajduje się urządzenie. To adres hierarchiczny: część identyfikuje sieć, część hosta, więc routery mogą wybierać drogę, nie znając każdego urządzenia na świecie. Adres MAC mówi natomiast, **które fizyczne urządzenie** na danym łączu ma odebrać ramkę. Karta sieciowa reaguje tylko na ramki z własnym adresem MAC (lub adresem rozgłoszeniowym czy grupowym) i nie interesuje się adresami IP.

Z tego wynika problem, który rozwiązuje ta lekcja. Aplikacja zna zazwyczaj tylko adres IP odbiorcy (lub nazwę zamienioną przez DNS na IP). Aby jednak wysłać ramkę przez Ethernet lub Wi-Fi, system musi umieścić w niej **adres MAC odbiorcy**. Potrzebny jest więc mechanizm, który **zamienia adres logiczny na fizyczny**: to właśnie nazywamy **wiązaniem adresów** (*address resolution*).

- W sieciach **IPv4** robi to protokół **ARP** (*Address Resolution Protocol*).
- W sieciach **IPv6** robi to protokół **NDP** (*Neighbor Discovery Protocol*), będący częścią ICMPv6.

### 1.1. Dlaczego nie używać tylko jednego adresu

Można zapytać, czy nie wystarczyłby jeden rodzaj adresu. Podział ma uzasadnienie techniczne:

- adresy MAC są **płaskie** (bez struktury), więc nie da się ich zagregować, a routery musiałyby pamiętać miliardy pozycji;
- adresy IP są **hierarchiczne**, więc tablice routingu pozostają małe;
- niezależność warstw pozwala zmieniać technologię łącza (Ethernet, Wi-Fi, światłowód) bez zmiany adresacji IP i odwrotnie.

Koszt tej elastyczności to właśnie konieczność wiązania adresów.

## 2. Zasada działania: lokalnie czy przez router

Zanim host wyśle pakiet IP, musi rozstrzygnąć, **czyj adres MAC** wstawić do ramki. Decyzja zależy od tego, czy odbiorca znajduje się w tej samej sieci IP.

1. Host porównuje adres docelowy z własnym adresem i maską podsieci (operacją bitowego AND).
2. **Ta sama sieć:** potrzebny jest MAC **odbiorcy**, więc host wysyła zapytanie ARP o adres docelowy.
3. **Inna sieć:** pakiet musi trafić do routera, więc host wysyła zapytanie ARP o adres **bramy domyślnej** i wstawia do ramki MAC bramy. Adres IP w pakiecie pozostaje adresem końcowego odbiorcy.

**Przykład.** Host `192.168.1.10/24`:

| Cel | Ta sama sieć? | Dla kogo ARP? | MAC w ramce |
|---|---|---|---|
| `192.168.1.20` | tak (obliczenia: `192.168.1.0/24`) | `192.168.1.20` | MAC hosta B |
| `10.0.0.5` | nie | `192.168.1.1` (brama) | MAC bramy |
| `8.8.8.8` | nie | `192.168.1.1` (brama) | MAC bramy |

### 2.1. Adres IP stały, adres MAC zmienny na każdym łączu

To jedna z najważniejszych zasad komunikacji sieciowej. Gdy pakiet przechodzi przez router, adresy IP nadawcy i odbiorcy **nie zmieniają się** (poza przypadkiem translacji adresów NAT), a adresy MAC są **wymieniane na każdym łączu**: router zdejmuje starą ramkę, odczytuje pakiet IP, wybiera trasę, zmniejsza TTL i buduje **nową ramkę** z własnym MAC jako nadawcą i MAC kolejnego urządzenia jako odbiorcą.

![Adresy IP są stałe, adresy MAC zmieniają się na każdym łączu](arp-lokalne-i-zdalne.svg)

W tym schemacie host A (`192.168.1.10`) wysyła dane do serwera (`10.0.0.5`):

| | Ramka 1 (A → router) | Ramka 2 (router → serwer) |
|---|---|---|
| src MAC | MAC hosta A | MAC interfejsu e1 routera |
| dst MAC | MAC interfejsu e0 routera | MAC serwera |
| src IP | `192.168.1.10` | `192.168.1.10` |
| dst IP | `10.0.0.5` | `10.0.0.5` |

Host A nigdy nie poznaje adresu MAC serwera. Zna tylko MAC swojej bramy. Każdy fragment trasy ma więc własne wiązanie adresów i własne zapytanie ARP.

## 3. Protokół ARP (IPv4)

### 3.1. Rola i podstawowe informacje

ARP (RFC 826, 1982) działa na granicy warstwy łącza danych i sieciowej. Nie ma własnego nagłówka IP: komunikaty ARP są przenoszone **bezpośrednio w ramce Ethernet** z polem EtherType równym `0x0806`. Oznacza to, że ARP działa wyłącznie w obrębie jednej **domeny rozgłoszeniowej** (jednej sieci lokalnej) i nie przechodzi przez routery.

### 3.2. Przebieg wymiany: żądanie i odpowiedź

Załóżmy, że host A (`192.168.1.10`) chce wysłać dane do hosta B (`192.168.1.20`), a nie zna jego adresu MAC.

1. **ARP Request (żądanie).** Host A buduje ramkę o adresie docelowym **broadcast** `FF:FF:FF:FF:FF:FF` i wysyła pytanie: „Kto ma adres `192.168.1.20`? Odpowiedz pod `00:1A:2B:00:00:0A`”. Pole docelowego adresu sprzętowego (THA) jest w żądaniu wypełnione zerami, bo jest nieznane.
2. **Rozgłoszenie.** Przełącznik przekazuje ramkę broadcast na wszystkie porty (poza wejściowym), więc dociera do każdego hosta w sieci. Hosty, które nie mają szukanego adresu IP, ignorują pytanie (ale często zapamiętują wpis nadawcy).
3. **ARP Reply (odpowiedź).** Host B rozpoznaje własny adres IP i odpowiada **jednostkowo** (unicast) bezpośrednio do A: „`192.168.1.20` jest pod adresem `00:1A:2B:00:00:0B`”.
4. **Zapis w pamięci podręcznej.** A zapisuje parę (IP, MAC) w **tablicy ARP** i wysyła zbuforowany pakiet. Kolejne ramki do B nie wymagają już zapytania.

![ARP: zapytanie rozgłoszeniowe i odpowiedź jednostkowa](arp-zapytanie-odpowiedz.svg)

Warto zauważyć, że host B w momencie otrzymania żądania **uczy się** adresu MAC hosta A (z pól nadawcy), więc dodaje go do własnej tablicy. Dzięki temu odpowiedź nie wymaga kolejnego zapytania ARP w przeciwnym kierunku.

### 3.3. Format pakietu ARP

Pakiet ARP dla Ethernetu i IPv4 ma stałą długość **28 bajtów**.

![Format pakietu ARP](arp-format-pakietu.svg)

| Pole | Rozmiar | Wartość dla Ethernet/IPv4 | Znaczenie |
|---|---|---|---|
| Hardware Type (HTYPE) | 2 B | 1 | typ sieci łącza (1 = Ethernet) |
| Protocol Type (PTYPE) | 2 B | `0x0800` | protokół warstwy sieciowej (IPv4) |
| Hardware Length (HLEN) | 1 B | 6 | długość adresu sprzętowego (bajty) |
| Protocol Length (PLEN) | 1 B | 4 | długość adresu protokołu (bajty) |
| Operation (OPER) | 2 B | 1 lub 2 | 1 = żądanie, 2 = odpowiedź |
| Sender Hardware Address (SHA) | 6 B | MAC nadawcy | |
| Sender Protocol Address (SPA) | 4 B | IP nadawcy | |
| Target Hardware Address (THA) | 6 B | MAC celu | w żądaniu: `00:00:00:00:00:00` |
| Target Protocol Address (TPA) | 4 B | IP szukanego hosta | |

Ponieważ minimalne pole danych ramki Ethernet to 46 bajtów, a pakiet ARP ma 28, ramka jest uzupełniana **18 bajtami dopełnienia** (padding). Pełna ramka bez FCS ma więc 60 bajtów (14 B nagłówka + 46 B danych), a z FCS 64 bajty.

Pola HTYPE, PTYPE, HLEN i PLEN sprawiają, że ARP jest protokołem **ogólnym**: potrafi powiązać adresy innych par technologii (inne długości adresów). W praktyce niemal zawsze spotyka się wariant Ethernet/IPv4.

### 3.4. Tablica ARP (pamięć podręczna)

Wysyłanie zapytania przed każdym pakietem byłoby bardzo kosztowne, więc każdy host przechowuje **tablicę ARP**: listę znanych par adres IP – adres MAC. Wpisy są dwojakiego rodzaju:

| Rodzaj | Powstaje | Czas życia |
|---|---|---|
| dynamiczny | z odpowiedzi ARP (lub żądania) | ograniczony: od kilkudziesięciu sekund do godzin, zależnie od systemu |
| statyczny | ręcznie przez administratora | do restartu lub usunięcia (zależnie od systemu) |

Typowe czasy ważności wpisu dynamicznego: w systemach Linux i Windows wpis jest uznawany za aktualny przez kilkanaście do kilkudziesięciu sekund od ostatniego potwierdzenia, a potem weryfikowany lub usuwany; na routerach Cisco domyślny czas to **4 godziny**. Krótki czas ważności pozwala szybko reagować na zmiany (np. wymianę karty sieciowej), a długi zmniejsza ruch rozgłoszeniowy.

Polecenia do przeglądania i zarządzania tablicą:

| System | Wyświetlenie | Usunięcie wpisu | Wpis statyczny |
|---|---|---|---|
| Windows | `arp -a` | `arp -d 192.168.1.20` | `arp -s 192.168.1.20 00-1a-2b-00-00-0b` |
| Linux | `ip neigh show` (lub `arp -n`) | `ip neigh del 192.168.1.20 dev eth0` | `ip neigh add 192.168.1.20 lladdr 00:1a:2b:00:00:0b dev eth0 nud permanent` |
| Cisco IOS | `show ip arp` | `clear arp-cache` | `arp 192.168.1.20 001a.2b00.000b arpa` |

Przykładowy wynik na Linuksie:

```text
$ ip neigh show
192.168.1.1  dev eth0 lladdr 00:1a:2b:00:00:01 REACHABLE
192.168.1.20 dev eth0 lladdr 00:1a:2b:00:00:0b STALE
```

### 3.5. Tablica ARP a tablica adresów MAC przełącznika

Te dwie struktury bywają mylone, a pełnią zupełnie różne role.

| Cecha | Tablica ARP | Tablica adresów MAC (CAM) przełącznika |
|---|---|---|
| Gdzie się znajduje | host, router, urządzenie warstwy 3 | przełącznik warstwy 2 |
| Zawartość | adres IP → adres MAC | adres MAC → numer portu |
| Do czego służy | ustalenie MAC odbiorcy | ustalenie portu wyjściowego dla ramki |
| Jak powstaje | z komunikatów ARP | z adresów źródłowych odbieranych ramek |

Obie tablice współpracują: host A dzięki ARP zna MAC hosta B, a przełącznik dzięki własnej tablicy wie, na którym porcie ten MAC leży, i przesyła ramkę jednostkowo. Ramka rozgłoszeniowa ARP Request trafia na wszystkie porty, bo jej adres docelowy `FF:FF:FF:FF:FF:FF` nie występuje w tablicy MAC.

### 3.6. Szczególne odmiany ARP

**Gratuitous ARP (nieproszony).** Host wysyła ARP, w którym adres nadawcy i szukany adres IP są **identyczne** (pyta o własny adres). Nie oczekuje odpowiedzi. Zastosowania:

- ogłoszenie zmiany powiązania IP–MAC, aby aktualizować tablice sąsiadów (np. po zmianie karty);
- **przełączanie awaryjne** w klastrach i protokołach nadmiarowości bramy (VRRP, HSRP): nowy aktywny węzeł ogłasza, że przejął wspólny adres IP;
- wykrywanie konfliktu adresów IP: jeśli ktoś odpowie, adres jest zajęty.

**ARP Probe i wykrywanie konfliktów (RFC 5227).** Przed użyciem adresu IP host wysyła ARP Probe z adresem nadawcy `0.0.0.0` i pyta, kto ma ten adres. Brak odpowiedzi oznacza, że adres jest wolny. Po jego przyjęciu host ogłasza go komunikatem ARP Announcement. Mechanizm ten wykorzystują m.in. klienci DHCP.

**Proxy ARP (RFC 1027).** Router odpowiada na zapytania ARP **w imieniu** hostów z innej sieci, podając własny adres MAC. Host wysyłający zapytanie „myśli”, że cel jest w tej samej sieci, i przekazuje pakiet do routera. Stosowany bywa w starych sieciach z hostami o niepoprawną maską lub w niektórych połączeniach VPN. Wada: ukrywa błędy konfiguracji i powiększa tablice ARP.

**Reverse ARP (RARP) i jego następcy.** RARP (RFC 903) umożliwiał stacji bez dysku poznanie własnego adresu IP na podstawie adresu MAC. Dziś jest przestarzały, a jego zadanie przejęły protokoły **BOOTP** i **DHCP**.

## 4. Protokół NDP (IPv6)

### 4.1. Dlaczego IPv6 nie używa ARP

W IPv6 nie ma adresów rozgłoszeniowych (broadcast), więc ARP w dotychczasowej postaci nie mógłby działać. Funkcję wiązania adresów przejął protokół **NDP** (*Neighbor Discovery Protocol*, RFC 4861), zbudowany na komunikatach **ICMPv6**. Zamiast broadcastu wykorzystuje on **multicast**, dzięki czemu zapytanie trafia tylko do wybranej grupy hostów, a nie do wszystkich.

NDP realizuje znacznie więcej zadań niż ARP:

| Funkcja | Opis |
|---|---|
| rozpoznawanie adresów | wiązanie adresu IPv6 z adresem MAC (odpowiednik ARP) |
| wykrywanie routerów | hosty dowiadują się, gdzie jest brama |
| autokonfiguracja | pozyskiwanie prefiksu sieci i budowa adresu (SLAAC) |
| wykrywanie duplikatów adresów | DAD (*Duplicate Address Detection*) |
| sprawdzanie osiągalności | NUD (*Neighbor Unreachability Detection*) |
| przekierowania | router wskazuje lepszą trasę (Redirect) |

### 4.2. Pięć komunikatów NDP

| Komunikat | Typ ICMPv6 | Nadawca | Cel |
|---|---|---|---|
| Router Solicitation (RS) | 133 | host | prośba o ogłoszenie routerów |
| Router Advertisement (RA) | 134 | router | prefiks, brama, parametry sieci |
| Neighbor Solicitation (NS) | 135 | host | „Kto ma ten adres IPv6? Podaj MAC” (odpowiednik ARP Request) |
| Neighbor Advertisement (NA) | 136 | host | odpowiedź z adresem MAC (odpowiednik ARP Reply) |
| Redirect | 137 | router | wskazanie lepszego następnego przeskoku |

Wszystkie komunikaty NDP są wysyłane z polem **Hop Limit równym 255**. Odbiorca odrzuca pakiet, jeśli wartość jest mniejsza, ponieważ oznaczałoby to, że komunikat przeszedł przez router, a NDP ma być ściśle lokalny. To prosta ochrona przed atakami spoza łącza.

### 4.3. Adres węzła żądanego (solicited-node multicast)

Aby uniknąć rozgłaszania zapytania do wszystkich, każdy host IPv6 dołącza do specjalnej grupy multicast wyliczanej z jego adresu unicast. Jest to **adres węzła żądanego**:

$$ \text{ff02::1:ff00:0/104} \;+\; \text{ostatnie 24 bity adresu unicast} $$

Odpowiadający mu adres MAC multicast to `33:33:` dopisane do ostatnich 32 bitów adresu multicast IPv6.

![Adres solicited-node i odpowiadający mu adres MAC](ndp-solicited-node.svg)

**Przykład.** Dla adresu `2001:db8::1a2b:3c4d`:

1. Ostatnie 24 bity to `2b:3c4d` (czyli `2b:3c:4d`).
2. Adres solicited-node: `ff02::1:ff2b:3c4d`.
3. Adres MAC multicast: `33:33:ff:2b:3c:4d`.

Zapytanie NS trafia więc tylko do hostów, których adres kończy się na `2b:3c4d`. W praktyce jest to zwykle jeden host (lub bardzo niewiele). Pozostałe karty sieciowe odrzucają ramkę **na poziomie sprzętu**, bez angażowania procesora, co jest dużą zaletą w porównaniu z ARP, który odbiera każdy host w sieci.

### 4.4. Przebieg rozpoznawania adresu w IPv6

1. Host A chce wysłać dane do `2001:db8::1a2b:3c4d` i nie zna MAC tego hosta.
2. A wysyła **Neighbor Solicitation** pod adres solicited-node `ff02::1:ff2b:3c4d` (MAC `33:33:ff:2b:3c:4d`), zawierający własny adres warstwy łącza.
3. Host B (właściciel adresu) odpowiada jednostkowo komunikatem **Neighbor Advertisement** z własnym adresem MAC.
4. A zapisuje wpis w **Neighbor Cache** (odpowiednik tablicy ARP) i wysyła dane.

### 4.5. Pamięć podręczna sąsiadów i stany wpisów

W odróżnieniu od tablicy ARP, wpis w Neighbor Cache ma wyraźnie określony **stan**, a przejścia między stanami realizuje mechanizm NUD.

![Stany wpisu w pamięci podręcznej sąsiadów](ndp-stany-pamieci-sasiadow.svg)

| Stan | Znaczenie |
|---|---|
| INCOMPLETE | wysłano NS, czekamy na NA; adres MAC nieznany |
| REACHABLE | niedawno potwierdzono osiągalność sąsiada (domyślnie ok. 30 s) |
| STALE | czas REACHABLE minął; wpis jest używany, ale wymaga weryfikacji przy najbliższym użyciu |
| DELAY | wpis użyto; czeka 5 s na potwierdzenie z wyższej warstwy (np. odpowiedź TCP) |
| PROBE | wysyłane są unicastowe NS, aby potwierdzić osiągalność |

Jeśli w stanie PROBE nie nadejdzie odpowiedź po kilku próbach (domyślnie 3), wpis jest usuwany. Podejście to jest mniej kosztowne niż okresowe przepytywanie wszystkich sąsiadów: potwierdzeniem osiągalności bywa także zwykły ruch TCP.

Polecenia diagnostyczne:

| System | Polecenie |
|---|---|
| Windows | `netsh interface ipv6 show neighbors` |
| Linux | `ip -6 neigh show` |
| Cisco IOS | `show ipv6 neighbors` |

### 4.6. Wykrywanie duplikatów adresów (DAD)

Zanim host zacznie używać nowego adresu IPv6 (stan „tentative”), wysyła NS, w którym adres nadawcy to `::` (nieokreślony), a szukany adres to ten sprawdzany. Jeśli ktokolwiek odpowie, adres jest już zajęty i nie zostaje przypisany. To odpowiednik ARP Probe z IPv4.

### 4.7. Porównanie ARP i NDP

| Cecha | ARP (IPv4) | NDP (IPv6) |
|---|---|---|
| Protokół transportowy | bezpośrednio w ramce Ethernet (EtherType `0x0806`) | ICMPv6 w pakiecie IPv6 |
| Zapytanie | broadcast `FF:FF:FF:FF:FF:FF` | multicast solicited-node |
| Odbiera zapytanie | każdy host w sieci | tylko hosty z pasującą grupą |
| Odpowiedź | ARP Reply | Neighbor Advertisement |
| Wykrywanie duplikatów | ARP Probe | DAD |
| Wykrywanie routerów | brak (DHCP lub konfiguracja ręczna) | RS i RA |
| Sprawdzanie osiągalności | brak | NUD (stany wpisów) |
| Ochrona kryptograficzna | brak | opcjonalnie SEND |

## 5. Bezpieczeństwo wiązania adresów

### 5.1. Podatność ARP

ARP powstał w czasach, gdy zakładano zaufanie wszystkich uczestników sieci lokalnej. Protokół **nie ma uwierzytelniania**: host akceptuje każdą odpowiedź ARP, nawet taką, o którą nie pytał. Umożliwia to atak **ARP spoofing** (zatruwanie tablic ARP, *ARP poisoning*).

![ARP spoofing i metody obrony](arp-spoofing.svg)

**Przebieg ataku (Man-in-the-Middle).** Atakujący w tej samej sieci wysyła do ofiary fałszywe odpowiedzi ARP: „adres IP bramy ma adres MAC atakującego”, a do bramy: „adres IP ofiary ma adres MAC atakującego”. Od tej chwili cały ruch między ofiarą a bramą przechodzi przez atakującego, który może go podsłuchiwać, modyfikować lub blokować (atak na dostępność).

**Objawy** w tablicy ARP: kilka różnych adresów IP wskazuje ten sam adres MAC, albo adres MAC bramy nagle się zmienił. W Wireshark pomaga filtr `arp.duplicate-address-detected` oraz analiza częstości odpowiedzi ARP.

### 5.2. Metody ochrony

| Metoda | Opis | Poziom |
|---|---|---|
| **DHCP Snooping** | przełącznik uczy się, który port jest zaufany (serwer DHCP) i buduje tablicę powiązań IP–MAC–port | przełącznik |
| **Dynamic ARP Inspection (DAI)** | przełącznik odrzuca pakiety ARP niezgodne z tablicą DHCP Snooping | przełącznik |
| **Port security** | ogranicza liczbę i listę adresów MAC na porcie | przełącznik |
| **802.1X** | uwierzytelnianie urządzeń przed dopuszczeniem do sieci | przełącznik, serwer RADIUS |
| **Statyczne wpisy ARP** | dla krytycznych hostów (brama, serwery); nie skalują się w dużych sieciach | host |
| **Segmentacja (VLAN)** | mniejsze domeny rozgłoszeniowe ograniczają zasięg ataku | sieć |
| **Szyfrowanie ruchu** | TLS, SSH, VPN: przechwycony ruch jest nieczytelny | aplikacje |
| **Monitorowanie** | narzędzia wykrywające zmiany powiązań (np. arpwatch) | sieć |

### 5.3. Zagrożenia w IPv6 i obrona

NDP jest podatny na analogiczne ataki: **fałszywe Neighbor Advertisement** (odpowiednik ARP spoofingu) oraz **fałszywe Router Advertisement**, w którym atakujący ogłasza się routerem i przejmuje ruch. Mechanizmy obrony to:

- **RA Guard** (RFC 6105): przełącznik blokuje komunikaty RA na portach, do których nie są podłączone legalne routery;
- **DHCPv6 Guard**, **ND Inspection** i **Source Guard**: odpowiedniki DAI dla IPv6;
- **SEND** (*Secure Neighbor Discovery*, RFC 3971): kryptograficzne podpisywanie komunikatów NDP; rzadko wdrażane ze względu na złożoność.

## 6. Diagnostyka i praktyka

### 6.1. Typowa sekwencja zdarzeń przy pierwszym `ping`

Gdy host A pierwszy raz wykonuje `ping 192.168.1.20`:

1. Tablica ARP nie zawiera wpisu dla `192.168.1.20`, więc pierwszy pakiet ICMP jest wstrzymany.
2. A wysyła ARP Request (broadcast) i otrzymuje ARP Reply.
3. Wysyłany jest pakiet ICMP Echo Request w ramce z MAC hosta B.

Dlatego pierwszy `ping` do nowego hosta bywa nieco wolniejszy niż kolejne (kilka milisekund więcej) lub w skrajnym przypadku pierwszy pakiet zostaje zgubiony.

### 6.2. Obserwacja w analizatorze pakietów

W programie Wireshark przydatne filtry wyświetlania:

| Cel | Filtr |
|---|---|
| wszystkie komunikaty ARP | `arp` |
| tylko żądania | `arp.opcode == 1` |
| tylko odpowiedzi | `arp.opcode == 2` |
| komunikaty Neighbor Solicitation | `icmpv6.type == 135` |
| komunikaty Neighbor Advertisement | `icmpv6.type == 136` |
| komunikaty Router Advertisement | `icmpv6.type == 134` |

### 6.3. Najczęstsze problemy

| Objaw | Możliwa przyczyna | Co sprawdzić |
|---|---|---|
| host nie komunikuje się w sieci lokalnej, mimo poprawnego IP | brak odpowiedzi ARP (zapora, izolacja klientów Wi-Fi, błąd VLAN) | `arp -a`, wpis w stanie niekompletnym |
| przerywana łączność, „flapping” | konflikt adresów IP (dwa hosty z tym samym IP) | log systemowy o duplikacie, ARP Probe |
| zmiana adresu MAC bramy w tablicy | atak spoofing lub wymiana urządzenia | porównać z oczekiwanym MAC |
| brak komunikacji z siecią zewnętrzną | błędna brama domyślna, brak ARP dla bramy | `arp -a`, `ip route` |
| przeładowana sieć rozgłoszeniami | zbyt duża domena rozgłoszeniowa | segmentacja VLAN |

### 6.4. Dobre praktyki

1. Dziel sieć na rozsądnej wielkości podsieci (typowo do kilkuset hostów), aby ograniczyć ruch broadcast.
2. Na przełącznikach dostępowych włącz DHCP Snooping i Dynamic ARP Inspection.
3. Zabezpiecz porty (port security, 802.1X), szczególnie w miejscach publicznie dostępnych.
4. W IPv6 włącz RA Guard na portach użytkowników.
5. Dla krytycznych serwerów i bramy dopuszczaj statyczne wpisy lub monitoruj zmiany powiązań.
6. Stosuj szyfrowanie ruchu, nawet w sieci lokalnej.
7. Dokumentuj adresację (IPAM), aby szybko wykrywać nieautoryzowane urządzenia.

## 7. Podsumowanie

1. Adres IP identyfikuje host w sieci i jest hierarchiczny, a adres MAC identyfikuje kartę na łączu. Do wysłania ramki potrzebne są oba.
2. Host sprawdza maskę podsieci: dla odbiorcy lokalnego pyta o jego MAC, dla zdalnego o MAC bramy domyślnej.
3. Na każdym łączu zmieniają się adresy MAC, a adresy IP pozostają stałe (poza NAT).
4. ARP wysyła żądanie rozgłoszeniowe, a odpowiedź jednostkowa wraca do pytającego; wyniki trafiają do tablicy ARP.
5. Pakiet ARP ma 28 bajtów i jest przenoszony w ramce o EtherType `0x0806`.
6. Gratuitous ARP, ARP Probe i Proxy ARP to odmiany o szczególnych zastosowaniach.
7. W IPv6 rolę ARP przejmuje NDP: zapytania NS wysyłane są pod adres solicited-node (multicast), a wpisy mają stany (INCOMPLETE, REACHABLE, STALE, DELAY, PROBE).
8. ARP nie ma uwierzytelniania, co umożliwia ARP spoofing. Ochrona to DHCP Snooping, DAI, port security i szyfrowanie. W IPv6 dochodzi RA Guard.

## 8. Słowniczek pojęć

| Pojęcie | Znaczenie |
|---|---|
| Adres logiczny | adres IP, identyfikujący host w sieci |
| Adres fizyczny | adres MAC karty sieciowej, 48 bitów |
| Wiązanie adresów | odwzorowanie adresu logicznego na fizyczny |
| ARP | protokół wiązania adresów w IPv4 |
| NDP | protokół wykrywania sąsiadów w IPv6 |
| Tablica ARP | pamięć podręczna par IP–MAC w hoście |
| Neighbor Cache | pamięć podręczna sąsiadów w IPv6 |
| Brama domyślna | router, do którego host kieruje ruch spoza własnej sieci |
| Broadcast | adres rozgłoszeniowy, odbierany przez wszystkie hosty |
| Multicast | adres grupowy, odbierany przez wybraną grupę hostów |
| Gratuitous ARP | ARP bez pytania, ogłaszający własne powiązanie |
| Proxy ARP | odpowiedzi ARP routera w imieniu innej sieci |
| Solicited-node | adres multicast wyliczany z ostatnich 24 bitów adresu IPv6 |
| DAD | wykrywanie duplikatów adresów IPv6 |
| NUD | wykrywanie nieosiągalności sąsiada |
| ARP spoofing | atak polegający na fałszowaniu odpowiedzi ARP |
| DAI | Dynamic ARP Inspection, mechanizm ochrony przełącznika |
| DHCP Snooping | funkcja przełącznika budująca tablicę powiązań IP–MAC–port |
| RA Guard | blokowanie fałszywych komunikatów Router Advertisement |

## 9. Pytania kontrolne

1. Dlaczego do wysłania danych w sieci lokalnej nie wystarczy sam adres IP? Czym różnią się oba rodzaje adresów?
2. Jak host decyduje, czy do ramki wstawić MAC odbiorcy, czy MAC bramy domyślnej?
3. Które adresy (IP, MAC) zmieniają się, a które pozostają stałe, gdy pakiet przechodzi przez router?
4. Opisz przebieg wymiany ARP Request i ARP Reply, wskazując adresy docelowe obu ramek.
5. Jaką długość ma pakiet ARP dla Ethernetu i IPv4 i jakim EtherType jest oznaczany? Dlaczego ramka jest dopełniana?
6. Czym różni się tablica ARP od tablicy adresów MAC przełącznika?
7. Do czego służy Gratuitous ARP i ARP Probe? Podaj po jednym zastosowaniu.
8. Dlaczego IPv6 nie używa ARP? Wyjaśnij rolę adresu solicited-node i oblicz go dla adresu `2001:db8::5e6f:7a8b`.
9. Wymień stany wpisu w Neighbor Cache i opisz przejście z REACHABLE do usunięcia wpisu.
10. Na czym polega ARP spoofing i jakie dwie metody ochrony można wdrożyć na przełączniku?

## 10. Zadania obliczeniowe i praktyczne

**Zadanie 1.** Host `192.168.10.37/26` chce wysłać pakiety do `192.168.10.50`, `192.168.10.70` oraz `172.16.0.9`. Brama domyślna to `192.168.10.1`. Dla którego adresu host wyśle zapytanie ARP w każdym z trzech przypadków?

**Zadanie 2.** Oblicz adres solicited-node oraz odpowiadający mu adres MAC multicast dla `fe80::21a:2bff:fe3c:4d5e`.

**Zadanie 3.** Pakiet ARP ma 28 bajtów. Ile bajtów dopełnienia trzeba dodać w ramce Ethernet i ile bajtów ma ramka z FCS?

**Zadanie 4.** W tablicy ARP hosta pojawiły się wpisy: `192.168.1.1 → 66:66:66:00:00:66` oraz `192.168.1.10 → 66:66:66:00:00:66`. Co to sugeruje i jakie działania podejmiesz?

**Zadanie 5.** Przedstaw w tabeli wartości src MAC, dst MAC, src IP i dst IP na każdym z trzech łączy, gdy host A (`10.1.1.10`) wysyła dane do serwera (`10.3.3.30`) przez dwa routery R1 i R2 (podaj nazwy MAC symbolicznie, np. MAC-A, MAC-R1a).

### Klucz odpowiedzi

**Zadanie 1.** Maska `/26` to `255.255.255.192`, bloki po 64 adresy. Host `192.168.10.37` leży w zakresie `192.168.10.0–63`.
- `192.168.10.50` jest w tej samej sieci, więc ARP o `192.168.10.50`.
- `192.168.10.70` leży w zakresie `64–127`, czyli w innej sieci, więc ARP o bramę `192.168.10.1`.
- `172.16.0.9` jest w innej sieci, więc ARP o bramę `192.168.10.1`.

**Zadanie 2.** Adres kończy się grupami `fe3c:4d5e`, więc ostatnie 24 bity to `3c:4d:5e`. Adres solicited-node: `ff02::1:ff3c:4d5e`. Adres MAC multicast: `33:33:ff:3c:4d:5e`.

**Zadanie 3.** Minimalne pole danych to 46 B, więc dopełnienie wynosi 46 − 28 = **18 B**. Ramka: 14 B nagłówka + 46 B danych + 4 B FCS = **64 B**.

**Zadanie 4.** Dwa różne adresy IP (w tym brama) wskazują ten sam adres MAC, co jest typowym objawem **ARP spoofingu**: urządzenie `66:66:66:00:00:66` podszywa się pod bramę i pod hosta. Działania: zidentyfikować port przełącznika z tym MAC, odłączyć lub zablokować urządzenie, wyczyścić tablice ARP, włączyć DAI i DHCP Snooping, ewentualnie ustawić statyczny wpis bramy i zmienić hasła, jeśli ruch mógł być podsłuchiwany.

**Zadanie 5.**

| Łącze | src MAC | dst MAC | src IP | dst IP |
|---|---|---|---|---|
| A – R1 | MAC-A | MAC-R1a | `10.1.1.10` | `10.3.3.30` |
| R1 – R2 | MAC-R1b | MAC-R2a | `10.1.1.10` | `10.3.3.30` |
| R2 – serwer | MAC-R2b | MAC-S | `10.1.1.10` | `10.3.3.30` |

Adresy IP są takie same na wszystkich łączach (TTL maleje o 1 na każdym routerze), a adresy MAC zmieniają się na każdym łączu.
