---
autoseo:
    enabled: 1
title: 'Modyfikacja struktur DDL'
---

## 1. Wprowadzenie do języka DDL i architektury modyfikacji schematu

Język **DDL** (*Data Definition Language*) stanowi podzbiór języka SQL odpowiedzialny za definiowanie, modyfikację oraz usuwanie struktur logicznych i fizycznych schematu bazy danych (tabel, indeksów, więzów integralności, przestrzeni tabel). W systemie MySQL operacje DDL są silnie powiązane z warstwą **silnika pamięci masowej** (*storage engine*), przede wszystkim z domyślnym silnikiem **InnoDB**.

W przeciwieństwie do wielu innych systemów relacyjnych, w MySQL instrukcje DDL często wiążą się z niejawym zatwierdzaniem transakcji (*implicit commit*), przebudową struktur fizycznych (np. drzew $B^+$) lub aktualizacją metadanych w słowniku danych (*Data Dictionary*).

![Schemat cyklu operacji DDL w MySQL InnoDB](Indeksowanie.png)

---

## 2. Zmiana i usuwanie struktur tabel: `ALTER TABLE`, `DROP TABLE`, `TRUNCATE TABLE`

### 2.1. `ALTER TABLE` — ewolucja schematu relacyjnego

Instrukcja `ALTER TABLE` umożliwia modyfikację definicji istniejącej tabeli bez konieczności ręcznego odtwarzania jej zawartości przez programistę. W ramach jednej instrukcji można łączyć wiele klauzul (np. dodawanie kolumn, modyfikację typów, zakładanie i usuwanie więzów czy indeksów), co często ogranicza liczbę przebudów struktury fizycznej.

#### Najważniejsze operacje w `ALTER TABLE` (MySQL 8.x):
- **Dodawanie i usuwanie kolumn:** `ADD COLUMN ... [FIRST | AFTER kolumna]`, `DROP COLUMN nazwa_kolumny`.
- **Zmiana definicji kolumn:** `MODIFY COLUMN` (zmiana typu/atrybutów bez zmiany nazwy) oraz `CHANGE COLUMN` (zmiana nazwy i definicji) lub `RENAME COLUMN` (zmiana wyłącznie nazwy kolumny).
- **Zmiana nazwy tabeli:** `RENAME TO nowa_nazwa`.
- **Zarządzanie więzami i wartościami domyślnymi:** `ADD CONSTRAINT`, `DROP CONSTRAINT`, `DROP PRIMARY KEY`, `DROP FOREIGN KEY`, `ALTER COLUMN ... SET DEFAULT / DROP DEFAULT`.

```sql
CREATE TABLE studenci (
    id_studenta BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    nr_albumu VARCHAR(20) NOT NULL,
    nazwisko VARCHAR(100) NOT NULL,
    data_urodzenia DATE NULL,
    rok_studiow TINYINT UNSIGNED NOT NULL DEFAULT 1,
    CONSTRAINT uq_studenci_album UNIQUE (nr_albumu),
    CONSTRAINT chk_studenci_rok CHECK (rok_studiow BETWEEN 1 AND 6)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_polish_ci;

-- Ewolucja schematu w jednej instrukcji DDL
ALTER TABLE studenci
    ADD COLUMN email VARCHAR(150) NULL AFTER nazwisko,
    MODIFY COLUMN nazwisko VARCHAR(120) NOT NULL,
    ADD COLUMN aktywny BOOLEAN NOT NULL DEFAULT TRUE,
    ADD CONSTRAINT uq_studenci_email UNIQUE (email);
```

