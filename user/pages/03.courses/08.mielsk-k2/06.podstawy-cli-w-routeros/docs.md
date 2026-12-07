---
title: 'Podstawy CLI w RouterOS'
---

# Kompletny Przewodnik po MikroTik RouterOS (CLI)

System **MikroTik RouterOS** to niezwykle potężny, oparty na jądrze Linux system operacyjny przeznaczony do zarządzania ruchem sieciowym (obecnie rozwijany głównie w ramach gałęzi RouterOS v7). Choć większość początkujących administratorów korzysta z graficznego interfejsu **WinBox** lub **WebFig**, prawdziwa szybkość, automatyzacja i pełna kontrola nad urządzeniem kryją się w **CLI (Command Line Interface)**.

---
## Karta Pracy
[Karta Pracy](Karta-Pracy-MikroTik-RouterOS(CLI).docx)

## 1. Metody dostępu do CLI

Zanim zaczniesz wpisywać polecenia, musisz połączyć się z routerem. Możesz to zrobić na kilka sposobów:

1. **WinBox (Terminal):** Po zalogowaniu przez GUI kliknij przycisk **New Terminal** w menu po lewej stronie. Jest to najbezpieczniejsza metoda dla początkujących, ponieważ w razie błędu możesz skorzystać z funkcji *Safe Mode*.
2. **SSH (Secure Shell):** Zalecana metoda zdalna (szyfrowana).
   ```bash
   ssh admin@192.168.88.1 -p 2222
   ```
3. **Kabel konsolowy (Serial / RS232 / USB-to-Serial):** Niezbędny, gdy zablokujesz sobie dostęp po sieci (np. błędną regułą firewalla). Domyślna prędkość transmisji (baud rate) dla większości urządzeń MikroTik to **115200 bps** (dla starszych RouterBOARDów bywa to 9600).
4. **MAC-Telnet:** Specyficzny protokół MikroTika pozwalający na połączenie po warstwie 2 (adres MAC), nawet jeśli router nie ma skonfigurowanego adresu IP. Dostępny z poziomu WinBoxa lub innego routera MikroTik (`/tool mac-telnet AA:BB:CC:DD:EE:FF`).

---

## 2. Architektura i nawigacja w menu

CLI w RouterOS ma strukturę hierarchiczną (drzewiastą), przypominającą strukturę katalogów w systemie plików.

![Hierarchia drzewa poleceń w RouterOS CLI](cli_drzewo_polecen.svg)

### Podstawowe zasady nawigacji:
* `/` – powrót do głównego katalogu (root) z dowolnego miejsca.
* `..` – przejście o jeden poziom wyżej w hierarchii.
* `?` – wyświetlenie listy dostępnych poleceń oraz podmenu w bieżącej lokalizacji.
* `Tab` – automatyczne uzupełnianie nazw poleceń i parametrów (dwukrotne naciśnięcie wyświetla wszystkie pasujące opcje).

### Przykład nawigacji:
Możesz wejść do konkretnego podmenu i wykonywać tam operacje, lub wywołać pełną ścieżkę z poziomu głównego:

```routeros
# Sposób 1: Wejście do podmenu
/ip address
print
add address=192.168.10.1/24 interface=ether2

# Sposób 2: Wykonanie polecenia z poziomu głównego (root)
/ip address add address=192.168.10.1/24 interface=ether2
```

---

## 3. Uniwersalne polecenia (CRUD)

Niezależnie od tego, w jakim miejscu drzewa konfiguracji się znajdujesz (czy jest to firewall, routing, czy interfejsy), obowiązują te same podstawowe komendy:

