## 1. Podstawy PHP (znaczniki, zmienne, wyświetlanie)

PHP to język działający **po stronie serwera** (w XAMPP). Przeglądarka nigdy nie widzi kodu PHP — dostaje od serwera wyłącznie gotowy HTML, który PHP wygenerowało.

### 1. Gdzie i jak umieszczać kod PHP?
*   **Rozszerzenie pliku:** Plik **musi** mieć rozszerzenie **`.php`** (np. `index.php`, `sklep.php`). W pliku `.html` kod PHP w ogóle się nie uruchomi.
*   **Znaczniki:** Kod PHP zawsze zamykamy w znacznikach `<?php ... ?>`.
*   **Gdzie wklejać?** Dokładnie w tym miejscu pliku HTML, w którym arkusz CKE wskazuje *„efekt działania skryptu 1”* (np. wewnątrz konkretnego `<section>`, `<table>`, `<ul>` lub `<select>`). W jednym pliku możesz mieć wiele osobnych bloków `<?php ... ?>`.

```html
<main>
    <h2>Lista produktów</h2>
    <?php
        // Tutaj wpisujesz kod PHP — wynik pojawi się dokładnie pod nagłówkiem h2
    ?>
</main>
```

### 2. Tworzenie zmiennych
Nazwa każdej zmiennej w PHP **zawsze zaczyna się od znaku dolara `$`**. Nie trzeba podawać typu danych (PHP rozpoznaje go sam). Każdą instrukcję kończymy średnikiem `;`.

```php
<?php
    $imie = "Jan";        // tekst (string) — w cudzysłowie lub apostrofach
    $cena = 49.99;        // liczba zmiennoprzecinkowa (kropka, nie przecinek!)
    $ilosc = 5;           // liczba całkowita
?>
```

### 3. Wyświetlanie treści i kodu HTML (`echo`)
Do wypisywania tekstu, zmiennych oraz znaczników HTML służy instrukcja **`echo`**.

```php
<?php
    $produkt = "Farba czerwona";
    $cena = 35;

    // 1. Zwykły tekst ze znacznikiem HTML
    echo "<h3>Oferta dnia</h3>";

    // 2. Wstawienie zmiennej bezpośrednio w podwójny cudzysłów (najprostsze!)
    echo "<p>Produkt: $produkt</p>";

    // 3. Łączenie tekstu i zmiennych kropką (konkatenacja)
    echo "<p>Cena: " . $cena . " zł</p>";
?>
```

> 💡 **Cudzysłowy przy atrybutach HTML:** Jeśli w `echo` wypisujesz znacznik z atrybutami (np. `<img src="...">` lub `<a href="...">`), użyj **podwójnych cudzysłowów na zewnątrz** i **pojedynczych apostrofów w środku**:
> ```php
> echo "<img src='obraz1.jpg' alt='Zdjęcie'>";
> ```

---

### Jak czytać polecenie CKE? (Analiza przykładu)

> **Przykładowe polecenie:**  
> *„W bloku prawym wstaw **skrypt 1**, który utworzy zmienną z ceną równą `25`, a następnie wyświetli **akapit** o treści: `Koszt usługi: 25 zł`.”*

Co dokładnie przekładamy na kod:
*   **„W bloku prawym wstaw skrypt 1”** → wchodzimy w HTML do `<section id="prawy">` (lub `<aside>`) i otwieramy `<?php ... ?>`.
*   **„utworzy zmienną z ceną równą `25`”** → `$cena = 25;`
*   **„wyświetli akapit o treści: `Koszt usługi: 25 zł`”** → `echo "<p>Koszt usługi: $cena zł</p>";`

```html
<section id="prawy">
    <?php
        $cena = 25;
        echo "<p>Koszt usługi: $cena zł</p>";
    ?>
</section>
```

---

> ⚠️ **Pułapki CKE:**  
> 1. **Otwieranie pliku dwuklikiem:** Nigdy nie otwieraj pliku `.php` klikając go w folderze (adres `file:///C:/xampp/...`). Zawsze uruchamiaj stronę przez przeglądarkę wpisując **`http://localhost/nazwa_folderu/index.php`**.  
> 2. **Brak średnika `;` lub dolara `$`:** Zapomniany średnik na końcu linii albo napisanie `cena = 25;` zamiast `$cena = 25;` od razu wysypie stronę błędem *Parse error*.  
> 3. **Wielkość liter w zmiennych:** `$Cena` i `$cena` to dla PHP dwie zupełnie różne zmienne.  
> 4. **Pojedyncze apostrofy nie czytają zmiennych:** Zapis `echo 'Cena: $cena';` wypisze dosłownie napis `$cena` zamiast liczby. Jeśli wrzucasz zmienną w środek napisu, używaj podwójnych cudzysłowów `"..."`.

## 2. Łączenie z bazą danych (`mysqli_connect`, `mysqli_close`)

Żeby PHP mogło pobrać lub zapisać dane w bazie MySQL (w XAMPP), musi najpierw nawiązać z nią połączenie, a na samym końcu je zamknąć. Na egzaminie INF.03 najprościej i najbezpieczniej korzystać z funkcji **`mysqli_connect()`** oraz **`mysqli_close()`**.

### Wzór składni
```php
<?php
    // 1. Nawiązanie połączenia z bazą danych
    $polaczenie = mysqli_connect("localhost", "root", "", "nazwa_bazy");

    // ... tutaj wykonujesz zapytania do bazy ...

    // 2. Zamknięcie połączenia (OBOWIĄZKOWE na CKE!)
    mysqli_close($polaczenie);
?>
```

