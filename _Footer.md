**Zmiany 29.05.2024:**
* Zrezygnowano z obrazów. Problem z wyświetlaniem.
* Dodano pogrubienie dla nagłówków (nazwa przepisu, czas przygotowania, składniki, sposób przygotowania) za pomocą set_markup.
* Ustawiono zawijanie tekstu dla etykiet składników i sposobu przygotowania (set_line_wrap na True).
* Zaktualizowano metody create_welcome_screen i create_recipe_screen, aby odpowiednio wyczyścić i ustawić nowy układ.
* Dodano metodę format_steps, która przekształca tekst sposobu przygotowania, aby każde zdanie zaczynało się od nowej linii i myślnika.
* Zaktualizowano metodę create_recipe_screen, aby używała format_steps do formatowania sposobu przygotowania przed wyświetleniem.