| Polecenie | Opis działania | Przykład użycia |
| :--- | :--- | :--- |
| **`print`** | Wyświetla listę elementów i przypisuje im tymczasowe numery ID (`0`, `1`, `2`...). | `/interface print` |
| **`add`** | Dodaje nowy wpis do konfiguracji. | `/ip pool add name=dhcp_pool ranges=192.168.1.10-192.168.1.100` |
| **`set`** | Modyfikuje istniejący wpis. Wymaga podania ID lub użycia funkcji `find`. | `/interface set 0 name=WAN-ISP` |
| **`remove`** | Usuwa wybrany element. | `/ip address remove 1` |
| **`enable`** | Włącza wyłączony element. | `/interface enable ether2` |
| **`disable`** | Wyłącza element bez jego usuwania (oznacza flagą `X`). | `/ip firewall filter disable 3` |
| **`comment`** | Dodaje komentarz do reguły lub interfejsu (kluczowe dla porządku!). | `/ip address comment 0 "Glowny adres LAN"` |
| **`export`** | Generuje skrypt tekstowy z bieżącą konfiguracją danego działu. | `/ip firewall export` |
| **`move`** | Zmienia kolejność reguł (np. w firewallu lub kolejkach). | `/ip firewall filter move 5 0` |

> **Ważna uwaga o `print`:** Numery ID (np. `0`, `1`, `2`) są generowane dynamicznie w pamięci bieżącej sesji CLI. **Nigdy nie używaj numerów ID w skryptach!** Zawsze najpierw wykonaj `print` przed użyciem `set` lub `remove` ręcznie, a w skryptach używaj konstrukcji `[find ...]`.

### Zrozumienie flag przy poleceniu `print`
Gdy wpiszesz np. `/ip route print`, zobaczysz kolumnę z literami (flagami). Na górze zawsze znajduje się legenda, np.:
`Flags: D - dynamic; X - disabled, I - inactive, A - active; c - connect, s - static, H - hw-offloaded`
* **`X`** – wyłączony przez administratora.
* **`D`** – utworzony dynamicznie (np. przez klienta DHCP lub protokół routingu).
* **`I`** – nieaktywny (np. kabel jest odłączony od portu).
* **`A`** – aktywny i działający.
* **`H`** – *Hardware Offloaded* – ruch przetwarzany bezpośrednio przez układ przełączający (Switch Chip), bez obciążania procesora CPU.

---

## 4. Zaawansowane filtrowanie i funkcja `find`

W rozbudowanych konfiguracjach lista reguł firewalla czy adresów może mieć setki pozycji. Użyj parametru `where` oraz polecenia `find`.

```routeros
# Wyświetl tylko wyłączone reguły firewalla
/ip firewall filter print where disabled=yes

# Wyświetl adresy IP przypisane do konkretnego interfejsu
/ip address print where interface="ether1"

# Wyświetl szczegółowy widok (detail) w formie pionowej listy
/ip route print detail where active=yes

# Modyfikacja elementu bez znajomości jego ID (bezpieczne dla skryptów)
/interface ethernet set [find default-name=ether1] name="WAN" comment="Lacze glowne"

# Wyłączenie wszystkich reguł firewalla zawierających słowo "test" w komentarzu
/ip firewall filter disable [find comment~"test"]
```
*(Symbol `~` oznacza dopasowanie za pomocą wyrażeń regularnych).*

---

## 5. Przydatne skróty klawiszowe w CLI

* **`Ctrl + C`** – przerywa wykonywanie bieżącego polecenia (np. ciągłego pingu).
* **`Ctrl + X`** – **Włącza / wyłącza Safe Mode (Tryb Bezpieczny)**. Jeśli w trybie Safe Mode stracisz połączenie z routerem (np. odetniesz się firewallem), router automatycznie cofnie wszystkie zmiany wprowadzone od momentu włączenia tego trybu! Znak zachęty zmieni się na `[admin@MikroTik] <SAFE> >`.
* **`Ctrl + V`** – przełącza tryb *HotLock* (automatyczne uzupełnianie podczas pisania).
* **`Ctrl + L`** – czyści ekran terminala.
* **`Ctrl + A` / `Ctrl + E`** – przenosi kursor na początek / koniec linii.
* **`F1`** – kontekstowa pomoc w terminalu.

---