**4 obowiązkowe parametry `mysqli_connect()` (zawsze w tej kolejności!):**
1. `"localhost"` – adres serwera bazy danych.
2. `"root"` – nazwa użytkownika (domyślny w XAMPP).
3. `""` – hasło (domyślnie puste w XAMPP — dwa cudzysłowy bez spacji w środku!).
4. `"nazwa_bazy"` – dokładna nazwa bazy danych utworzonej wcześniej w phpMyAdmin.

*(Zmienna `$polaczenie` przechowuje aktywne połączenie z bazą — używaj tej samej nazwy w całym skrypcie).*

---

### Jak czytać polecenie CKE? (Analiza przykładu)

> **Przykładowe polecenie:**  
> *„Skrypt **łączy się z serwerem bazodanowym na `localhost`**, **użytkownik `root` bez hasła**, **baza danych o nazwie `sklep`**. Po wykonaniu operacji skrypt **zamyka połączenie z serwerem**.”*

Co dokładnie przekładamy na kod:
*   **„łączy się z serwerem bazodanowym na `localhost`, użytkownik `root` bez hasła, baza danych o nazwie `sklep`”** → `$polaczenie = mysqli_connect("localhost", "root", "", "sklep");`
*   **„zamyka połączenie z serwerem”** → `mysqli_close($polaczenie);`

```php
<?php
    $polaczenie = mysqli_connect("localhost", "root", "", "sklep");

    // Miejsce na zapytania SQL i wyświetlanie wyników

    mysqli_close($polaczenie);
?>
```

---

> ⚠️ **Pułapki CKE:**  
> 1. **Zapomniane `mysqli_close($polaczenie);`:** CKE prawie zawsze przyznaje osobny punkt za zamknięcie połączenia. Zawsze dopisuj tę linijkę na końcu skryptu. > 2. **Spacja zamiast pustego hasła:** Hasło puste to `""`, a **nie** `" "`. Spacja w środku wyrzuci błąd autoryzacji *Access denied for user 'root'@'localhost'*. > 3. **Literówka w nazwie bazy:** Jeśli w phpMyAdmin nazwałeś bazę `sklep`, a w kodzie wpisałeś `Sklep2`, dostaniesz błąd *Unknown database*. > 4. **Kilka skryptów na jednej stronie:** Jeśli w jednym pliku masz Skrypt 1 i Skrypt 2, najbezpieczniej w każdym z nich osobno otworzyć i zamknąć połączenie — albo otworzyć je raz na górze strony, a `mysqli_close($polaczenie);` wrzucić dopiero w ostatnim skrypcie na dole pliku.

## 3. Wykonywanie zapytań `SELECT` i wyświetlanie wyników (`mysqli_query`, `while`)

To najważniejszy schemat w całym PHP na egzaminie INF.03 — pojawia się praktycznie w każdym arkuszu. Służy do pobrania danych z bazy i wygenerowania na ich podstawie kodu HTML.

---

### Ogólny schemat (zawsze te same 4 kroki)

```php
<?php
    // 1. Połączenie z bazą
    $polaczenie = mysqli_connect("localhost", "root", "", "nazwa_bazy");

    // 2. Zapisanie zapytania SQL w zmiennej i wysłanie go do bazy
    $zapytanie = "SELECT kolumna1, kolumna2 FROM tabela;";
    $wynik = mysqli_query($polaczenie, $zapytanie);

    // 3. Pętla while — pobiera z wyniku po JEDNYM wierszu aż do końca tabeli
    while ($wiersz = mysqli_fetch_row($wynik)) {
        echo "<p>" . $wiersz[0] . " - " . $wiersz[1] . "</p>";
    }

    // 4. Zamknięcie połączenia
    mysqli_close($polaczenie);
?>
```

**Jak działa `while ($wiersz = mysqli_fetch_row($wynik))`?**
*   `mysqli_fetch_row($wynik)` wyciąga z bazy **jeden wiersz** i zapisuje go jako tablicę indeksowaną liczbami **od zera**:
    *   `$wiersz[0]` → pierwsza kolumna z `SELECT` (`kolumna1`)
    *   `$wiersz[1]` → druga kolumna z `SELECT` (`kolumna2`)
    *   `$wiersz[2]` → trzecia kolumna z `SELECT` itd.
*   Pętla kręci się automatycznie tyle razy, ile wierszy zwróciło zapytanie SQL — gdy wiersze się skończą, pętla sama się zatrzymuje.

> 💡 **`mysqli_fetch_row()` vs `mysqli_fetch_array()` — co wybrać?**
> *   **`mysqli_fetch_row($wynik)`** *(używane poniżej)* – zwraca tablicę **tylko z numerami** (`$wiersz[0]`, `$wiersz[1]`). Jest krótsze, szybsze w pisaniu i odporne na długie lub kłopotliwe nazwy kolumn (np. z aliasami lub funkcjami jak `COUNT(*)` czy `AVG(cena)`).
> *   **`mysqli_fetch_array($wynik)`** – zwraca tablicę z **numerami ORAZ nazwami kolumn** (możesz pisać zarówno `$wiersz[0]`, jak i `$wiersz['nazwa']`). Przydaje się, gdy masz bardzo dużo kolumn i łatwo się pogubić w numeracji.

---

### Przykłady (jak czytać polecenia CKE?)

> 💡 **Złota zasada przed pisaniem pętli:** Znaczniki nadrzędne (`<table>`, `<ul>`, `<select>`) wpisujesz **raz w HTML**, a skrypt PHP wklejasz **do ich środka**, żeby generował tylko powtarzające się elementy (`<tr>`, `<li>`, `<option>`).

