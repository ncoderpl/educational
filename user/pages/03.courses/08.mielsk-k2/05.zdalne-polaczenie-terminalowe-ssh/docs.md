---
title: 'Zdalne połaczenie terminalowe SSH'
---

## Karta Pracy

[Karta Pracy](karta-pracy-telnet-ssh.docx)

## Wprowadzenie

Router MikroTik umożliwia konfigurację z poziomu wiersza poleceń również **zdalnie** — bez fizycznego dostępu do urządzenia ani konieczności uruchamiania WinBoksa czy przeglądarki. Służą do tego dwa protokoły terminalowe, oba **domyślnie włączone** na nowym urządzeniu: **Telnet** oraz **SSH** (ang. *Secure Shell*).

Oba protokoły realizują dokładnie to samo zadanie — zdalny dostęp do wiersza poleceń routera — ale diametralnie różnią się pod względem bezpieczeństwa. Ta różnica jest na tyle istotna, że zasługuje na osobną, dogłębną analizę.

---

## 2.3. Telnet — wygoda okupiona brakiem bezpieczeństwa

### Jak działa i dlaczego jest ryzykowny

Telnet przesyła wszystkie dane — włącznie z loginem i hasłem administratora — **otwartym tekstem** (ang. *plain text*). Oznacza to, że każdy, kto przechwyci ruch sieciowy pomiędzy komputerem a routerem (atak typu *sniffing*, podsłuch w tej samej sieci lokalnej, przełącznik z portem monitorującym itp.), bez trudu odczyta dane logowania do urządzenia.

Z tego właśnie powodu — jak jednoznacznie podkreśla autor podręcznika — **protokołu Telnet należy unikać** w pracy z realnym sprzętem sieciowym. Mimo to warto wiedzieć, jak taką sesję zestawić — choćby po to, by rozpoznać ją w starszej dokumentacji, środowisku laboratoryjnym lub podczas pracy z urządzeniami, na których SSH z jakiegoś powodu nie jest dostępny.

![Telnet a SSH — ten sam cel, inny poziom bezpieczeństwa](telnet-vs-ssh-bezpieczenstwo.svg)

### Jak nawiązać połączenie Telnet

**Windows** — po zainstalowaniu klienta Telnet:

1. Wciskamy `Win+R`, a w oknie *Uruchom* wpisujemy `optionalfeatures`.
2. Zaznaczamy komponent **Klient Telnet** i zatwierdzamy instalację.
3. W wierszu poleceń wydajemy polecenie:

```
telnet <adres_IP_routera>
```

albo, w trybie interaktywnym:

```
telnet
open <adres_IP_routera>
```

**Linux** — klienta usługi instalujemy poleceniem:

```bash
sudo apt install telnetd
```

### PuTTY jako alternatywne narzędzie

