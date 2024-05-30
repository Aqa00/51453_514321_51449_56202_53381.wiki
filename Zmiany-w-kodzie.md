**Zmiany 06.05.2024**
* modyfikacja kodu, połączenie bazy z programem.
* nie udane połączenie, konfiguracja programu pycharm,
* Instalacja MariaDB, import bazy danych mySQL. Połączenie bazy z kodem.
* pobrano dodatkowe zależności,
Instalacja:
libgirepository1.0-dev
libcairo2-dev
PyGObject
* pomyślne połączenie programu z bazą.

**Zmiany 11.05.2024**
*utworzenie pliku konfiguracyjnego json dla połączenia z bazą
*Dane uwierzytelniania w innym miejscu aby nie udostępniać danych uwierzytelniania publicznie.
*Zaciągnięcie pliku konfiguracyjnego do kodu.
Zmiany 17.05.2024
W powyższym kodzie dodaliśmy obsługę pola tekstowego do wyszukiwania przepisów. Po naciśnięciu klawisza Enter w polu wyszukiwania, aplikacja wykonuje zapytanie SQL, które przeszukuje tabelę odpowiadającą wybranemu rodzajowi posiłku i wyświetla wyniki w aplikacji.

Używamy Gtk.TreeView i Gtk.ListStore do wyświetlania wyników w bardziej przejrzysty sposób.
Dodaliśmy zawijanie tekstu w kolumnach Gtk.TreeViewColumn.
Dodaliśmy przycisk powrotu do ekranu początkowego, który przywraca początkowy widok po jego naciśnięciu.

Dodałem przycisk Powrót w create_recipe_screen oraz metodę on_back_button_clicked, która przywraca ekran powitalny.

Zwiększenie wartości wrap_width do 500 w rendererze Gtk.CellRendererText, aby zapewnić szersze wyświetlanie tekstu.
Ustawienie minimalnej szerokości kolumny za pomocą column.set_min_width(500).

5.Zmiany, które zostały wprowadzone:
Ustawienie domyślnego rozmiaru okna na 800x600 za pomocą self.set_default_size(800, 600).
Ustawienie minimalnej szerokości kolumny na 500 pikseli w Gtk.TreeViewColumn poprzez column.set_min_width(500).
Ustawienie minimalnej szerokości okna przewijania na 600 pikseli za pomocą
self.scrolled_window.set_min_content_width(600).
Umożliwienie zmiany rozmiaru kolumny za pomocą column.set_resizable(True).