## 6. Podstawowa konfiguracja routera brzegowego (Krok po kroku)

Poniżej znajduje się kompletny zestaw komend potrzebny do uruchomienia podstawowego routera brzegowego od zera (po wykonaniu `/system reset-configuration no-defaults=yes`).

### Krok 1: Tożsamość urządzenia, czas i zabezpieczenie dostępu
```routeros
# Nadanie nazwy routerowi
/system identity set name="RTR-BIURO-01"

# Ustawienie strefy czasowej i synchronizacji NTP (kluczowe dla logów i certyfikatów!)
/system clock set time-zone-name=Europe/Warsaw
/system ntp client set enabled=yes servers=tempus1.gum.gov.pl,tempus2.gum.gov.pl

# Utworzenie nowego administratora i usunięcie domyślnego 'admin'
/user add name=netadmin group=full password="SuperSilneHaslo123!"
/user remove admin

# Wyłączenie nieużywanych usług dostępowych i zmiana portu SSH
/ip service disable telnet,ftp,www,api,api-ssl
/ip service set ssh port=2222
/ip service set winbox address=192.168.50.0/24
```

### Krok 2: Konfiguracja interfejsów i mostka (Bridge)
Załóżmy, że `ether1` to port WAN, a `ether2`, `ether3` i `ether4` mają tworzyć sieć lokalną LAN.

```routeros
# Zmiana nazw portów dla czytelności
/interface ethernet set [find default-name=ether1] name=ether1-WAN

# Utworzenie interfejsu Bridge dla sieci LAN
/interface bridge add name=bridge-LAN

# Dodanie portów do Bridge
/interface bridge port
add bridge=bridge-LAN interface=ether2
add bridge=bridge-LAN interface=ether3
add bridge=bridge-LAN interface=ether4
```

### Krok 3: Adresacja IP, DHCP i DNS
```routeros
# Pobranie adresu IP na porcie WAN z serwera DHCP operatora
/ip dhcp-client add interface=ether1-WAN disabled=no

# Przypisanie statycznego adresu IP dla sieci LAN
/ip address add address=192.168.50.1/24 interface=bridge-LAN comment="Brama LAN"

# Konfiguracja puli, sieci i serwera DHCP dla LAN
/ip pool add name=pool-LAN ranges=192.168.50.50-192.168.50.200
/ip dhcp-server network add address=192.168.50.0/24 gateway=192.168.50.1 dns-server=192.168.50.1,1.1.1.1
/ip dhcp-server add name=dhcp-LAN interface=bridge-LAN address-pool=pool-LAN disabled=no

# Włączenie serwera DNS na routerze (cache)
/ip dns set allow-remote-requests=yes servers=1.1.1.1,8.8.8.8
```

---

## 7. Zaawansowany Firewall (Filter, NAT, Address Lists, FastTrack)

Zrozumienie przepływu pakietów w RouterOS jest kluczowe. Trzy główne łańcuchy w `/ip firewall filter` to:
* **`input`** – ruch skierowany **bezpośrednio do samego routera** (np. połączenie SSH, WinBox, Ping na bramę, zapytania DNS do routera).
* **`forward`** – ruch przechodzący **przez router** (np. z sieci LAN do Internetu lub między podsieciami VLAN).
* **`output`** – ruch generowany **przez sam router** na zewnątrz (np. zapytania NTP, aktualizacje, ping z terminala routera).

![Przepływ pakietów przez łańcuchy Firewalla](firewall_przeplyw_pakietow.svg)

### Listy interfejsów (Interface Lists) i Listy adresów (Address Lists)
Zamiast pisać reguły dla każdego portu z osobna, grupujemy je w listy:

```routeros
# Tworzenie list interfejsów
/interface list add name=WAN
/interface list add name=LAN
/interface list member add list=WAN interface=ether1-WAN
/interface list member add list=LAN interface=bridge-LAN

# Tworzenie listy zaufanych adresów IP (np. do zdalnego zarządzania)
/ip firewall address-list
add list=ZAUFANE_IP address=192.168.50.0/24 comment="Siec lokalna"
add list=ZAUFANE_IP address=203.0.113.45 comment="Biuro zdalne"
```

