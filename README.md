# 📚 Kompendium INF.03

Praktyczne kompendium przygotowujące do części praktycznej egzaminu zawodowego **INF.03** (*Tworzenie i administrowanie stronami i aplikacjami internetowymi oraz bazami danych*).

Repozytorium zbiera w jednym miejscu najważniejsze zagadnienia z baz danych (**SQL**), skryptów po stronie serwera (**PHP**) oraz skryptów po stronie klienta (**JavaScript**) — rozbite na pojedyncze tematy ze wzorami składni, analizą autentycznych poleceń CKE, najczęstszymi pułapkami egzaminacyjnymi oraz dobranymi arkuszami do przećwiczenia.

---

## 📂 Działy kompendium

| Dział | Link do kompendium | Zakres materiału |
| :--- | :--- | :--- |
| **🗄️ SQL** | [Przejdź do działu SQL](./sql/README.md) | Obsługa XAMPP i phpMyAdmin, `SELECT`, `WHERE`, `AND`/`OR`/`NOT`, `LIKE`/`LEFT`/`RIGHT`, `ORDER BY`/`LIMIT`/`DISTINCT`/`RAND()`, obliczenia i aliasy `AS`, agregacje i `GROUP BY`, relacje `INNER JOIN` i `LEFT JOIN` z diagramami, `INSERT`/`UPDATE`/`DELETE`/`ALTER`/`CREATE`, widoki `CREATE VIEW`, użytkownicy i uprawnienia (`CREATE USER`, `GRANT`).<br>Dodatkowo: gotowe pliki bazowe `.sql` z arkuszy znajdziesz w folderze [sql/sql_pliki/](./sql/sql_pliki/). |
| **🐘 PHP** | [Przejdź do działu PHP](./php/README.md) | Uruchamianie projektów w XAMPP (`htdocs`), znaczniki, zmienne i `echo`, łączenie z bazą (`mysqli_connect`, `mysqli_close`), wykonywanie `SELECT` i wyświetlanie wyników w pętli `while`, obsługa formularzy (`$_POST`, `isset`, `empty`), przekazywanie parametrów w linku (`$_GET`), przekierowania i odświeżanie (`header`), sesje (`$_SESSION`), ciasteczka (`$_COOKIE`) oraz zapis i usuwanie danych (`INSERT`, `DELETE`). |
| **⚡ JavaScript** | [Przejdź do działu JS](./js/README.md) | Podpinanie skryptów i debugowanie w konsoli `F12`, podstawy JS i konwersje liczbowe, DOM i odczyt formularzy (`.value`, `.checked`), zmiana treści i stylów (`innerHTML`, `textContent`, `style`, `classList`), ukrywanie elementów (`display` vs `visibility`), walidacja `if / else`, obsługa obrazków i filtrów CSS, `<input type="file">`, dynamiczne tworzenie elementów (`createElement`, `appendChild`), tablice i `dane.json` oraz aktywacja kontrolek (`disabled`). |

---

## 🧭 Jak korzystać z kompendium?

1. **Sugerowana kolejność nauki:** zacznij od [działu SQL](./sql/README.md) (baza danych jest fundamentem większości arkuszy), a następnie przejdź do [PHP](./php/README.md) oraz [JavaScript](./js/README.md).
2. **Budowa każdej sekcji:**
   * **Wzór składni** – gotowy schemat kodu do szybkiego przypomnienia.
   * **Jak czytać polecenie CKE?** – przełożenie typowego sformułowania z arkusza krok po kroku na działający kod.
   * **Pułapki CKE** – najczęstsze błędy, przez które traci się punkty na egzaminie.
   * **Arkusze do przećwiczenia** – wyselekcjonowane kody arkuszy (a w dziale SQL także bezpośrednie linki do plików `.sql`), na których od razu przećwiczysz dane zagadnienie.