**Zmiany 18.05.2024**
Dodatkowe kolumny: Dodamy kolumny Czas przygotowania, Składniki i Tagi.
Dodatkowe informacje obok przepisów.
W tej zmodyfikowanej wersji create_recipe_screen() pole Id_posilku nie jest dodawane do Gtk.ListStore, a podczas dodawania przepisów do Gtk.ListStore, pomija się pierwszy element każdej tupli, którym jest Id_posilku.
Próby i niepowodzenia:
próbowałem dodać dodatkowe pole do wybrania rodzaju posiłków
CREATE TABLE rodzaje_posilkow (
ID int(3) NOT NULL,
Rodzaj_posilku text NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci;

--
-- Dumping data for table rodzaje_posilkow
INSERT INTO rodzaje_posilkow (ID, Rodzaj_posilku) VALUES
(1, 'Śniadanie standard'),
(2, 'Śniadanie wegetariańskie'),
(3, 'Śniadanie wegańskie'),
(4, 'Obiad standard'),
(5, 'Obiad wegetariański'),
(6, 'Obiad wegański'),
(7, 'Kolacja standard'),
(8, 'Kolacja wegetariańska'),
(9, 'Kolacja wegańska');

**Zmiany 19.05.2024**
Podczas wyszukiwania błędy.
Pole obraz na razie zostawiam, bo będę próbował jeszcze dodać obrazy.
Tagi jako przyciski z najpopularniejszymi słowami lub zaciągnąć tagi na stronę główną jako podpowiedzi.
Poprawa wyświetlanego rozmiaru okna.
Usunięto pełny ekran:
Początkowo aplikacja miała uruchamiać się w trybie pełnoekranowym, ale usunęliśmy tę funkcjonalność. Chcieliśmy aby wyświetlała się w pełnym ekranie ale z przyskami funkcyjnymi. Tymczasem zrobiliśmy całkowicie pełny ekran.
Ostatecznie w konstruktorze init metody MealTypeWindow ustawiłem domyślny rozmiar okna na 1897 x 927 pikseli za pomocą `self. Aplikacja teraz uruchamia się w pełnym ekranie ale z zachowaniem przycisków funkcyjnych. Gdy aplikację odłączymy od pełnego okna to przechodzi ona w rodzielczość 1897 x 927 pikseli. Taki efekt nam odpowiada.
Wyświetlanie tagów jako przyciski:
Zamiast wyświetlania tagów w tabeli z przepisami, teraz są one wyświetlane na ekranie powitalnym jako przyciski. Kliknięcie przycisku z tagiem automatycznie wypełnia pole wyszukiwania odpowiednim tagiem i uruchamia wyszukiwanie przepisów.
Rozmieszczenie tagów w układzie pionowym i poziomym:
Do rozmieszczenia przycisków z tagami użyliśmy Gtk.FlowBox, który pozwala na elastyczne rozmieszczenie przycisków zarówno w pionie, jak i w poziomie. Dzięki temu przyciski są bardziej czytelne i łatwe do użycia.
Modyfikacja zapytania MySQL aby wyszukiwarka szukała po każdym słowie zawartym w przepisach. Zapytanie utworzyłem tak aby search_text przeszukał czy słowo znajduje się w dowolnym z wymienionych pól: Nazwa, Czas_przygotowania, Skladniki, Sposob_przygotowania oraz Tagi.

**Zmiany 29.05.2024:**
* Zrezygnowano z obrazów. Problem z wyświetlaniem.
* Dodano pogrubienie dla nagłówków (nazwa przepisu, czas przygotowania, składniki, sposób przygotowania) za pomocą set_markup.
* Ustawiono zawijanie tekstu dla etykiet składników i sposobu przygotowania (set_line_wrap na True).
* Zaktualizowano metody create_welcome_screen i create_recipe_screen, aby odpowiednio wyczyścić i ustawić nowy układ.
* Dodano metodę format_steps, która przekształca tekst sposobu przygotowania, aby każde zdanie zaczynało się od nowej linii i myślnika.
* Zaktualizowano metodę create_recipe_screen, aby używała format_steps do formatowania sposobu przygotowania przed wyświetleniem.
* Dodano metodę display_no_meal_selected_message, która wyświetla komunikat ostrzegawczy, gdy użytkownik nie wybierze typu dania.
* W metodzie search_recipes dodano sprawdzenie, czy selected_meal jest None. Jeśli tak, to wywoływana jest metoda display_no_meal_selected_message i przerywane jest wyszukiwanie.
* Aktualizacja tworzenia obiektów Gtk.MessageDialog za pomocą nazwanych argumentów, aby uniknąć ostrzeżeń o przestarzałych metodach. Program wyświetlał błędy po zamknięciu.
* Dodałem etykietę self.results_label w metodzie create_welcome_screen.
* Zaktualizowałem create_recipe_screen, aby wyświetlała liczbę znalezionych przepisów.
* Zaktualizowałem metodę display_no_results_message, aby aktualizowała self.results_label na "Znaleziono 0 przepisów".

**Zmiany 30.05.2024**
*Dodanie ikony na Pulpit i uruchomienie programu.
*Na początku skryptu project_przepisy.py dodaliśmy shebang #!/usr/bin/env python3, aby umożliwić jego bezpośrednie uruchamianie jako skrypt.
*Zmieniliśmy uprawnienia pliku project_przepisy.py, aby był wykonywalny (chmod +x).
*Zaktualizowaliśmy funkcję load_tags, aby używała pełnej ścieżki do pliku config.json.
*Dodaliśmy obsługę błędów, aby uniknąć odwołań do zmiennej mydb przed jej przypisaniem, co zapobiega wystąpieniu UnboundLocalError.
*Zaktualizowaliśmy plik .desktop, aby używał interpretera Pythona (python3) do uruchamiania skryptu i dodaliśmy przekierowanie wyjścia do pliku logów.
