---
title: 'Definiowanie struktur DDL'
published: true
---


## 1. Wprowadzenie do definiowania struktur danych (DDL) w MySQL

Język **DDL** (*Data Definition Language*) umożliwia deklaratywne opisywanie przestrzeni bazodanowych, tabel, kolumn, typów danych oraz więzów integralności. W systemie **MySQL** proces tworzenia obiektów schematu łączy warstwę analizy składniowej i słownika danych (*Data Dictionary*) z fizyczną alokacją przestrzeni i struktur indeksowych w silniku pamięci masowej (domyślnie **InnoDB**).

Każda instrukcja tworząca obiekty schematu (`CREATE DATABASE`, `CREATE TABLE`, `CREATE TEMPORARY TABLE`) wymusza w MySQL **niejawne zatwierdzenie bieżącej transakcji** (*implicit commit*), co ma istotne znaczenie przy projektowaniu migracji schematu oraz skryptów inicjalizacyjnych.

![Architektura tworzenia bazy danych i tabeli w MySQL InnoDB](g2.png)

## 2. Instrukcja `CREATE DATABASE` (oraz `CREATE SCHEMA`)

W systemie MySQL polecenia `CREATE DATABASE` oraz `CREATE SCHEMA` są ze sobą w pełni równoważne składniowo i semantycznie. Tworzą one nowy katalog logiczny w instancji serwera, przechowujący definicje obiektów oraz domyślne ustawienia kodowania znaków i reguł porównywania (*collation*).

### Składnia i kluczowe opcje

```sql
CREATE DATABASE [IF NOT EXISTS] nazwa_bazy
    [[DEFAULT] CHARACTER SET nazwa_kodowania]
    [[DEFAULT] COLLATE nazwa_reguly_porownywania];
```

- **`IF NOT EXISTS`:** Chroni skrypt przed przerwaniem, jeśli baza o wskazanej nazwie już istnieje (zamiast błędu zgłaszane jest ostrzeżenie).
- **`CHARACTER SET`:** Określa domyślny zestaw znaków dla bazy oraz dla nowo tworzonych w niej tabel, gdy nie podano go na poziomie tabeli lub kolumny. W nowoczesnych systemach standardem jest `utf8mb4` (pełna obsługa Unicode, w tym znaków spoza podstawowej płaszczyzny wielojęzycznej BMP, np. emoji czy rzadkich znaków matematycznych).
- **`COLLATE`:** Definiuje reguły sortowania i porównywania ciągów znaków (np. uwzględnianie lub pomijanie wielkości liter — `ci` oznacza *case-insensitive*, `cs` — *case-sensitive*, `bin` — porównywanie binarne).

```sql
CREATE DATABASE IF NOT EXISTS uczelnia_db
    DEFAULT CHARACTER SET utf8mb4
    DEFAULT COLLATE utf8mb4_polish_ci;

USE uczelnia_db;
```

**Uwaga inżynierska:** Wybór spójnego kodowania `utf8mb4` już na etapie `CREATE DATABASE` ogranicza ryzyko błędów konwersji, obcinania znaków oraz problemów z indeksowaniem kolumn tekstowych podczas łączeń (`JOIN`) i porównań.

---

## 3. Instrukcja `CREATE TABLE` i architektura tabeli w InnoDB

Instrukcja `CREATE TABLE` definiuje strukturę relacji: listę kolumn z typami danych, atrybuty kolumn, więzy integralności (*constraints*), indeksy oraz parametry silnika pamięci masowej i kodowania.

### Składnia i przykład definicji tabeli

```sql
CREATE [TEMPORARY] TABLE [IF NOT EXISTS] [nazwa_bazy.]nazwa_tabeli (
    definicja_kolumny_lub_wiezu,
    ...
) [ENGINE = nazwa_silnika]
  [DEFAULT CHARACTER SET nazwa_kodowania]
  [DEFAULT COLLATE nazwa_reguly_porownywania];
```

```sql
CREATE TABLE wydzialy (
    id_wydzialu INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    kod_wydzialu VARCHAR(16) NOT NULL,
    nazwa_wydzialu VARCHAR(150) NOT NULL,
    budynek VARCHAR(40) NOT NULL DEFAULT 'Budynek Główny',
    aktywny BOOLEAN NOT NULL DEFAULT TRUE,
    CONSTRAINT uq_wydzialy_kod UNIQUE (kod_wydzialu),
    CONSTRAINT uq_wydzialy_nazwa UNIQUE (nazwa_wydzialu)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_polish_ci;
```

