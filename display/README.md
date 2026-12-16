# Trener układów INF.03 — Flexbox & Float

Samodzielna, jednoplikowa aplikacja webowa ([layout_training.html](layout_training.html)) napisana w czystym HTML, CSS i JavaScript (bez zewnętrznych bibliotek i kroku budowania), służąca do wizualnego ćwiczenia budowania układów stron pod egzamin zawodowy **INF.03**.

Aplikacja pełni rolę **wizualnej piaskownicy** — uczeń samodzielnie porównuje ułożony przez siebie układ ze schematem egzaminacyjnym CKE. Celowo nie zawiera automatycznego sprawdzacza poprawności ani generatora gotowego kodu HTML/CSS, aby skupić się na zrozumieniu struktury kontenerów i mechaniki CSS.

---

## Jak uruchomić

Otwórz plik `layout_training.html` bezpośrednio w dowolnej nowoczesnej przeglądarce internetowej (dwukrotne kliknięcie pliku lub przeciągnięcie do okna przeglądarki). Aplikacja nie wymaga serwera ani instalacji żadnych zależności.

---

## Dostępne układy egzaminacyjne CKE

W górnym pasku można wybrać jedno z 5 klasycznych zadań egzaminacyjnych:

1. **Układ 1: Boczny po prawej na całą wysokość** (`<header>`, `<main>` z `<section>`, `<aside>`, `<footer>`)
2. **Układ 2: Wodospady (`INF.03-02-26.06`)** (`<header>`, `<main>` z `<aside>` i `<section>`, `<article>`, `<footer>`)
3. **Układ 3: Matura (`INF.03-04-26.01`)** (`<header>`, `<aside>`, dwie `<section>`, `<footer>`)
4. **Układ 4: Opony (`INF.03-11-25.06`)** (`<main>` z `<aside>` i dwiema `<section>`, `<footer>`)
5. **Układ 5: Lotnisko (`EE.09-05-21.01`)** (trzy `<section>` jako banery, `<main>`, dwie `<footer>`)

---

## Budowa interfejsu

1. **Górny pasek sterowania:**
   - wybór zadania egzaminacyjnego z listy **Układ**,
   - przełącznik trybu **Flexbox** / **Float** (zmiana trybu zeruje dotychczasowe style CSS do wartości domyślnych, aby właściwości obu metod nie mieszały się ze sobą),
   - przycisk **Resetuj układ**, który usuwa dodane `<div>`-y i przywraca stan początkowy bieżącego zadania.
2. **Wzór egzaminacyjny (Cel):**
   - schemat blokowy w stylu „Ilustracji 3” z arkusza CKE oraz legenda domyślnych szerokości bloków.
3. **Struktura HTML i edycja:**
   - drzewo pokazujące kolejność elementów i fabryczne zagnieżdżenia (np. `<section>` wewnątrz `<main>`),
   - zaznaczanie bloków i pakowanie ich w kontenery `<div>` (oraz przycisk **Rozpakuj** na utworzonych `<div>`-ach),
   - minimalne kontrolki CSS dla wybranego trybu:
     - **Flexbox:** `display` (`block` / `flex`), `flex-direction` (`row` / `column`, aktywne przy `display: flex`, domyślnie `row` jak w prawdziwym CSS) oraz `width` dla bloków i `<div>`-ów,
     - **Float:** `float` (`none` / `left` / `right`), `clear` (`none` / `both`) oraz `width` dla bloków i `<div>`-ów.
4. **Blok pracy (Podgląd na żywo):**
   - render aktualizowany natychmiast po każdej zmianie,
   - utworzone `<div>`-y rysowane są jako bezwymiarowe przerywane ramki z etykietą w prawym dolnym rogu, więc same nie rozpychają bloków i pozwalają uzyskać idealnie równe krawędzie jak na wzorze CKE,
   - najechanie kursorem na element w drzewie podświetla jego odpowiednik w podglądzie (i odwrotnie).

---

## Jak korzystać krok po kroku

1. Wybierz układ z listy na górnym pasku oraz tryb pracy (**Flexbox** lub **Float**).
2. Zastanów się, które sąsiadujące elementy wymagają wspólnego kontenera, aby ustawić je obok siebie lub w kolumnie:
   - zaznacz pola wyboru przy **sąsiadujących** blokach na **tym samym poziomie drzewa**,
   - kliknij **Zapakuj (N) w `<div>`** (zaznaczenie elementów niesąsiadujących lub z różnych poziomów zostanie zablokowane komunikatem),
   - w razie pomyłki kliknij **Rozpakuj** przy wybranym `<div>`, aby usunąć sam kontener i przywrócić jego dzieci.
3. Ustaw odpowiednie właściwości CSS dla kontenerów (`<body>`, `<main>`, utworzonych `<div>`-ów) i bloków w drzewie.
4. Porównaj wynik w panelu **Blok pracy** ze schematem **Wzór egzaminacyjny (Cel)**.

---

## Na co zwrócić uwagę (ważne mechanizmy CSS pod INF.03)

* **Szerokość procentowa odnosi się zawsze do najbliższego rodzica:**
  Jeśli zapakujesz np. `<header>` (`75%`) i `<main>` (`75%`) do nowego `<div>` o szerokości `75%`, to bloki wewnątrz zajmą **75% z 75%** (czyli `56,25%` strony) i po prawej zostanie pusta luka. Aby wypełniły cały swój kontener `<div>`, ustaw im `width: 100%`.
* **Ostrzeżenia o automatycznym ściskaniu (`flex-shrink`):**
  Gdy w kontenerze z `display: flex` i `flex-direction: row` suma szerokości dzieci przekracza `100%`, Flexbox automatycznie je ściska. Aplikacja sygnalizuje to na dwa sposoby:
  - w drzewie HTML przy kontenerze pojawia się odznaka `⚠ suma: ...% (flex-shrink)`,
  - w podglądzie na żywo etykieta ściśniętego bloku lub `<div>`-a zmienia kolor i pokazuje wartość ustawioną oraz rzeczywistą względem rodzica (np. `⚠ <aside> 25% (realnie 20%)`).
  Po dobraniu sumy szerokości do `100%` (lub użyciu `width: auto` na `<div>`, które wyświetla wyliczony udział np. `auto · 75%`) ostrzeżenia znikają.
* **Tryb Float i `clear: both`:**
  Elementowi znajdującemu się pod pływającymi blokami (np. `<footer>`) trzeba ustawić `clear: both`, aby nie podchodził pod kolumny powyżej.
