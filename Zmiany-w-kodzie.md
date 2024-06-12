Opis zmian w kodzie: 

Zmiany 06.05.2024 

Zmodyfikowano kod. Połączono bazę danych z programem. 

Skonfigurowano program PyCharm po nieudanym połączeniu. 

Zainstalowano MariaDB. Zaimportowano bazę danych MySQL. Połączono bazę z kodem. 

Pobrano dodatkowe zależności. Zainstalowano libgirepository1.0-dev libcairo2-dev PyGObject. 

Połączono program z bazą danych. 

Zmiany 11.05.2024 

Utworzono plik konfiguracyjny JSON dla połączenia z bazą. 

Przeniesiono dane uwierzytelniania, aby nie udostępniać ich publicznie. 

Zaimportowano plik konfiguracyjny do kodu. 

Zmiany 17.05.2024 

Dodano obsługę pola tekstowego do wyszukiwania przepisów. 

Dodano zapytanie SQL, aby po wprowadzeniu tekstu użytkownik mógł nacisnąć ENTER w celu wyszukania przepisu. 

Dodano zawijanie tekstu w kolumnach Gtk.TreeViewColumn. 

Dodano przycisk powrotu do ekranu początkowego. 

Utworzono metodę on_back_button_clicked do przycisku Powrót. 

Ustawiono minimalną szerokość kolumny na 500 pikseli. 

Ustawiono domyślny rozmiar okna na 800x600. 

Ustawiono minimalną szerokość okna przewijania na 600 pikseli. 

Umożliwiono zmianę rozmiaru kolumny. 

Zmiany 18.05.2024 

Dodano kolumny Czas przygotowania, Składniki i Tagi do programu.  

Usunięto pole Id_posilku z Gtk.ListStore. 

Dodano tabelę rodzaje_posilkow do tabeli w programie. 

Zmiany 19.05.2024 

Naprawiono błędy podczas wyszukiwania. 

Dodano przyciski z tagami na ekranie powitalnym. 

Poprawiono wyświetlany rozmiar okna. 

Usunięto pełny ekran. 

Ustawiono domyślny rozmiar okna na 1897x927 pikseli. 

Wyświetlono tagi jako przyciski. 

Użyto Gtk.FlowBox do rozmieszczenia przycisków. 

Zmodyfikowano zapytanie MySQL, aby przeszukiwać po każdym słowie. 

Zmiany 29.05.2024 

Zrezygnowano z obrazów z powodu problemów z wyświetlaniem. 

Pogrubiono nagłówki za pomocą set_markup. 

Ustawiono zawijanie tekstu dla etykiet składników i sposobu przygotowania. 

Dodano metodę format_steps do formatowania tekstu sposobu przygotowania. 

Zaktualizowano create_recipe_screen, aby wyświetlała liczbę znalezionych przepisów. 

Zmiany 30.05.2024 

Dodano ikonę na Pulpit i uruchomiono program. 

Dodano shebang #!/usr/bin/env python3 na początku skryptu project_przepisy.py. 

Zmieniono uprawnienia pliku project_przepisy.py na wykonywalne (chmod +x). 

Zaktualizowano funkcję load_tags, aby używała pełnej ścieżki do pliku config.json. 

Dodano obsługę błędów, aby zapobiec UnboundLocalError. 

Zaktualizowano plik .desktop, aby używał interpretera Pythona (python3) i dodano przekierowanie wyjścia do pliku logów. 