### Kompletny, bezpieczny zestaw reguł Firewalla (SOHO / Enterprise)
```routeros
# 1. NAT (Maskarada) dla ruchu wychodzącego
/ip firewall nat add chain=srcnat out-interface-list=WAN action=masquerade comment="NAT wyjsciowy"

# 2. Przekierowanie portów (Destination NAT / Port Forwarding) - np. serwer WWW w LAN
/ip firewall nat add chain=dstnat in-interface-list=WAN protocol=tcp dst-port=8080 action=dst-nat to-addresses=192.168.50.10 to-ports=80 comment="Przekierowanie HTTP"

# 3. Reguły Filter - Łańcuch INPUT (ochrona routera)
/ip firewall filter
add chain=input connection-state=established,related,untracked action=accept comment="Akceptuj nawiazane"
add chain=input connection-state=invalid action=drop comment="Odrzuc bledne pakiety"
add chain=input protocol=icmp action=accept comment="Zezwol na Ping"
add chain=input src-address-list=ZAUFANE_IP action=accept comment="Dostep administracyjny tylko z listy ZAUFANE_IP"
add chain=input in-interface-list=LAN protocol=udp dst-port=53 action=accept comment="Zezwol na DNS z LAN"
add chain=input in-interface-list=LAN protocol=tcp dst-port=53 action=accept comment="Zezwol na DNS TCP z LAN"
add chain=input action=drop comment="Odrzuc cala reszte ruchu do routera"

# 4. Reguły Filter - Łańcuch FORWARD (ruch przez router)
/ip firewall filter
add chain=forward action=fasttrack-connection connection-state=established,related hw-offload=yes comment="FastTrack - przyspieszenie ruchu"
add chain=forward connection-state=established,related,untracked action=accept comment="Akceptuj nawiazane"
add chain=forward connection-state=invalid action=drop comment="Odrzuc bledne pakiety"
add chain=forward in-interface-list=LAN out-interface-list=WAN action=accept comment="Zezwol LAN na wyjscie do Internetu"
add chain=forward connection-nat-state=dstnat action=accept comment="Zezwol na przekierowane porty (DST-NAT)"
add chain=forward action=drop comment="Blokuj caly pozostaly ruch miedzy sieciami"
```
*(Uwaga: Funkcja **FastTrack** omija większość procesów jądra dla nawiązanych połączeń, zwiększając przepustowość routera nawet 3-5 krotnie, ale wyłącza dla tych połączeń działanie kolejek Simple Queues).*

---

## 8. Segmentacja sieci: Konfiguracja VLAN (Bridge VLAN Filtering)

Nowoczesny sposób konfiguracji VLAN w RouterOS (od wersji 6.41+) polega na wykorzystaniu jednego mostka (`bridge`) z włączoną funkcją `vlan-filtering=yes`. Zapewnia to wsparcie sprzętowe (*Hardware Offloading*) na wielu switchach MikroTik (seria CRS3xx, CRS5xx, RB5009, hAP ax2/ax3).

![Architektura Bridge VLAN Filtering](bridge_vlan_architektura.svg)

### Scenariusz:
* **VLAN 10 (Pracownicy):** `10.10.10.1/24` – port `ether2` jako port dostępowy (Access/Untagged).
* **VLAN 20 (Goście):** `10.10.20.1/24` – port `ether3` jako port dostępowy (Access/Untagged).
* **Port `ether4`:** Port **Trunk** (Tagged dla obu VLAN-ów, np. do Access Pointa Wi-Fi).