### Jak InnoDB przechowuje utworzoną tabelę?
1. **Słownik danych (*Data Dictionary*):** Metadane tabeli, kolumn, typów i więzów zapisywane są w transakcyjnym słowniku danych MySQL 8.
2. **Przestrzeń tabel (*tablespace*):** W typowej konfiguracji (`innodb_file_per_table = ON`) dane i indeksy tabeli trafiają do dedykowanego pliku `.ibd`.
3. **Indeks klastrowany (*clustered index*):** W silniku InnoDB każda tabela jest zorganizowana jako drzewo $B^+$ według klucza głównego (`PRIMARY KEY`), a węzły liściowe przechowują bezpośrednio pełne rekordy wierszy.

---

## 4. Tabele tymczasowe (`TEMPORARY TABLE`)

Tabela tymczasowa tworzona za pomocą `CREATE TEMPORARY TABLE` jest obiektem widocznym **wyłącznie w obrębie bieżącej sesji (połączenia)**, w której została utworzona.

### Najważniejsze własności `TEMPORARY TABLE`
- **Izolacja sesyjna:** Dwie różne sesje mogą utworzyć tabele tymczasowe o tej samej nazwie bez konfliktu między sobą.
- **Przesłanianie nazw:** Jeśli w danej bazie istnieje zwykła tabela o nazwie `raport_temp`, to w ramach sesji z utworzoną tabelą tymczasową `CREATE TEMPORARY TABLE raport_temp ...` odwołania do `raport_temp` kierują do tabeli tymczasowej (dopóki nie zostanie usunięta lub sesja się nie zakończy).
- **Cykl życia i automatyczne sprzątanie:** Tabela tymczasowa jest automatycznie usuwana po zakończeniu sesji (rozłączeniu klienta), a także może zostać jawnie usunięta poprzez `DROP TEMPORARY TABLE [IF EXISTS] nazwa_tabeli;`.
- **Zastosowania akademickie i praktyczne:** Przechowywanie wyników pośrednich wieloetapowych zapytań, wstępne czyszczenie i walidacja danych wsadowych (*staging*) przed zasileniem tabel docelowych, testy algorytmów na wydzielonym podzbiorze danych.

```sql
CREATE TEMPORARY TABLE tmp_studenci_stypendium (
    id_studenta BIGINT UNSIGNED PRIMARY KEY,
    srednia_ocen DECIMAL(3,2) NOT NULL,
    kwalifikuje_sie BOOLEAN NOT NULL DEFAULT FALSE
) ENGINE=InnoDB;

INSERT INTO tmp_studenci_stypendium (id_studenta, srednia_ocen, kwalifikuje_sie)
SELECT id_studenta, 4.65, TRUE
FROM studenci
WHERE rok_studiow >= 2;

SELECT * FROM tmp_studenci_stypendium;

DROP TEMPORARY TABLE IF EXISTS tmp_studenci_stypendium;
```

**Uwaga dotycząca `DROP TABLE` a `DROP TEMPORARY TABLE`:** W skryptach zaleca się stosowanie `DROP TEMPORARY TABLE IF EXISTS ...`, aby jawnie zaznaczyć intencję usunięcia tabeli tymczasowej (zwykłe `DROP TABLE` bez `TEMPORARY` również usunie tabelę tymczasową, jeśli w bieżącej bazie nie ma zwykłej tabeli o tej samej nazwie, ale jawne `TEMPORARY` zwiększa czytelność i bezpieczeństwo kodu).

---

## 5. Atrybuty kolumn w definicji tabeli

Atrybuty kolumn doprecyzowują zachowanie wartości przechowywanych w poszczególnych kolumnach oraz wymuszają reguły spójności na poziomie silnika bazy danych.

![Atrybuty kolumn](g1.png)

### 5.1. `PRIMARY KEY` (klucz główny)
Klucz główny jednoznacznie identyfikuje każdy rekord w tabeli. W definicji tabeli może istnieć **wyłącznie jeden** `PRIMARY KEY` (choć może być złożony z wielu kolumn).
- Wartości w kolumnach klucza głównego muszą być **unikalne** oraz **niepuste (`NOT NULL`)** — w MySQL kolumny wchodzące w skład `PRIMARY KEY` są traktowane jako `NOT NULL` nawet wtedy, gdy nie dopisano tego jawnie.
- W silniku **InnoDB** klucz główny pełni rolę **indeksu klastrowanego** (*clustered index*): określa fizyczny porządek rekordów w strukturze drzewa $B^+$ i jest dołączany do każdego indeksu drugorzędnego w tej tabeli. Dlatego warto wybierać klucze główne możliwie zwarte, stabilne i rzadko modyfikowane.

