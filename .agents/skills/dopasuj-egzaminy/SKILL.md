---
name: dopasuj-egzaminy
description: Przeszukuje lokalny folder z arkuszami PDF egzaminu INF.03 i dopasowuje konkretne egzaminy do każdej sekcji w plikach README.md. Użyj, gdy użytkownik prosi o znalezienie zadań do przećwiczenia dla działów SQL, PHP lub JS.
---

# Dopasowywanie arkuszy INF.03 do sekcji kompendium

## Cel
Znaleźć po 1–2 najlepiej pasujące arkusze z folderu z egzaminami dla każdej sekcji wskazanego pliku `README.md`.

## Instrukcja krok po kroku
1. **Odczytaj sekcje:** Przeczytaj docelowy plik (np. `02-php/README.md`) i wypisz listę jego numerowanych sekcji oraz kluczowych zagadnień (np. `$_GET`, `$_SESSION`, `header`, `DISTINCT`, `GROUP BY`).
2. **Zbuduj lub użyj indeksu tekstowego (oszczędność tokenów):**
   - Sprawdź, czy istnieje plik `_cache/egzaminy_index.json` (dodaj `_cache/` do `.gitignore`).
   - Jeśli go nie ma lub doszły nowe PDF-y, uruchom jednorazowy skrypt Pythona (`pypdf` lub `pymupdf`), który przejdzie po wszystkich plikach `.pdf` w folderze z egzaminami i dla każdego zapisze: nazwę pliku, nazwę bazy, treść zapytań SQL oraz opisy skryptów (PHP/JS).
   - NIE wczytuj surowych PDF-ów pojedynczo do kontekstu, jeśli indeks jest dostępny.
3. **Zmapuj arkusze do sekcji:**
   - Dla każdej sekcji z `README.md` wybierz 1–2 arkusze, które najczytelniej ćwiczą dane zagadnienie.
   - Zawsze podaj dokładne uzasadnienie z arkusza (np. „Zapytanie 2 – usuwanie duplikatów” albo „Skrypt 1 i 2 – przekazywanie `id` metodą GET”).
   - Unikaj powtarzania tego samego arkusza w każdej sekcji, chyba że jest jedynym przykładem danej funkcji.
4. **Format wyjściowy:**
   - Najpierw przedstaw wynik jako tabelę Markdown do akceptacji: `Sekcja | Plik arkusza | Co dokładnie przećwiczysz`.
   - Dopiero po potwierdzeniu użytkownika dopisz wybrane arkusze do `README.md`.

## Ograniczenia
- Nie usuwaj ani nie modyfikuj oryginalnych plików PDF.
- Nie zmieniaj istniejącej treści sekcji w `README.md` poza dopisaniem bloku z zadaniami do przećwiczenia.