#### Przykład A — wyświetlanie wierszy tabeli (`<tr>`, `<td>`)
> **Polecenie:**  
> *„W tabeli wypełnij wiersze za pomocą skryptu, wyświetlając **`nazwa`** oraz **`cena`** z tabeli `towary` w kolejnych komórkach.”*

```html
<table>
    <tr>
        <th>Nazwa towaru</th>
        <th>Cena</th>
    </tr>
    <?php
        $polaczenie = mysqli_connect("localhost", "root", "", "sklep");
        $zapytanie = "SELECT nazwa, cena FROM towary;";
        $wynik = mysqli_query($polaczenie, $zapytanie);

        while ($wiersz = mysqli_fetch_row($wynik)) {
            echo "<tr>";
            echo "<td>" . $wiersz[0] . "</td>";
            echo "<td>" . $wiersz[1] . " zł</td>";
            echo "</tr>";
        }

        mysqli_close($polaczenie);
    ?>
</table>
```

#### Przykład B — wyświetlanie elementów listy (`<li>`)
> **Polecenie:**  
> *„Wygeneruj **listę punktowaną**, w której każdy element zawiera **`imie`** i **`nazwisko`** z tabeli `klienci`.”*

```html
<ul>
    <?php
        $polaczenie = mysqli_connect("localhost", "root", "", "paznokcie");
        $zapytanie = "SELECT imie, nazwisko FROM klienci;";
        $wynik = mysqli_query($polaczenie, $zapytanie);

        while ($wiersz = mysqli_fetch_row($wynik)) {
            echo "<li>" . $wiersz[0] . " " . $wiersz[1] . "</li>";
        }

        mysqli_close($polaczenie);
    ?>
</ul>
```

#### Przykład C — dodawanie opcji listy rozwijanej (`<option>`)
> **Polecenie:**  
> *„Wypełnij listę rozwijaną (`<select>`) **nazwami kształtów** z tabeli `ksztalty`, ustawiając jako wartość opcji jej **`id`**.”*

```html
<select name="ksztalt">
    <?php
        $polaczenie = mysqli_connect("localhost", "root", "", "paznokcie");
        $zapytanie = "SELECT id, ksztalt FROM ksztalty;";
        $wynik = mysqli_query($polaczenie, $zapytanie);

        while ($wiersz = mysqli_fetch_row($wynik)) {
            echo "<option value='" . $wiersz[0] . "'>" . $wiersz[1] . "</option>";
        }

        mysqli_close($polaczenie);
    ?>
</select>
```

> 🔍 **Ważna różnica: `value` vs tekst między znacznikami `<option>`**
> *   **`value='...'` (atrybut):** To wartość **niewidoczna dla użytkownika**, ale dokładnie ta, którą formularz wyśle do PHP (w `$_POST`) po kliknięciu przycisku „Wyślij”. Najczęściej wpisujemy tu `id` z bazy (`$wiersz[0]`, np. `value='3'`), bo łatwo go potem użyć w zapytaniu `INSERT` lub `WHERE`.
> *   **Tekst między `<option>` a `</option>`:** To napis, który **widzi człowiek** na ekranie, rozwijając listę (`$wiersz[1]`, np. `migdał`).
> *   *Uwaga:* Jeśli polecenie nie wymaga osobnego `id`, w obu miejscach można wpisać tę samą kolumnę (np. `<option value='migdał'>migdał</option>`).

#### Przykład D — generowanie obrazków (`<img>` z `src` i `alt`)
> **Polecenie:**  
> *„Dla każdego rekordu z tabeli `obiekty` wygeneruj obraz, gdzie źródłem (`src`) jest pole **`plik`**, a tekstem alternatywnym (`alt`) pole **`nazwa`**.”*

```php
<?php
    $polaczenie = mysqli_connect("localhost", "root", "", "islandia");
    $zapytanie = "SELECT plik, nazwa FROM obiekty;";
    $wynik = mysqli_query($polaczenie, $zapytanie);

    while ($wiersz = mysqli_fetch_row($wynik)) {
        echo "<img src='" . $wiersz[0] . "' alt='" . $wiersz[1] . "'>";
    }

    mysqli_close($polaczenie);
?>
```
*(Zwróć uwagę na cudzysłowy: na zewnątrz `echo` są podwójne `"..."`, a wewnątrz przy `src` i `alt` pojedyncze `'...'`.)*

#### Przykład E — generowanie całego bloku (`<div>` z `<h4>`, `<h2>`, `<p>`)
> **Polecenie:**  
> *„Dla każdego pojazdu wygeneruj **blok (`<div>`)** z klasą `karta`, zawierający: nagłówek `<h4>` z **`marka`**, nagłówek `<h2>` z **`model`** oraz akapit `<p>` z **`cena`**.”*

```php
<?php
    $polaczenie = mysqli_connect("localhost", "root", "", "samochody");
    $zapytanie = "SELECT marka, model, cena FROM pojazdy;";
    $wynik = mysqli_query($polaczenie, $zapytanie);

    while ($wiersz = mysqli_fetch_row($wynik)) {
        echo "<div class='karta'>";
        echo "<h4>" . $wiersz[0] . "</h4>";
        echo "<h2>" . $wiersz[1] . "</h2>";
        echo "<p>Cena: " . $wiersz[2] . " zł</p>";
        echo "</div>";
    }

    mysqli_close($polaczenie);
?>
```

---

