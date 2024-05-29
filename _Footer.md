Zmiany 06.05.2024
* modyfikacja kodu, połączenie bazy z programem.
* nie udane połączenie, konfiguracja programu pycharm,
* Instalacja MariaDB, import bazy danych mySQL. Połączenie bazy z kodem.
* pobrano dodatkowe zależności,
Instalacja:
libgirepository1.0-dev
libcairo2-dev
PyGObject
* pomyślne połączenie programu z bazą.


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
