**To co udało się zrobić:**
1. Połączenie programu z bazą danych przebiegło pomyślnie.
2. Utworzenie pliku konfiguracyjnego JSON dla połączenia z bazą danych.
3. Ustawienie danych uwierzytelniających w bezpiecznym miejscu oraz zaciągnięcie pliku konfiguracyjnego do kodu.
4. Obsługa pola tekstowego do wyszukiwania przepisów. Program wyszukiwał tylko po nagłówkach. Po testach zmodyfikowano kod tak aby brał pod uwagę każde słowo.
5. Implementacja zapytania SQL do przeszukiwania tabeli i wyświetlania wyników w aplikacji.
6. Użycie Gtk.TreeView i Gtk.ListStore do wyświetlania wyników.
7. Dodanie zawijania tekstu w kolumnach Gtk.TreeViewColumn.
8. Dodanie przycisku powrotu do ekranu początkowego oraz metody on_back_button_clicked.
9. Zwiększenie wartości wrap_width i ustawienie minimalnej szerokości kolumny.
10. Ustawienie domyślnego rozmiaru okna na 800x600.
11. Dodanie kolumn dla Czasu przygotowania, Składników i Tagów.
12. Dodanie pogrubienia dla nagłówków oraz zawijania tekstu dla etykiet składników i sposobu przygotowania.
13. Wyskakiwaly błędy po zakończeniu działania programu. Dodano metody display_no_meal_selected_message do wyświetlania komunikatu ostrzegawczego, gdy użytkownik nie wybierze typu dania.
14. Dodanie etykiety self.results_label do wyświetlania liczby znalezionych przepisów.
15. Utworzono ikonę, która nie reagowała na kliknięcie. Podczas uruchamiania przez terminal wyskakiwały błędy związane z bazą i plikiem .json. Dodano shebang #!/usr/bin/env python3, aby umożliwić jego bezpośrednie uruchamianie jako skrypt. Ikona zaczęła działać.

**To czego nie udało się zrobić:**
1. Przyciski "Kuchnia Świata". Brak reakcji na przyciski "Kuchnia Świata". Problem nie został naprawiony.
2. Problemy z ładowaniem obrazów z lokalnego komputera oraz nieprawidłowe wyświetlanie.
3. Problemy z rozdzielczością obrazów, które się rozjeżdżają i nie wyświetlają poprawnie.
4. W końcu zdecydowano się na rezygnację z obrazów z powodu problemów z wyświetlaniem.
5. Po stworzeniu ikony i uruchomieniu programu przez ikonę nie działa wyszukiwanie przepisu.

**Podsumowanie testów:**
W projekcie udało się poprawnie skonfigurować połączenie z bazą danych, dodać funkcje wyszukiwania i obsługi interfejsu użytkownika, a także implementować mechanizmy obsługi błędów. Natomiast problemy z przyciskami "Kuchnia Świata" oraz wyświetlaniem obrazów nie zostały rozwiązane, co doprowadziło do rezygnacji z implementacji tych funkcji.