> ⚠️ **Pułapki CKE:**  
> 1. **Numeracja w `mysqli_fetch_row()` zaczyna się od `0`:** Pierwsza kolumna z `SELECT` to zawsze `$wiersz[0]`, a **nie** `$wiersz[1]`. Jeśli w `SELECT` są 2 kolumny, to masz tylko `$wiersz[0]` i `$wiersz[1]` — użycie `$wiersz[2]` wyrzuci błąd *Undefined array key*. > 2. **Próba użycia nazwy kolumny w `mysqli_fetch_row()`:** Zapis `$wiersz['cena']` przy `mysqli_fetch_row()` **nie zadziała**! Jeśli chcesz używać nazw kolumn, musisz zmienić funkcję na `mysqli_fetch_array()`.  
> 3. **Wstawienie `<table>` lub `<ul>` wewnątrz `while`:** Jeśli wrzucisz `<ul>` do środka pętli, PHP wygeneruje 10 osobnych list po 1 elemencie zamiast jednej listy z 10 elementami.  
> 4. **Podwójne cudzysłowy w podwójnych cudzysłowach:** Zapis `echo "<div class="karta">";` od razu wyrzuci błąd *Parse error*. Wewnątrz `echo "..."` dla atrybutów HTML zawsze używaj pojedynczych apostrofów: `echo "<div class='karta'>";`.

## 4. Formularze i odbieranie danych (`$_POST`, `isset`, `empty`)

Na egzaminie INF.03 formularze służą najczęściej do dwóch rzeczy: **filtrowania wyników** (np. wybór kategorii z listy i wyświetlenie pasujących rekordów) albo **dodawania nowych danych do bazy** (`INSERT`).

---

### 1. Jak po prostu pobrać dane z formularza?

Żeby PHP mogło odebrać dane z formularza HTML, muszą być spełnione **dwa warunki**:
1. Znacznik `<form>` musi mieć ustawioną metodę **`method="post"`** (domyślnie jest `get`).
2. Każde pole formularza (`<input>`, `<select>`, `<textarea>`) musi mieć atrybut **`name="..."`** — to właśnie ta nazwa staje się kluczem w tablicy `$_POST`.

```html
<form action="index.php" method="post">
    <input type="text" name="imie" placeholder="Wpisz imię">
    <button type="submit">Wyślij</button>
</form>

<?php
    // Proste pobranie danych z pola o atrybucie name="imie"
    $imie = $_POST['imie'];
    echo "<p>Witaj, $imie!</p>";
?>
```

---

### 2. Dlaczego ten kod wyrzuci błąd przy pierwszym odpaleniu strony?

Gdy wpisujesz adres strony w przeglądarce po raz pierwszy, **nikt jeszcze nie kliknął przycisku „Wyślij”**. Tablica `$_POST` jest całkowicie pusta, ale PHP i tak od razu wykonuje linijkę `$imie = $_POST['imie'];`.

Efekt? Na środku strony pojawia się pomarańczowy błąd:
> `Warning: Undefined array key "imie" in C:\xampp\htdocs\...\index.php`

Oznacza on dosłownie: *„Próbujesz wyciągnąć z tablicy `$_POST` klucz `imie`, ale on jeszcze nie istnieje!”*.

---

### 3. Rozwiązanie: funkcja `isset()` (domyślna na CKE) oraz `empty()`

Aby skrypt uruchamiał się **dopiero po wysłaniu formularza** (i nie wyrzucał błędów na starcie), zamykamy go w warunku `if` z użyciem funkcji **`isset()`** (znajdziesz ją też w tabeli z podpowiedziami na końcu arkusza CKE!).

*   **`isset($_POST['imie'])`** *(podstawa na egzaminie)* – zwraca `TRUE`, jeśli zmienna/klucz **istnieje** (czyli formularz został wysłany), a `FALSE`, gdy strona dopiero się załadowała.
*   **`!empty($_POST['imie'])`** *(wykrzyknik oznacza zaprzeczenie: „NIE jest puste”)* – działa jak `isset()`, ale dodatkowo sprawdza, czy użytkownik **faktycznie coś wpisał** (chroni przed wysłaniem pustego pola `""`).

```php
<?php
    // Domyślny, bezpieczny schemat — zadziała dopiero po wysłaniu formularza
    if (isset($_POST['imie'])) {
        $imie = $_POST['imie'];
        echo "<p>Witaj, $imie!</p>";
    }
?>
```

> 💡 **Kiedy dopisać `!empty()`?**  
> Na co dzień do sprawdzania wysłania formularza w zupełności wystarczy **`isset()`**. Po `!empty()` sięgnij wtedy, gdy polecenie CKE wyraźnie wymaga, aby *„pola formularza nie były puste”* (np. przy `INSERT`, żeby nie dodawać pustych rekordów do bazy).

---

### Jak czytać polecenie CKE? (Analiza przykładów z bazą danych)

#### Przykład A — filtrowanie danych z bazy (`SELECT` + `WHERE`)
> **Polecenie:**  
> *„Skrypt uruchamia się **po wysłaniu formularza**. Pobiera wybraną **`marka`** z pola formularza (**`name="marka"`**) i wyświetla pasujące **modele oraz ceny** z tabeli **`pojazdy`**.”*

Co dokładnie przekładamy na kod:
*   **„uruchamia się po wysłaniu formularza (`name="marka"`)”** → `if (isset($_POST['marka']))`
*   **„Pobiera wybraną `marka` z pola formularza”** → `$marka = $_POST['marka'];`
*   **„pasujące modele oraz ceny z tabeli `pojazdy`”** → `$zapytanie = "SELECT model, cena FROM pojazdy WHERE marka = '$marka';";` *(zmienna tekstowa `$marka` w apostrofach)*
*   **„wyświetla”** → pętla `while ($wiersz = mysqli_fetch_row($wynik))` i `echo "<p>" . $wiersz[0] . " - " . $wiersz[1] . " zł</p>";`