#### Algorytmy (`ALGORITHM`) i tryby blokowania (`LOCK`) w InnoDB
MySQL pozwala wskazać preferowany algorytm wykonania `ALTER TABLE`:
1. **`INSTANT`** — modyfikacja wyłącznie metadanych w słowniku danych (np. dodanie kolumny na końcu tabeli z wartością domyślną). Czas wykonania jest bliski $O(1)$, niezależnie od liczby wierszy $n$.
2. **`NOCOPY`** — zmiana odbywa się bez przebudowy i kopiowania danych wierszy (np. zmiana nazwy kolumny, zmiana rozmiaru `VARCHAR` w obrębie tego samego bajtowego prefiksu długości).
3. **`INPLACE`** — modyfikacja realizowana bezpośrednio na strukturach tabeli/indeksów w silniku InnoDB bez tworzenia pełnej kopii tabeli, choć może wymagać przebudowy indeksu lub chwilowego blokowania zapisu.
4. **`COPY`** — utworzenie nowej tabeli tymczasowej, skopiowanie wszystkich $n$ wierszy (złożoność czasowa $O(n)$), przełączenie struktur i usunięcie starej tabeli.

Tryby blokowania `LOCK` określają dopuszczalny poziom współbieżności: `DEFAULT`, `NONE` (brak blokowania odczytu i zapisu, jeśli operacja na to pozwala), `SHARED` (blokada odczytu, brak zapisu) oraz `EXCLUSIVE` (pełna blokada).

---

### 2.2. `DROP TABLE` — trwałe usunięcie struktury i danych

Instrukcja `DROP TABLE` usuwa definicję tabeli ze słownika danych MySQL, usuwa powiązane z nią obiekty metadanych/statystyk oraz zwalnia pliki przestrzeni tabel (np. plik `.ibd` w trybie `innodb_file_per_table`). Operacja jest **nieodwracalna** z poziomu standardowego `ROLLBACK` (wymaga odtworzenia z kopii zapasowej lub *point-in-time recovery* na bazie *binary log*).

```sql
DROP TABLE IF EXISTS archiwum_sesji;

-- Usunięcie wielu tabel jednocześnie
DROP TABLE IF EXISTS oceny_tymczasowe, logi_importu;
```

**Kluczowe aspekty akademickie i praktyczne:**
- **Więzy klucza obcego (`FOREIGN KEY`):** Jeżeli na usuwaną tabelę wskazuje klucz obcy z innej tabeli, `DROP TABLE` zakończy się błędem integralności referencyjnej (chyba że uprzednio usunięto więzy klucza obcego lub wyłączono chwilowo kontrolę `SET FOREIGN_KEY_CHECKS = 0`, co należy stosować z dużą ostrożnością, aby nie naruszyć spójności bazy).
- **Wartość `IF EXISTS`:** Zapobiega przerwaniu skryptów migracyjnych w przypadku, gdy tabela już nie istnieje.

---

### 2.3. `TRUNCATE TABLE` — szybkie opróżnienie zawartości tabeli

Instrukcja `TRUNCATE TABLE` usuwa **wszystkie wiersze** z tabeli, zachowując jej strukturę, kolumny, indeksy oraz więzy integralności. W MySQL pod maską `TRUNCATE TABLE` działa semantycznie jak para `DROP TABLE` i `CREATE TABLE` (odtworzenie pustej struktury), co odróżnia ją od `DELETE FROM tabela` bez klauzuli `WHERE`.

```sql
TRUNCATE TABLE logi_zdarzen;
```

**Porównanie `TRUNCATE TABLE`, `DELETE` (bez `WHERE`) oraz `DROP TABLE`:**