### 5.2. `NOT NULL`
Atrybut `NOT NULL` zabrania przechowywania wartości `NULL` (nieznanej lub nieokreślonej) w danej kolumnie.
- Zapobiega niejednoznaczności danych w kolumnach wymaganych domenowo (np. numer albumu, nazwa wydziału, kwota zamówienia).
- W trybie ścisłym (*strict SQL mode*, domyślnym we współczesnym MySQL) próba wstawienia `NULL` do kolumny `NOT NULL` bez odpowiedniego domyślnego zachowania kończy się błędem (`ERROR 1048`).

### 5.3. `AUTO_INCREMENT`
Atrybut `AUTO_INCREMENT` zleca silnikowi bazy danych automatyczne generowanie kolejnych wartości liczbowych dla kolumny całkowitej podczas wstawiania nowych wierszy, gdy wartość nie została jawnie podana (lub podano `NULL` / `0` w zależności od trybu SQL).
- Kolumna `AUTO_INCREMENT` musi być zdefiniowana jako klucz (`PRIMARY KEY` lub `UNIQUE INDEX`).
- W jednej tabeli może występować **tylko jedna** kolumna z atrybutem `AUTO_INCREMENT`.
- W InnoDB licznik `AUTO_INCREMENT` jest utrzymywany w pamięci i aktualizowany przy alokacji wartości; wartości zużyte przez wycofane transakcje (`ROLLBACK`) zazwyczaj nie są zwracane, co zapewnia brak kolizji identyfikatorów w środowisku współbieżnym.

### 5.4. `UNIQUE`
Atrybut lub więz `UNIQUE` wymusza, aby w obrębie kolumny (lub zestawu kolumn przy kluczu unikalnym złożonym) nie powtarzały się dwie różne wartości niepuste.
- W systemie MySQL indeks unikalny **dopuszcza wielokrotne występowanie wartości `NULL`**, ponieważ w logice relacyjnej wartość `NULL` oznacza brak wartości, a nie konkretną wartość równą innej wartości `NULL`.
- Pod spodem MySQL tworzy dla więzu `UNIQUE` indeks unikalny (np. w strukturze drzewa $B^+$ w InnoDB).

### 5.5. `DEFAULT`
Klauzula `DEFAULT` określa wartość domyślną przypisywaną kolumnie w sytuacji, gdy instrukcja `INSERT` pomija tę kolumnę (lub jawnie używa słowa kluczowego `DEFAULT`).
- Pozwala upraszczać zapytania `INSERT` i zapewniać spójny stan początkowy rekordów (np. `DEFAULT TRUE`, `DEFAULT 0`, `DEFAULT 'Budynek Główny'`).
- W nowszych wersjach MySQL (8.0+) obsługiwane są również domyślne wyrażenia w nawiasach, np. `DEFAULT (CURRENT_DATE)` lub `DEFAULT (UUID())`, w zależności od typu kolumny i kontekstu.

### Przykład łącznego użycia atrybutów kolumn

```sql
CREATE TABLE zapisy_na_przedmioty (
    id_zapisu BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    id_studenta BIGINT UNSIGNED NOT NULL,
    kod_przedmiotu VARCHAR(20) NOT NULL,
    status_zapisu VARCHAR(20) NOT NULL DEFAULT 'ZAPISANY',
    uwagi VARCHAR(255) NULL DEFAULT NULL,
    CONSTRAINT uq_student_przedmiot UNIQUE (id_studenta, kod_przedmiotu)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_polish_ci;
```

---

## 6. Dobre praktyki projektowe i akademickie

1. **Świadomie wybieraj `PRIMARY KEY`:** W InnoDB klucz główny to indeks klastrowany; krótki, stabilny klucz (np. `BIGINT UNSIGNED AUTO_INCREMENT` lub przemyślany klucz naturalny/złożony) zmniejsza narzut pamięciowy w indeksach drugorzędnych.
2. **Stosuj `NOT NULL` i `DEFAULT` tam, gdzie ma to sens domenowy:** Ogranicza to liczbę przypadków brzegowych z `NULL` w logice aplikacji i zapytań analitycznych.
3. **Nie nadużywaj `UNIQUE` na kolumnach, które mogą zmieniać unikalność:** Upewnij się, że wymóg unikalności wynika z reguł biznesowych, a nie z chwilowego stanu danych.
4. **Wykorzystuj `TEMPORARY TABLE` z rozwagą:** Idealne do izolowanych obliczeń w sesji, ale należy pamiętać o ich życiu w ramach połączenia oraz o narzucie pamięciowym/dyskowym przy dużych wolumenach danych.
5. **Ujednolicaj kodowanie znaków (`utf8mb4`):** Ustawiaj je na poziomie bazy danych oraz tabel, aby uniknąć niejawnych konwersji i problemów z porównywaniem napisów.