```php
<?php
    if (isset($_POST['marka'])) {
        $polaczenie = mysqli_connect("localhost", "root", "", "samochody");
        $marka = $_POST['marka'];

        $zapytanie = "SELECT model, cena FROM pojazdy WHERE marka = '$marka';";
        $wynik = mysqli_query($polaczenie, $zapytanie);

        while ($wiersz = mysqli_fetch_row($wynik)) {
            echo "<p>" . $wiersz[0] . " - " . $wiersz[1] . " zł</p>";
        }

        mysqli_close($polaczenie);
    }
?>
```

#### Przykład B — dodawanie rekordu z formularza (`INSERT INTO`)
> **Polecenie:**  
> *„**Po wysłaniu formularza** (**`name="imie"`**, **`name="nazwisko"`**) skrypt **wstawia nowego klienta** do tabeli **`klienci`** i wyświetla **komunikat o dodaniu**.”*

Co dokładnie przekładamy na kod:
*   **„Po wysłaniu formularza (`name="imie"`, `name="nazwisko"`)”** → `if (isset($_POST['imie']) && isset($_POST['nazwisko']))`
*   **pobranie wartości z obu pól** → `$imie = $_POST['imie'];` oraz `$nazwisko = $_POST['nazwisko'];`
*   **„wstawia nowego klienta do tabeli `klienci`”** → `$zapytanie = "INSERT INTO klienci (imie, nazwisko) VALUES ('$imie', '$nazwisko');";` oraz `mysqli_query($polaczenie, $zapytanie);` *(tu nie ma pętli `while`, bo `INSERT` nie zwraca wierszy do wyświetlenia)*
*   **„wyświetla komunikat o dodaniu”** → `echo "<p>Dodano klienta: $imie $nazwisko</p>";`

```php
<?php
    if (isset($_POST['imie']) && isset($_POST['nazwisko'])) {
        $polaczenie = mysqli_connect("localhost", "root", "", "paznokcie");

        $imie = $_POST['imie'];
        $nazwisko = $_POST['nazwisko'];

        $zapytanie = "INSERT INTO klienci (imie, nazwisko) VALUES ('$imie', '$nazwisko');";
        mysqli_query($polaczenie, $zapytanie);

        echo "<p>Dodano klienta: $imie $nazwisko</p>";

        mysqli_close($polaczenie);
    }
?>
```

#### Przykład C — sprawdzanie, czy pola nie są puste (`!empty()`)
> **Polecenie:**  
> *„Skrypt sprawdza, czy pola formularza (**`name="nazwa"`** oraz **`name="cena"`**) **nie są puste**. Jeśli oba są wypełnione, **dodaje nowy produkt do tabeli `towary`** w bazie `sklep`, wyświetla **akapit z komunikatem** `Dodano produkt: [nazwa]` i **zamyka połączenie**.”*

Co dokładnie przekładamy na kod:
*   **„pola formularza (`name="nazwa"` oraz `name="cena"`) nie są puste”** → `if (!empty($_POST['nazwa']) && !empty($_POST['cena']))` *(zabezpiecza jednocześnie przed błędem na starcie strony ORAZ przed wysłaniem pustego formularza)*
*   **pobranie wartości z formularza** → `$nazwa = $_POST['nazwa'];` oraz `$cena = $_POST['cena'];`
*   **„dodaje nowy produkt do tabeli `towary`”** → `$zapytanie = "INSERT INTO towary (nazwa, cena) VALUES ('$nazwa', $cena);";` oraz `mysqli_query($polaczenie, $zapytanie);` *(tekst `$nazwa` w apostrofach, liczba `$cena` bez apostrofów)*
*   **„wyświetla akapit z komunikatem `Dodano produkt: [nazwa]`”** → `echo "<p>Dodano produkt: $nazwa</p>";`
*   **„zamyka połączenie”** → `mysqli_close($polaczenie);`

```php
<?php
    if (!empty($_POST['nazwa']) && !empty($_POST['cena'])) {
        $polaczenie = mysqli_connect("localhost", "root", "", "sklep");

        $nazwa = $_POST['nazwa'];
        $cena = $_POST['cena'];

        $zapytanie = "INSERT INTO towary (nazwa, cena) VALUES ('$nazwa', $cena);";
        mysqli_query($polaczenie, $zapytanie);

        echo "<p>Dodano produkt: $nazwa</p>";

        mysqli_close($polaczenie);
    }
?>
```

---

> ⚠️ **Pułapki CKE:**  
> 1. **`id` zamiast `name` w HTML:** PHP **nie widzi** atrybutu `id` z HTML-a! Jeśli w `<input>` wpiszesz `id="imie"`, ale zapomnisz o `name="imie"`, `isset($_POST['imie'])` zawsze zwróci `FALSE`.  
> 2. **Brak `method="post"` w `<form>`:** Jeśli zapomnisz o `method="post"`, formularz wyśle dane metodą `GET` (w pasku adresu) i `$_POST` niczego nie odbierze. > 3. **Brak apostrofów wokół zmiennej tekstowej w SQL:** W zapytaniu `$zapytanie = "... WHERE marka = '$marka';";` zmienna tekstowa **musi** być w apostrofach `'...'`. Bez nich SQL wyrzuci błąd składni.  
> 4. **Przycisk bez `type="submit"`:** Jeśli przycisk ma `type="button"`, w ogóle nie wyśle formularza. Zawsze używaj `<button type="submit">` lub `<input type="submit">`.
## 5. Przesyłanie danych w linku (`$_GET`)

Metoda `GET` pozwala przesyłać parametry **bezpośrednio w adresie URL** za pomocą zwykłego odnośnika `<a>` — bez użycia formularza `<form>`. Na egzaminie INF.03 pojawia się to w dwóch wariantach: kliknięcie linku filtruje dane **na tej samej stronie** albo przenosi ze szczegółami **na drugą podstronę**.

