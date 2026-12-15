# ⚡ JavaScript — Kompendium INF.03

Kompletna pigułka wiedzy z języka **JavaScript** (obsługa formularzy, DOM, stylów CSS, obrazków, `input file`, tworzenie elementów oraz tablice) pod egzamin praktyczny **INF.03**.  
Każdy dział został rozbity na pojedyncze zagadnienie i składa się ze **wzoru składni**, **analizy prawdziwych poleceń CKE** (jak przełożyć tekst zadania na kod) oraz **najczęstszych pułapek**, na których można stracić punkty.

### Spis treści
0. [Krok po kroku: podpinanie JS, testowanie i konsola `F12`](#0-krok-po-kroku-podpinanie-js-testowanie-i-konsola-f12)
1. [Podstawy JS (zmienne, funkcje, zdarzenia i konwersja na liczby)](#1-podstawy-js-zmienne-funkcje-zdarzenia-i-konwersja-na-liczby)
2. [Pobieranie elementów i danych z formularzy (DOM, `.value`, `.checked`)](#2-pobieranie-elementów-i-danych-z-formularzy-dom-value-checked)
3. [Wyświetlanie wyników i zmiana stylów (`innerHTML`, `textContent`, `style`, `classList`)](#3-wyświetlanie-wyników-i-zmiana-stylów-innerhtml-textcontent-style-classlist)
4. [Ukrywanie i pokazywanie elementów (`display: block/none` vs `visibility: hidden/visible`)](#4-ukrywanie-i-pokazywanie-elementów-display-blocknone-vs-visibility-hiddenvisible)
5. [Instrukcje warunkowe i walidacja formularzy (`if / else`, operatory logiczne)](#5-instrukcje-warunkowe-i-walidacja-formularzy-if--else-operatory-logiczne)
6. [Obsługa obrazków (`<img>`, pułapka `.src`, `getAttribute("src")` i `.includes()`)](#6-obsługa-obrazków-img-pułapka-src-getattributesrc-i-includes)
7. [Obsługa `<input type="file">` i pobieranie `src` zdjęcia](#7-obsługa-input-typefile-i-pobieranie-src-zdjęcia)
8. [Dynamiczne tworzenie elementów (`createElement`, `appendChild`)](#8-dynamiczne-tworzenie-elementów-createelement-appendchild)
9. [Tablice i obiekty z `dane.json` (od podstaw do pełnych zadań CKE)](#9-tablice-i-obiekty-z-danejson-od-podstaw-do-pełnych-zadań-cke)
10. [Aktywacja i dezaktywacja kontrolek (`disabled = true / false`)](#10-aktywacja-i-dezaktywacja-kontrolek-disabled--true--false)

---

## 0. Krok po kroku: podpinanie JS, testowanie i konsola `F12`

W przeciwieństwie do PHP, **JavaScript działa bezpośrednio w przeglądarce** (po stronie klienta). Nie potrzebujesz do niego serwera Apache ani XAMPP — wystarczy zwykły plik `.html`. Trzymaj się poniższej kolejności przy każdym arkuszu:

### Krok 1: Gdzie umieścić kod JavaScript?
Masz dwa sposoby — sprawdź w arkuszu, czy wymaga osobnego pliku `.js`, czy pozwala na skrypt w pliku HTML:

1. **W osobnym pliku (np. `skrypt.js`)** — najczęstsze i najczytelniejsze rozwiązanie:
   * Wstawiasz znacznik `<script src="skrypt.js"></script>` **tuż przed zamknięciem `</body>`**.
2. **Bezpośrednio w pliku `.html`**:
   * Otwierasz i zamykasz `<script> ... </script>` **tuż przed `</body>`**.

```html
    <!-- ... cała treść strony (header, main, footer) ... -->

    <script src="skrypt.js"></script>
</body>
</html>
```

> ⚠️ **Najczęstszy błąd:** Wstawienie `<script src="skrypt.js"></script>` w sekcji `<head>` bez atrybutu `defer`. Gdy skrypt uruchamia się w `<head>`, elementy z `<body>` jeszcze nie istnieją, więc `document.getElementById(...)` zwraca `null` i skrypt przestaje działać. Umieszczenie `<script>` **przed `</body>`** rozwiązuje ten problem od razu.

### Krok 2: Uruchamianie strony i odświeżanie
1. Otwórz plik `.html` bezpośrednio w przeglądarce (dwuklik w folderze lub przeciągnięcie pliku na okno przeglądarki).
2. Po każdej zmianie w kodzie **zapisz oba pliki (`Ctrl + S` w HTML oraz `Ctrl + S` w JS!)** i odśwież stronę:
   * **`F5`** — zwykłe odświeżenie,
   * **`Ctrl + F5`** — twarde odświeżenie (wymusza przeładowanie CSS i pliku `skrypt.js`, jeśli przeglądarka trzymała starą wersję w pamięci).

### Krok 3: Szukanie błędów w Konsoli (`F12`)
Jeśli klikasz przycisk i *„nic się nie dzieje”*, **nie zgaduj** — od razu otwórz Narzędzia deweloperskie (**`F12`**) i przejdź do zakładki **`Console`**:

* **`Uncaught ReferenceError: oblicz is not defined`** → literówka w nazwie funkcji albo zapomniałeś zapisać pliku `skrypt.js` / źle go podpiąłeś w `<script src="...">`.
* **`Uncaught TypeError: Cannot read properties of null (reading 'value')`** → funkcja `document.getElementById("...")` nie znalazła elementu (literówka w `id` między HTML a JS, albo brakujące `id` w HTML).
* **Szybki podgląd zmiennych:** używaj `console.log(zmienna);`, żeby sprawdzić w konsoli, co naprawdę siedzi w zmiennej w trakcie działania skryptu.

### Krok 4: Zakończenie pracy i oddanie wyników
1. Sprawdź, czy w folderze z numerem zdającego są wszystkie pliki wymagane przez arkusz (`.html`, `.css`, `.js`, obrazki, `kwerendy.txt`, zrzuty ekranu).
2. Utwórz plik **`przegladarka.txt`** z nazwą przeglądarki, w której sprawdzałeś działanie strony i skryptów.

### 📝 Arkusze do przećwiczenia
* **`inf_03_2024_01_02_SG.pdf`** – sekcja ogólna dotycząca wszystkich 29 arkuszy JS; prosty arkusz bez bazy danych (`kontakt.html`) do przećwiczenia podpinania skryptu, zdarzenia przycisku i testowania w konsoli `F12`.

---

## 1. Podstawy JS (zmienne, funkcje, zdarzenia i konwersja na liczby)

Skrypt w JS reaguje na działania użytkownika (np. kliknięcie przycisku, zmianę opcji) i wykonuje obliczenia lub zmienia wygląd strony.

### Wzór składni
```javascript
// 1. Zmienne (let — może się zmieniać, const — stała wartość)
let cena = 49.99;
const stawka = 25;
let napis = "Wynik: ";

// 2. Łączenie tekstu i zmiennych
let komunikat1 = "Koszt wynosi: " + cena + " zł";
let komunikat2 = `Koszt wynosi: ${cena} zł`; // zapis w grawisach (backtickach)

// 3. Funkcja wywoływana po zdarzeniu
function oblicz() {
    let liczba = Number(document.getElementById("ilosc").value);
    let wynik = Math.ceil(liczba * 1.5);
    console.log(wynik);
}
```

**Najważniejsze funkcje konwersji i zaokrąglania na INF.03:**
*   `Number(tekst)` – zamienia tekst z formularza na liczbę (całkowitą lub z kropką, np. `"12.5"` → `12.5`).
*   `parseInt(tekst)` – zamienia tekst na liczbę **całkowitą** (ucina część po przecinku/kropce, np. `"12.9"` → `12`).
*   `parseFloat(tekst)` – zamienia tekst na liczbę zmiennoprzecinkową.
*   `Math.ceil(x)` – zaokrągla **zawsze w górę** do liczby całkowitej (np. `Math.ceil(2.1)` → `3`; klasyk w zadaniach typu *„ile puszek farby trzeba kupić”*).
*   `Math.round(x)` – standardowe zaokrąglenie do najbliższej liczby całkowitej.
*   `liczba.toFixed(2)` – formatuje liczbę do 2 miejsc po przecinku (np. ceny `45.50`).

**Podpinanie zdarzeń w HTML (najprostszy schemat pod CKE):**
*   `onclick="funkcja()"` – po kliknięciu przycisku, obrazka lub innego elementu.
*   `onchange="funkcja()"` – po zmianie wartości (np. w `<select>` lub `<input type="file">`).
*   `oninput="funkcja()"` – na żywo w trakcie wpisywania tekstu lub przesuwania suwaka (`range`).

> 💡 **Drugi sposób podpinania (`addEventListener`):** Jeśli wolisz trzymać zdarzenia w pliku JS zamiast atrybutów w HTML, możesz napisać:
> ```javascript
> document.getElementById("przycisk").addEventListener("click", oblicz);
> ```

---

### Jak czytać polecenie CKE? (Analiza przykładu)

> **Polecenie:**  
> *„Po kliknięciu przycisku **Oblicz** wywołaj skrypt, który pobierze powierzchnię w $m^2$ z pola o **`id="powierzchnia"`**, policzy liczbę potrzebnych puszek farby (1 puszka wystarcza na **4 $m^2$**, wynik **zaokrąglij w górę** do pełnych puszek) i wyświetli wynik w akapicie o **`id="wynik"`**.”*

Co dokładnie przekładamy na kod:
*   **„Po kliknięciu przycisku Oblicz”** → `<button type="button" onclick="policzPuszki()">Oblicz</button>`
*   **„pobierze powierzchnię z pola o `id="powierzchnia"`”** → `let powierzchnia = Number(document.getElementById("powierzchnia").value);` *(konwersja na liczbę przez `Number()`)*
*   **„1 puszka na 4 $m^2$, zaokrąglij w górę”** → `let puszki = Math.ceil(powierzchnia / 4);`
*   **„wyświetli wynik w akapicie o `id="wynik"`”** → `document.getElementById("wynik").innerHTML = "Liczba potrzebnych puszek: " + puszki;`

```html
<input type="number" id="powierzchnia" placeholder="Powierzchnia w m2">
<button type="button" onclick="policzPuszki()">Oblicz</button>
<p id="wynik"></p>

<script>
    function policzPuszki() {
        let powierzchnia = Number(document.getElementById("powierzchnia").value);
        let puszki = Math.ceil(powierzchnia / 4);
        document.getElementById("wynik").innerHTML = "Liczba potrzebnych puszek: " + puszki;
    }
</script>
```

---

> ⚠️ **Pułapki CKE:**  
> 1. **Sklejanie tekstu zamiast dodawania liczb (`"5" + "3" = "53"`):** Wszystko, co pobierzesz z `.value` w HTML, ma typ **tekstowy (`string`)** — nawet z `<input type="number">`. Jeśli dodasz dwie wartości bez `Number()`, JS sklei napisy (`"5" + "3"` da `"53"` zamiast `8`).  
> 2. **Przycisk bez `type="button"` wewnątrz `<form>`:** Domyślny `<button>` wewnątrz znacznika `<form>` ma typ `submit` — po kliknięciu przeładuje całą stronę i skasuje wynik JS! Jeśli nie wysyłasz formularza do PHP, zawsze dopisuj `<button type="button" onclick="...">` albo `<input type="button" ...>`.  
> 3. **Wielkość liter:** `getElementById`, `Math.ceil`, `innerHTML` — JS ściśle rozróżnia wielkie i małe litery (`getElementByID` z wielkim `D` nie zadziała).

### 📝 Arkusze do przećwiczenia
* **`inf_03_2023_01_01_SG.pdf`** – **Skrypt (`cena.html`):** konwersja wartości z pola liczbowego (`Number()`), dzielenie i zaokrąglanie w górę funkcją `Math.ceil()` (liczba puszek farby).
* **`inf_03_2025_01_01_SG.pdf`** – **Skrypt (`raty.html`):** pobieranie danych liczbowych, obliczanie kosztu całkowitego oraz wysokości jednej raty.

---

## 2. Pobieranie elementów i danych z formularzy (DOM, `.value`, `.checked`)

Żeby cokolwiek zrobić z elementem na stronie, najpierw musisz go **znaleźć w drzewie DOM**, a potem odczytać z niego właściwą cechę (inną dla zwykłego pola, inną dla checkboxa).

### Wzór składni
```javascript
// 1. Wyszukiwanie elementu
let element = document.getElementById("mojeId");        // po id (najczęstsze na CKE)
let pierwszy = document.querySelector(".klasa");        // pierwszy pasujący selektor CSS
let wszystkie = document.querySelectorAll("img");       // lista wszystkich pasujących elementów

// 2. Odczyt danych z kontrolek formularza
let tekst = document.getElementById("imie").value;      // input text, number, color, range, select, textarea
let zaznaczony = document.getElementById("zgoda").checked; // checkbox lub radio (true / false)
```

**Której właściwości użyć do odczytu?**
*   **`.value`** → `<input type="text">`, `number`, `password`, `color`, `range`, `date`, `<textarea>`, `<select>`.
*   **`.checked`** → `<input type="checkbox">` oraz `<input type="radio">` (zwraca `true`, jeśli zaznaczony, albo `false`, jeśli nie).

---

### Jak czytać polecenie CKE? (Analiza przykładów)

#### Przykład A — pole liczbowe i lista rozwijana (`<select>`)
> **Polecenie:**  
> *„Po kliknięciu przycisku skrypt pobiera **liczbę gości** z pola liczbowego oraz wybrany **rodzaj usługi** z listy rozwijanej (`wesele` = 150 zł/os., `urodziny` = 100 zł/os.) i wypisuje całkowity koszt.”*

Co dokładnie przekładamy na kod:
*   **„liczbę gości z pola liczbowego”** → `let goscie = Number(document.getElementById("goscie").value);`
*   **„rodzaj usługi z listy rozwijanej”** → w `<select>` ustawiamy `value` z cenami lub nazwami, a w JS odczytujemy `.value` dokładnie tak samo jak z `<input>`

```html
<input type="number" id="goscie">
<select id="usluga">
    <option value="150">Wesele (150 zł/os.)</option>
    <option value="100">Urodziny (100 zł/os.)</option>
</select>
<button type="button" onclick="obliczKoszt()">Oblicz</button>
<p id="wynik"></p>

<script>
    function obliczKoszt() {
        let goscie = Number(document.getElementById("goscie").value);
        let cenaZaOsobe = Number(document.getElementById("usluga").value);
        let suma = goscie * cenaZaOsobe;

        document.getElementById("wynik").innerHTML = "Koszt całkowity: " + suma + " zł";
    }
</script>
```

#### Przykład B — pola wyboru `checkbox` (sumowanie wybranych opcji)
> **Polecenie:**  
> *„Użytkownik może zaznaczyć dowolne zabiegi za pomocą pól `checkbox`: **Peeling (45 zł)**, **Maska (30 zł)**, **Masaż (60 zł)**. Skrypt po kliknięciu przycisku sumuje ceny zaznaczonych zabiegów i wyświetla wynik.”*

Co dokładnie przekładamy na kod:
*   Każdy `checkbox` może być zaznaczony niezależnie, więc sprawdzamy go osobnym `if (pole.checked)` (nie używamy tu `else if`!).
*   Zaczynamy od `let suma = 0;` i doliczamy cenę za każdy zaznaczony element.

```html
<label><input type="checkbox" id="peeling"> Peeling (45 zł)</label><br>
<label><input type="checkbox" id="maska"> Maska (30 zł)</label><br>
<label><input type="checkbox" id="masaz"> Masaż (60 zł)</label><br>
<button type="button" onclick="policzZabiegi()">Oblicz cenę</button>
<p id="cena"></p>

<script>
    function policzZabiegi() {
        let suma = 0;

        if (document.getElementById("peeling").checked) {
            suma += 45;
        }
        if (document.getElementById("maska").checked) {
            suma += 30;
        }
        if (document.getElementById("masaz").checked) {
            suma += 60;
        }

        document.getElementById("cena").innerHTML = "Cena zabiegów: " + suma + " zł";
    }
</script>
```

#### Przykład C — wybór jednej opcji z grupy `radio`
> **Polecenie:**  
> *„Użytkownik wybiera jeden rozmiar pizzy za pomocą przycisków `radio`: **Mała (25 zł)**, **Średnia (35 zł)**, **Duża (45 zł)**. Skrypt sprawdza wybraną opcję i wyświetla cenę.”*

Co dokładnie przekładamy na kod:
*   Wszystkie pola `radio` z jednej grupy **muszą mieć ten sam atrybut `name`**, żeby dało się wybrać tylko jedno naraz.
*   Każdemu dajemy unikalne `id` i sprawdzamy przez `if ... else if` za pomocą `.checked`.

```html
<label><input type="radio" name="rozmiar" id="mala" checked> Mała (25 zł)</label>
<label><input type="radio" name="rozmiar" id="srednia"> Średnia (35 zł)</label>
<label><input type="radio" name="rozmiar" id="duza"> Duża (45 zł)</label>
<button type="button" onclick="sprawdzRozmiar()">Sprawdź</button>
<p id="info"></p>

<script>
    function sprawdzRozmiar() {
        let cena = 0;

        if (document.getElementById("mala").checked) {
            cena = 25;
        } else if (document.getElementById("srednia").checked) {
            cena = 35;
        } else if (document.getElementById("duza").checked) {
            cena = 45;
        }

        document.getElementById("info").innerHTML = "Wybrano rozmiar za: " + cena + " zł";
    }
</script>
```

*(Alternatywnie z `querySelector`: jeśli każde `radio` ma przypisane `value="25"`, możesz pobrać zaznaczony przycisk jedną linijką: `let wybrany = document.querySelector('input[name="rozmiar"]:checked');` i odczytać `wybrany.value`.)*

---

> ⚠️ **Pułapki CKE:**  
> 1. **Użycie `.value` zamiast `.checked` dla checkboxa:** `document.getElementById("zgoda").value` zwraca zawsze `"on"` — niezależnie od tego, czy checkbox jest zaznaczony! Stan zaznaczenia sprawdzaj **wyłącznie przez `.checked`**.  
> 2. **`name` zamiast `id` w `getElementById()`:** W PHP formularz czyta atrybut `name`, ale `document.getElementById("...")` szuka **wyłącznie** atrybutu `id`.  
> 3. **Pobieranie `.value` poza funkcją (na starcie pliku):** Jeśli napiszesz `let imie = document.getElementById("imie").value;` na samej górze skryptu zamiast wewnątrz funkcji, zmienna zapamięta pusty tekst ze startu strony i nigdy się nie zaktualizuje po wpisaniu danych przez użytkownika.

### 📝 Arkusze do przećwiczenia
* **`inf_03_2024_01_05_SG.pdf`** – **Skrypt (`twarz.html`):** zliczanie łącznej ceny zabiegów wybranych za pomocą pól `checkbox` z użyciem `.checked`.
* **`inf_03_2026_06_12_SG.pdf`** – **Skrypt 1 i 2:** odczyt suwaka `range` (`.value`) oraz wybór współczynnika przez pola `radio` (`.checked`) do obliczenia rozmiaru ramy roweru.

---

## 3. Wyświetlanie wyników i zmiana stylów (`innerHTML`, `textContent`, `style`, `classList`)

Gdy masz już dane z formularza, możesz zmienić treść dowolnego bloku na stronie, jego wygląd CSS albo przypisane klasy.

### Wzór składni
```javascript
let akapit = document.getElementById("tekst");

// 1. Zmiana treści elementu
akapit.innerHTML = "<b>Pogrubiony</b> wynik"; // interpretuje znaczniki HTML
akapit.textContent = "Zwykły tekst";          // wstawia czysty tekst (bez HTML)
akapit.innerHTML += "<br>Kolejna linia";      // dopisuje na końcu obecnej treści

// 2. Zmiana stylu CSS inline (nazwy właściwości w camelCase!)
akapit.style.color = "red";
akapit.style.backgroundColor = "#f0f0f0";
akapit.style.fontSize = "20px";               // pamiętaj o jednostce "px" lub "%"
akapit.style.fontStyle = "italic";
akapit.style.textDecoration = "line-through";

// 3. Zarządzanie klasami CSS z pliku styl.css
akapit.classList.add("wazny");                // dodaje klasę
akapit.classList.remove("wazny");             // usuwa klasę
akapit.classList.toggle("wazny");             // przełącza (jak jest -> usuwa, jak nie ma -> dodaje)
```

> 🔍 **`innerHTML` vs `textContent` / `innerText`:**
> *   **`innerHTML`** użyj zawsze wtedy, gdy wstawiasz w środku znaczniki HTML (np. `"<b>Cena:</b> 50 zł"`, `"<li>Element</li>"`).
> *   **`textContent`** (lub `innerText`) użyj wtedy, gdy wstawiasz czysty napis bez znaczników (np. w akapicie czy nagłówku tworzonym przez `createElement`).

---

### Jak czytać polecenie CKE? (Analiza przykładu)

> **Polecenie:**  
> *„Po kliknięciu przycisku zastosuj formatowanie do paragrafu o **`id="cytat"`**: pobierz **rozmiar czcionki** (w %) z pola liczbowego, **kolor tekstu** z listy wyboru oraz sprawdź, czy zaznaczono pole **kursywa** (`checkbox`) — jeśli tak, ustaw pochylenie tekstu, w przeciwnym razie tekst prosty.”*

Co dokładnie przekładamy na kod:
*   **„paragraf o `id="cytat"`”** → `let cytat = document.getElementById("cytat");`
*   **„rozmiar czcionki (w %) z pola liczbowego”** → `cytat.style.fontSize = rozmiar + "%";` *(konieczne doklejenie jednostki `"%"`)*
*   **„kolor tekstu z listy wyboru”** → `cytat.style.color = kolor;`
*   **„zaznaczono pole kursywa (`checkbox`)”** → `if (document.getElementById("kursywa").checked) { cytat.style.fontStyle = "italic"; } else { cytat.style.fontStyle = "normal"; }`

```html
<input type="number" id="rozmiar" value="120"> %
<select id="kolor">
    <option value="black">Czarny</option>
    <option value="crimson">Czerwony</option>
    <option value="green">Zielony</option>
</select>
<label><input type="checkbox" id="kursywa"> Kursywa</label>
<button type="button" onclick="formatuj()">Zastosuj</button>

<p id="cytat">Przykładowy tekst do sformatowania.</p>

<script>
    function formatuj() {
        let rozmiar = document.getElementById("rozmiar").value;
        let kolor = document.getElementById("kolor").value;
        let czyKursywa = document.getElementById("kursywa").checked;
        let cytat = document.getElementById("cytat");

        cytat.style.fontSize = rozmiar + "%";
        cytat.style.color = kolor;

        if (czyKursywa) {
            cytat.style.fontStyle = "italic";
        } else {
            cytat.style.fontStyle = "normal";
        }
    }
</script>
```

---

> ⚠️ **Pułapki CKE:**  
> 1. **Myślniki w nazwach CSS:** W CSS piszesz `font-size`, `background-color`, `text-decoration`, ale w JS **myślnik oznacza odejmowanie**! Zawsze zamieniaj go na wielką literę (*camelCase*): `fontSize`, `backgroundColor`, `textDecoration`.  
> 2. **Brak jednostki przy rozmiarze:** Zapis `cytat.style.fontSize = 150;` nie zadziała. Zawsze dopisuj jednostkę jako tekst: `rozmiar + "%"` lub `rozmiar + "px"`.  
> 3. **Nadpisanie zamiast dopisania (`=` vs `+=`):** Jeśli masz w bloku wypisywać kolejne komunikaty pod sobą i użyjesz `=`, każdy nowy komunikat skasuje poprzedni. Użyj `+=`, gdy chcesz dopisywać do istniejącej treści.

### 📝 Arkusze do przećwiczenia
* **`inf_03_2024_06_08_SG.pdf`** – **Funkcja paska postępu:** dynamiczna zmiana `style.width` po utracie fokusa oraz wypisywanie wartości formularza w konsoli.
* **`inf_03_2026_06_04_SG.pdf`** – **Funkcje przycisków:** dynamiczna zmiana `style.backgroundColor` przycisków (`DodgerBlue` / `SkyBlue`) i aktywowanie/dezaktywowanie kontrolek formularza.

---

## 4. Ukrywanie i pokazywanie elementów (`display: block/none` vs `visibility: hidden/visible`)

Na egzaminie INF.03 często trzeba schować sekcję strony (np. krok formularza, blok z opisem, komunikat) i pokazać ją dopiero po kliknięciu. W CSS służą do tego dwie różne właściwości, które zachowują się **zupełnie inaczej**.

### Kluczowa różnica: `display` vs `visibility`

| Właściwość | Ukrycie | Pokazanie | Jak zachowuje się układ strony? |
| :--- | :--- | :--- | :--- |
| **`display`** | `element.style.display = "none";` | `element.style.display = "block";` | Element **całkowicie znika z układu** i **nie zajmuje miejsca** (sąsiednie bloki przesuwają się na jego miejsce). |
| **`visibility`** | `element.style.visibility = "hidden";` | `element.style.visibility = "visible";` | Element staje się niewidoczny, ale **nadal zajmuje swoje miejsce** na stronie (zostaje po nim pusta luka o tych samych wymiarach). |

### Wzór składni
```javascript
let blok = document.getElementById("sekcja");

// Sposób 1: display (znika całkowicie, zwalnia miejsce)
blok.style.display = "none";    // ukryj
blok.style.display = "block";   // pokaż (dla bloków div, section, p)

// Sposób 2: visibility (znika wizualnie, ale trzyma miejsce)
blok.style.visibility = "hidden";   // ukryj
blok.style.visibility = "visible";  // pokaż
```

*(Uwaga: jeśli element był w CSS ustawiony jako elastyczny kontener `flex` albo liniowo-blokowy `inline-block`, to zamiast `"block"` przywracasz odpowiednio `"flex"` lub `"inline-block"`.)*

---

### Jak czytać polecenie CKE? (Analiza przykładów)

#### Przykład A — przełączanie kroków / zakładek (`display: none` / `block`)
> **Polecenie (formularz wielokrokowy):**  
> *„Strona zawiera trzy bloki sekcji: `blok1` (widoczny na starcie), `blok2` i `blok3` (ukryte w CSS przez `display: none`). Po kliknięciu przycisku **Dalej** w pierwszym bloku, `blok1` zostaje **ukryty**, a w jego miejscu pojawia się `blok2`.”*

Co dokładnie przekładamy na kod:
*   **„`blok1` zostaje ukryty, a w jego miejscu pojawia się `blok2`”** → potrzebujemy, żeby `blok1` nie zajmował pustego miejsca nad `blok2`, więc używamy **`display`**:
    *   `document.getElementById("blok1").style.display = "none";`
    *   `document.getElementById("blok2").style.display = "block";`

```html
<section id="blok1">
    <h3>Krok 1: Dane osobowe</h3>
    <input type="text" placeholder="Imię">
    <button type="button" onclick="pokazKrok2()">Dalej</button>
</section>

<section id="blok2" style="display: none;">
    <h3>Krok 2: Adres</h3>
    <input type="text" placeholder="Miasto">
    <button type="button" onclick="pokazKrok1()">Wróć</button>
</section>

<script>
    function pokazKrok2() {
        document.getElementById("blok1").style.display = "none";
        document.getElementById("blok2").style.display = "block";
    }

    function pokazKrok1() {
        document.getElementById("blok2").style.display = "none";
        document.getElementById("blok1").style.display = "block";
    }
</script>
```

#### Przykład B — ukrywanie bez przesuwania układu strony (`visibility: hidden` / `visible`)
> **Polecenie:**  
> *„Po kliknięciu przycisku **Ukryj podpowiedź** akapit `podpowiedz` znika z ekranu, ale **układ elementów pod nim nie ulega zmianie** (pozostaje puste miejsce). Przycisk **Pokaż podpowiedź** przywraca jego widoczność.”*

Co dokładnie przekładamy na kod:
*   **„znika z ekranu, ale układ elementów pod nim nie ulega zmianie”** → to sygnał, żeby użyć **`visibility`**, a nie `display`!
    *   ukrycie: `document.getElementById("podpowiedz").style.visibility = "hidden";`
    *   pokazanie: `document.getElementById("podpowiedz").style.visibility = "visible";`

```html
<button type="button" onclick="ukryj()">Ukryj podpowiedź</button>
<button type="button" onclick="pokaz()">Pokaż podpowiedź</button>

<p id="podpowiedz">Hasło musi mieć co najmniej 8 znaków.</p>
<p>Kolejny element — nigdy nie podskoczy do góry!</p>

<script>
    function ukryj() {
        document.getElementById("podpowiedz").style.visibility = "hidden";
    }

    function pokaz() {
        document.getElementById("podpowiedz").style.visibility = "visible";
    }
</script>
```

---

> ⚠️ **Pułapki CKE:**  
> 1. **Mieszanie wartości `display` i `visibility`:** Zapis `style.display = "hidden"` albo `style.visibility = "none"` **nie zadziała**! Zapamiętaj pary: `display` przyjmuje **`"none"` / `"block"`**, a `visibility` przyjmuje **`"hidden"` / `"visible"`**.  
> 2. **Użycie `visibility: hidden` przy zakładkach/krokach:** Jeśli w formularzu 3-krokowym ukryjesz krok 1 przez `visibility: hidden`, to krok 2 pojawi się daleko w dole strony pod wielką pustą dziurą. Do zakładek i przełączanych sekcji zawsze używaj `display: none` / `block`.  
> 3. **Brak cudzysłowów wokół wartości:** Zapis `blok.style.display = none;` wyrzuci błąd *ReferenceError: none is not defined*. Wartości stylów w JS są zawsze tekstami w cudzysłowie (`"none"`, `"block"`).

### 📝 Arkusze do przećwiczenia
* **`inf_03_2024_06_06_SG.pdf`** – **Formularz wielokrokowy:** ukrywanie kolejnych bloków 1–3 i pokazywanie następnego poprzez `style.display` (`"none"` / `"block"`).
* **`inf_03_2025_06_08_SG.pdf`** – **Zakładki nawigacji:** przełączanie widoczności trzech sekcji oraz koloru tła po kliknięciu w blok nawigacyjny. *(Uwaga: w analizowanym zbiorze 80 arkuszy wszystkie zadania ukrywają elementy przez `display`, bez `visibility: hidden/visible`.)*

---

## 5. Instrukcje warunkowe i walidacja formularzy (`if / else`, operatory logiczne)

Instrukcje warunkowe pozwalają podjąć decyzję w zależności od tego, co wpisał lub zaznaczył użytkownik (np. przyznać rabat albo zablokować wysłanie błędnych danych).

### Wzór składni
```javascript
if (warunek1) {
    // kod wykona się, gdy warunek1 jest prawdziwy
} else if (warunek2) {
    // kod wykona się, gdy warunek1 był fałszywy, a warunek2 prawdziwy
} else {
    // kod wykona się w każdym innym przypadku
}
```

**Operatory porównania i logiczne:**
*   `===` (lub `==`) – równe (np. `haslo1 === haslo2`, `imie === ""`).
*   `!==` (lub `!=`) – różne (np. `indeks !== -1`).
*   `<`, `>`, `<=`, `>=` – mniejsze, większe, mniejsze lub równe, większe lub równe.
*   `&&` – **I** (oba warunki muszą być spełnione naraz).
*   `||` – **LUB** (wystarczy jeden prawdziwy warunek).
*   `!` – **NIE** (zaprzeczenie, np. `!regulamin.checked` oznacza *„regulamin NIE jest zaznaczony”*).

---

### Jak czytać polecenie CKE? (Analiza przykładów)

#### Przykład A — walidacja formularza (puste pola, zgodność haseł, checkbox)
> **Polecenie:**  
> *„Po kliknięciu przycisku **Zarejestruj** skrypt sprawdza: czy pole `login` nie jest puste, czy oba hasła (`haslo1`, `haslo2`) są takie same oraz czy zaznaczono akceptację regulaminu. Jeśli któryś warunek nie jest spełniony, wyświetla odpowiedni komunikat błędu na czerwono; w przeciwnym razie wypisuje `Konto utworzone poprawnie!` na zielono.”*

Co dokładnie przekładamy na kod:
*   **„czy pole `login` nie jest puste”** → sprawdzamy odwrotnie: `if (login === "")` (lub `login.trim() === ""`)
*   **„czy oba hasła są takie same”** → `else if (haslo1 !== haslo2)`
*   **„czy zaznaczono akceptację regulaminu”** → `else if (!regulamin)`
*   **„w przeciwnym razie”** → `else` (wszystko jest poprawne!)

```html
<input type="text" id="login" placeholder="Login"><br>
<input type="password" id="haslo1" placeholder="Hasło"><br>
<input type="password" id="haslo2" placeholder="Powtórz hasło"><br>
<label><input type="checkbox" id="regulamin"> Akceptuję regulamin</label><br>
<button type="button" onclick="waliduj()">Zarejestruj</button>
<p id="komunikat"></p>

<script>
    function waliduj() {
        let login = document.getElementById("login").value;
        let haslo1 = document.getElementById("haslo1").value;
        let haslo2 = document.getElementById("haslo2").value;
        let regulamin = document.getElementById("regulamin").checked;
        let komunikat = document.getElementById("komunikat");

        if (login === "") {
            komunikat.innerHTML = "Wpisz login!";
            komunikat.style.color = "red";
        } else if (haslo1 !== haslo2 || haslo1 === "") {
            komunikat.innerHTML = "Hasła są puste lub nie są identyczne!";
            komunikat.style.color = "red";
        } else if (!regulamin) {
            komunikat.innerHTML = "Musisz zaakceptować regulamin!";
            komunikat.style.color = "red";
        } else {
            komunikat.innerHTML = "Konto utworzone poprawnie!";
            komunikat.style.color = "green";
        }
    }
</script>
```

#### Przykład B — progi rabatowe / przedziały liczbowe
> **Polecenie:**  
> *„Dla zamówienia poniżej 50 zł naliczany jest pełny koszt. Od 50 do 100 zł przysługuje 10% rabatu, a powyżej 100 zł — 20% rabatu.”*

Co dokładnie przekładamy na kod:
*   Najłatwiej sprawdzać przedziały od najwyższego albo od najniższego — wtedy `else if` automatycznie wyklucza poprzedni zakres.

```javascript
let kwota = Number(document.getElementById("kwota").value);
let doZaplaty = kwota;

if (kwota > 100) {
    doZaplaty = kwota * 0.8;   // 20% rabatu
} else if (kwota >= 50) {
    doZaplaty = kwota * 0.9;   // 10% rabatu (wiemy już, że <= 100)
}
```

---

> ⚠️ **Pułapki CKE:**  
> 1. **Pojedyncze `=` zamiast `===` lub `==` w warunku:** Zapis `if (login = "")` **nie porównuje**, tylko nadpisuje zmienną `login` pustym napisem i psuje działanie skryptu. Do porównania zawsze używaj `==` lub `===`.  
> 2. **Błędny zapis przedziału `if (50 <= kwota <= 100)`:** W JS (inaczej niż w matematyce!) taki zapis nie działa! Przedział dwóch warunków zawsze łączysz przez `&&`: `if (kwota >= 50 && kwota <= 100)`.  
> 3. **Dwa osobne `if` zamiast `if ... else if`:** Przy walidacji, gdy wstawisz osobne `if`, drugi komunikat błędu nadpisze pierwszy w tym samym akapicie.

### 📝 Arkusze do przećwiczenia
* **`inf_03_2024_01_01_SG.pdf`** – **Skrypt (`kontakt.html`):** walidacja zaznaczenia regulaminu (`!checked`), różne kolory komunikatu (`red` vs `Navy`) oraz `.toUpperCase()`.
* **`inf_03_2025_01_02_SG.pdf`** – **Skrypt (`koszty.html`):** warunek `if / else` sprawdzający wypełnienie obu pól edycyjnych oraz wybór stawki z tabeli dla typu panelu.

---

## 6. Obsługa obrazków (`<img>`, pułapka `.src`, `getAttribute("src")` i `.includes()`)

Na egzaminie INF.03 często klikasz obrazek, żeby go przełączyć na inny (np. ikonka pustego serca → pełne serce, zmiana głównego zdjęcia w galerii) albo nakładasz na niego filtry CSS. Tutaj kryje się **jedna z największych pułapek JavaScriptu**.

### Dlaczego `obraz.src == "serce.png"` NIE działa?

Załóżmy, że w pliku HTML masz zwykły kod:
```html
<img id="ikona" src="serce_puste.png" onclick="polub()">
```

Kiedy w JS odczytasz `obraz.src`, przeglądarka **nie zwróci** tekstu `"serce_puste.png"`! Zwróci **pełny adres URL** z dysku albo z serwera, np.:
*   `file:///C:/Users/Egzamin/Desktop/zadanie/serce_puste.png`
*   albo `http://localhost/zadanie/serce_puste.png`

Dlatego warunek `if (obraz.src == "serce_puste.png")` **zawsze będzie fałszywy** (`false`), mimo że w HTML wpisałeś dokładnie `"serce_puste.png"`.

### Dwa pewne rozwiązania tego problemu

1. **`obraz.getAttribute("src")`** — pobiera **dokładnie ten napis**, który został wpisany w atrybucie `src="..."` w kodzie HTML (czyli czystą ścieżkę `"serce_puste.png"` lub `"img/kot.jpg"`).
2. **`obraz.src.includes("serce_puste.png")`** — sprawdza, czy w tym długim adresie URL znajduje się fragment `"serce_puste.png"` (zwraca `true` albo `false`).

```javascript
let obraz = document.getElementById("ikona");

// ✅ SPOSÓB 1: Czysta ścieżka z HTML
if (obraz.getAttribute("src") == "serce_puste.png") {
    obraz.src = "serce_pelne.png";
} else {
    obraz.src = "serce_puste.png";
}

// ✅ SPOSÓB 2: Sprawdzenie, czy ścieżka zawiera nazwę pliku
if (obraz.src.includes("serce_puste.png")) {
    obraz.src = "serce_pelne.png";
} else {
    obraz.src = "serce_puste.png";
}
```

### Nakładanie filtrów CSS na obrazek (`style.filter`)
W arkuszach INF.03 bardzo często pojawia się zmiana wyglądu zdjęcia za pomocą właściwości `style.filter`:
```javascript
let zdjecie = document.getElementById("zdjecie");

zdjecie.style.filter = "blur(5px)";         // rozmycie (w px)
zdjecie.style.filter = "sepia(100%)";       // sepia (w %)
zdjecie.style.filter = "grayscale(100%)";   // odcienie szarości (w %)
zdjecie.style.filter = "invert(100%)";      // negatyw (w %)
zdjecie.style.filter = "none";              // usunięcie wszystkich filtrów
```

---

### Jak czytać polecenie CKE? (Analiza przykładów)

#### Przykład A — przełączanie obrazka po kliknięciu
> **Polecenie:**  
> *„Po kliknięciu ikony **`icon-off.png`** (z `id="serce"`), obrazek zmienia się na **`icon-on.png`**. Ponowne kliknięcie przywraca **`icon-off.png`**.”*

Co dokładnie przekładamy na kod:
*   **„Po kliknięciu ikony z `id="serce"`”** → `<img id="serce" src="icon-off.png" onclick="zmienIkone()" alt="lubię to">`
*   **Sprawdzenie obecnego obrazka** → `if (ikona.getAttribute("src") == "icon-off.png")` *(albo `ikona.src.includes("icon-off.png")`)*
*   **Podmiana na drugi plik** → `ikona.src = "icon-on.png";` (w `else` z powrotem `"icon-off.png"`).

```html
<img id="serce" src="icon-off.png" alt="Polub" onclick="zmienIkone()">

<script>
    function zmienIkone() {
        let ikona = document.getElementById("serce");

        if (ikona.getAttribute("src") == "icon-off.png") {
            ikona.src = "icon-on.png";
        } else {
            ikona.src = "icon-off.png";
        }
    }
</script>
```

#### Przykład B — filtry na zdjęciu na podstawie opcji z formularza
> **Polecenie:**  
> *„Po wyborze opcji z przycisków `radio` (Blur, Sepia, Czarnobiałe) i kliknięciu **Zastosuj**, skrypt nakłada odpowiedni filtr na obrazek o `id="pszczola"`. Przycisk **Reset** usuwa filtry.”*

```html
<img id="pszczola" src="pszczola.jpg" alt="Pszczoła"><br>
<label><input type="radio" name="filtr" id="blur"> Blur</label>
<label><input type="radio" name="filtr" id="sepia"> Sepia</label>
<label><input type="radio" name="filtr" id="szary"> Czarnobiałe</label>
<button type="button" onclick="zastosujFiltr()">Zastosuj</button>
<button type="button" onclick="resetujFiltr()">Reset</button>

<script>
    function zastosujFiltr() {
        let zdjecie = document.getElementById("pszczola");

        if (document.getElementById("blur").checked) {
            zdjecie.style.filter = "blur(6px)";
        } else if (document.getElementById("sepia").checked) {
            zdjecie.style.filter = "sepia(100%)";
        } else if (document.getElementById("szary").checked) {
            zdjecie.style.filter = "grayscale(100%)";
        }
    }

    function resetujFiltr() {
        document.getElementById("pszczola").style.filter = "none";
    }
</script>
```

---

> ⚠️ **Pułapki CKE:**  
> 1. **Porównanie `img.src == "plik.jpg"`:** Jak opisano wyżej — `.src` zawiera cały adres `file:///...` lub `http://...`, więc takie porównanie **nigdy** nie przejdzie. Zawsze używaj **`getAttribute("src")`** albo **`.includes("plik.jpg")`**.  
> 2. **Folder w ścieżce (np. `img/icon-off.png`):** Jeśli obrazki leżą w podfolderze `img/`, to `getAttribute("src")` zwróci `"img/icon-off.png"` (musisz wtedy porównywać pełny napis z HTML lub przy ustawianiu `ikona.src` też dopisać `"img/..."`). W przypadku `.includes("icon-off.png")` wystarczy sama nazwa pliku.  
> 3. **Brak jednostek w `filter`:** `blur(5)` bez `px` nie zadziała (`blur(5px)` jest poprawne).

### 📝 Arkusze do przećwiczenia
* **`inf_03_2026_06_07_SG.pdf`** – **Plansza kółko i krzyżyk:** sprawdzanie aktualnego obrazka w komórce (`nic.png` — ćwiczenie `getAttribute("src")` / `.includes()`) i podmiana na `o.png` / `x.png`.
* **`inf_03_2024_06_12_SG.pdf`** – **Transformacje obrazów:** nakładanie i zdejmowanie filtrów CSS (`style.filter`: `blur`, `sepia`, `invert`, `grayscale`, `opacity`, `brightness`, `none`).

---

## 7. Obsługa `<input type="file">` i pobieranie `src` zdjęcia

Na egzaminie INF.03 wszystkie zdjęcia leżą w tym samym folderze co strona `.html` (folder egzaminacyjny). Gdy użytkownik wybiera plik przez `<input type="file">`, jako `src` obrazka potrzebujesz **samej nazwy pliku** (np. `"kot.jpg"`), żeby przeglądarka mogła go wczytać z folderu roboczego.

### Dlaczego surowe `.value` nie działa przy `<input type="file">`?

Jeśli odczytasz wprost `document.getElementById("plik").value`, przeglądarka ze względów bezpieczeństwa ukryje prawdziwą ścieżkę na dysku i zwróci sztuczny napis:
> **`C:\fakepath\moje_zdjecie.jpg`**

Gdy wstawisz taki tekst bezpośrednio do `<img src="C:\fakepath\moje_zdjecie.jpg">`, **obrazek się nie wyświetli** (pojawi się ikona uszkodzonego zdjęcia), bo w folderze ze stroną nie ma ścieżki `C:\fakepath\`.

### Trzy pewne sposoby na czystą nazwę pliku

Masz do wyboru **trzy sposoby**, aby pozbyć się `C:\fakepath\` i uzyskać samą nazwę pliku:

1. **Przez właściwość `.files[0].name` (najkrótszy sposób):**
   * Wybrany plik siedzi w tablicy `input.files` pod indeksem `0`, a jego pole `.name` przechowuje od razu czystą nazwę pliku (np. `"kot.jpg"`).
   ```javascript
   let pole = document.getElementById("plik");
   if (pole.files.length > 0) {
       let nazwaPliku = pole.files[0].name; // np. "kot.jpg"
   }
   ```

2. **Przez wycięcie fragmentu po ostatnim ukośniku — `lastIndexOf("\\")` + `substr()`:**
   * `lastIndexOf("\\")` szuka pozycji ostatniego znaku `\` w ścieżce `C:\fakepath\kot.jpg`.
   * `+ 1` przesuwa start o jeden znak w prawo (za ukośnik), a `substr(...)` wycina wszystko do końca napisu.
   * Podwójny ukośnik `"\\"` w JS oznacza jeden dosłowny znak `\`.
   ```javascript
   let sciezka = document.getElementById("plik").value;
   let nazwaPliku = sciezka.substr(sciezka.lastIndexOf("\\") + 1);
   ```

3. **Przez usunięcie prefiksu `C:\fakepath\` — `replace()`:**
   * Zamienia fragment `"C:\\fakepath\\"` na pusty napis `""`, zostawiając samą nazwę pliku.
   ```javascript
   let sciezka = document.getElementById("plikWzoru").value;
   let nazwaPliku = sciezka.replace("C:\\fakepath\\", "");
   ```

---

### Jak czytać polecenie CKE? (Analiza przykładów)

#### Przykład A — podmiana istniejącego obrazka po wybraniu pliku (`files[0].name`)
> **Polecenie:**  
> *„Na stronie znajduje się pole wyboru pliku (`id="wyborPliku"`) oraz obrazek **`<img>`** o `id="podglad"`. Po wybraniu pliku z folderu egzaminacyjnego skrypt pobiera nazwę wybranego pliku i ustawia ją jako źródło (`src`) obrazka `podglad`.”*

Co dokładnie przekładamy na kod:
*   **„Po wybraniu pliku”** → `<input type="file" id="wyborPliku" accept="image/*" onchange="zmienZdjecie()">`
*   **„pobiera nazwę wybranego pliku”** → `let nazwaPliku = pole.files[0].name;` *(po sprawdzeniu `pole.files.length > 0`)*
*   **„ustawia ją jako źródło (`src`) obrazka `podglad`”** → `document.getElementById("podglad").src = nazwaPliku;`

```html
<input type="file" id="wyborPliku" accept="image/*" onchange="zmienZdjecie()">
<br>
<img id="podglad" src="domyslne.jpg" alt="Wybrane zdjęcie" width="300">

<script>
    function zmienZdjecie() {
        let pole = document.getElementById("wyborPliku");
        let obrazek = document.getElementById("podglad");

        if (pole.files.length > 0) {
            let nazwaPliku = pole.files[0].name;
            obrazek.src = nazwaPliku;
        }
    }
</script>
```

#### Przykład B — dodanie nowego zdjęcia do galerii po kliknięciu przycisku (`replace` / `substr`)
> **Polecenie:**  
> *„Po wybraniu pliku wzoru w polu `id="plikWzoru"` i kliknięciu przycisku **Dodaj zdjęcie**, skrypt pobiera nazwę pliku, tworzy nowy element **`<img>`** z pobranym źródłem `src` i dodaje go do bloku o `id="galeria"`.”*

Co dokładnie przekładamy na kod:
*   **„pobiera nazwę pliku z `plikWzoru`”** → oczyszczamy `value` metodą `replace("C:\\fakepath\\", "")` (albo `substr(sciezka.lastIndexOf("\\") + 1)`).
*   **„tworzy nowy element `<img>` i dodaje go do `galeria`”** → schemat `createElement("img")` → `src = nazwaPliku` → `appendChild`.

```html
<input type="file" id="plikWzoru" accept="image/*">
<button type="button" onclick="dodajZdjecie()">Dodaj zdjęcie</button>
<div id="galeria"></div>

<script>
    function dodajZdjecie() {
        let sciezka = document.getElementById("plikWzoru").value;
        let nazwaPliku = sciezka.replace("C:\\fakepath\\", "");
        // Alternatywnie: let nazwaPliku = sciezka.substr(sciezka.lastIndexOf("\\") + 1);

        if (nazwaPliku !== "") {
            let nowyObraz = document.createElement("img");
            nowyObraz.src = nazwaPliku;
            nowyObraz.alt = nazwaPliku;
            document.getElementById("galeria").appendChild(nowyObraz);
        }
    }
</script>
```

---

> ⚠️ **Pułapki CKE:**  
> 1. **Użycie surowego `pole.value` w `src`:** Zapis `obraz.src = pole.value` wstawi `C:\fakepath\plik.jpg` i zdjęcie się nie załaduje. Zawsze wyczyść ścieżkę przez **`files[0].name`**, **`substr(lastIndexOf("\\") + 1)`** albo **`replace("C:\\fakepath\\", "")`**.  
> 2. **Pojedynczy ukośnik `\` zamiast podwójnego `\\`:** W napisach JS znak `\` jest znakiem specjalnym (np. `\n` to nowa linia). Dlatego w `lastIndexOf("\\")` oraz `replace("C:\\fakepath\\", "")` **zawsze pisz dwa ukośniki `\\`**.  
> 3. **Zapomnienie indeksu `[0]` lub sprawdzenia `length > 0`:** Przy pierwszym sposobie `pole.files.name` da `undefined` — musisz pisać **`pole.files[0].name`** i zabezpieczyć się warunkiem `if (pole.files.length > 0)` na wypadek anulowania wyboru pliku.  
> 4. **Testowanie na zdjęciu spoza folderu egzaminacyjnego:** Ponieważ do `src` trafia sama nazwa pliku (np. `"kot.jpg"`), przeglądarka szuka tego zdjęcia **obok pliku `.html`**. Podczas testów wybieraj wyłącznie obrazki z folderu roboczego!

### 📝 Arkusze do przećwiczenia
* **`inf_03_2025_06_05_SG.pdf`** – **Skrypt:** pobranie nazwy wybranego pliku z `<input type="file">` (usunięcie `C:\fakepath\` lub `.files[0].name`) i utworzenie elementu `<img>`.
* **`inf_03_2026_01_12_SG.pdf`** – **Skrypt:** oczyszczenie ścieżki z pola wyboru pliku, wyświetlenie komunikatu oraz dodanie miniatury `<img>` z klasą `miniatury`.

---

## 8. Dynamiczne tworzenie elementów (`createElement`, `appendChild`)

Zamiast ręcznie sklejać długie napisy HTML w `innerHTML`, w nowoczesnych arkuszach CKE (zwłaszcza z 2025 i 2026 roku) pojawia się **tworzenie elementów DOM krok po kroku**. W tabeli pomocniczej na końcu arkusza znajdziesz dokładnie te metody: `document.createElement(...)`, `element.classList.add(...)`, `element.innerText = ...`, `rodzic.appendChild(element)`.

### Złoty schemat 3 kroków (bez pętli)

Niezależnie od tego, czy tworzysz akapit `<p>`, nagłówek `<h2>`, element listy `<li>` czy cały blok `<div>`, zawsze wykonujesz **te same 3 kroki**:

```javascript
// KROK 1: Utwórz nowy element (na razie "wisi w powietrzu", nie ma go jeszcze na stronie)
let nowyElement = document.createElement("li");

// KROK 2: Edytuj go (dodaj tekst, klasę CSS, atrybuty)
nowyElement.innerText = "Kupić mleko";
nowyElement.classList.add("zadanie");

// KROK 3: Wstaw go do rodzica istniejącego już w HTML (np. do <ul> lub <main>)
let lista = document.getElementById("listaZadan");
lista.appendChild(nowyElement);
```

> 🔍 **Najczęstsza kolejność:** Najpierw tworzysz i uzupełniasz dziecko (`createElement`, `innerText`, `classList.add`), a dopiero na końcu przypinasz je do rodzica (`rodzic.appendChild(dziecko)`). Jeśli chcesz włożyć jeden nowy element do drugiego (np. `<p>` do nowego `<div>`), przypinasz `<p>` do `<div>`, a potem `<div>` do sekcji na stronie!

---

### Jak czytać polecenie CKE? (Analiza przykładów)

#### Przykład A — pojedyncze dodanie elementu (bez pętli)
> **Polecenie:**  
> *„Po wpisaniu notatki w pole o `id="tresc"` i kliknięciu przycisku **Dodaj**, skrypt tworzy nowy element listy **`<li>`**, wpisuje do niego treść z pola edycyjnego, nadaje mu klasę **`notatka`** i dodaje go do listy **`<ul>`** o `id="lista"`.”*

Co dokładnie przekładamy na kod:
*   **„tworzy nowy element listy `<li>`”** → `let element = document.createElement("li");`
*   **„wpisuje do niego treść z pola edycyjnego”** → `element.innerText = tresc;`
*   **„nadaje mu klasę `notatka`”** → `element.classList.add("notatka");`
*   **„dodaje go do listy `<ul>` o `id="lista"`”** → `document.getElementById("lista").appendChild(element);`

```html
<input type="text" id="tresc" placeholder="Wpisz notatkę">
<button type="button" onclick="dodajNotatke()">Dodaj</button>
<ul id="lista"></ul>

<script>
    function dodajNotatke() {
        let pole = document.getElementById("tresc");
        let tekst = pole.value;

        if (tekst !== "") {
            // 1. Utworzenie elementu
            let nowyLi = document.createElement("li");
            // 2. Edycja elementu
            nowyLi.innerText = tekst;
            nowyLi.classList.add("notatka");
            // 3. Dodanie do rodzica
            document.getElementById("lista").appendChild(nowyLi);

            pole.value = ""; // wyczyszczenie pola po dodaniu
        }
    }
</script>
```

#### Przykład B — tworzenie wielu elementów w pętli `for`
> **Polecenie:**  
> *„Po kliknięciu przycisku **Generuj**, utwórz w bloku `id="kontener"` **5 kolejnych akapitów `<p>`** o treści `Element nr 1`, `Element nr 2` ... `Element nr 5`.”*

Gdy trzeba powtórzyć ten sam 3-krokowy schemat wiele razy, zamykamy go w pętli `for`:

```html
<button type="button" onclick="generuj()">Generuj</button>
<div id="kontener"></div>

<script>
    function generuj() {
        let kontener = document.getElementById("kontener");
        kontener.innerHTML = ""; // opcjonalnie: czyścimy przed ponownym wygenerowaniem

        for (let i = 1; i <= 5; i++) {
            // 1. Utworzenie
            let akapit = document.createElement("p");
            // 2. Edycja
            akapit.innerText = "Element nr " + i;
            // 3. Dodanie do rodzica
            kontener.appendChild(akapit);
        }
    }
</script>
```

---

> ⚠️ **Pułapki CKE:**  
> 1. **Zapomniane `appendChild()`:** Sam `document.createElement("p")` tworzy obiekt tylko w pamięci komputera — dopóki nie wywołasz `rodzic.appendChild(nowy)`, nic nie pojawi się na ekranie.  
> 2. **Ostry nawias w `createElement()`:** Piszemy nazwę znacznika **bez nawiasów trójkątnych**, czyli `document.createElement("h2")`, a **nie** `document.createElement("<h2>")`.  
> 3. **Kropka w `classList.add()`:** Piszemy samą nazwę klasy `element.classList.add("opis")`, a **nie** `element.classList.add(".opis")` (kropka sprawi, że styl CSS nie zadziała).  
> 4. **Odwrotna kolejność w `appendChild`:** Zawsze **`rodzic.appendChild(dziecko)`** (np. `ul.appendChild(li)`), nigdy na odwrót.

### 📝 Arkusze do przećwiczenia
* **`inf_03_2025_06_02_SG.pdf`** – **Skrypt listy zadań:** tworzenie nowego elementu `<li>` z treścią z inputa oraz dynamicznie podpiętym przyciskiem „Wykonane” (przekreślanie).
* **`inf_03_2026_06_09_SG.pdf`** – **Skrypt 1–3:** dodawanie elementów listy po kliknięciu na blok z potrawą, czyszczenie listy i obsługa `alert`.

---

## 9. Tablice i obiekty z `dane.json` (od podstaw do pełnych zadań CKE)

W najnowszych arkuszach CKE tablice są głównym sposobem przechowywania danych po stronie przeglądarki. Żeby rozwiązać każde takie zadanie bez stresu, przejdziemy przez temat od całkowitych podstaw aż do **dwóch kompletnych zadań egzaminacyjnych**.

---

### 9.1. Podstawy tablic (indeksy, długość, dodawanie, wyszukiwanie)

**Tablica** to zmienna przechowująca wiele wartości pod jedną nazwą w nawiasach kwadratowych `[...]`.

```javascript
// 1. Tworzenie tablicy (indeksy zawsze liczymy od 0!)
let drzewa = ["buk", "lipa", "wierzba", "brzoza"];
// indeksy:    0      1        2          3

// 2. Odczyt i zmiana pojedynczego elementu
console.log(drzewa[0]);     // "buk" (pierwszy element)
console.log(drzewa[2]);     // "wierzba" (trzeci element)
drzewa[1] = "klon";         // podmiana elementu pod indeksem 1

// 3. Długość tablicy (ile ma elementów)
console.log(drzewa.length); // 4 (ostatni element to zawsze drzewa[drzewa.length - 1])

// 4. Dodanie nowego elementu na koniec tablicy
drzewa.push("dąb");         // teraz długość wynosi 5

// 5. Wyszukiwanie indeksu elementu (.indexOf)
let pozycja1 = drzewa.indexOf("wierzba"); // zwraca 2 (bo jest pod indeksem 2)
let pozycja2 = drzewa.indexOf("akacja");  // zwraca -1 (NIE MA takiego elementu w tablicy!)

// 6. Losowanie dowolnego elementu z tablicy
let losowyIndeks = Math.floor(Math.random() * drzewa.length);
let losoweDrzewo = drzewa[losowyIndeks];
```

> 🔍 **Jak działa `.indexOf(szukana)`?**  
> *   Jeśli element **istnieje** w tablicy → zwraca jego indeks (`0`, `1`, `2`...).
> *   Jeśli elementu **nie ma** w tablicy → zwraca zawsze **`-1`**.
> *   Dlatego warunek *„czy element istnieje w tablicy?”* zapisujesz jako: **`if (indeks !== -1)`**.

---

### 9.2. Przechodzenie po tablicy pętlą `for`

Gdy chcesz wypisać lub przetworzyć wszystkie elementy tablicy po kolei, używasz pętli `for` z właściwością **`.length`**:

```javascript
let owoce = ["jabłko", "gruszka", "śliwka"];

for (let i = 0; i < owoce.length; i++) {
    console.log("Indeks " + i + ": " + owoce[i]);
}
```

> ⚠️ **Bardzo ważne na CKE!** Nigdy nie wpisuj w pętli liczby elementów na sztywno (np. `i < 3`), bo arkusz wyraźnie zaznacza: *„tablica może ulec zmianie — mogą zostać dopisane nowe elementy, co należy uwzględnić w skrypcie”*. Zawsze używaj **`i < nazwaTablicy.length`**.

---

### 9.3. Dwa rodzaje struktur w plikach pomocniczych CKE (`do_strony.txt` / `dane.json`)

Na arkuszach INF.03 spotkasz dwa sposoby zapisu danych, które musisz skopiować do swojego pliku `.js` lub `<script>`:

#### Typ 1: Tablice równoległe (powiązane tym samym indeksem)
Dwie osobne tablice, w których pozycja `i` w pierwszej tablicy odpowiada pozycji `i` w drugiej tablicy:
```javascript
const nazwy = ["buk", "lipa", "wierzba"];
const opisy = [
    "Duże drzewo liściaste z gładką, szarą korą...",
    "Drzewo o sercowatych liściach i wonnych kwiatach...",
    "Drzewo rosnące często nad wodą..."
];

// Informacje o lipie są w obu tablicach pod indeksem 1:
// nazwy[1] -> "lipa"
// opisy[1] -> "Drzewo o sercowatych liściach..."
```

#### Typ 2: Obiekt z zagnieżdżoną tablicą obiektów (skopiowany z `dane.json`)
W arkuszach CKE dane z `dane.json` mają często postać głównego obiektu (np. `pacjenci`), wewnątrz którego siedzi tablica obiektów (`recepty`). Do pól obiektu wchodzisz **po kropce**, a do konkretnego elementu tablicy **po indeksie `[i]`**:
```javascript
var pacjenci = {
    "id": "1",
    "imie": "Agnieszka",
    "nazwisko": "Nowak",
    "wystawca": "lek. Marian Kowal",
    "numer": "4387203",
    "recepty": [
        {"id": "0", "data": "8.03.2025",  "kod": "1220", "lek1": "Witamina C", "lek2": "Potas",      "lek3": "Syrop prawoślazowy"},
        {"id": "1", "data": "23.04.2025", "kod": "4634", "lek1": "APAP",       "lek2": "Witamina B", "lek3": ""}
    ]
};

// Jak odczytać pojedyncze pola i dane z drugiej recepty (indeks 1)?
console.log(pacjenci.imie);            // "Agnieszka"
console.log(pacjenci.recepty.length);  // 2 (liczba recept w tablicy)
console.log(pacjenci.recepty[1].data); // "23.04.2025"
console.log(pacjenci.recepty[1].lek1); // "APAP"
console.log(pacjenci.recepty[1].kod);  // "4634"
```

---

### 9.4. Gotowe zadanie CKE 1 — *Atlas drzew* (`INF.03-11-26.06-SG`)

> **Treść polecenia (skrócona z arkusza):**  
> *„W pliku `do_strony.txt` znajdują się dwie tablice: pierwsza zawiera **nazwy drzew**, druga **ich opisy** (pod tym samym indeksem, np. `buk` pod indeksem `0`).  
> **Skrypt 1:** Wykonywany po kliknięciu na obraz w bloku bocznym. Usuwa zawartość bloku głównego, tworzy i dodaje do niego: element DOM nagłówka `<h2>` z nazwą drzewa oraz element DOM paragrafu `<p>` z opisem i nadaną klasą `opis`.  
> **Skrypt 2:** Wykonywany po kliknięciu przycisku `Szukaj`. Pobiera nazwę z pola edycyjnego i sprawdza, czy znajduje się w tablicy nazw drzew. Jeśli istnieje — wypisuje informacje o drzewie (jak w Skrypcie 1); w przeciwnym wypadku wypisuje w bloku głównym tekst: **`"Drzewa, o którym chcesz znaleźć informacje, nie ma w naszym Atlasie drzew."`**”*

#### Jak przełożyć to na kod krok po kroku?
1. **W HTML:** obrazkom w bloku bocznym dajemy zdarzenie `onclick="pokazDrzewo(0)"`, `onclick="pokazDrzewo(1)"` itd. (albo przekazujemy nazwę z `alt` / szukamy jej w tablicy). Przekazanie indeksu lub nazwy pozwala **Skryptowi 2 wywołać tę samą funkcję ze Skryptu 1** (o czym mówi podpowiedź w arkuszu!).
2. **Skrypt 1 (`pokazDrzewo(indeks)`):**
   * czyści blok główny: `glowny.innerHTML = "";`
   * tworzy `h2` (`createElement("h2")`), wpisuje `nazwy[indeks]`, podpina przez `appendChild`
   * tworzy `p` (`createElement("p")`), wpisuje `opisy[indeks]`, nadaje klasę `opis` (`classList.add("opis")`), podpina przez `appendChild`
3. **Skrypt 2 (`szukajDrzewa()`):**
   * pobiera tekst z pola edycyjnego
   * szuka jego indeksu w tablicy nazw: `let indeks = nazwy.indexOf(szukanaNazwa);`
   * jeśli `indeks !== -1` → wywołuje `pokazDrzewo(indeks);`
   * w przeciwnym razie (`else`) → czyści blok główny i wypisuje wymagany komunikat.

#### Pełne rozwiązanie:

```html
<!-- Fragment bloku bocznego (aside) -->
<aside>
    <h3>Wybierz drzewo, aby przeczytać o nim informacje</h3>
    <div id="obrazy">
        <img src="buk.jpg" alt="buk" onclick="pokazDrzewo(0)">
        <img src="lipa.jpg" alt="lipa" onclick="pokazDrzewo(1)">
        <img src="wierzba.jpg" alt="wierzba" onclick="pokazDrzewo(2)">
        <!-- kolejne obrazy z odpowiednimi indeksami 3, 4, 5... -->
    </div>
    <input type="text" id="poleSzukaj" placeholder="Wyszukaj drzewo...">
    <button type="button" onclick="szukajDrzewa()">Szukaj</button>
</aside>

<!-- Blok główny (main) -->
<main id="glowny">
    <p class="opis">Witamy w naszym <strong>Atlasie drzew</strong>...</p>
</main>

<script>
    // Dane skopiowane z pliku do_strony.txt (tablice równoległe)
    const nazwy = ["buk", "lipa", "wierzba"];
    const opisy = [
        "Duże drzewo liściaste z gładką, szarą korą i gęstą, rozłożystą koroną...",
        "Drzewo liściaste o sercowatych liściach i pachnących kwiatach...",
        "Drzewo o długich, giętkich pędach, często spotykane nad wodą..."
    ];

    // Skrypt 1: wyświetlenie opisu drzewa o podanym indeksie
    function pokazDrzewo(indeks) {
        let glowny = document.getElementById("glowny");
        glowny.innerHTML = ""; // usunięcie dotychczasowej zawartości bloku głównego

        // Nagłówek <h2> z nazwą drzewa
        let naglowek = document.createElement("h2");
        naglowek.innerText = nazwy[indeks];
        glowny.appendChild(naglowek);

        // Paragraf <p class="opis"> z opisem drzewa
        let paragraf = document.createElement("p");
        paragraf.innerText = opisy[indeks];
        paragraf.classList.add("opis");
        glowny.appendChild(paragraf);
    }

    // Skrypt 2: wyszukiwanie drzewa wpisanego w pole edycyjne
    function szukajDrzewa() {
        let szukana = document.getElementById("poleSzukaj").value;
        let indeks = nazwy.indexOf(szukana);

        if (indeks !== -1) {
            pokazDrzewo(indeks); // wykorzystanie funkcji ze Skryptu 1
        } else {
            let glowny = document.getElementById("glowny");
            glowny.innerHTML = "";

            let komunikat = document.createElement("p");
            komunikat.innerText = "Drzewa, o którym chcesz znaleźć informacje, nie ma w naszym Atlasie drzew.";
            glowny.appendChild(komunikat);
        }
    }
</script>
```

> 💡 **Co jeśli użytkownik wpisze `"Buk"` wielką literą?** Jeśli w tablicy `nazwy` wszystkie nazwy są małymi literami, możesz bezpiecznie sprowadzić wpisany tekst do małych liter przed sprawdzeniem w `indexOf()`:
> `let szukana = document.getElementById("poleSzukaj").value.trim().toLowerCase();`

---

### 9.5. Gotowe zadanie CKE 2 — *Konto pacjenta / Recepty* (`INF.03-06-26.06-SG`)

> **Treść polecenia (skrócona z arkusza):**  
> *„Skrypt ma za zadanie wygenerować elementy w bloku sekcji **`prawa2`** wraz z danymi. Strukturę danych należy skopiować z pliku `dane.json`. Tablica `recepty` może ulec zmianie (mogą zostać dopisane nowe elementy), co należy uwzględnić w skrypcie.  
> Generowanych jest tyle bloków, ile jest elementów tablicy `recepty`. Każdy blok ma przypisaną klasę **`recepty`**. Wewnątrz jednego bloku generowane są:  
> 1. Paragraf `<p>` o treści **`"Data wystawienia: "`**, dalej wstawiona wartość z tablicy.  
> 2. Lista numerowana **`<ol>`** z nazwami leków pobranymi z tablicy (pola `lek1`, `lek2`, `lek3`). Pierwszy lek zawsze jest wpisany, kolejne wpisy mogą być puste — **gdy wpis jest pusty, nie jest uwzględniany w liście**.  
> 3. Nagłówek czwartego stopnia **`<h4>`** o treści **`"Kod: "`**, dalej wstawiona wartość kodu z tablicy.”*

#### Jak przełożyć to na kod krok po kroku?
1. Kopiujemy cały obiekt `var pacjenci = { ... };` z pliku `dane.json` — nasza lista recept znajduje się pod **`pacjenci.recepty`**.
2. Skrypt ma wygenerować recepty **automatycznie po załadowaniu strony**, więc umieszczamy `<script>` przed `</body>`.
3. Pętla `for (let i = 0; i < pacjenci.recepty.length; i++)` przechodzi po każdej recepcie niezależnie od tego, ile ich dopiszą w tablicy:
   * Tworzy `<div class="recepty">` (`blok`).
   * Tworzy `<p>` z `"Data wystawienia: " + pacjenci.recepty[i].data` i wrzuca do `blok`.
   * Tworzy `<ol>`:
     * zawsze tworzy `<li>` dla `pacjenci.recepty[i].lek1`,
     * warunkiem `if (pacjenci.recepty[i].lek2 !== "")` sprawdza `lek2` — jeśli niepusty, tworzy `<li>` i wrzuca do `<ol>`,
     * warunkiem `if (pacjenci.recepty[i].lek3 !== "")` sprawdza `lek3` — jeśli niepusty, tworzy `<li>` i wrzuca do `<ol>`,
     * wrzuca `<ol>` do `blok`.
   * Tworzy `<h4>` z `"Kod: " + pacjenci.recepty[i].kod` i wrzuca do `blok`.
   * Na końcu cały `blok` wrzuca do sekcji `prawa2`.

#### Pełne rozwiązanie:

```html
<section id="prawa2">
    <!-- Tutaj skrypt wygeneruje bloki recept -->
</section>

<script>
    // Struktura skopiowana bezpośrednio z pliku dane.json
    var pacjenci = {
        "id": "1",
        "imie": "Agnieszka",
        "nazwisko": "Nowak",
        "wystawca": "lek. Marian Kowal",
        "numer": "4387203",
        "recepty": [
            {"id": "0", "data": "8.03.2025",  "kod": "1220", "lek1": "Witamina C", "lek2": "Potas",      "lek3": "Syrop prawoślazowy"},
            {"id": "1", "data": "23.04.2025", "kod": "4634", "lek1": "APAP",       "lek2": "Witamina B", "lek3": ""},
            {"id": "2", "data": "13.05.2025", "kod": "2913", "lek1": "Melatonina", "lek2": "",           "lek3": ""},
            {"id": "3", "data": "30.10.2025", "kod": "1105", "lek1": "Witamina C", "lek2": "Calcium",    "lek3": "Sinupret"}
        ]
    };

    let sekcjaPrawa2 = document.getElementById("prawa2");

    // Pętla używa pacjenci.recepty.length, więc zadziała nawet po dopisaniu nowych recept
    for (let i = 0; i < pacjenci.recepty.length; i++) {
        // 1. Blok recepty (<div class="recepty">)
        let blok = document.createElement("div");
        blok.classList.add("recepty");

        // 2. Paragraf z datą wystawienia
        let pData = document.createElement("p");
        pData.innerText = "Data wystawienia: " + pacjenci.recepty[i].data;
        blok.appendChild(pData);

        // 3. Lista numerowana <ol> z lekami (pomijamy puste wpisy!)
        let listaLekow = document.createElement("ol");

        // Pierwszy lek zawsze jest wpisany
        let li1 = document.createElement("li");
        li1.innerText = pacjenci.recepty[i].lek1;
        listaLekow.appendChild(li1);

        // Drugi lek — dodajemy tylko, gdy nie jest pusty
        if (pacjenci.recepty[i].lek2 !== "") {
            let li2 = document.createElement("li");
            li2.innerText = pacjenci.recepty[i].lek2;
            listaLekow.appendChild(li2);
        }

        // Trzeci lek — dodajemy tylko, gdy nie jest pusty
        if (pacjenci.recepty[i].lek3 !== "") {
            let li3 = document.createElement("li");
            li3.innerText = pacjenci.recepty[i].lek3;
            listaLekow.appendChild(li3);
        }

        blok.appendChild(listaLekow);

        // 4. Nagłówek <h4> z kodem recepty
        let h4Kod = document.createElement("h4");
        h4Kod.innerText = "Kod: " + pacjenci.recepty[i].kod;
        blok.appendChild(h4Kod);

        // 5. Dodanie gotowego bloku recepty do sekcji prawa2
        sekcjaPrawa2.appendChild(blok);
    }
</script>
```

---

### 9.6. Pułapki CKE dla tablic i `dane.json`

> ⚠️ **Pułapki CKE:**  
> 1. **Pominięcie nazwy głównego obiektu (`recepty` zamiast `pacjenci.recepty`):** Jeśli dane w `dane.json` są zamknięte w obiekcie `var pacjenci = { ..., "recepty": [...] };`, to nie istnieje osobna zmienna `recepty`! Zapis `recepty.length` wyrzuci błąd *ReferenceError: recepty is not defined* — zawsze odwołuj się przez **`pacjenci.recepty.length`** i **`pacjenci.recepty[i]`**.  
> 2. **`i <= tablica.length` zamiast `i < tablica.length`:** Skoro indeksy liczymy od `0`, to dla 4-elementowej tablicy `pacjenci.recepty` ostatni indeks to `3`. Zapis `i <= 4` wyjdzie poza tablicę, wywoła błąd *Cannot read properties of undefined* (przy `pacjenci.recepty[4].data`) i wysypie skrypt. Zawsze pisz **`i < pacjenci.recepty.length`**.  
> 3. **Wpisanie długości na sztywno:** Jeśli zamiast `pacjenci.recepty.length` napiszesz `i < 4`, a egzaminator podczas oceniania dopisze do tablicy 5. receptę, stracisz punkty za działanie skryptu.  
> 4. **Sprawdzanie pustego leku bez warunku:** Bez `if (pacjenci.recepty[i].lek3 !== "")` na liście `<ol>` pojawi się pusty punkt `3.` (np. przy drugiej i trzeciej recepcie).  
> 5. **Literówka w nazwie pola obiektu z `dane.json`:** JS rozróżnia wielkość liter (np. `lek1`, `data`, `kod`). Jeśli wpiszesz `pacjenci.recepty[i].Kod` wielką literą, na ekranie pojawi się `undefined`.  
> 6. **Zapomnienie o `-1` w `indexOf()`:** Zapis `if (nazwy.indexOf(szukana))` dla pierwszego elementu z tablicy (indeks `0`) zadziała jak `false`, bo `0` oznacza w JS fałsz! Zawsze porównuj jawnie: **`if (indeks !== -1)`**.

### 📝 Arkusze do przećwiczenia
* **`inf_03_2026_06_11_SG.pdf`** – **Skrypt 1 i 2 (*Atlas drzew*):** dwie tablice równoległe z `do_strony.txt`, wyszukiwanie przez `indexOf()` oraz tworzenie elementów DOM (`h2`, `p.opis`).
* **`inf_03_2026_06_06_SG.pdf`** – **Skrypt (*Konto pacjenta*):** zagnieżdżona tablica obiektów z `dane.json`, pętla po `.length` oraz warunkowe pomijanie pustych pól `lek2` i `lek3`.

---

## 10. Aktywacja i dezaktywacja kontrolek (`disabled = true / false`)

Na egzaminie INF.03 pojawia się czasem wymaganie, aby **część pól formularza była na starcie zablokowana** (użytkownik nie może w nie kliknąć ani nic wpisać), a **aktywowała się dopiero po kliknięciu przycisku lub zaznaczeniu zgody**. Służy do tego atrybut HTML `disabled` oraz odpowiadająca mu właściwość logiczna `.disabled` w JavaScript.

### Wzór składni

```html
<!-- 1. Stan początkowy w HTML — kontrolki nieaktywne na starcie strony -->
<input type="number" id="osoby" value="2" disabled>
<select id="wylot" disabled>
    <option>Warszawa</option>
    <option>Kraków</option>
</select>
<button type="button" id="wyslij" disabled>Wyślij</button>
```

```javascript
// 2. Włączanie i wyłączanie kontrolek w JS bezpośrednio po id
document.getElementById("osoby").disabled = true;   // dezaktywuje (blokuje) kontrolkę
document.getElementById("osoby").disabled = false;  // aktywuje (odblokowuje) kontrolkę
document.getElementById("wylot").disabled = false;  // odblokowuje listę <select>
document.getElementById("wyslij").disabled = false; // odblokowuje przycisk <button>
```

> 💡 **Które znaczniki obsługują `.disabled`?** Właściwość `.disabled` działa na wszystkich kontrolkach formularza: `<input>` (w tym `text`, `number`, `checkbox`, `radio`), `<select>`, `<textarea>` oraz `<button>`. Każdą z nich możesz pobrać po `id` przez `document.getElementById("...")`.

---

### Jak czytać polecenie CKE? (Analiza przykładów)

#### Przykład A — odblokowanie przycisku po zaznaczeniu zgody (`checkbox`)
> **Polecenie:**  
> *„Przycisk **Wyślij** jest domyślnie **nieaktywny**. Po zaznaczeniu pola wyboru **Akceptuję regulamin** przycisk staje się **aktywny**, a po odznaczeniu ponownie się blokuje.”*

Co dokładnie przekładamy na kod:
*   **„Przycisk jest domyślnie nieaktywny”** → `<button type="button" id="przycisk" disabled>Wyślij</button>`
*   **„Po zaznaczeniu / odznaczeniu pola wyboru”** → zdarzenie `onchange` na `<input type="checkbox">`
*   **Logika odwrotności:** gdy `zgoda.checked` ma wartość `true`, to `przycisk.disabled` ma mieć wartość `false` (czyli `!zgoda.checked`)

```html
<label><input type="checkbox" id="zgoda" onchange="przelaczPrzycisk()"> Akceptuję regulamin</label><br>
<button type="button" id="przycisk" disabled>Wyślij</button>

<script>
    function przelaczPrzycisk() {
        let czyZaznaczono = document.getElementById("zgoda").checked;
        document.getElementById("przycisk").disabled = !czyZaznaczono;
    }
</script>
```

#### Przykład B — przełączanie aktywności całych sekcji formularza (`INF.03-04-26.06-SG`)
> **Polecenie (skrócone z arkusza *Biuro turystyczne*):**  
> *„W pierwszej sekcji znajdują się pola **Imię** i **Nazwisko** (aktywne na starcie). W drugiej sekcji znajdują się kontrolki: **Liczba osób** (`number`), **Miejsce wylotu** (`select`) oraz trzy pola opcji (`radio`) — wszystkie **nieaktywne** na starcie.  
> Po kliknięciu przycisku **Uczestnik** kolor tła przycisku zmienia się na `DodgerBlue`, przycisku **Rezerwacja** na `SkyBlue`, kontrolki pierwszej sekcji są **aktywowane**, a kontrolki drugiej sekcji są **nieaktywne**. Po kliknięciu przycisku **Rezerwacja** kolory i aktywność sekcji zamieniają się miejscami.”*

Co dokładnie przekładamy na kod:
*   **„w drugiej sekcji … wszystkie są nieaktywne na starcie”** → do każdego `<input>` i `<select>` w drugiej sekcji dopisujemy w HTML unikalne `id` oraz atrybut `disabled`.
*   **„kontrolki pierwszego/drugiego bloku sekcji są aktywowane / nieaktywne”** → każdą kontrolkę pobieramy przez `document.getElementById("...")` i ustawiamy jej `.disabled = false` lub `.disabled = true`.
*   **„Zmieniane są kolory tła przycisków”** → zmieniamy `style.backgroundColor` na `"DodgerBlue"` lub `"SkyBlue"`.

```html
<nav>
    <button type="button" id="btnUczestnik" style="background-color: DodgerBlue;" onclick="pokazUczestnika()">Uczestnik</button>
    <button type="button" id="btnRezerwacja" onclick="pokazRezerwacje()">Rezerwacja</button>
</nav>

<section id="sekcja1">
    <h3>Dane Klienta</h3>
    <input type="text" id="imie" placeholder="Imię">
    <input type="text" id="nazwisko" placeholder="Nazwisko">
</section>

<section id="sekcja2">
    <h3>Dane rezerwacji</h3>
    <input type="number" id="osoby" min="1" max="4" value="2" disabled>
    <select id="wylot" disabled>
        <option>Warszawa</option>
        <option>Kraków</option>
        <option>Wrocław</option>
    </select>
    <label><input type="radio" name="wyzywienie" id="sniadania" checked disabled> Śniadania</label>
    <label><input type="radio" name="wyzywienie" id="obiadokolacje" disabled> Śniadania i obiadokolacje</label>
    <label><input type="radio" name="wyzywienie" id="allInclusive" disabled> All inclusive</label>
</section>

<script>
    function pokazUczestnika() {
        document.getElementById("btnUczestnik").style.backgroundColor = "DodgerBlue";
        document.getElementById("btnRezerwacja").style.backgroundColor = "SkyBlue";

        document.getElementById("imie").disabled = false;
        document.getElementById("nazwisko").disabled = false;

        document.getElementById("osoby").disabled = true;
        document.getElementById("wylot").disabled = true;
        document.getElementById("sniadania").disabled = true;
        document.getElementById("obiadokolacje").disabled = true;
        document.getElementById("allInclusive").disabled = true;
    }

    function pokazRezerwacje() {
        document.getElementById("btnUczestnik").style.backgroundColor = "SkyBlue";
        document.getElementById("btnRezerwacja").style.backgroundColor = "DodgerBlue";

        document.getElementById("imie").disabled = true;
        document.getElementById("nazwisko").disabled = true;

        document.getElementById("osoby").disabled = false;
        document.getElementById("wylot").disabled = false;
        document.getElementById("sniadania").disabled = false;
        document.getElementById("obiadokolacje").disabled = false;
        document.getElementById("allInclusive").disabled = false;
    }
</script>
```

---

> ⚠️ **Pułapki CKE:**  
> 1. **Odwrotna logika `true` i `false`:** Właściwość nazywa się `disabled` (*wyłączony*), więc **`disabled = true` blokuje kontrolkę**, a **`disabled = false` ją aktywuje** — nie myl jej z nieistniejącą właściwością `.enabled`!  
> 2. **Cudzysłowy wokół wartości logicznej (`"false"` zamiast `false`):** Zapis `pole.disabled = "false";` **zablokuje** kontrolkę, bo każdy niepusty tekst w JS jest traktowany jako prawda (*truthy*). Zawsze pisz `true` i `false` **bez cudzysłowów**.  
> 3. **Pominięcie części kontrolek w sekcji (np. `<select>` lub każdego `radio`):** Gdy arkusz każe zablokować lub odblokować całą sekcję, pamiętaj o ustawieniu `.disabled` dla **każdej** kontrolki po jej `id` — w tym dla listy `<select>` i każdego z trzech przycisków `radio` z osobna.  
> 4. **Brak atrybutu `disabled` w HTML na starcie:** Jeśli pole ma być nieaktywne od razu po otwarciu strony, musisz dopisać atrybut `disabled` bezpośrednio w kodzie HTML — sam skrypt podpięty pod przycisk zadziała dopiero po kliknięciu.

### 📝 Arkusze do przećwiczenia
* **`inf_03_2026_06_04_SG.pdf`** – **Funkcje przycisków „Uczestnik” i „Rezerwacja”:** kontrolki w drugiej sekcji (`input`, `select`, 3 pola `radio`) są nieaktywne na starcie (`disabled`), a kliknięcie przycisków przełącza aktywność kontrolek między pierwszą a drugą sekcją (`disabled = true` / `false`).