Bardzo popularnym programem do zestawiania połączeń terminalowych jest darmowy **PuTTY** ([putty.org](https://www.putty.org/)). Oprócz sesji Telnet i SSH umożliwia on również nawiązanie połączenia **serialowego** — w ten sposób uzyskuje się np. łączność z konsolą routerów i przełączników Cisco.

Aby zestawić sesję Telnet w PuTTY:

1. W polu adresu wpisujemy adres IP routera.
2. Typ połączenia ustawiamy na **Other**.
3. Z rozwijanej listy wybieramy **Telnet**.

---

## 2.4. SSH — bezpieczny odpowiednik Telnetu

### Podstawowe połączenie

SSH realizuje to samo zadanie co Telnet, ale **szyfruje cały przesyłany ruch** — to właśnie czyni go znacznie bezpieczniejszą formą komunikacji.

Do połączenia możemy użyć:

- narzędzia **PuTTY**,
- wiersza poleceń systemu **Windows** (po instalacji klienta OpenSSH: *Ustawienia → Aplikacje → Funkcje opcjonalne → Wyświetl funkcje*),
- konsoli **Linux**, gdzie klient SSH jest zainstalowany domyślnie.

Polecenie nawiązujące połączenie ma postać:

```bash
ssh <nazwa_użytkownika>@<adres_IP_routera>
# np.
ssh admin@192.168.88.1
```

### Typowy problem: „Host key verification failed”

Przy pierwszym połączeniu z danym urządzeniem klient SSH prosi o zaakceptowanie jego **odcisku klucza** (ang. *fingerprint*). Odcisk ten zostaje zapisany w pliku `known_hosts`, znajdującym się w katalogu `\.ssh` wewnątrz folderu użytkownika (np. `C:\Users\luk\.ssh`), i jest powiązany z konkretnym **adresem IP**.

Jeśli pod tym samym adresem IP w innym czasie pracowało inne urządzenie (np. po reinstalacji systemu, wymianie routera czy zmianie przydziału z serwera DHCP), jego fingerprint będzie inny niż zapisany wcześniej. Klient SSH wykryje tę niezgodność i zablokuje połączenie komunikatem ostrzegawczym.

**Rozwiązanie:** należy usunąć z pliku `known_hosts` wpis dotyczący spornego adresu IP — kolejna próba połączenia zapisze nowy, aktualny odcisk klucza.

![Błąd „Host key verification failed” — skąd się bierze](known-hosts-problem.svg)

### Uwierzytelnianie parą kluczy — wyższy poziom bezpieczeństwa

Oprócz klasycznego logowania hasłem, SSH pozwala uwierzytelnić się za pomocą **pary kluczy**: prywatnego i publicznego. To rozwiązanie zalecane szczególnie w środowiskach produkcyjnych.

**Krok 1. Generowanie kluczy (PuTTY Key Generator)**

1. Uruchamiamy *PuTTYgen*, wybieramy typ klucza i jego długość (domyślnie RSA, 2048 bitów, to dobry punkt startu).
2. Poruszamy myszą nad oknem programu — to źródło losowych danych potrzebnych do wygenerowania klucza.
3. Klikamy **Generate**.

Opcjonalnie możemy ustawić:
- **Key passphrase** — dodatkowe hasło zabezpieczające sam plik klucza prywatnego (kolejna warstwa zabezpieczeń — użycie klucza nie wyklucza użycia hasła),
- **Key comment** — komentarz identyfikujący klucz.

Klikamy **Save public key** oraz **Save private key**. Uwaga na rozszerzenia:

| Typ klucza | Rozszerzenie |
|---|---|
| Publiczny | plik zapisuje się bez rozszerzenia — trzeba dopisać ręcznie `.pub` |
| Prywatny | `.ppk` |

**Krok 2. Import klucza publicznego do routera**

Plik klucza publicznego kopiujemy do pamięci routera — najprościej przez przeciągnięcie i upuszczenie go nad oknem aplikacji WinBox, albo przez zakładkę **Files → Upload**.

Następnie przechodzimy do **System → Users → SSH Keys → Import SSH Key**, wskazujemy nazwę użytkownika oraz plik klucza i klikamy **Import SSH Key**. Po imporcie plik klucza znika z listy plików routera — kolejny import wymaga ponownego skopiowania pliku.

Odpowiednik w terminalu:

```
user ssh-keys import public-key-file=id_rsa.pub
```

**Krok 3. Połączenie z użyciem klucza prywatnego**

W PuTTY wybieramy z menu po lewej **Auth/Credentials**, a w polu *Private keys file for authentication* wskazujemy plik klucza prywatnego. Kliknięcie **Open** inicjuje połączenie. Jeśli przy generowaniu klucza ustawiliśmy passphrase, zostaniemy o nie poproszeni.

### Alternatywa: ssh-keygen

Parę kluczy można też wygenerować narzędziem `ssh-keygen` (dostępnym po instalacji klienta SSH):

```bash
ssh-keygen
```

Kreator zadaje dwa pytania: o nazwę i lokalizację plików oraz opcjonalne hasło. Domyślnie pliki trafiają do katalogu `C:\Users\<nazwa_użytkownika>\.ssh`. Powstają dwa pliki:

- `id_rsa` — klucz **prywatny** (służy do zestawienia połączenia),
- `id_rsa.pub` — klucz **publiczny** (importujemy do routera dokładnie tak samo jak przy użyciu PuTTYgen).

---

## Telnet kontra SSH — zestawienie

| Kryterium | Telnet | SSH |
|---|---|---|
| Szyfrowanie ruchu | **brak** — dane otwartym tekstem | tak — pełne szyfrowanie sesji |
| Odporność na podsłuch (sniffing) | brak | wysoka |
| Domyślny stan na routerze | włączony | włączony |
| Weryfikacja tożsamości urządzenia | brak mechanizmu | odcisk klucza (fingerprint) + `known_hosts` |
| Uwierzytelnianie parą kluczy | niedostępne | dostępne (RSA, opcjonalnie z passphrase) |
| Narzędzia | wiersz poleceń, PuTTY | wiersz poleceń, PuTTY |
| Zalecane zastosowanie | wyłącznie laboratoria/testy | zdalna administracja produkcyjna |

### Dlaczego to nie jest wybór „kwestii gustu”

Różnica między tymi protokołami to nie kwestia wygody czy przyzwyczajenia administratora — to różnica między **jawnym ujawnieniem danych logowania** każdemu, kto znajdzie się na trasie pakietów, a **w pełni poufną sesją**, której podsłuchanie w praktyce nic nie daje atakującemu (widzi jedynie nieczytelny szyfrogram). W kontekście urządzenia, które zarządza całym ruchem sieciowym (a takim jest router), to różnica krytyczna.

---

## Podsumowanie

Telnet i SSH realizują to samo zadanie — zdalny dostęp do terminala RouterOS — ale różnią się fundamentalnie pod względem bezpieczeństwa. Telnet, mimo prostoty konfiguracji, przesyła dane jawnym tekstem i nie powinien być używany poza środowiskiem testowym. SSH, dzięki szyfrowaniu całej sesji oraz możliwości uwierzytelniania parą kluczy, jest standardem w profesjonalnej, zdalnej administracji urządzeniami sieciowymi — a jego dodatkowe mechanizmy (weryfikacja fingerprintu, opcjonalne passphrase) jeszcze bardziej podnoszą poziom ochrony.

---

## 10 pytań kontrolnych

1. Jakie dwa protokoły terminalowe są domyślnie włączone na routerze MikroTik i czym fundamentalnie się różnią pod względem bezpieczeństwa?
2. Dlaczego protokół Telnet uznaje się za niebezpieczny i w jakich sytuacjach mimo to warto znać sposób jego konfiguracji?
3. Jak zainstalować klienta Telnet w systemie Windows i jakim poleceniem nawiązuje się nim połączenie z routerem?
4. Jaką dodatkową funkcję (poza Telnet i SSH) oferuje narzędzie PuTTY?
5. Jakiego polecenia używa się do nawiązania połączenia SSH z routerem w wierszu poleceń?
6. Co oznacza błąd „Host key verification failed” i w jakim pliku przechowywane są odciski kluczy (fingerprinty) wcześniej zaakceptowanych urządzeń?
7. W jaki sposób rozwiązuje się problem niezgodności odcisku klucza SSH po podmianie urządzenia pod tym samym adresem IP?
8. Opisz krok po kroku proces generowania pary kluczy SSH za pomocą narzędzia PuTTY Key Generator.
9. Jakie rozszerzenia plików otrzymują odpowiednio klucz publiczny i klucz prywatny wygenerowany w PuTTYgen?
10. Jakim poleceniem terminala importuje się klucz publiczny SSH do pamięci routera, i jakie są dwa sposoby skopiowania pliku klucza do routera z poziomu WinBoksa?