---

### Budowa linku i odbieranie danych

Parametry dopisujemy po nazwie pliku za **znakiem zapytania `?`**. Jeśli parametrów jest więcej niż jeden, oddzielamy je znakiem **`&`**:

```html
<!-- Jeden parametr -->
<a href="index.php?id=6">Europa</a>

<!-- Kilka parametrów naraz -->
<a href="wynik.php?id=44&imie=Aleksander&nazwisko=Kosiński">44. Aleksander Kosiński</a>
```

W pliku PHP odbieramy je z tablicy globalnej **`$_GET`**:
```php
<?php
    // Odbieranie z wartością domyślną (gdy nikt jeszcze nie kliknął linku)
    if (isset($_GET['id'])) {
        $id = $_GET['id'];
    } else {
        $id = 6; // wartość domyślna przy pierwszym wejściu na stronę
    }
?>
```

---

### Jak czytać polecenie CKE? (Analiza przykładów)

#### Przykład A — 1 parametr do tej samej strony + wartość domyślna (arkusz `wodospady`)
> **Polecenie (Skrypt 1 i Skrypt 2 w `index.php`):**  
> * **Skrypt 1:** *„Wysyła zapytanie wybierające `idKontynent` i `nazwa` z tabeli `kontynenty`. Dla każdego rekordu wyświetla **odnośnik**, którego treścią jest nazwa kontynentu. Odnośnik prowadzi do **tej samej strony** (`index.php`) i przesyła identyfikator kontynentu jako parametr metody GET (`index.php?id=6`).”*  
> * **Skrypt 2:** *„**Pobiera wartość przesłaną metodą GET**, a **w przypadku braku przyjmuje wartość `6`**. Wysyła zapytanie o wodospady (`idRodzaj = 10`) dla tego kontynentu i wstawia wiersze tabeli.”*

Co dokładnie przekładamy na kod:
*   **„odnośnik prowadzi do tej samej strony i przesyła identyfikator jako `id`”** → `echo "<a href='index.php?id=" . $wiersz[0] . "'>" . $wiersz[1] . "</a>";`
*   **„Pobiera wartość przesłaną metodą GET, a w przypadku braku przyjmuje wartość 6”** → `if (isset($_GET['id'])) { $id = $_GET['id']; } else { $id = 6; }`
*   **„zapytanie zmodyfikowane tak, że sprawdzany jest identyfikator kontynentu”** → `... WHERE idRodzaj = 10 AND idKontynent = $id;`

```php
<!-- Skrypt 1 (generowanie linków w bloku bocznym) -->
<?php
    $polaczenie = mysqli_connect("localhost", "root", "", "wodospady");
    $zapytanie = "SELECT idKontynent, nazwa FROM kontynenty;";
    $wynik = mysqli_query($polaczenie, $zapytanie);

    while ($wiersz = mysqli_fetch_row($wynik)) {
        echo "<a href='index.php?id=" . $wiersz[0] . "'>" . $wiersz[1] . "</a>";
    }

    mysqli_close($polaczenie);
?>
```

```php
<!-- Skrypt 2 (odbieranie $_GET i wypełnianie tabeli w bloku sekcji) -->
<?php
    $polaczenie = mysqli_connect("localhost", "root", "", "wodospady");

    if (isset($_GET['id'])) {
        $id = $_GET['id'];
    } else {
        $id = 6;
    }

    $zapytanie = "SELECT idObiekt, panstwo, nazwa, wartoscCechy FROM obiekty WHERE idRodzaj = 10 AND idKontynent = $id;";
    $wynik = mysqli_query($polaczenie, $zapytanie);

    while ($wiersz = mysqli_fetch_row($wynik)) {
        echo "<tr>";
        echo "<td>" . $wiersz[0] . "</td>";
        echo "<td>" . $wiersz[1] . "</td>";
        echo "<td>" . $wiersz[2] . "</td>";
        echo "<td>" . $wiersz[3] . "</td>";
        echo "</tr>";
    }

    mysqli_close($polaczenie);
?>
```

---

#### Przykład B — kilka parametrów do drugiej podstrony (arkusz `matura`)
> **Polecenie (Skrypt 2 w `index.php` oraz Skrypt 3 w `wynik.php`):**  
> * **Skrypt 2 (`index.php`):** *„Dla każdego ucznia (`id`, `imie`, `nazwisko`) definiuje odnośnik o treści **`<id>. <imie> <nazwisko>`**, prowadzący do **`wynik.php`** i przesyłający metodą GET parametry **`id`, `imie` i `nazwisko`**.”*  
> * **Skrypt 3 (`wynik.php`):** *„W nagłówku **`<h2>`** wyświetla **`imie` i `nazwisko`** przesłane metodą GET. Następnie wysyła zapytanie o wyniki dla ucznia o przesłanym **`id`** i dla każdego wiersza wyświetla: w **`<h3>`** rok i sesję oddzielone spacją, a w **`<p>`** przedmiot i punkty oddzielone dwukropkiem i spacją.”*

Co dokładnie przekładamy na kod:
*   **„przesyłający parametry `id`, `imie` i `nazwisko` do `wynik.php`”** → `wynik.php?id=...&imie=...&nazwisko=...` *(kolejne parametry łączymy znakiem `&`)*
*   **„W nagłówku `<h2>` wyświetla `imie` i `nazwisko` z GET”** → `$imie = $_GET['imie'];` + `$nazwisko = $_GET['nazwisko'];` + `echo "<h2>$imie $nazwisko</h2>";`
*   **„zapytanie dla ucznia o przesłanym `id`”** → `$id = $_GET['id'];` i wstawienie `$id` do `WHERE wynik.maturzysta_id = $id;`