| Kryterium | `TRUNCATE TABLE` | `DELETE` (bez `WHERE`) | `DROP TABLE` |
| :--- | :--- | :--- | :--- |
| **Kategoria SQL** | DDL | DML | DDL |
| **Struktura tabeli** | Zachowana | Zachowana | Usunięta |
| **Wiersze w tabeli** | Wszystkie usunięte | Wszystkie usunięte | Brak (tabela nie istnieje) |
| **Licznik `AUTO_INCREMENT`** | Resetowany do wartości początkowej (zwykle `1`) | Zwykle bez resetowania | Tabela usunięta |
| **Wyzwalacze (`TRIGGERS`)** | Nie są uruchamiane | Uruchamiane dla usuwanych wierszy | Nie dotyczy |
| **Dziennik undo / transakcyjność** | Niejawny `COMMIT`; brak wycofania pojedynczych wierszy w standardowej transakcji | Rejestrowany w *undo log*; podlega `ROLLBACK` (dla InnoDB) | Niejawny `COMMIT`; brak prostego `ROLLBACK` |
| **Złożoność i zasoby** | Bardzo szybka (dealokacja stron/pliku `.ibd`) | Wolniejsza przy dużych tabelach (przeglądanie/oznaczanie rekordów i logowanie) | Bardzo szybka |

---

## 3. Teoria indeksowania i struktura drzewa $B^+$ w MySQL

Indeks w bazie danych to redundantna struktura danych przyspieszająca wyszukiwanie i sortowanie rekordów kosztem dodatkowej pamięci dyskowej oraz narzutu czasowego przy operacjach `INSERT`, `UPDATE` i `DELETE`.

W silniku **InnoDB** standardowe indeksy (klasteryzowany oraz indeksy drugorzędne) opierają się na drzewie **$B^+$** (*$B^+$-tree*):
- Wszystkie wartości klucza znajdują się w **węzłach liściowych**, które są połączone w dwukierunkową listę wiązaną (co usprawnia skanowanie zakresowe `BETWEEN`, `>`, `<`, `ORDER BY`).
- Węzły wewnętrzne przechowują wyłącznie klucze nawigacyjne i wskaźniki do poddrzew, dzięki czemu pojedyncza strona (domyślnie $16\text{ KB}$) mieści wiele kluczy, a wysokość drzewa $h$ rośnie logarytmicznie względem liczby rekordów $N$:

$$h = O(\log_B N)$$

gdzie $B$ oznacza współczynnik rozgałęzienia (*fan-out*) węzła drzewa.

![Struktura drzewa B+ w silniku InnoDB z indeksem klastrowanym i drugorzędnym](modyfikacja.png)

---

## 4. Tworzenie i usuwanie indeksów: `CREATE INDEX` oraz `DROP INDEX`

### 4.1. `CREATE INDEX` — indeksy pojedyncze, złożone i unikalne

Instrukcja `CREATE INDEX` tworzy indeks na istniejącej tabeli (w MySQL jest równoważna dodaniu indeksu poprzez `ALTER TABLE ... ADD INDEX`).

```sql
-- Zwykły indeks na pojedynczej kolumnie
CREATE INDEX idx_studenci_nazwisko ON studenci (nazwisko);

-- Indeks złożony (kompozytowy) — liczy się kolejność kolumn (lewy prefiks / leftmost prefix)
CREATE INDEX idx_studenci_rok_nazwisko ON studenci (rok_studiow, nazwisko);

-- Indeks unikalny wymuszający unikalność wartości (w MySQL dopuszcza wiele wartości NULL)
CREATE UNIQUE INDEX uq_studenci_email_idx ON studenci (email);
```

**Zasada lewego prefiksu (*leftmost prefix*):** Dla indeksu złożonego `(A, B, C)` optymalizator może efektywnie wykorzystać ten indeks dla zapytań filtrujących lub sortujących po prefiksach: `(A)`, `(A, B)` oraz `(A, B, C)`, natomiast zwykle nie wykorzysta go bezpośrednio dla samej kolumny `B` lub `C` bez warunku na `A`.

### 4.2. `DROP INDEX` — usuwanie zbędnych lub nieefektywnych indeksów

Usuwanie nieużywanych indeksów jest istotnym elementem utrzymania bazy danych: zmniejsza zużycie przestrzeni dyskowej oraz przyspiesza operacje zapisu (`INSERT`, `UPDATE`, `DELETE`), ponieważ silnik nie musi utrzymywać tej struktury w stanie spójnym.

