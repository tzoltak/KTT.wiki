# Korzystanie z pakietu 'KTT'

## Wczytywanie danych

Wczytać danych do programu R najprościej jest przy użyciu funkcji import(). Funkcja postara się sama zgadnąć format pliku na podstawie rozszerzenia (i ew. jego struktury) i wczytać je w odpowiedni sposób. Wspierane formaty plików obejmują w szczególności pliki tekstowe (CSV, z różnymi wariantami użytego separatora pól), arkusze kalkulacyjne MS Excel, pliki programu SPSS i pliki programu Stata.

    mojeDane = import('nazwa pliku.rozszerzenie')

W przypadku plików tekstowych, które zostały zapisane w kodowaniu UTF-8, konieczne będzie wywołanie funkcji import() z dodatkowym parametrem:

    mojeDane = import('nazwa pliku.csv', encoding = 'UTF-8')

W efekcie wykonania powyższego kodu dane wczytane z pliku zostały przypisane do obiektu o nazwie _mojeDane_. Możemy przyjrzeć się ich strukturze wykonując polecenia:

    summary(mojeDane)
    str(mojeDane)

# Funkcje pakietu

Więcej o sposobie użycia każdej z wymienionych poniżej funkcji można dowiedzieć się poprzez zapoznanie się z jej dokumentacją. Aby to zrobić wywołaj w konsoli polecenie:

    ?nazwa_funkcji_którą_chcę_bliżej_poznać

## Funkcja służąca generowaniu raportu z analizy

* **raport()** - generowanie raportu (w formacie .html, .docx lub .odt) z analizy podstawowych własności psychometrycznych testu

## Funkcje służące przekształcaniu danych

* **przypisz_punktacje()** - pozwala zapunktować zadania zamknięte na podstawie klucza (i ew. sprawdzić poprawność danych z opisem struktury testu dla wszystkich zadań)
* **normy_staninowe()** - przelicza sumę punktów testu na wyniki na skali staninowej

## Funkcje do analizy testu jako całości

* **parametry_zadan()** - oszacowania parametrów zadań (łatwość/trudność, moc różnicująca, rzetelność bez zadania) i rzetelności całego testu
* **wykres_rs()** - rozkład sumy punktów wraz z informacjami o normach staninowych
* **wykres_twg()** - wykres parametrów zadań testu: trudność x moc różnicująca

## Funkcje do analizy własności poszczególnych zadań

* **wykres_rd()** - rozkład częstości wyboru dystraktorów
* **wykres_rwz()** - rozkład częstości wyników zadania (dla zadań o wielu poziomach wykonania)
* **wykres_twg()** - trudność zadania w podziale na grupy uczniów

## Funkcje specjalizowane

Funkcje te wykorzystywane są do obliczenia statystyk, zwracanych przez wymienione wyżej funkcje - w szczególności przez parametry_zadan().

* **alfa_c()** - szacowanie współczynnika rzetelności alfa Cronbacha
* **alfa_fr()** - szacowanie współczynnika rzetelności alfa Feldt-Raju
* **moc_roznicujaca()** - szacowanie mocy różnicującej (korelacja Pearsona, korelacja Pearsona bez zadania, korelacja dwuseryjna)
* **latwosc()** - szacowanie łatwości zadań
* **trudnosc()** - szacowanie trudności zadań