```php
<!-- Skrypt 2 w pliku index.php (generowanie linków z 3 parametrami) -->
<?php
    $polaczenie = mysqli_connect("localhost", "root", "", "matura");
    $zapytanie = "SELECT id, imie, nazwisko FROM maturzysta WHERE szkola = 'T3' ORDER BY nazwisko ASC;";
    $wynik = mysqli_query($polaczenie, $zapytanie);

    while ($wiersz = mysqli_fetch_row($wynik)) {
        echo "<p><a href='wynik.php?id=" . $wiersz[0] . "&imie=" . $wiersz[1] . "&nazwisko=" . $wiersz[2] . "'>" . $wiersz[0] . ". " . $wiersz[1] . " " . $wiersz[2] . "</a></p>";
    }

    mysqli_close($polaczenie);
?>
```

```php
<!-- Skrypt 3 w pliku wynik.php (odbieranie 3 parametrów i wyświetlanie wyników) -->
<?php
    if (isset($_GET['id']) && isset($_GET['imie']) && isset($_GET['nazwisko'])) {
        $polaczenie = mysqli_connect("localhost", "root", "", "matura");

        $id = $_GET['id'];
        $imie = $_GET['imie'];
        $nazwisko = $_GET['nazwisko'];

        echo "<h2>$imie $nazwisko</h2>";

        $zapytanie = "SELECT arkusz.rok, arkusz.sesja, arkusz.przedmiot, wynik.punkty FROM arkusz INNER JOIN wynik ON arkusz.symbol = wynik.symbol WHERE wynik.maturzysta_id = $id;";
        $wynik = mysqli_query($polaczenie, $zapytanie);

        while ($wiersz = mysqli_fetch_row($wynik)) {
            echo "<h3>" . $wiersz[0] . " " . $wiersz[1] . "</h3>";
            echo "<p>" . $wiersz[2] . ": " . $wiersz[3] . "</p>";
        }

        mysqli_close($polaczenie);
    }
?>
```

---

> ⚠️ **Pułapki CKE:**  
> 1. **Spacje w adresie URL przy parametrach:** Nie wstawiaj spacji wokół znaku `=` ani `&` w linku (poprawnie: `?id=6&imie=Jan`, błędnie: `?id = 6 & imie = Jan`).  
> 2. **Znak `?` tylko raz:** Znak zapytania `?` oddziela nazwę pliku od parametrów i występuje w linku **tylko raz**. Każdy kolejny parametr doklejasz już przez `&` (błąd: `wynik.php?id=1?imie=Jan`).  
> 3. **Brak wartości domyślnej przy wejściu na `index.php`:** Gdy link prowadzi do tej samej strony, przy pierwszym jej otwarciu w pasku adresu nie ma jeszcze `?id=...`. Zawsze obsłuż to przez `if (isset($_GET['id'])) ... else ...`, inaczej dostaniesz błąd *Undefined array key*.  
> 4. **Zgodność nazw parametrów:** Jeśli w linku napisałeś `?idKontynent=6`, to w PHP musisz odebrać `$_GET['idKontynent']`, a nie `$_GET['id']`.

## 6. Przekierowania, sesje i ciasteczka (`header`, `$_SESSION`, `$_COOKIE`)

Wszystkie trzy mechanizmy z tej sekcji łączy jedna **żelazna zasada**: wysyłają one nagłówki HTTP, dlatego **`session_start()`**, **`header()`** oraz **`setcookie()`** musisz wywoływać **na samej górze pliku PHP — jeszcze przed `<!DOCTYPE html>`** i jakimkolwiek `echo` (nawet przed pustą linią!).

---

### 1. Funkcja `header()` — przekierowanie i auto-odświeżanie

Na egzaminie INF.03 funkcja `header()` pojawia się w dwóch zastosowaniach:
```php
<?php
    // 1. Natychmiastowe przekierowanie na inną podstronę
    header("Location: wyniki.php");

    // 2. Automatyczne odświeżanie bieżącej strony co 10 sekund
    header("refresh: 10;");
?>
```

#### Przykład A — odświeżanie strony co 10 sekund (arkusz `opony`)
> **Polecenie (`opony.php`):**  
> *„**Strona jest odświeżana co 10 sekund**.”*

Co dokładnie przekładamy na kod:
*   **„odświeżana co 10 sekund”** → `header("refresh: 10;");` *(bez podawania `url=...`, bo odświeżamy bieżący adres; umieszczone w pierwszej linijce pliku)*

```php
<?php
    header("refresh: 10;");
?>
<!DOCTYPE html>
<html lang="pl">
...
```

---

### 2. Sesje (`$_SESSION`) — logowanie i wylogowanie

Sesja pozwala „zapamiętać” zalogowanego użytkownika podczas przechodzenia między różnymi podstronami (np. `login.php` → `wyniki.php` → `wyloguj.php`).

**4 podstawowe polecenia (znajdziesz je w tabeli pomocniczej CKE):**
*   `session_start();` – uruchamia sesję (**musi być na samej górze każdego pliku**, który korzysta z `$_SESSION`).
*   `$_SESSION['uzytkownik'] = $login;` – zapisuje dane w sesji.
*   `unset($_SESSION['uzytkownik']);` – usuwa pojedynczą zmienną z sesji.
*   `session_destroy();` – całkowicie niszczy sesję.

