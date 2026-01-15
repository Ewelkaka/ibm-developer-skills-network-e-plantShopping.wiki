Jeśli nie masz otwartego terminala, wybierz zakładkę „Terminal” w prawym górnym rogu okna, a następnie wybierz „Nowy terminal”. Zrzut ekranu poniżej pokazuje, gdzie znaleźć te opcje na ekranie.

SN screenshot

Teraz sklonuj forkowane repozytorium, używając podanego polecenia, zastępując <forked-repo-link> swoim własnym linkiem do repozytorium.

1
git clone <forked-repo-link>

Copied!

Wrap Toggled!
Uwaga: Powinieneś zachować oryginalną nazwę repozytorium e-plantShopping

Upewnij się, że nazwa twojej aplikacji odpowiada twojemu projektowi.
Po sklonowaniu repozytorium zobaczysz strukturę folderów jak na podanym zrzucie ekranu.

FP ss.png

Napisz polecenie, aby wejść do folderu aplikacji w terminalu. Polecenie ustawi ścieżkę terminala do uruchomienia aplikacji React w folderze <forked-folder-name>.

1
cd e-plantShopping

Copied!

Wrap Toggled!

Executed!
Aby upewnić się, że sklonowany kod działa poprawnie, musisz wykonać następujące kroki:

Napisz poniższe polecenie w terminalu i naciśnij Enter, aby zainstalować wszystkie niezbędne pakiety do uruchomienia aplikacji.

1
npm install

Copied!

Wrap Toggled!

Executed!
Następnie wykonaj poniższe polecenie, aby uruchomić aplikację, co zapewni ci numer portu 4173.

1
npm run preview

Copied!

Wrap Toggled!

Executed!
Aby zobaczyć swoją aplikację React, kliknij ikonę Skills Network w lewym panelu (odnieś się do punktu 1). Ta akcja otworzy Skills Network Toolbox. Następnie kliknij Uruchom aplikację (odnieś się do punktu 2). Wprowadź numer portu 4173 w Porcie aplikacji (odnieś się do punktu 3) i kliknij arrow pointing outside of a box.

Uruchom swoją aplikację

Wynik będzie zgodny z podanym zrzutem ekranu z tłem.



Teraz kliknij przycisk Rozpocznij i zobaczysz podany układ zgodny ze zrzutem ekranu, który zawiera pasek nawigacyjny z zielonym tłem.


Pasek nawigacyjny zawiera trzy linki:

Paradise Nursey - to przeniesie cię z powrotem do strony startowej aplikacji.
Rośliny - to przeniesie cię na stronę, na której będą widoczne informacje związane z stroną.
Ikona koszyka - to przeniesie cię do sekcji przedmiotów w koszyku.
Po kliknięciu na ikona koszyka wynik będzie widoczny zgodnie z podanym zrzutem ekranu.



Wykonaj wymagane zadania opisane na stronach, które następują. Będziesz oceniany na podstawie tych zadań.