```sql
DROP INDEX idx_studenci_nazwisko ON studenci;
```

W MySQL składnia `DROP INDEX` wymaga podania nazwy tabeli (`ON nazwa_tabeli`), ponieważ nazwy indeksów są unikalne w obrębie konkretnej tabeli, a nie całej bazy danych.

---

## 5. Indeksy częściowe (wzorce i realizacja w MySQL) oraz indeksy `FULLTEXT`

### 5.1. Indeksy częściowe (*partial indexes*) — specyfika MySQL

W niektórych systemach bazodanowych (np. PostgreSQL) *indeks częściowy* (*partial index* / *filtered index*) tworzy się bezpośrednio z klauzulą `WHERE`, np. `CREATE INDEX ... ON t(col) WHERE aktywny = 1`, tak aby w strukturze indeksu znalazł się wyłącznie podzbiór wierszy spełniający warunek.

**W natywnej składni `CREATE INDEX` w MySQL nie ma bezpośredniej klauzuli `WHERE` tworzącej indeks częściowy.** W praktyce akademickiej i inżynierskiej w MySQL stosuje się jednak **ekwiwalentne wzorce projektowe**, które realizują podobne cele (warunkową unikalność lub wydzielenie podzbioru rekordów):

1. **Kolumna generowana (`GENERATED COLUMN`) + indeks na tej kolumnie:**
   Tworzy się wirtualną lub przechowywaną kolumnę wyliczaną, która przyjmuje konkretną wartość (np. `1` lub wartość kolumny) tylko dla interesującego podzbioru wierszy, a dla pozostałych zwraca `NULL` (w indeksie unikalnym w MySQL wiele wartości `NULL` nie narusza unikalności).

```sql
CREATE TABLE rezerwacje_sal (
    id_rezerwacji BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    sala_kod VARCHAR(20) NOT NULL,
    termin_od DATETIME NOT NULL,
    status_rezerwacji ENUM('POTWIERDZONA', 'ANULOWANA', 'OCZEKUJACA') NOT NULL,
    -- Kolumna generowana: niepusta wyłącznie dla rezerwacji aktywnych/potwierdzonych
    aktywna_sala_termin VARCHAR(60) AS (
        CASE
            WHEN status_rezerwacji = 'POTWIERDZONA'
            THEN CONCAT(sala_kod, '#', DATE_FORMAT(termin_od, '%Y%m%d%H%i'))
            ELSE NULL
        END
    ) VIRTUAL
);

-- Unikalność terminu sali wymuszona tylko dla rezerwacji POTWIERDZONYCH
CREATE UNIQUE INDEX uq_rezerwacje_aktywne_termin
    ON rezerwacje_sal (aktywna_sala_termin);
```

2. **Indeksy funkcyjne (MySQL 8.0.13+):**
   Pozwalają indeksować wyrażenie (np. `((CASE WHEN ... THEN ... END))`), co bywa używane do emulacji warunków filtrowania lub unikalności, choć optymalizator używa indeksu funkcyjnego tylko wtedy, gdy zapytanie odwołuje się do zgodnego wyrażenia lub w określonych scenariuszach.

---

### 5.2. Indeksy `FULLTEXT` — wyszukiwanie pełnotekstowe

Standardowe indeksy $B^+$ są zoptymalizowane pod kątem dopasowania prefiksowego (np. `LIKE 'algo%'`), natomiast słabo radzą sobie z wyszukiwaniem słów wewnątrz dłuższych tekstów czy ocenianiem trafności (*relevance*). Do tego celu służy indeks **`FULLTEXT`** (dostępny dla kolumn tekstowych `CHAR`, `VARCHAR`, `TEXT` w silnikach InnoDB oraz MyISAM).