```routeros
# 1. Utworzenie interfejsów VLAN na moście (aby router mógł być dla nich bramą)
/interface vlan
add interface=bridge-LAN name=vlan10-Pracownicy vlan-id=10
add interface=bridge-LAN name=vlan20-Goscie vlan-id=20

# 2. Przypisanie adresów IP do interfejsów VLAN
/ip address
add address=10.10.10.1/24 interface=vlan10-Pracownicy
add address=10.10.20.1/24 interface=vlan20-Goscie

# 3. Konfiguracja portów w Bridge (ustawienie PVID dla portów dostępowych)
/interface bridge port
add bridge=bridge-LAN interface=ether2 pvid=10 frame-types=admit-only-untagged-and-priority-tagged
add bridge=bridge-LAN interface=ether3 pvid=20 frame-types=admit-only-untagged-and-priority-tagged
add bridge=bridge-LAN interface=ether4 frame-types=admit-only-vlan-tagged

# 4. Zdefiniowanie tablicy VLAN w Bridge (kto jest tagged, a kto untagged)
/interface bridge vlan
add bridge=bridge-LAN tagged=bridge-LAN,ether4 untagged=ether2 vlan-ids=10
add bridge=bridge-LAN tagged=bridge-LAN,ether4 untagged=ether3 vlan-ids=20

# 5. Włączenie filtrowania VLAN na moście (UWAGA: zrób to na końcu, najlepiej w Safe Mode!)
/interface bridge set bridge-LAN vlan-filtering=yes
```
*(Pamiętaj, że dla każdego nowego VLAN-u musisz także skonfigurować osobny serwer DHCP oraz dodać interfejsy `vlan10` i `vlan20` do listy `LAN`, aby miały dostęp do Internetu).*

---

## 9. Nowoczesny VPN: WireGuard (RouterOS v7)

WireGuard to ultraszybki, nowoczesny protokół VPN wbudowany bezpośrednio w jądro RouterOS v7.

```routeros
# 1. Utworzenie interfejsu WireGuard (klucze wygenerują się automatycznie)
/interface wireguard add name=wg-vpn listen-port=13231

# 2. Wyświetlenie klucza publicznego routera (będzie potrzebny na kliencie, np. w telefonie)
/interface wireguard print

# 3. Przypisanie adresacji IP dla tunelu VPN
/ip address add address=10.200.200.1/24 interface=wg-vpn

# 4. Dodanie klienta (Peer) - podajemy klucz publiczny wygenerowany na urządzeniu klienta
/interface wireguard peers add interface=wg-vpn public-key="KLUCZ_PUBLICZNY_KLIENTA_BASE64=" allowed-address=10.200.200.2/32 comment="Laptop Admina"

# 5. Otwarcie portu UDP 13231 na firewallu (łańcuch input)
/ip firewall filter add chain=input protocol=udp dst-port=13231 action=accept place-before=1 comment="Zezwol na WireGuard VPN"
```

---

## 10. Zarządzanie pasmem (QoS - Simple Queues)

Jeśli chcesz ograniczyć prędkość pobierania i wysyłania dla konkretnego urządzenia lub całej podsieci (np. sieci dla gości), użyj `Simple Queues`.

```routeros
# Ograniczenie prędkości dla pojedynczego adresu IP do 20 Mbps pobierania i 5 Mbps wysyłania
/queue simple add name="Limit-Gosc-PC" target=192.168.50.150/32 max-limit=5M/20M

# Ograniczenie prędkości dla całej podsieci VLAN 20 (Goście) do 50/50 Mbps
/queue simple add name="Limit-Cala-Siec-Gosci" target=10.10.20.0/24 max-limit=50M/50M
```
*(Składnia `max-limit` to zawsze **Upload/Download**, czyli `wysyłanie/pobieranie` z perspektywy klienta).*

---

## 11. Automatyzacja: Skrypty, Scheduler i Netwatch

RouterOS pozwala na pisanie własnych skryptów oraz reagowanie na zdarzenia w sieci.

### Netwatch (Monitorowanie dostępności hostów i reakcja na awarię)
Narzędzie `Netwatch` cyklicznie pinguje wskazany adres IP i uruchamia skrypt w przypadku utraty łączności (`down-script`) lub jej powrotu (`up-script`).