#### Przykład B — pełny system logowania (arkusz `laboratorium`)
> **Polecenie (`login.php`, `wyniki.php`, `wyloguj.php`):**  
> * **Skrypt 1 (`login.php`):** *„Jeżeli dane zostały wysłane z formularza i **login to `admin`**, a **hasło to `TajneHaslo321*`**, ustawiana jest **zmienna sesji** zawierająca nazwę użytkownika oraz **zostaje załadowana strona `wyniki.php`**.”*  
> * **Skrypt 2 (`wyniki.php`):** *„Jeżeli zmienna sesji **nie jest ustawiona**, następuje **przekierowanie do `login.php`**. W bloku nagłówkowym wyświetlany jest napis **`Witaj, <użytkownik>`**, gdzie nazwa użytkownika jest w znaczniku semantycznym tekstu ważnego (`<strong>`).”*  
> * **Skrypt 4 (`wyloguj.php`):** *„Jeżeli jest ustawiona zmienna sesji, to jest ona **usuwana (dane sesji są czyszczone)** i następuje **przekierowanie do `login.php`**.”*

Co dokładnie przekładamy na kod:
*   **„dane zostały wysłane i login to `admin`, a hasło to `TajneHaslo321*`”** → `if (isset($_POST['login']) && isset($_POST['haslo']))` oraz `if ($_POST['login'] == "admin" && $_POST['haslo'] == "TajneHaslo321*")`
*   **„ustawiana jest zmienna sesji … załadowana strona `wyniki.php`”** → `$_SESSION['uzytkownik'] = $_POST['login'];` + `header("Location: wyniki.php");`
*   **„Jeżeli zmienna sesji nie jest ustawiona, przekierowanie do `login.php`”** → `if (!isset($_SESSION['uzytkownik'])) { header("Location: login.php"); }`
*   **„usuwana (dane sesji są czyszczone)”** → `unset($_SESSION['uzytkownik']);` + `session_destroy();`

```php
<!-- Plik 1: login.php (na samej górze pliku, przed <!DOCTYPE html>) -->
<?php
    session_start();

    if (isset($_POST['login']) && isset($_POST['haslo'])) {
        if ($_POST['login'] == "admin" && $_POST['haslo'] == "TajneHaslo321*") {
            $_SESSION['uzytkownik'] = $_POST['login'];
            header("Location: wyniki.php");
        }
    }
?>
```

```php
<!-- Plik 2: wyniki.php (na samej górze pliku) -->
<?php
    session_start();

    if (!isset($_SESSION['uzytkownik'])) {
        header("Location: login.php");
    }
?>
<!-- ... dalej w bloku nagłówkowym <header>: ... -->
<p>Witaj, <strong><?php echo $_SESSION['uzytkownik']; ?></strong></p>
```

```php
<!-- Plik 3: wyloguj.php (cały plik — bez HTML) -->
<?php
    session_start();

    if (isset($_SESSION['uzytkownik'])) {
        unset($_SESSION['uzytkownik']);
        session_destroy();
    }

    header("Location: login.php");
?>
```

---

### 3. Ciasteczka (`setcookie`, `$_COOKIE`) — krótko

Ciasteczko to mały plik zapisywany **w przeglądarce użytkownika** na określony czas (liczony w sekundach od obecnej chwili `time()`).

```php
<?php
    // Utworzenie ciasteczka na 2 godziny (2 * 3600 = 7200 sekund)
    setcookie("odwiedziny", "tak", time() + 7200);

    // Sprawdzenie, czy ciasteczko już istnieje
    if (isset($_COOKIE['odwiedziny'])) {
        // użytkownik był już wcześniej
    }
?>
```

#### Przykład C — powitanie przy pierwszej i kolejnej wizycie (arkusz `lotnisko`)
> **Polecenie (`lotnisko.php`):**  
> *„Gdy odwiedzający wejdzie **pierwszy raz**, zakładane jest **ciasteczko z czasem trwania 2 godziny** oraz wyświetlany jest w paragrafie pogrubiony komunikat: **`Dzień dobry! Strona lotniska używa ciasteczek`**. Jeżeli wejdzie **ponownie w ciągu 2 godzin**, wyświetlany jest w paragrafie pochylony komunikat: **`Witaj ponownie na stronie lotniska`**.”*

Co dokładnie przekładamy na kod:
*   **„wejdzie pierwszy raz”** *(czyli ciasteczko NIE istnieje)* → `if (!isset($_COOKIE['ciasteczko']))`
*   **„zakładane jest ciasteczko z czasem trwania 2 godziny”** → `setcookie("ciasteczko", "1", time() + 7200);` *(wykonane na samej górze pliku, przed HTML!)*
*   **„wejdzie ponownie w ciągu 2 godzin”** *(ciasteczko już istnieje)* → `else` i wyświetlenie komunikatu kursywą (`<i>...</i>`)

```php
<!-- Na samej górze pliku lotnisko.php (przed <!DOCTYPE html>) -->
<?php
    if (!isset($_COOKIE['ciasteczko'])) {
        setcookie("ciasteczko", "1", time() + 7200);
        $komunikat = "<p><b>Dzień dobry! Strona lotniska używa ciasteczek</b></p>";
    } else {
        $komunikat = "<p><i>Witaj ponownie na stronie lotniska</i></p>";
    }
?>
<!-- ... dalej w pierwszym bloku stopki: ... -->
<?php
    echo $komunikat;
?>
```

---

> ⚠️ **Pułapki CKE:**  
> 1. **Błąd `Cannot modify header information - headers already sent`:** Najczęstszy błąd przy `header()`, `session_start()` i `setcookie()`. Oznacza, że wywołałeś funkcję **za późno** — po znaczniku `<!DOCTYPE html>`, po `echo` albo nawet po jednej spacji przed `<?php`. Zawsze dawaj ten blok w **linii nr 1** pliku.  