Indeks `FULLTEXT` buduje **indeks odwrócony** (*inverted index*), wiążący tokeny (słowa) z identyfikatorami dokumentów/wierszy, z uwzględnieniem m.in. minimalnej długości tokenu, listy słów pomijanych (*stopwords*) oraz wybranych parserów (np. domyślnego lub `ngram`).

```sql
CREATE TABLE artykuly_naukowe (
    id_artykulu BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    tytul VARCHAR(255) NOT NULL,
    streszczenie TEXT NOT NULL,
    FULLTEXT INDEX ft_artykuly_tytul_streszczenie (tytul, streszczenie)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- Dodanie indeksu FULLTEXT do istniejącej tabeli
ALTER TABLE artykuly_naukowe
    ADD FULLTEXT INDEX ft_streszczenie (streszczenie);
```

#### Tryby zapytań z użyciem `MATCH (...) AGAINST (...)`:
- **`IN NATURAL LANGUAGE MODE` (domyślny):** Interpretuje ciąg jako zapytanie w języku naturalnym i zwraca wyniki uporządkowane malejąco według miary trafności (*relevance score*).
- **`IN BOOLEAN MODE`:** Umożliwia stosowanie operatorów logicznych i modyfikatorów w wyrażeniu wyszukiwania, m.in.:
  - `+` — słowo musi wystąpić w dopasowanym wierszu,
  - `-` — słowo nie może wystąpić w dopasowanym wierszu,
  - `*` — prefiks wieloznaczny (np. `indeks*`),
  - `"..."` — dopasowanie frazy.
- **`WITH QUERY EXPANSION`:** Dwuetapowe wyszukiwanie rozszerzające zapytanie o słowa powiązane z najlepiej dopasowanymi dokumentami z pierwszego przebiegu.

```sql
-- Wyszukiwanie w trybie języka naturalnego z oceną trafności
SELECT
    id_artykulu,
    tytul,
    MATCH(tytul, streszczenie) AGAINST('drzewo B+ indeksowanie' IN NATURAL LANGUAGE MODE) AS trafnosc
FROM artykuly_naukowe
WHERE MATCH(tytul, streszczenie) AGAINST('drzewo B+ indeksowanie' IN NATURAL LANGUAGE MODE)
ORDER BY trafnosc DESC;

-- Wyszukiwanie w trybie logicznym (BOOLEAN MODE)
SELECT id_artykulu, tytul
FROM artykuly_naukowe
WHERE MATCH(tytul, streszczenie) AGAINST('+indeks* -myisam "drzewo B+"' IN BOOLEAN MODE);
```

---

## 6. Dobre praktyki akademickie i inżynierskie

1. **Projektuj strukturę przed obciążeniem:** Zmiany schematu na dużych tabelach produkcyjnych weryfikuj najpierw na środowisku testowym z realistycznym wolumenem danych oraz analizuj plan wykonania (`EXPLAIN` / `EXPLAIN ANALYZE`).
2. **Mierz koszt każdego indeksu:** Indeks przyspiesza wybrane odczyty (`SELECT`), ale wydłuża zapisy i zajmuje pamięć. Unikaj duplikowania niemal identycznych indeksów (np. gdy istnieje indeks `(a, b)`, osobny indeks `(a)` często bywa nadmiarowy).
3. **Rozróżniaj semantykę usuwania danych:** Stosuj `DELETE` z `WHERE` dla selektywnego usuwania i kontroli transakcyjnej, `TRUNCATE TABLE` dla całkowitego opróżnienia tabeli bez wyzwalaczy i z resetem `AUTO_INCREMENT`, a `DROP TABLE` wyłącznie wtedy, gdy struktura przestaje być częścią schematu.
4. **Dobieraj mechanizm do typu zapytania:** Dla równości, zakresów i sortowania stosuj indeksy $B^+$, dla wyszukiwania po słowach kluczowych i trafności w tekstach — `FULLTEXT`, a dla warunków podzbiorowych w MySQL projektuj kolumny generowane lub przemyślane klucze złożone.