```routeros
# Wysyłanie wpisu do logów, gdy główny serwer DNS przestanie odpowiadać
/tool netwatch add host=8.8.8.8 interval=30s timeout=2s \
    down-script="/log error \"AWARIA LACZA: Brak odpowiedzi od 8.8.8.8\"" \
    up-script="/log warning \"LACZE PRZYWROCONE: 8.8.8.8 odpowiada\""
```

### Scheduler (Harmonogram zadań)
Pozwala na uruchamianie poleceń o określonej porze lub w stałych odstępach czasu (np. codzienna kopia zapasowa o 3:00 w nocy).

```routeros
# Codzienny automatyczny eksport konfiguracji o godzinie 03:00
/system scheduler add name="Auto-Export-Nocny" start-time=03:00:00 interval=1d \
    on-event="/export file=auto_backup_konfiguracji"
```

---

## 12. Diagnostyka zaawansowana i aktualizacja systemu

### Aktualizacja RouterOS i Firmware (RouterBOOT)
Aktualizacja w MikroTiku składa się z dwóch etapów: aktualizacji systemu operacyjnego oraz aktualizacji oprogramowania układowego płyty głównej (BIOS/RouterBOOT).

```routeros
# 1. Sprawdzenie dostępnych aktualizacji (kanał stable)
/system package update set channel=stable
/system package update check-for-updates

# 2. Pobranie i instalacja aktualizacji (router zrestartuje się automatycznie)
/system package update install

# 3. Po restarcie - sprawdzenie i aktualizacja firmware płyty głównej
/system routerboard print
/system routerboard upgrade
/system reboot
```

### Narzędzia diagnostyczne w CLI:
* **Ping z określonego interfejsu lub adresu źródłowego:**
  `/ping 8.8.8.8 src-address=192.168.50.1 count=5`
* **Traceroute:**
  `/tool traceroute 1.1.1.1`
* **Torch (analizator ruchu w czasie rzeczywistym – pokazuje kto i ile pasma zużywa):**
  `/tool torch interface=ether1-WAN src-address=0.0.0.0/0`
* **Packet Sniffer (zrzut pakietów do pliku `.pcap` dla programu Wireshark):**
  `/tool sniffer set file-name=przechwycone.pcap filter-interface=ether1-WAN`
  `/tool sniffer start` *(zatrzymanie: `/tool sniffer stop`)*
* **Podgląd tablicy połączeń (Connection Tracking):**
  `/ip firewall connection print where protocol="tcp"`
* **Sprawdzenie obciążenia CPU przez poszczególne procesy:**
  `/tool profile`

---

## 13. Zarządzanie kopiami zapasowymi (Backup vs Export)

W RouterOS istnieją dwa rodzaje kopii zapasowych, które pełnią zupełnie inne funkcje:

1. **Backup binarny (`.backup`):** Zawiera całą konfigurację, hasła użytkowników, klucze prywatne i certyfikaty. Przeznaczony do odtworzenia na **dokładnie tym samym** modelu urządzenia.
   ```routeros
   /system backup save name=kopia_pelna password=HasloDoBackupu
   # Odtworzenie:
   /system backup load name=kopia_pelna.backup password=HasloDoBackupu
   ```
2. **Eksport tekstowy (`.rsc`):** Czytelny dla człowieka skrypt z poleceniami CLI. Domyślnie nie zawiera haseł użytkowników ani kluczy prywatnych (w RouterOS v7 można dodać parametr `show-sensitive`). Idealny do przenoszenia konfiguracji między różnymi modelami urządzeń oraz do analizy zmian.
   ```routeros
   /export file=konfiguracja_tekstowa
   # Eksport wraz z hasłami i kluczami (RouterOS v7):
   /export show-sensitive file=konfiguracja_pelna
   # Odtworzenie na czystym routerze:
   /import file-name=konfiguracja_tekstowa.rsc
   ```