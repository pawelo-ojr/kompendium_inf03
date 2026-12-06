# 🗄️ SQL — Kompendium INF.03

Szybka powtórka z baz danych (MySQL / MariaDB) pod egzamin praktyczny INF.03.  
Każdy dział zawiera **wzór składni**, **pułapkę CKE** oraz **zadania do przećwiczenia** w phpMyAdmin (XAMPP).

### Spis treści
1. [Podstawy i filtrowanie (`SELECT`)](#1-podstawy-i-filtrowanie-select)
2. [Funkcje agregujące i grupowanie](#2-funkcje-agregujące-i-grupowanie)
3. [Łączenie tabel (`JOIN`)](#3-łączenie-tabel-join)
4. [Modyfikacja danych i struktury (DML / DDL)](#4-modyfikacja-danych-i-struktury-dml--ddl)
5. [Użytkownicy i uprawnienia (DCL)](#5-użytkownicy-i-uprawnienia-dcl)
6. [Checklista: najczęstsze pułapki CKE](#6-checklista-najczęstsze-pułapki-cke)

> **Jak ćwiczyć?** Pobierz plik `.sql` z folderu [`bazy/`](./bazy/), zaimportuj go w phpMyAdmin do nowej bazy danych i wpisz zapytanie w zakładce **SQL**. Odpowiedź rozwijaj dopiero po własnej próbie.

---

## 1. Podstawy i filtrowanie (`SELECT`)

### Wzór składni
```sql
SELECT DISTINCT kolumna1, kolumna2
FROM tabela
WHERE kolumna1 LIKE 'A%' AND kolumna2 BETWEEN 10 AND 50
ORDER BY kolumna2 DESC
LIMIT 5;
```

*   `LIKE 'A%'` – zaczyna się na „A” (`%` = dowolny ciąg znaków, `_` = dokładnie jeden znak).
*   `IS NULL` / `IS NOT NULL` – sprawdzanie pustych wartości (nigdy nie pisz `= NULL`).
*   `ORDER BY ... ASC` (rosnąco – domyślnie) / `DESC` (malejąco).

> ⚠️ **Pułapka CKE:** Jeśli polecenie prosi o *„wypisanie wyłącznie nazw produktów”*, użyj `SELECT nazwa`, a **nie** `SELECT *`. Za nadmiarowe kolumny egzaminator może odjąć punkt.

### Zadania do przećwiczenia
*   **Baza:** [`2024-06-sklep.sql`](./bazy/2024-06-sklep.sql) *(podmień na własny plik)*
*   **Polecenie:** Wybierz jedynie pola `nazwa` i `cena` z tabeli `towary` dla produktów, których cena jest mniejsza niż 50 zł. Wynik posortuj malejąco według ceny.

<details>
<summary>👁️ Pokaż rozwiązanie</summary>

```sql
SELECT nazwa, cena
FROM towary
WHERE cena < 50
ORDER BY cena DESC;
```
</details>

---

## 2. Funkcje agregujące i grupowanie

### Wzór składni
```sql
SELECT kategoria, COUNT(*) AS ile_produktow, AVG(cena) AS srednia_cena
FROM towary
WHERE dostepny = 1
GROUP BY kategoria
HAVING COUNT(*) > 3;
```

*   Podstawowe funkcje: `COUNT()`, `SUM()`, `AVG()`, `MIN()`, `MAX()`.
*   `WHERE` filtruje **wiersze przed grupowaniem**.
*   `HAVING` filtruje **grupy po grupowaniu** (używaj go zawsze dla warunków na `COUNT`, `SUM`, `AVG` itp.).

> ⚠️ **Pułapka CKE:** Użycie funkcji agregującej (np. `COUNT(id)`) w klauzuli `WHERE` zawsze zwraca błąd składni. Takie warunki muszą trafić do `HAVING`.

### Zadania do przećwiczenia
*   **Baza:** [`2024-01-wedkowanie.sql`](./bazy/2024-01-wedkowanie.sql) *(podmień na własny plik)*
*   **Polecenie:** Policz liczbę ryb dla każdego `styl_zycia` z tabeli `ryby`. Wyświetl kolumnę `styl_zycia` oraz liczbę ryb pod aliasem `liczba`.

<details>
<summary>👁️ Pokaż rozwiązanie</summary>

```sql
SELECT styl_zycia, COUNT(*) AS liczba
FROM ryby
GROUP BY styl_zycia;
```
</details>

---

## 3. Łączenie tabel (`JOIN`)

### Wzór składni
```sql
SELECT t.nazwa, p.nazwa_producenta
FROM towary AS t
INNER JOIN producenci AS p ON t.producent_id = p.id
WHERE p.kraj = 'Polska';
```

*   `INNER JOIN` – zwraca tylko wiersze mające dopasowanie w obu tabelach (najczęstszy na INF.03).
*   `LEFT JOIN` – zwraca wszystkie wiersze z lewej tabeli + dopasowania z prawej (lub `NULL`).
*   Możesz łączyć więcej niż 2 tabele, dopisując kolejne linijki `INNER JOIN ... ON ...`.

> ⚠️ **Pułapka CKE:** Gdy dwie łączone tabele mają kolumnę o tej samej nazwie (np. `id` lub `nazwa`), musisz poprzedzić ją nazwą tabeli lub aliasem (np. `towary.nazwa`), inaczej MySQL rzuci błąd *Column 'nazwa' in field list is ambiguous*.

### Zadania do przećwiczenia
*   **Baza:** [`2023-06-biblioteka.sql`](./bazy/2023-06-biblioteka.sql) *(podmień na własny plik)*
*   **Polecenie:** Wyświetl `tytul` książki oraz `imie` i `nazwisko` jej autora, łącząc tabele `ksiazki` i `autorzy` relacją.

<details>
<summary>👁️ Pokaż rozwiązanie</summary>

```sql
SELECT ksiazki.tytul, autorzy.imie, autorzy.nazwisko
FROM ksiazki
INNER JOIN autorzy ON ksiazki.id_autor = autorzy.id;
```
</details>

---

## 4. Modyfikacja danych i struktury (DML / DDL)

### Wzór składni
```sql
-- Dodawanie rekordu
INSERT INTO klienci (imie, nazwisko, miasto)
VALUES ('Jan', 'Kowalski', 'Bydgoszcz');

-- Aktualizacja rekordu
UPDATE towary
SET cena = cena * 1.1
WHERE id = 5;

-- Usuwanie rekordu
DELETE FROM towary
WHERE id = 5;

-- Zmiana struktury tabeli (dodanie kolumny)
ALTER TABLE klienci
ADD COLUMN telefon VARCHAR(15);
```

> ⚠️ **Pułapka CKE:** Brak klauzuli `WHERE` w `UPDATE` lub `DELETE` nadpisuje lub kasuje **całą tabelę**. Zawsze sprawdzaj warunek `WHERE` przed kliknięciem „Wykonaj”.

### Zadania do przećwiczenia
*   **Baza:** [`2024-06-sklep.sql`](./bazy/2024-06-sklep.sql) *(podmień na własny plik)*
*   **Polecenie:** Zaktualizuj cenę towaru o `id = 3` w tabeli `towary`, ustawiając ją na `29.99`.

<details>
<summary>👁️ Pokaż rozwiązanie</summary>

```sql
UPDATE towary
SET cena = 29.99
WHERE id = 3;
```
</details>

---

## 5. Użytkownicy i uprawnienia (DCL)

### Wzór składni
```sql
-- Tworzenie użytkownika z hasłem (tylko lokalny serwer)
CREATE USER 'jan'@'localhost' IDENTIFIED BY 'TajneHaslo123';

-- Nadanie wybranych uprawnień do konkretnej bazy i tabeli
GRANT SELECT, INSERT, UPDATE ON nazwa_bazy.nazwa_tabeli TO 'jan'@'localhost';

-- Nadanie uprawnień do wszystkich tabel w bazie
GRANT SELECT ON nazwa_bazy.* TO 'jan'@'localhost';

-- Odebranie uprawnień
REVOKE INSERT ON nazwa_bazy.nazwa_tabeli FROM 'jan'@'localhost';
```

> ⚠️ **Pułapka CKE:** Zwróć uwagę na hosta w poleceniu. CKE niemal zawsze wymaga `'nazwa_uzytkownika'@'localhost'`. Pamiętaj też o wielkości liter w haśle — musi być identyczne co do znaku z treścią arkusza.

### Zadania do przećwiczenia
*   **Polecenie:** Utwórz użytkownika `kierownik` łączącego się z `localhost` z hasłem `Kierownik1!`, a następnie nadaj mu uprawnienia do odczytu (`SELECT`) oraz aktualizacji (`UPDATE`) wszystkich tabel w bazie `sklep`.

<details>
<summary>👁️ Pokaż rozwiązanie</summary>

```sql
CREATE USER 'kierownik'@'localhost' IDENTIFIED BY 'Kierownik1!';
GRANT SELECT, UPDATE ON sklep.* TO 'kierownik'@'localhost';
```
</details>

---

## 6. Checklista: najczęstsze pułapki CKE

Przed zapisaniem pliku `kwerendy.txt` i zrobieniem zrzutów ekranu sprawdź te 5 rzeczy:

- [ ] **Format pliku `kwerendy.txt`:** Każde zapytanie oznacz numerem (np. `Zapytanie 1:`, `Zapytanie 2:`) dokładnie tak, jak wymaga instrukcja.
- [ ] **Cudzysłowy:** Wartości tekstowe i daty zapisuj w apostrofach (`'2024-06-01'`), a nazwy kolumn/tabel bez cudzysłowów lub w grawisach (`` `tabela` ``).
- [ ] **Zrzuty ekranu:** Na screenie z phpMyAdmin musi być wyraźnie widać **treść zapytania** oraz **wynik działania** (tabelę z rekordami lub zielony komunikat sukcesu).
- [ ] **Kolejność importu:** Zawsze najpierw utwórz nową bazę danych o dokładnej nazwie z arkusza (kodowanie `utf8_polish_ci` lub `utf8mb4_general_ci`), zaznacz ją po lewej stronie i dopiero wtedy kliknij **Import**.
- [ ] **Średniki:** Zamykaj każde zapytanie średnikiem `;`, szczególnie jeśli testujesz kilka zapytań naraz.