# 🗄️ SQL — Kompendium INF.03

Kompletna pigułka wiedzy z baz danych (**MySQL / MariaDB**) pod egzamin praktyczny **INF.03**.  
Każdy dział został rozbity na pojedyncze zagadnienie i składa się ze **wzoru składni**, **analizy prawdziwych poleceń CKE** (jak przełożyć tekst zadania na kod) oraz **najczęstszych pułapek**, na których można stracić punkty.

### Spis treści
0. [Krok po kroku: obsługa XAMPP, phpMyAdmin i zapis wyników](#0-krok-po-kroku-obsługa-xampp-phpmyadmin-i-zapis-wyników)
1. [Podstawowy `SELECT` (wybieranie kolumn)](#1-podstawowy-select-wybieranie-kolumn)
2. [Podstawowe filtrowanie (`WHERE`)](#2-podstawowe-filtrowanie-where)
3. [Łączenie warunków (`AND`, `OR`, `NOT`)](#3-łączenie-warunków-and-or-not)
4. [Porównywanie tekstów (`LIKE`, `LEFT`, `RIGHT`)](#4-porównywanie-tekstów-like-left-right)
5. [Porządkowanie wyników (`ORDER BY`, `LIMIT`, `DISTINCT`, `RAND()`)](#5-porządkowanie-wyników-order-by-limit-distinct-rand)
6. [Obliczenia w `SELECT` i aliasy (`AS`)](#6-obliczenia-w-select-i-aliasy-as)
7. [Funkcje agregujące i grupowanie (`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, `GROUP BY`, `HAVING`)](#7-funkcje-agregujące-i-grupowanie-count-sum-avg-min-max-group-by-having)
8. [Relacje i łączenie tabel (`INNER JOIN`, `LEFT JOIN`)](#8-relacje-i-łączenie-tabel-inner-join-left-join)
9. [Modyfikacja danych i struktury (`INSERT`, `UPDATE`, `DELETE`, `ALTER TABLE`, `CREATE TABLE`)](#9-modyfikacja-danych-i-struktury-insert-update-delete-alter-table-create-table)
10. [Widoki / perspektywy (`CREATE VIEW`)](#10-widoki--perspektywy-create-view)
11. [Użytkownicy i uprawnienia (`CREATE USER`, `GRANT`, `REVOKE`)](#11-użytkownicy-i-uprawnienia-create-user-grant-revoke)

---

## 0. Krok po kroku: obsługa XAMPP, phpMyAdmin i zapis wyników

Na egzaminie INF.03 punkty zdobywasz nie tylko za poprawny kod, ale też za **prawidłowe przygotowanie bazy i udokumentowanie swojej pracy**. Trzymaj się poniższej kolejności przy każdym arkuszu:

### Krok 1: Uruchomienie serwera (XAMPP)
1. Otwórz **XAMPP Control Panel**.
2. Kliknij **Start** przy modułach **Apache** oraz **MySQL** (oba muszą podświetlić się na zielono).
3. Otwórz przeglądarkę i wejdź na adres: `http://localhost/phpmyadmin` *(lub kliknij przycisk **Admin** obok MySQL w XAMPP)*.

### Krok 2: Utworzenie bazy danych i import pliku `.sql`
1. W lewym panelu phpMyAdmin kliknij **Nowa** (New).
2. W polu **Nazwa bazy danych** wpisz **dokładną nazwę z arkusza** (np. `paznokcie`, `sklep`, `samochody` — bez literówek i spacji).
3. Z listy obok wybierz **zestaw znaków (metodę porównywania napisów)** wymagany w poleceniu:
   * jeśli arkusz mówi *„zestaw polskich znaków”* → wybierz `utf8_polish_ci` (lub `utf8mb4_polish_ci`),
   * jeśli arkusz podaje konkretną nazwę (np. `utf8_unicode_ci`) → wybierz dokładnie tę.
4. Kliknij **Utwórz**.
5. **Bardzo ważne:** Upewnij się, że w lewym panelu **kliknąłeś swoją nowo utworzoną bazę** (na górnym pasku musi być widoczne `Baza danych: nazwa_twojej_bazy`).
6. Przejdź do górnej zakładki **Import** → kliknij **Wybierz plik** → wskaż rozpakowany plik `.sql` z folderu egzaminacyjnego → zjedź na dół i kliknij **Importuj** (lub **Wykonaj**).
7. Po poprawnym imporcie w lewym panelu pod nazwą Twojej bazy pojawią się tabele.

> ⚠️ **Najczęstszy błąd:** Kliknięcie zakładki **Import** na ekranie głównym phpMyAdmin (bez zaznaczenia swojej bazy po lewej). Skutkuje to błędem `No database selected` albo zaimportowaniem tabel w złe miejsce.

### Krok 3: Pisanie i testowanie zapytań
1. Zawsze upewnij się, że jesteś **wewnątrz swojej bazy danych** (a nie wewnątrz konkretnej tabeli czy na ekranie głównym serwera).
2. Kliknij górną zakładkę **SQL**, wpisz zapytanie i kliknij **Wykonaj** (w prawym dolnym rogu).
3. Jeśli potrzebujesz podejrzeć nazwy kolumn i typy danych, otwórz zakładkę **Struktura** w danej tabeli.
4. **Wyjątek — użytkownicy i uprawnienia (`CREATE USER`, `GRANT`):** Te zapytania możesz wykonać w zakładce **SQL** zarówno z poziomu bazy, jak i z ekranu głównego serwera.

### Krok 4: Zapisanie efektów pracy (`kwerendy.txt` i zrzuty ekranu)
Egzaminator nie widzi Twojej historii klikania — ocenia **wyłącznie** plik tekstowy oraz zrzuty ekranu zapisane w folderze roboczym.

1. **Plik `kwerendy.txt`:**
   * Utwórz plik `kwerendy.txt` w folderze ze stroną (np. w VS Code lub Notatniku).
   * Wklejaj do niego **tylko finalne, przetestowane zapytania**, dokładnie ponumerowane zgodnie z arkuszem:
```text
Zapytanie 1:
SELECT imie, kolor, cena FROM klienci WHERE topKlient = 1;

Zapytanie 2:
...
```
2. **Zrzuty ekranu (screeny):**
   * Sprawdź w arkuszu **dokładną nazwę i rozszerzenie** plików (najczęściej `kw1.jpg`, `kw2.jpg`, `kw3.jpg`, `kw4.jpg` lub `.png`).
   * Użyj **Narzędzia Wycinanie** (skrót `Win + Shift + S`) lub zapisz zrzut w programie Paint.
   * **Co musi być widać na zrzucie?** Na jednym obrazku muszą być wyraźnie widoczne **dwie rzeczy jednocześnie**:
     1. **Zielony/żółty pasek z treścią wykonanego zapytania** na górze,
     2. **Wynik działania** pod spodem (tabela z rekordami dla `SELECT` albo zielony komunikat o zmodyfikowaniu wierszy / utworzeniu użytkownika dla `INSERT`, `UPDATE`, `ALTER`, `GRANT`).
   * Jeśli wykonujesz zapytanie `CREATE VIEW`, `ALTER TABLE` lub `CREATE USER` i na ekranie nie widać szczegółów, upewnij się, że uchwyciłeś zielony komunikat potwierdzający wykonanie polecenia bez błędów.

### 📝 Arkusze do przećwiczenia
* **`inf_03_2026_06_01_SG.pdf`** *(baza: `islandia`, [plik SQL](./sql_pliki/inf03_2026_06_01__baza1.sql))* – sekcja ogólna dotycząca wszystkich 77 arkuszy z bazą; na start: tworzenie bazy z jawnym kodowaniem `utf8_unicode_ci`, import pliku `.sql`, zrzut `import.png`, plik `kwerendy.txt` oraz zrzuty `kw1`–`kw4`.
* **`inf_03_2025_06_03_SG.pdf`** *(baza: `biblioteka`, [plik SQL](./sql_pliki/inf03_2025_06_03__baza.sql))* – tworzenie bazy z zestawem polskich znaków, import z pliku `.sql` i dokumentacja wykonania zapytań w `kwerendy.txt` oraz zrzutach ekranu.

---
## 1. Podstawowy `SELECT` (wybieranie kolumn)

Najprostsze zapytanie w SQL: wskazujesz **co** chcesz zobaczyć (`SELECT`) i **skąd** to pobrać (`FROM`).

### Wzór składni
```sql
SELECT kolumna1, kolumna2
FROM nazwa_tabeli;
```
*Jeśli potrzebujesz wszystkich kolumn z tabeli, zamiast ich nazw wpisujesz gwiazdkę: `SELECT * FROM nazwa_tabeli;`*

---

### Jak czytać polecenie CKE? (Analiza przykładu)

> **Przykładowe polecenie:**  
> *„Wybierz **jedynie pola `imie` i `nazwisko`** z **tabeli `pracownicy`**.”*

Co dokładnie przekładamy na kod:
*   **„Wybierz jedynie pola `imie` i `nazwisko`”** $\rightarrow$ `SELECT imie, nazwisko` *(wymieniasz kolumny po przecinku, bez gwiazdki `*`)*
*   **„z tabeli `pracownicy`”** $\rightarrow$ `FROM pracownicy`

**Gotowe zapytanie:**
```sql
SELECT imie, nazwisko
FROM pracownicy;
```

> ⚠️ **Pułapka CKE:** Jeśli w poleceniu pada słowo **„jedynie”** lub **„wyłącznie”**, użycie `SELECT *` jest błędem. Zawsze sprawdzaj dokładną pisownię nazw kolumn w strukturze tabeli (np. czy jest `imie`, czy `imie_pracownika`).

### 📝 Arkusze do przećwiczenia
* **`inf_03_2023_01_02_SG.pdf`** *(baza: `wynajem`, [plik SQL](./sql_pliki/inf03_2023_01_02__wynajem.sql))* – **Zapytanie 1:** wybieranie wszystkich wierszy i kolumn (`SELECT * FROM pokoje`).
* **`inf_03_2024_06_03_SG.pdf`** *(baza: `rzeki`, [plik SQL](./sql_pliki/inf03_2024_06_03__baza.sql))* – **Zapytanie 1:** wybieranie jedynie wskazanych pól (`nazwa`, `rzeka`, `stanAlarmowy`) z tabeli `wodowskazy` bez filtrowania.

---

## 2. Podstawowe filtrowanie (`WHERE`)

Klauzula `WHERE` pozwala wybrać tylko te wiersze, które spełniają określony warunek. Zawsze stoi **po** `FROM`.

### Wzór składni
```sql
SELECT kolumna1, kolumna2
FROM nazwa_tabeli
WHERE kolumna = wartosc;
```

Podstawowe operatory porównania: `=` (równe), `!=` lub `<>` (różne), `<`, `>`, `<=`, `>=`.

---

### Jak czytać polecenie CKE? (Analiza przykładów)

#### Przykład A — warunek liczbowy
> **Polecenie:**  
> *„Wybierz **jedynie imię, kolor i cenę** tylko dla **ważnych klientów (`topKlient=1`)**.”*

Co dokładnie przekładamy na kod:
*   **„Wybierz jedynie imię, kolor i cenę”** → `SELECT imie, kolor, cena`
*   **„z tabeli…”** *(sprawdzamy w strukturze bazy)* → `FROM klienci`
*   **„tylko dla ważnych klientów (`topKlient=1`)”** → `WHERE topKlient = 1` *(liczby wpisujemy **bez** apostrofów)*

```sql
SELECT imie, kolor, cena
FROM klienci
WHERE topKlient = 1;
```

#### Przykład B — warunek z datą lub tekstem
> **Polecenie:**  
> *„Wybierz **jedynie imię i cenę** dla **klientów umówionych na dzień 2024-05-23**.”*

Co dokładnie przekładamy na kod:
*   **„Wybierz jedynie imię i cenę”** → `SELECT imie, cena`
*   **„dla klientów umówionych na dzień 2024-05-23”** → `WHERE data = '2024-05-23'` *(daty i teksty **zawsze** w apostrofach `'...'`)*

```sql
SELECT imie, cena
FROM klienci
WHERE data = '2024-05-23';
```

> ⚠️ **Pułapka CKE:** Tekst i daty **muszą** być w apostrofach (np. `nazwa = 'Markery 4 szt.'`, `data = '2024-05-23'`). Brak apostrofów przy dacie sprawi, że SQL potraktuje ją jak odejmowanie (`2024 - 5 - 23`) i zwróci puste wyniki bez komunikatu o błędzie.

### 📝 Arkusze do przećwiczenia
* **`inf_03_2026_01_09_SG.pdf`** *(baza: `paznokcie`, [plik SQL](./sql_pliki/inf03_2026_01_09__paznokcie.sql))* – **Zapytanie 1 i 2:** proste filtrowanie `WHERE` liczbowe (ważni klienci) oraz z datą (`2024-05-23`).
* **`inf_03_2025_06_11_SG.pdf`** *(baza: `opony`, [plik SQL](./sql_pliki/inf03_2025_06_11__opona.sql))* – **Zapytanie 2:** filtrowanie po konkretnym numerze katalogowym (`= 9`).

## 3. Łączenie warunków (`AND`, `OR`, `NOT`)

Gdy jeden warunek w `WHERE` nie wystarcza, łączymy je za pomocą operatorów logicznych.

### Wzór składni
```sql
SELECT kolumna1, kolumna2
FROM nazwa_tabeli
WHERE warunek1 AND warunek2;
```

*   `AND` – **oba** warunki muszą być prawdziwe jednocześnie (w poleceniach: *„oraz”*, *„i”*, *„których…”*).
*   `OR` – wystarczy, że **przynajmniej jeden** warunek jest prawdziwy (w poleceniach: *„lub”*, *„albo”*).
*   `NOT` – zaprzeczenie warunku (w poleceniach: *„nie jest”*, *„oprócz”*, *„inny niż”*).

---

### Jak czytać polecenie CKE? (Analiza przykładów)

#### Przykład A — dwa warunki jednocześnie (`AND`)
> **Polecenie:**  
> *„Wybierz **jedynie nazwy obiektów** z **Islandii**, których **identyfikator rodzaju to 10**.”*

Co dokładnie przekładamy na kod:
*   **„Wybierz jedynie nazwy obiektów”** → `SELECT nazwa`
*   **„z Islandii”** → `kraj = 'Islandia'` *(pierwszy warunek)*
*   **„których identyfikator rodzaju to 10”** → `AND idRodzaju = 10` *(drugi warunek — oba muszą być spełnione naraz)*

```sql
SELECT nazwa
FROM obiekty
WHERE kraj = 'Islandia' AND idRodzaju = 10;
```

#### Przykład B — wybór opcji i zaprzeczenie (`OR`, `NOT`)
> **Polecenie:**  
> *„Wybierz **jedynie `imie` i `nazwisko`** klientów z **Bydgoszczy lub Torunia**, którzy **nie są** ważnymi klientami (`topKlient=1`).”*

Co dokładnie przekładamy na kod:
*   **„z Bydgoszczy lub Torunia”** → `(miasto = 'Bydgoszcz' OR miasto = 'Toruń')` *(nawiasy są tu obowiązkowe)*
*   **„którzy nie są ważnymi klientami”** → `AND NOT topKlient = 1` *(zamiennie można też napisać `AND topKlient != 1`)*

```sql
SELECT imie, nazwisko
FROM klienci
WHERE (miasto = 'Bydgoszcz' OR miasto = 'Toruń')
  AND NOT topKlient = 1;
```

> ⚠️ **Pułapki CKE:**  
> 1. **Powtarzaj nazwę kolumny!** Zapis `WHERE miasto = 'Bydgoszcz' OR 'Toruń'` jest błędny. Zawsze pisz pełny warunek po obu stronach `OR`: `miasto = 'Bydgoszcz' OR miasto = 'Toruń'`.  
> 2. **Kolejność wykonywania:** `AND` wiąże silniej niż `OR` (jak mnożenie przed dodawaniem). Jeśli w jednym zapytaniu łączysz `AND` i `OR`, **zawsze zamykaj `OR` w nawiasach**.

### 📝 Arkusze do przećwiczenia
* **`inf_03_2025_06_05_SG.pdf`** *(baza: `fotografia`, [plik SQL](./sql_pliki/inf03_2025_06_05__fotografia.sql))* – **Zapytanie 1:** łączenie dwóch warunków operatorem `AND` (papier matowy oraz liczba odbitek `> 100`).
* **`inf_03_2025_06_12_SG.pdf`** *(baza: `medica`, [plik SQL](./sql_pliki/inf03_2025_06_12__baza.sql))* – **Zapytanie 4:** łączenie warunków operatorem `OR` (w opisie słowo `'zdrowie'` albo `'opieką'`).

## 4. Porównywanie tekstów (`LIKE`, `LEFT`, `RIGHT`)

Operator `=` wymaga idealnego dopasowania całego napisu. Gdy szukamy tylko fragmentu tekstu (początku, końca lub słowa w środku), używamy operatora **`LIKE`** ze znakami wieloznacznymi lub funkcji tekstowych **`LEFT()`** i **`RIGHT()`**.

### Wzór składni
```sql
-- Wyszukiwanie po wzorcu (LIKE)
SELECT kolumna1
FROM nazwa_tabeli
WHERE kolumna1 LIKE 'wzorzec';

-- Wycinanie znaków z początku lub końca tekstu
SELECT LEFT(kolumna1, 3), RIGHT(kolumna1, 2)
FROM nazwa_tabeli;
```

**Znaki wieloznaczne w `LIKE` (MySQL / MariaDB):**
*   `%` – zastępuje **dowolną liczbę znaków** (nawet zero).
*   `_` (podkreślnik) – zastępuje **dokładnie jeden** dowolny znak.

**Najczęstsze wzorce `LIKE`:**
*   `'A%'` – **zaczyna się** na literę „A” (np. *Anna*, *Adam*).
*   `'%a'` – **kończy się** na literę „a” (np. *Anna*, *Kasia*).
*   `'%kot%'` – **zawiera** ciąg „kot” w dowolnym miejscu (np. *kotek*, *maskotka*).
*   `'_a%'` – ma literę „a” na **drugim miejscu** (np. *Marek*, *Kasia*).

**Funkcje `LEFT()` i `RIGHT()`:**
*   `LEFT(tekst, n)` – pobiera `n` pierwszych znaków od **lewej** strony (np. `LEFT('Bydgoszcz', 3)` → `'Byd'`).
*   `RIGHT(tekst, n)` – pobiera `n` ostatnich znaków od **prawej** strony (np. `RIGHT('2024-05-23', 2)` → `'23'`).

---

### Jak czytać polecenie CKE? (Analiza przykładów)

#### Przykład A — zaczyna się / kończy się (`LIKE`)
> **Polecenie:**  
> *„Wybierz **jedynie `imie` i `nazwisko`** klientów, których **nazwisko zaczyna się na literę K**.”*

Co dokładnie przekładamy na kod:
*   **„Wybierz jedynie `imie` i `nazwisko`”** → `SELECT imie, nazwisko`
*   **„których nazwisko zaczyna się na literę K”** → `WHERE nazwisko LIKE 'K%'` *(po literze K może być dowolny ciąg znaków)*

```sql
SELECT imie, nazwisko
FROM klienci
WHERE nazwisko LIKE 'K%';
```

#### Przykład B — tekst zawiera słowo (`LIKE`)
> **Polecenie:**  
> *„Wybierz **jedynie `nazwa` i `cena`** z tabeli `towary` dla produktów, które **w nazwie zawierają słowo `farba`**.”*

Co dokładnie przekładamy na kod:
*   **„w nazwie zawierają słowo `farba`”** → `WHERE nazwa LIKE '%farba%'` *(procent z obu stron oznacza dowolny tekst przed i po słowie)*

```sql
SELECT nazwa, cena
FROM towary
WHERE nazwa LIKE '%farba%';
```

#### Przykład C — wycinanie fragmentu tekstu (`LEFT` / `RIGHT`)
> **Polecenie:**  
> *„Wybierz **pierwsze 3 litery nazwy** produktu oraz **ostatnie 4 znaki numeru seryjnego** z tabeli `towary`.”*

Co dokładnie przekładamy na kod:
*   **„pierwsze 3 litery nazwy”** → `LEFT(nazwa, 3)`
*   **„ostatnie 4 znaki numeru seryjnego”** → `RIGHT(nr_seryjny, 4)`

```sql
SELECT LEFT(nazwa, 3), RIGHT(nr_seryjny, 4)
FROM towary;
```
*(Funkcji `LEFT` i `RIGHT` można też używać w `WHERE`, np. `WHERE LEFT(nazwisko, 1) = 'K'` działa tak samo jak `LIKE 'K%'`.)*

> ⚠️ **Pułapki CKE:**  
> 1. **Procent `%`, a NIE gwiazdka `*`!** W MySQL znakiem dowolnego ciągu jest `%`. Zapis `LIKE 'K*'` nie zadziała (gwiazdka działała w starym MS Access).  
> 2. **Zawsze `LIKE`, nigdy `=`!** Zapis `WHERE nazwa = '%farba%'` będzie szukał produktu, który dosłownie nazywa się `%farba%`, i zwróci pustą tabelę.  
> 3. **Wielkość liter:** W domyślnym kodowaniu w phpMyAdmin (`utf8_polish_ci` / `utf8mb4_general_ci`) operator `LIKE` **nie rozróżnia** wielkości liter (`'k%'` znajdzie zarówno *Kowalski*, jak i *kowalski*).

### 📝 Arkusze do przećwiczenia
* **`inf_03_2025_01_02_SG.pdf`** *(baza: `przewozy`, [plik SQL](./sql_pliki/inf03_2025_01_02__baza.sql))* – **Zapytanie 1 i 2:** wzorce `LIKE 'A%'` (imiona rozpoczynające się od litery `A`) oraz `LIKE '%mebli%'` (w nazwie zadania zawiera się słowo `mebli`).
* **`inf_03_2025_06_01_SG.pdf`** *(baza: `gry`, [plik SQL](./sql_pliki/inf03_2025_06_01__baza.sql))* – **Zapytanie 2:** wycinanie początku tekstu funkcją `LEFT()` (pierwsze 100 znaków opisu). *(Uwaga: w analizowanym zbiorze 80 arkuszy nie wystąpiła funkcja `RIGHT()`.)*

## 5. Porządkowanie wyników (`ORDER BY`, `LIMIT`, `DISTINCT`, `RAND()`)

Domyślnie baza zwraca wszystkie pasujące wiersze (włącznie z powtórzeniami) w kolejności, w jakiej zostały zapisane. Do uporządkowania i oczyszczenia wyniku służą: `ORDER BY`, `LIMIT` oraz `DISTINCT`.

### Wzór składni
```sql
SELECT DISTINCT kolumna1, kolumna2
FROM nazwa_tabeli
WHERE warunek
ORDER BY kolumna2 DESC
LIMIT 10;
```

*   `DISTINCT` – **usuwa duplikaty** (wpisywane zaraz po `SELECT`; każda wartość pojawi się na liście tylko raz).
*   `ORDER BY kolumna ASC` – sortowanie **rosnąco** (od A do Z, od najmniejszej liczby; jest domyślne, więc `ASC` można pominąć).
*   `ORDER BY kolumna DESC` – sortowanie **malejąco** (od Z do A, od największej liczby).
*   `LIMIT n` – ogranicza wynik do `n` pierwszych rekordów.
*   `ORDER BY RAND()` – układa rekordy w **losowej kolejności** (w połączeniu z `LIMIT` pozwala wylosować dowolną liczbę wierszy).

---

### Jak czytać polecenie CKE? (Analiza przykładów)

#### Przykład A — sortowanie i limit (`ORDER BY` + `LIMIT`)
> **Polecenie:**  
> *„Wybierz **pierwsze 15 rekordów**, **jedynie pola: `marka`, `model`, `cena`** dla pojazdów, których **marka to `BM`**. **Posortuj malejąco według ceny**.”*

Co dokładnie przekładamy na kod:
*   **„jedynie pola: `marka`, `model`, `cena`”** → `SELECT marka, model, cena`
*   **„których marka to `BM`”** → `WHERE marka = 'BM'`
*   **„Posortuj malejąco według ceny”** → `ORDER BY cena DESC`
*   **„Wybierz pierwsze 15 rekordów”** → `LIMIT 15`

```sql
SELECT marka, model, cena
FROM pojazdy
WHERE marka = 'BM'
ORDER BY cena DESC
LIMIT 15;
```

#### Przykład B — losowanie rekordów (`ORDER BY RAND()` + `LIMIT`)
> **Polecenie:**  
> *„**Wylosuj dwa dowolne rekordy** z tabeli `pojazdy` i wybierz **jedynie `marka`, `model` i `cena`**.”*

Co dokładnie przekładamy na kod:
*   **„wybierz jedynie `marka`, `model` i `cena`”** → `SELECT marka, model, cena`
*   **„Wylosuj … dowolne rekordy”** → `ORDER BY RAND()` *(miesza wszystkie wiersze w tabeli)*
*   **„dwa … rekordy”** → `LIMIT 2` *(zostawia tylko dwa pierwsze z wymieszanych)*

```sql
SELECT marka, model, cena
FROM pojazdy
ORDER BY RAND()
LIMIT 2;
```

#### Przykład C — usuwanie duplikatów (`DISTINCT`)
> **Polecenie:**  
> *„Wybierz z tabeli `pojazdy` **wszystkie marki bez powtórzeń** (unikalne nazwy marek).”*

Co dokładnie przekładamy na kod:
*   **„bez powtórzeń” / „unikalne” / „niepowtarzające się”** → `SELECT DISTINCT`
*   **„marki”** → `marka`

```sql
SELECT DISTINCT marka
FROM pojazdy;
```

---

> ⚠️ **Pułapki CKE:**  
> 1. **Sztywna kolejność klauzul:** `LIMIT` **zawsze** musi stać na samym końcu (po `ORDER BY`), a `ORDER BY` zawsze po `WHERE`. Zamiana miejscami wyrzuci błąd składni.  
> 2. **Nawiasy w `RAND()`:** `RAND()` to funkcja, więc wymaga pustych nawiasów. Zapis `ORDER BY RAND` bez nawiasów nie zadziała.  
> 3. **„Najdroższy” / „Najtańszy” bez funkcji agregujących:** Częsty trik CKE — zamiast `MAX()` można posortować malejąco i wziąć `LIMIT 1` (np. `ORDER BY cena DESC LIMIT 1`).  
> 4. **`DISTINCT` działa na cały wiersz:** Jeśli napiszesz `SELECT DISTINCT id, marka`, to ponieważ każde `id` jest inne, duplikaty marek w ogóle nie znikną. Wypisuj w `SELECT` tylko te kolumny, których powtórzeń chcesz się pozbyć.

### 📝 Arkusze do przećwiczenia
* **`inf_03_2025_01_12_SG.pdf`** *(baza: `piekarnia`, [plik SQL](./sql_pliki/inf03_2025_01_12__baza.sql))* – **Zapytanie 2:** `DISTINCT` + `ORDER BY ... DESC` (unikalne rodzaje wyrobów posortowane malejąco).
* **`inf_03_2025_01_10_SG.pdf`** *(baza: `szachy`, [plik SQL](./sql_pliki/inf03_2025_01_10__szachy.sql))* – **Zapytanie 1 i 2:** sortowanie malejące po rankingu (`ORDER BY ranking DESC`) oraz losowanie 2 rekordów (`ORDER BY RAND() LIMIT 2`).

## 6. Obliczenia w `SELECT` i aliasy (`AS`)

SQL pozwala wykonywać działania matematyczne bezpośrednio na wartościach z kolumn (`+`, `-`, `*`, `/`). Żeby wynikowa kolumna nie miała brzydkiego nagłówka typu `cena / pojemnosc`, nadajemy jej własną nazwę — **alias** za pomocą słowa kluczowego **`AS`**.

### Wzór składni
```sql
SELECT kolumna1, (kolumna2 / kolumna3) AS nowa_nazwa
FROM nazwa_tabeli;
```

*   **Alias jednowyrazowy** (lub z podkreślnikiem): wpisujemy normalnie, np. `AS liczba_towarow`.
*   **Alias ze spacją lub polskimi znakami:** zamykamy w cudzysłowie lub apostrofach, np. `AS 'cena jednostkowa'` lub `AS "Średnia cena"`.
*   **Zaokrąglanie:** `ROUND(wyrazenie, 2)` zaokrągla wynik do 2 miejsc po przecinku.

---

### Jak czytać polecenie CKE? (Analiza przykładów)

#### Przykład A — obliczenie i alias ze spacją
> **Polecenie:**  
> *„Wybierz **jedynie `kolor`** oraz **cenę jednego litra farby**, wyliczoną z pól **`cena` i `pojemnosc`** dla wszystkich farb. Cena jednego litra farby powinna być **podpisana jako `cena jednostkowa`**.”*

Co dokładnie przekładamy na kod:
*   **„Wybierz jedynie `kolor`”** → `SELECT kolor`
*   **„cenę jednego litra farby, wyliczoną z pól `cena` i `pojemnosc`”** → `cena / pojemnosc`
*   **„podpisana jako `cena jednostkowa`”** → `AS 'cena jednostkowa'` *(spacja w nazwie wymaga apostrofów lub cudzysłowów)*

```sql
SELECT kolor, cena / pojemnosc AS 'cena jednostkowa'
FROM farby;
```

#### Przykład B — obliczenie procentowe i zaokrąglenie (`ROUND`)
> **Polecenie:**  
> *„Wybierz **jedynie `nazwa`** oraz **cenę po 10% rabacie** zaokrągloną do 2 miejsc po przecinku z tabeli `towary`. Kolumnę z nową ceną **nazwij `cena_promocyjna`**.”*

Co dokładnie przekładamy na kod:
*   **„cenę po 10% rabacie”** → `cena * 0.9` *(obniżka o 10% to 90% ceny; podwyżka o 10% to `cena * 1.1`)*
*   **„zaokrągloną do 2 miejsc po przecinku”** → `ROUND(cena * 0.9, 2)`
*   **„nazwij `cena_promocyjna`”** → `AS cena_promocyjna`

```sql
SELECT nazwa, ROUND(cena * 0.9, 2) AS cena_promocyjna
FROM towary;
```

> ⚠️ **Pułapki CKE:**  
> 1. **Kropka zamiast przecinka:** W liczbach dziesiętnych SQL używa wyłącznie kropki (`0.9`, a nie `0,9` — przecinek oddziela kolejne kolumny w `SELECT`).  
> 2. **Spacja w aliasie bez cudzysłowu:** Zapis `AS cena jednostkowa` wyrzuci błąd składni. Jeśli w nazwie aliasu jest spacja, **musisz** użyć `'cena jednostkowa'` lub `"cena jednostkowa"`.  
> 3. **Dokładność nazwy:** Alias musi być przepisany co do znaku z treści polecenia (z zachowaniem wielkich liter i polskich znaków, np. `'Średnia cena'`).

### 📝 Arkusze do przećwiczenia
* **`inf_03_2023_01_01_SG.pdf`** *(baza: `malarz`, [plik SQL](./sql_pliki/inf03_2023_01_01__malarz.sql))* – **Zapytanie 2:** dzielenie kolumn (`cena / pojemnosc`) z aliasem ze spacją `'cena jednostkowa'`.
* **`inf_03_2024_06_02_SG.pdf`** *(baza: `chat`, [plik SQL](./sql_pliki/inf03_2024_06_02__baza.sql))* – **Zapytanie 2:** obliczenie średniego roku urodzenia z zaokrągleniem w dół i aliasem `'Średni rok urodzenia'`.

## 7. Funkcje agregujące i grupowanie (`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, `GROUP BY`, `HAVING`)

Funkcje agregujące biorą **wiele wierszy** i „zgniatają” je w **jedną liczbę** (np. średnią, sumę albo liczbę rekordów).

*   `COUNT(*)` – **zlicza wiersze** (ile ich jest).
*   `SUM(kolumna)` – **sumuje** wartości liczbowe.
*   `AVG(kolumna)` – oblicza **średnią** arytmetyczną.
*   `MIN(kolumna)` – znajduje wartość **najmniejszą**.
*   `MAX(kolumna)` – znajduje wartość **największą**.

---

### Jak i dlaczego działa `GROUP BY`? (Zasada pudełek)

*   **Bez `GROUP BY`:** Funkcja agregująca wrzuca całą tabelę (lub to, co zostało po `WHERE`) do **jednego wielkiego pudełka** i zwraca dokładnie **1 wiersz** z wynikiem.
*   **Z `GROUP BY`:** SQL najpierw **rozdziela wiersze do osobnych pudełek** według wartości w podanej kolumnie (np. osobne pudełko dla marki `Audi`, osobne dla `BMW`, osobne dla `Fiat`), a dopiero potem liczy `COUNT`, `SUM` czy `AVG` **osobno dla każdego pudełka**.

> 💡 **Złota zasada — po czym zawsze grupować?**  
> 1. **W treści polecenia CKE** szukaj słów-kluczy: ***„dla każdego…”***, ***„w każdej…”***, ***„danego…”***, ***„osobno dla…”*** (np. *„dla każdej marki”* → `GROUP BY marka`).  
> 2. **W samym kodzie SQL:** każda kolumna wpisana w `SELECT`, która **nie siedzi wewnątrz funkcji agregującej**, musi znaleźć się w `GROUP BY`.  
>    Przykład: skoro piszesz `SELECT marka, COUNT(*)`, to `marka` jest poza funkcją → obowiązkowo `GROUP BY marka`.

### Wzór składni (sztywna kolejność!)
```sql
SELECT kolumna_grupujaca, COUNT(*) AS ile, AVG(cena) AS srednia
FROM nazwa_tabeli
WHERE warunek_dla_pojedynczych_wierszy
GROUP BY kolumna_grupujaca
HAVING warunek_dla_calych_grup
ORDER BY srednia DESC;
```

---

### Jak czytać polecenie CKE? (Analiza przykładów)

#### Przykład A — agregacja BEZ grupowania (jeden wynik dla całej grupy z `WHERE`)
> **Polecenie:**  
> *„**Policz średnią cenę** pojazdów oraz **wybierz najdroższy pojazd** dla **modelu `meta`**. Nazwy kolumn (aliasy) odpowiednio: **`Średnia cena`**, **`Maksymalna cena`**.”*

Co dokładnie przekładamy na kod:
*   **„Policz średnią cenę”** + alias → `AVG(cena) AS 'Średnia cena'`
*   **„wybierz najdroższy pojazd”** + alias → `MAX(cena) AS 'Maksymalna cena'`
*   **„dla modelu `meta`”** → `WHERE model = 'meta'` *(tu nie ma `GROUP BY`, bo interesuje nas tylko jeden konkretny model — cały wynik to jeden wiersz)*

```sql
SELECT AVG(cena) AS 'Średnia cena', MAX(cena) AS 'Maksymalna cena'
FROM pojazdy
WHERE model = 'meta';
```

#### Przykład B — podstawowe grupowanie (`GROUP BY` + `COUNT`)
> **Polecenie:**  
> *„Wybierz **`marka`** oraz **zlicz liczbę pojazdów dla każdej marki** z tabeli `pojazdy`. Kolumnę ze zliczeniem nazwij **`liczba_aut`**.”*

Co dokładnie przekładamy na kod:
*   **„Wybierz `marka`”** → `SELECT marka`
*   **„zlicz liczbę pojazdów”** + alias → `COUNT(*) AS liczba_aut`
*   **„dla każdej marki”** *(słowo-klucz + kolumna `marka` w `SELECT`)* → `GROUP BY marka`

```sql
SELECT marka, COUNT(*) AS liczba_aut
FROM pojazdy
GROUP BY marka;
```
*Dlaczego to działa:* SQL robi osobne pudełko dla każdej marki, liczy ile wierszy wpadło do każdego pudełka i wypisuje nazwę pudełka obok jego zawartości.

#### Przykład C — `WHERE` przed `GROUP BY` (filtrowanie wierszy, potem grupowanie)
> **Polecenie:**  
> *„Dla **każdej kategorii** w tabeli `towary` oblicz **średnią cenę** produktów, biorąc pod uwagę **tylko towary dostępne (`dostepny = 1`)**.”*

Co dokładnie przekładamy na kod:
*   **„biorąc pod uwagę tylko towary dostępne”** → `WHERE dostepny = 1` *(najpierw wyrzucamy niedostępne wiersze, zanim trafią do pudełek)*
*   **„Dla każdej kategorii”** → `GROUP BY kategoria`
*   **„oblicz średnią cenę”** → `AVG(cena)`

```sql
SELECT kategoria, AVG(cena) AS srednia_cena
FROM towary
WHERE dostepny = 1
GROUP BY kategoria;
```

#### Przykład D — `HAVING` (filtrowanie gotowych grup)
> **Polecenie:**  
> *„Wybierz **`marka`** oraz **liczbę pojazdów** z tabeli `pojazdy`, ale wyświetl **tylko te marki, które mają więcej niż 5 aut**.”*

Co dokładnie przekładamy na kod:
*   **„Wybierz `marka` oraz liczbę pojazdów”** → `SELECT marka, COUNT(*) AS ile`
*   **„dla każdej marki”** *(wynika z kontekstu — liczymy auta danej marki)* → `GROUP BY marka`
*   **„tylko te marki, które mają więcej niż 5 aut”** → `HAVING COUNT(*) > 5` *(nie znamy liczby aut danej marki przed zgrupowaniem, więc nie można tego wpisać w `WHERE`!)*

```sql
SELECT marka, COUNT(*) AS ile
FROM pojazdy
GROUP BY marka
HAVING COUNT(*) > 5;
```

#### Przykład E — `WHERE` i `HAVING` w jednym zapytaniu
> **Polecenie:**  
> *„Dla **każdego klienta (`id_klienta`)** policz **łączną kwotę jego zamówień** z tabeli `zamowienia`, biorąc pod uwagę **tylko zamówienia opłacone (`oplacone = 1`)**. Wyświetl wyłącznie klientów, którzy **wydali łącznie co najmniej 500 zł**.”*

Co dokładnie przekładamy na kod:
*   **„tylko zamówienia opłacone”** *(warunek na pojedynczy wiersz)* → `WHERE oplacone = 1`
*   **„Dla każdego klienta”** → `GROUP BY id_klienta`
*   **„łączną kwotę”** → `SUM(kwota)`
*   **„wydali łącznie co najmniej 500 zł”** *(warunek na wynik `SUM`)* → `HAVING SUM(kwota) >= 500`

```sql
SELECT id_klienta, SUM(kwota) AS suma_wydatkow
FROM zamowienia
WHERE oplacone = 1
GROUP BY id_klienta
HAVING SUM(kwota) >= 500;
```

---

> ⚠️ **Pułapki CKE:**  
> 1. **`WHERE` vs `HAVING` (najczęstszy błąd!):**  
>    * `WHERE` filtruje **pojedyncze wiersze przed grupowaniem** (np. `cena > 100`, `oplacone = 1`).  
>    * `HAVING` filtruje **gotowe grupy po grupowaniu** (zawsze tu trafiają warunki z `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`). Wpisanie `WHERE COUNT(*) > 5` zawsze wyrzuci błąd!  
> 2. **Brak `GROUP BY` przy zwykłej kolumnie:** Jeśli w `SELECT` masz zwykłą kolumnę i funkcję (np. `SELECT marka, COUNT(*)`), ale zapomnisz o `GROUP BY marka`, baza zgniecie wszystko w jeden losowy wiersz lub wyrzuci błąd.  
> 3. **`COUNT(*)` vs `COUNT(kolumna)`:** `COUNT(*)` liczy wszystkie wiersze (również z pustymi polami `NULL`), natomiast `COUNT(telefon)` zliczy tylko te wiersze, które mają wpisany numer telefonu (pominie `NULL`).

### 📝 Arkusze do przećwiczenia
* **`inf_03_2026_06_12_SG.pdf`** *(baza: `rowery`, [plik SQL](./sql_pliki/inf03_2026_06_12__rowery.sql))* – **Zapytanie 2:** `MIN`, `AVG`, `MAX` z grupowaniem `GROUP BY` dla każdego producenta i aliasami (`'najtańszy'`, `'średnia cena'`, `'najdroższy'`).
* **`inf_03_2024_06_06_SG.pdf`** *(baza: `konferencja`, [plik SQL](./sql_pliki/inf03_2024_06_06__baza.sql))* – **Zapytanie 2:** trzy agregacje w jednym zapytaniu (`AVG`, `SUM`, `COUNT`) z aliasami ze spacjami. *(Uwaga: w analizowanym zbiorze 80 arkuszy nie wystąpiła klauzula `HAVING`.)*

## 8. Relacje i łączenie tabel (`INNER JOIN`, `LEFT JOIN`)

W bazach danych informacje są rozbite na kilka tabel (np. osobno `klienci`, osobno `ksztalty`), żeby nie powtarzać tych samych danych. Gdy polecenie CKE zawiera zdanie ***„Należy posłużyć się relacją”*** lub prosi o kolumny z dwóch różnych tabel, musisz połączyć je za pomocą **`JOIN`**.

---

### Jak czytać diagramy CKE i dobierać klucze?

Złota zasada łączenia tabel w klauzuli `ON`:
> **Łączysz zawsze Klucz Obcy (FK) z jednej tabeli z Kluczem Głównym (PK) w drugiej tabeli.**  
> *(Nigdy nie łącz `tabela1.id = tabela2.id` — to najczęstszy błąd!)*

Na arkuszach INF.03 spotkasz **dwa rodzaje diagramów**:

#### Typ 1: Diagram z phpMyAdmin (linie prowadzą prosto do kolumn)

![Diagram relacji phpMyAdmin](./img/diagram_phpmyadmin.png)

Ten diagram jest najprostszy, bo **linia dotyka dokładnie tych dwóch kolumn, które masz wpisać po `ON`**:
*   **Żółty kluczyk** to klucz główny (PK), np. `ksztalty.id`.
*   Śledzisz niebieską linię od `klienci` do `ksztalty` → łączy `klienci.ksztalty_id` z `ksztalty.id`.
    *   Warunek łączenia: `ON klienci.ksztalty_id = ksztalty.id`
*   Śledzisz zieloną linię od `klienci` do `wzory` → łączy `klienci.wzory_id` z `wzory.id`.
    *   Warunek łączenia: `ON klienci.wzory_id = wzory.id`

#### Typ 2: Diagram z MySQL Workbench (linie prowadzą do całych tabel)

![Diagram relacji MySQL Workbench](./img/diagram_mysqlworkbench.png)

Tutaj linia **nie wskazuje konkretnej kolumny**, tylko sam fakt, że dwie tabele są połączone. Musisz sam dopasować klucze, patrząc na **ikony i nazwy kolumn**:
*   **Żółty kluczyk** = Klucz główny (PK), prawie zawsze nazywa się `id`.
*   **Czerwony romb** = Klucz obcy (FK), jego nazwa podpowiada, do której tabeli prowadzi (np. `idPacjenta` prowadzi do tabeli `Pacjent`, `idZlecenia` do `Zlecenie`, `idDiagnosty` do `Diagnosta`).
*   **Jak wyznaczyć połączenia z powyższego diagramu?**
    *   `Zlecenie` ↔ `Pacjent`: `ON Zlecenie.idPacjenta = Pacjent.id`
    *   `Wynik` ↔ `Zlecenie`: `ON Wynik.idZlecenia = Zlecenie.id`
    *   `Wynik` ↔ `Diagnosta`: `ON Wynik.idDiagnosty = Diagnosta.id`
*   **Zasada „mostu”:** Jeśli potrzebujesz danych z `Pacjent` oraz z `Wynik`, spójrz na diagram — **nie ma między nimi bezpośredniej linii**. Musisz przejść przez tabelę pośrednią (`Zlecenie`): `Pacjent` → `Zlecenie` → `Wynik`.

---

### Wzór składni (`INNER JOIN` vs `LEFT JOIN`)

```sql
SELECT tabela1.kolumnaA, tabela2.kolumnaB
FROM tabela1
INNER JOIN tabela2 ON tabela1.klucz_obcy = tabela2.id;
```

*   **`INNER JOIN`** *(domyślny na CKE)* – zwraca **tylko te wiersze**, które mają dopasowanie w obu tabelach. Jeśli zlecenie nie ma jeszcze wyniku, zniknie z listy.
*   **`LEFT JOIN`** – zwraca **wszystkie wiersze z lewej tabeli** (tej po `FROM`) oraz dopasowania z prawej. Jeśli w prawej tabeli nie ma dopasowania, w jej kolumnach pojawi się `NULL`.

---

### Jak czytać polecenie CKE? (Analiza przykładów)

#### Przykład A — łączenie 2 tabel (`INNER JOIN`)
> **Polecenie (na podstawie diagramu 1 — `paznokcie`):**  
> *„Wybierz **jedynie `imie` i `kolor` z tabeli `klienci`** oraz **odpowiadającą im nazwę kształtu z tabeli `ksztalty`** dla **kształtu `migdał`**. Należy posłużyć się relacją.”*

Co dokładnie przekładamy na kod:
*   **Kolumny do wyświetlenia:** `klienci.imie, klienci.kolor, ksztalty.ksztalt`
*   **Tabele do połączenia:** `klienci` i `ksztalty`
*   **Klucze z diagramu (niebieska linia):** `ON klienci.ksztalty_id = ksztalty.id`
*   **Warunek:** `WHERE ksztalty.ksztalt = 'migdał'`

```sql
SELECT klienci.imie, klienci.kolor, ksztalty.ksztalt
FROM klienci
INNER JOIN ksztalty ON klienci.ksztalty_id = ksztalty.id
WHERE ksztalty.ksztalt = 'migdał';
```

#### Przykład B — łączenie 3 tabel (metoda „od tabeli środkowej”)
> **Polecenie (na podstawie diagramu 2 — `Pacjent`, `Zlecenie`, `Wynik`):**  
> *„Wybierz **jedynie `imie` i `nazwisko` pacjenta** oraz **nazwę pliku z wynikiem (`plik`)** dla wszystkich wykonanych badań. Należy posłużyć się relacją.”*

Co dokładnie przekładamy na kod:
*   **Skąd bierzemy dane?** `imie` i `nazwisko` są w `Pacjent`, a `plik` jest w `Wynik`.
*   **Szukamy tabeli środkowej:** Na diagramie `Pacjent` nie ma bezpośredniej linii z `Wynik` — łączy je tabela **`Zlecenie`**.
*   **Najłatwiejszy schemat (`FROM` od środka):** Zaczynamy od tabeli środkowej (`FROM Zlecenie`) i robimy z niej dwa połączenia na boki:
    1. w jedną stronę do `Pacjent` (`ON Zlecenie.idPacjenta = Pacjent.id`)
    2. w drugą stronę do `Wynik` (`ON Zlecenie.id = Wynik.idZlecenia`)

```sql
SELECT Pacjent.imie, Pacjent.nazwisko, Wynik.plik
FROM Zlecenie
INNER JOIN Pacjent ON Zlecenie.idPacjenta = Pacjent.id
INNER JOIN Wynik ON Zlecenie.id = Wynik.idZlecenia;
```

> 💡 **Warto wiedzieć (drugi sposób):** Startowanie od tabeli środkowej jest najwygodniejsze, ale przy `INNER JOIN` **kolejność tabel nie zmienia wyniku**. Równie poprawnie można połączyć te tabele „łańcuszkiem” od jednego końca do drugiego (`Pacjent` → `Zlecenie` → `Wynik`):
> ```sql
> SELECT Pacjent.imie, Pacjent.nazwisko, Wynik.plik
> FROM Pacjent
> INNER JOIN Zlecenie ON Pacjent.id = Zlecenie.idPacjenta
> INNER JOIN Wynik ON Zlecenie.id = Wynik.idZlecenia;
> ```

#### Przykład C — `LEFT JOIN` (wszystkie rekordy z pierwszej tabeli, nawet bez dopasowania)
> **Polecenie (na podstawie diagramu 2 — `Zlecenie`, `Wynik`):**  
> *„Wybierz **`id` oraz `data` dla wszystkich zleceń** z tabeli `Zlecenie` oraz **odpowiadający im `plik` z tabeli `Wynik`** — również dla zleceń, które nie mają jeszcze wyniku.”*

Co dokładnie przekładamy na kod:
*   **„dla wszystkich zleceń … również tych bez wyniku”** → to sygnał, że `INNER JOIN` odpadnie (uciąłby zlecenia bez wyników). Używamy **`LEFT JOIN`**, stawiając `Zlecenie` jako tabelę główną po `FROM`.
*   **Uwaga na kolumnę `data`:** Występuje w obu tabelach (`Zlecenie.data` i `Wynik.data`), więc **musimy** napisać `Zlecenie.data`.

```sql
SELECT Zlecenie.id, Zlecenie.data, Wynik.plik
FROM Zlecenie
LEFT JOIN Wynik ON Zlecenie.id = Wynik.idZlecenia;
```
*(Dla zleceń bez wyniku w kolumnie `plik` pojawi się wartość `NULL`.)*

---

> ⚠️ **Pułapki CKE:**  
> 1. **Niejednoznaczna nazwa kolumny (`Column 'id' in field list is ambiguous`):** Jeśli obie łączone tabele mają kolumnę o tej samej nazwie (np. `id`, `nazwa`, `data`), **musisz** poprzedzić ją nazwą tabeli (np. `Zlecenie.data`), inaczej SQL wyrzuci błąd.  
> 2. **Łączenie `id = id`:** Zapis `ON klienci.id = ksztalty.id` nie wyrzuci błędu składni, ale połączy przypadkowych ludzi z przypadkowymi kształtami! Zawsze sprawdzaj na diagramie nazwę klucza obcego (`ksztalty_id`, `idZlecenia`).  
> 3. **Kolejność w `LEFT JOIN`:** Ma znaczenie! `A LEFT JOIN B` zachowa wszystkie wiersze z tabeli **A**. Jeśli zamienisz je miejscami, wynik będzie inny.

### 📝 Arkusze do przećwiczenia
* **`inf_03_2026_06_08_SG.pdf`** *(baza: `bazagier`, [plik SQL](./sql_pliki/inf03_2026_06_08__bazagier.sql))* – **Zapytanie 2 i 3:** `LEFT JOIN` z `GROUP BY` (wszyscy producenci, nawet z zerową liczbą gier) oraz złożone łączenie 3 tabel (`gry`, `producenci`, `wydawcy`).
* **`inf_03_2026_06_10_SG.pdf`** *(baza: `laboratorium`, [plik SQL](./sql_pliki/inf03_2026_06_10__laboratorium.sql))* – **Zapytanie 4:** łączenie 3 tabel (`Pacjent` – `Zlecenie` – `Wynik`) z użyciem `LEFT JOIN` (wszystkie zlecenia niezależnie od tego, czy mają wynik).

## 9. Modyfikacja danych i struktury (`INSERT`, `UPDATE`, `DELETE`, `ALTER TABLE`, `CREATE TABLE`)

W tej sekcji dzielimy polecenia na dwie grupy:
*   **Zmiana danych (wierszy w tabeli):** `INSERT` (dodaj), `UPDATE` (zmień), `DELETE` (usuń).
*   **Zmiana struktury (budowy tabeli):** `ALTER TABLE` (zmodyfikuj tabelę), `CREATE TABLE` (utwórz nową tabelę).

### Wzór składni
```sql
-- 1. Dodawanie nowego rekordu
INSERT INTO nazwa_tabeli (kolumna1, kolumna2)
VALUES ('tekst', 123);

-- 2. Aktualizacja istniejących rekordów
UPDATE nazwa_tabeli
SET kolumna1 = 'nowa_wartosc', kolumna2 = kolumna2 + 10
WHERE id = 5;

-- 3. Usuwanie rekordów
DELETE FROM nazwa_tabeli
WHERE id = 5;

-- 4. Zmiana struktury tabeli (dodanie / usunięcie kolumny)
ALTER TABLE nazwa_tabeli
ADD COLUMN nowa_kolumna INT;

-- 5. Tworzenie nowej tabeli
CREATE TABLE nowa_tabela (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nazwa VARCHAR(50) NOT NULL,
    cena DECIMAL(10,2)
);
```

**Najczęstsze typy danych na INF.03:**
*   `INT` – liczby całkowite (np. `id`, `ilosc`, `doplata`).
*   `VARCHAR(n)` – krótki tekst o maksymalnej długości `n` znaków (np. `VARCHAR(50)`).
*   `TEXT` – długi tekst bez podawania limitu w nawiasie (np. `opis`, `informacje`).
*   `DATE` / `DATETIME` – data (`'2024-05-23'`) lub data z godziną.
*   `DECIMAL(10,2)` lub `FLOAT` – liczby zmiennoprzecinkowe (np. `cena`).

---

### Jak czytać polecenie CKE? (Analiza przykładów)

#### Przykład A — dodawanie rekordu (`INSERT INTO`)
> **Polecenie:**  
> *„Wstaw do tabeli **`klienci`** nowy rekord: **`imie` = `Anna`**, **`nazwisko` = `Nowak`**, **`topKlient` = `1`**. Klucz główny `id` ma nadać się automatycznie.”*

Co dokładnie przekładamy na kod:
*   **„Wstaw do tabeli `klienci`”** → `INSERT INTO klienci (imie, nazwisko, topKlient)` *(wymieniamy tylko te kolumny, które podajemy — pomijamy `id`, żeby zadziałał `AUTO_INCREMENT`)*
*   **Wartości w tej samej kolejności:** → `VALUES ('Anna', 'Nowak', 1)`

```sql
INSERT INTO klienci (imie, nazwisko, topKlient)
VALUES ('Anna', 'Nowak', 1);
```

#### Przykład B — aktualizacja danych (`UPDATE`)
> **Polecenie:**  
> *„Zaktualizuj **cenę** w tabeli **`towary`**, zwiększając ją o **10%** dla towaru o **`id` równym 4**.”*

Co dokładnie przekładamy na kod:
*   **„Zaktualizuj … w tabeli `towary`”** → `UPDATE towary`
*   **„cenę … zwiększając ją o 10%”** → `SET cena = cena * 1.1`
*   **„dla towaru o `id` równym 4”** → `WHERE id = 4`

```sql
UPDATE towary
SET cena = cena * 1.1
WHERE id = 4;
```

#### Przykład C — usuwanie rekordu (`DELETE`)
> **Polecenie:**  
> *„Usuń z tabeli **`klienci`** rekord o **`id` równym 12**.”*

Co dokładnie przekładamy na kod:
*   **„Usuń z tabeli `klienci`”** → `DELETE FROM klienci`
*   **„rekord o `id` równym 12”** → `WHERE id = 12`

```sql
DELETE FROM klienci
WHERE id = 12;
```

#### Przykład D — modyfikacja struktury tabeli (`ALTER TABLE`)
> **Polecenie (z `paznokcie.sql`):**  
> *„**Zmodyfikuj strukturę** tabeli **`wzory`**, poprzez **dodanie kolumny** o nazwie **`doplata`**, dowolnego **typu całkowitego**.”*

Co dokładnie przekładamy na kod:
*   **„Zmodyfikuj strukturę tabeli `wzory`”** → `ALTER TABLE wzory`
*   **„dodanie kolumny o nazwie `doplata`, typu całkowitego”** → `ADD COLUMN doplata INT` *(słowo `COLUMN` jest opcjonalne, ale warto je pisać dla czytelności)*

```sql
ALTER TABLE wzory
ADD COLUMN doplata INT;
```
*(Inny przykład CKE: dodanie pola typu tekstowego o nazwie `informacje` do tabeli `dostawcy` → `ALTER TABLE dostawcy ADD COLUMN informacje TEXT;`)*

#### Przykład E — tworzenie nowej tabeli (`CREATE TABLE`)
> **Polecenie:**  
> *„Utwórz tabelę **`promocje`** z polami: **`id`** (liczba całkowita, klucz główny, automatycznie numerowana), **`nazwa`** (tekst do 100 znaków, pole wymagane), **`rabat`** (liczba całkowita).”*

Co dokładnie przekładamy na kod:
*   **„liczba całkowita, klucz główny, automatycznie numerowana”** → `id INT AUTO_INCREMENT PRIMARY KEY`
*   **„tekst do 100 znaków, pole wymagane”** → `nazwa VARCHAR(100) NOT NULL`
*   **„liczba całkowita”** → `rabat INT`

```sql
CREATE TABLE promocje (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nazwa VARCHAR(100) NOT NULL,
    rabat INT
);
```

---

> ⚠️ **Pułapki CKE:**  
> 1. **Brak `WHERE` w `UPDATE` i `DELETE`:** Jeśli pominiesz `WHERE`, zmienisz ceny **wszystkim** produktom albo usuniesz **całą zawartość tabeli**. Przed kliknięciem „Wykonaj” zawsze sprawdź warunek `WHERE`.  
> 2. **`VARCHAR` bez rozmiaru:** Zapis `nazwa VARCHAR` wyrzuci błąd — `VARCHAR` **zawsze** wymaga podania limitu znaków w nawiasie (np. `VARCHAR(50)`). Jeśli nie ma podanego limitu w poleceniu, bezpieczniej użyć `TEXT`.  
> 3. **Kolejność wartości w `INSERT`:** Wartości w `VALUES (...)` muszą dokładnie odpowiadać kolejnością i liczbą kolumnom wypisanym po nazwie tabeli.

### 📝 Arkusze do przećwiczenia
* **`inf_03_2025_06_04_SG.pdf`** *(baza: `przewozy`, [plik SQL](./sql_pliki/inf03_2025_06_04__baza.sql))* – **Zapytanie 2 i 3:** wstawianie nowego rekordu (`INSERT INTO`) oraz usuwanie wskazanego wiersza (`DELETE FROM ... WHERE id_zadania = 2`).
* **`inf_03_2023_01_03_SG.pdf`** *(baza: `kwiaciarnia`, [plik SQL](./sql_pliki/inf03_2023_01_03__kwiaciarnia.sql))* – **Zapytanie 4:** tworzenie nowej tabeli `klienci` (`CREATE TABLE` z `AUTO_INCREMENT`, `PRIMARY KEY`, `NOT NULL`, `VARCHAR(15)`).

## 10. Widoki / perspektywy (`CREATE VIEW`)

Widok (w arkuszach CKE nazywany też **perspektywą**) to po prostu **zapisane na stałe zapytanie `SELECT`**, które zachowuje się jak wirtualna tabela. Nie kopiuje danych — za każdym razem, gdy go otwierasz, pobiera aktualne wyniki z oryginalnej tabeli.

### Wzór składni
```sql
CREATE VIEW nazwa_widoku AS
SELECT kolumna1, kolumna2
FROM nazwa_tabeli
WHERE warunek;
```

---

### Jak czytać polecenie CKE? (Analiza przykładu)

> **Polecenie (z `malarz.sql`):**  
> *„**Utwórz widok (perspektywę)** o nazwie **`pomieszczenie1`**, w którym znajdują się **jedynie pola `id_sciany`, `id_farby`, `liczba_puszek`** dla **pomieszczenia o `id` równym 1**.”*

Co dokładnie przekładamy na kod:
*   **„Utwórz widok o nazwie `pomieszczenie1`”** → `CREATE VIEW pomieszczenie1 AS`
*   **Reszta to zwykły `SELECT`:**
    *   **„jedynie pola `id_sciany`, `id_farby`, `liczba_puszek`”** → `SELECT id_sciany, id_farby, liczba_puszek`
    *   **„dla pomieszczenia o `id` równym 1”** → `WHERE id_pomieszczenia = 1` *(dokładną nazwę kolumny sprawdzamy w strukturze tabeli `malowanie`)*

```sql
CREATE VIEW pomieszczenie1 AS
SELECT id_sciany, id_farby, liczba_puszek
FROM malowanie
WHERE id_pomieszczenia = 1;
```

> ⚠️ **Pułapki CKE:**  
> 1. **Najpierw przetestuj sam `SELECT`!** Zanim dopiszesz `CREATE VIEW ... AS`, uruchom samo zapytanie `SELECT`, żeby upewnić się, że zwraca poprawne wyniki.  
> 2. **Nie zapomnij o słowie `AS`:** Po nazwie widoku **zawsze** musi stać `AS` (bez niego SQL wyrzuci błąd składni).  
> 3. **Sprawdzenie efektu:** Po utworzeniu widoku pojawi się on w lewym panelu phpMyAdmin w zakładce **Widoki** — możesz go też odpytać jak zwykłą tabelę: `SELECT * FROM pomieszczenie1;`.

### 📝 Arkusze do przećwiczenia
* **`inf_03_2026_06_03_SG.pdf`** *(baza: `sklep`, [plik SQL](./sql_pliki/inf03_2026_06_03__sklep.sql))* – **Zapytanie 2 i 3:** utworzenie widoku (perspektywy) `komody` (`CREATE VIEW ... AS`) dla kategorii równej 3 oraz wykorzystanie tego widoku w kolejnym zapytaniu `SELECT` do obliczenia `AVG`, `MIN` i `MAX`.

## 11. Użytkownicy i uprawnienia (`CREATE USER`, `GRANT`, `REVOKE`)

To jeden z najczęstszych „pewniaków” na egzaminie INF.03 (często jako Zapytanie 4). Uczniowie często je pomijają, mimo że składnia jest krótka i powtarzalna.

### Wzór składni
```sql
-- 1. Tworzenie użytkownika z hasłem
CREATE USER 'nazwa'@'localhost' IDENTIFIED BY 'Haslo123!';

-- 2. Nadawanie uprawnień do konkretnej tabeli
GRANT SELECT, INSERT, UPDATE ON nazwa_bazy.nazwa_tabeli TO 'nazwa'@'localhost';

-- 3. Nadawanie uprawnień do WSZYSTKICH tabel w bazie
GRANT SELECT ON nazwa_bazy.* TO 'nazwa'@'localhost';

-- 4. Odbieranie uprawnień
REVOKE INSERT ON nazwa_bazy.nazwa_tabeli FROM 'nazwa'@'localhost';

-- 5. Usuwanie użytkownika
DROP USER 'nazwa'@'localhost';
```

**Najczęstsze uprawnienia w arkuszach CKE:**
*   `SELECT` – odczyt / przeglądanie danych.
*   `INSERT` – dodawanie nowych rekordów.
*   `UPDATE` – modyfikacja / aktualizacja danych.
*   `DELETE` – usuwanie rekordów.
*   `CREATE`, `ALTER`, `DROP` – tworzenie, modyfikacja i usuwanie tabel.
*   `ALL PRIVILEGES` – wszystkie uprawnienia.

---

### Jak czytać polecenie CKE? (Analiza przykładów)

#### Przykład A — tworzenie użytkownika (`CREATE USER`)
> **Polecenie:**  
> *„Utwórz użytkownika **`kierownik`** łączącego się z **`localhost`** z hasłem **`Kierownik1!`**.”*

Co dokładnie przekładamy na kod:
*   **„Utwórz użytkownika `kierownik` łączącego się z `localhost`”** → `CREATE USER 'kierownik'@'localhost'`
*   **„z hasłem `Kierownik1!`”** → `IDENTIFIED BY 'Kierownik1!'`

```sql
CREATE USER 'kierownik'@'localhost' IDENTIFIED BY 'Kierownik1!';
```

#### Przykład B — nadawanie uprawnień (`GRANT ... TO`)
> **Polecenie:**  
> *„Nadaj użytkownikowi **`kierownik`** (z `localhost`) prawa do **przeglądania i aktualizacji danych** w **tabeli `towary`** w **bazie `sklep`**.”*

Co dokładnie przekładamy na kod:
*   **„prawa do przeglądania i aktualizacji”** → `GRANT SELECT, UPDATE`
*   **„w tabeli `towary` w bazie `sklep`”** → `ON sklep.towary` *(gdyby polecenie mówiło „dla wszystkich tabel w bazie `sklep`”, wpisalibyśmy `ON sklep.*`)*
*   **„użytkownikowi `kierownik` (z `localhost`)”** → `TO 'kierownik'@'localhost'`

```sql
GRANT SELECT, UPDATE ON sklep.towary TO 'kierownik'@'localhost';
```

#### Przykład C — odbieranie uprawnień (`REVOKE ... FROM`)
> **Polecenie:**  
> *„Odbierz użytkownikowi **`kierownik`** (z `localhost`) prawo do **aktualizacji danych** w **tabeli `towary`** w **bazie `sklep`**.”*

Co dokładnie przekładamy na kod:
*   **„Odbierz … prawo do aktualizacji”** → `REVOKE UPDATE`
*   **„w tabeli `towary` w bazie `sklep`”** → `ON sklep.towary`
*   **„użytkownikowi `kierownik`”** → `FROM 'kierownik'@'localhost'` *(uwaga: przy `REVOKE` jest `FROM`, a nie `TO`!)*

```sql
REVOKE UPDATE ON sklep.towary FROM 'kierownik'@'localhost';
```

---

> ⚠️ **Pułapki CKE:**  
> 1. **Apostrofy wokół nazwy i hosta:** Zawsze zapisuj osobno: `'kierownik'@'localhost'`. Zapis `'kierownik@localhost'` (jedne apostrofy na całość) utworzy użytkownika o dziwnej nazwie z małpą i nie zadziała poprawnie.  
> 2. **`GRANT ... TO` vs `REVOKE ... FROM`:** Nadajemy uprawnienia **komuś** (`TO`), ale odbieramy **od kogoś** (`FROM`).  
> 3. **Wielkość liter w haśle:** Hasło jest wrażliwe na wielkość liter — przepisz je co do znaku z arkusza (włącznie ze znakami specjalnymi typu `!`, `@`, `#`).  
> 4. **Kropka i gwiazdka (`baza.*`):** Jeśli polecenie dotyczy całej bazy (wszystkich tabel), pisz `nazwa_bazy.*`, a nie samo `nazwa_bazy`.

### 📝 Arkusze do przećwiczenia
* **`inf_03_2022_06_02_SG.pdf`** *(baza: `samochody`, [plik SQL](./sql_pliki/inf03_2022_06_02__baza.sql))* – **Zapytanie 4 i 5:** utworzenie użytkownika (`CREATE USER 'jan'@'localhost'`) oraz nadanie praw (`GRANT SELECT, INSERT, UPDATE`) do tabeli `samochody`.
* **`inf_03_2024_01_05_SG.pdf`** *(baza: `salon`, [plik SQL](./sql_pliki/inf03_2024_01_05__egzamin.sql))* – **Zapytanie 3 i 4:** utworzenie użytkownika (`CREATE USER 'kosmetyczka'@'localhost'`) oraz nadanie uprawnień (`GRANT SELECT, UPDATE`) do tabeli `salon.uslugi`. *(Uwaga: w analizowanym zbiorze 80 arkuszy nie wystąpiło polecenie `REVOKE`.)*