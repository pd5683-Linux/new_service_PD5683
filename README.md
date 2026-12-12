# New Service - Dokumentacja nowej usługi medycznej
1. 
1.1 Opis usługi medycznej
Nazwa usługi: Tele-stymulator serca

Opis usługi: Tesle-stymulator serca umożliwia zdalna kontrolę i analizę stymulatora wszczepionego w serce pacjen>
Grupa lekarzy sprawująca opiekę na daną grupą Pacjentów może kontrolować zaburzenia pracy serca, sprawdzać stan >
Dodatkowo funkcja AI (sztucznej inteligencji) może powiadomić służby ratunkowe w przypadku zaburzeń zagrażającyc>

Cele: poprawa opieki kardiologicznej dla Pacjentów z wszepionym stymulatorem serca.

Korzyści dla Pacjentów:
- Wyższa jakość opieki kardiologicznej.
- Wyższy poziom bezpieczeńśtwa w sytuacji zagrożenia życia.
- Szybsza reakcja na niepokojące zmiany stanu zdrowia serca.
- Możłiwość analizy pracy serca w dłuższym przedziale czasowym.


1.2 Lista dokumentów stworzonych w projekcie

- `README.md` – główna dokumentacja projektu
- `opis_uslugi.txt` – szczegółowy opis działania usługi tele-stymulator serca
- `plan_wdrozenia.txt` – etapy wdrożenia usługi medycznej.
- `ryzyka.txt` – opis ryzyka związanego z usługą
- `kampania_marketingowa.txt` – opis działań promocyjnych
- `ankieta_pacjentow.txt` – ankieta dla pacjentów.
- `images/logo.jpeg` – binarny plik logo serwisu.
- `.gitattributes` – konfiguracja atrybutów GIT jako jawne oznaczenie plików `*.jpeg` jako binarnych: `*.jpeg binary`).
- `.gitignore` – wykaz plików / katalogów wyłączonych ze śledzenia przez GIT.
- `moje_notatki.txt` – plik roboczy, lokalny (ignorowany przez GIT).


2. Instrukcje dotyczące pracy w repozytorium
Celem:
- sklonowania repozytorium z GitHuba na swój komputer, użyj polecenia `git clone` i wejdź do katalogu projektu: https://github.com/pd5683-Linux/new_service_PD5683.git](https://github.com/pd5683-Linux/new_service_PD5683.git)
cd new_service_PD5683

- pobrania repozytorium z GitHuba na swój komputer, wpisz polecenie git clone https://github.com/pd5683-Linux/new_service_PD5683.git i wejdź do katalogu projektu poleceniem cd new_service_PD5683, a aby pobrać najnowsze zmiany i tagi do już istniejącego repozytorium lokalnego, użyj poleceń git fetch --all --tags oraz git pull origin main.

- nawigowania po gałęziach, sprawdź dostępne gałęzie i układ commitów poleceniami git branch -a oraz git log --oneline --decorate --graph --all, przełączaj się między gałęziami poleceniami git checkout main oraz git checkout marketing, przejdź na tag poleceniem git checkout v1.0 i wróć na gałąź główną poleceniem git checkout main.

- przywrócenia  wcześniejszych wersji dokumentów, sprawdź najpierw historię zmian wybranego pliku poleceniem git log --oneline plan_wdrozenia.txt celem znalezienia identyfikatora commita, a następnie przywrócenia wersji pliku ze wskazanego commita poleceniem git checkout <HASH_COMMITA> -- plan_wdrozenia.txt i zapisz to jako nowy commit poleceniem git commit -m "Przywrócenie wcześniejszej wersji pliku plan_wdrozenia.txt". Celem cofnięcia niezatwierdzonych zmian w bieżącym pliku, użyj git checkout -- plan_wdrozenia.txt, a aby cofnąć zmiany z konkretnego commita nowym commitem odwracającym, wpisz git revert <HASH_COMMITA>.

3. Informacje o wykorzystanych opleceniach GIT i ich zasotsowanie w projekcie
## Wykorzystane polecenia GIT i ich zastosowanie w projekcie

- `git init` – zainicjowanie repozytorium GIT (lokalnego) 
- `git status` – sprawdzanie stanu katalogu roboczego
- `git add` – dodawanie nowych plików
- `git commit` – zapisywanie kolejnych etapów prac w historii repozytorium wraz z opisowymi komunikatami.
- `git branch` – tworzenie gałęzi
- `git checkout` – przełączanie się między gałęziami
- `git merge` – scalanie zmian tj. gałąź boczna z gałęzią główną
- `git tag` – tworzenie adnotowanego tagu `v1.0`
- `git remote` – podłączenie zdalnego repozytorium na GitHubie 
- `git push` – wypychanie gałęzi głównej, tagu `v1.0` oraz gałęzi `marketing` do zdalnego repozytorium (GitHub)..
- `git log` – przeglądanie historii zmian commitów, gałęzi i tagów
- `git check-attr` – weryfikacja stosowania reguły z pliku `.gitattributes`

4. Opis problemów
Bez większych problemów. Problem z tokenem - początkowo wygenerowałam zły token. Po wygenerowaniu tokena "classic" z oznaczeniem "repo" problem został rozwiązany.

5. Opis, w jakim trybie GIT scalił gałąź marketing z gałązią główną. Wyjaśnienie, czym ten tryb różni się od scalenie z zadania GIT_7 i dlaczego GIT go wybrał.

GIT scalił gałąź `marketing` z gałęzią główną w trybie fast-forward (przesunięcia wskaźnika gałęzi do przodu). Dzieje się tak w GIT, gdy gałąź docelowa nie posiada żadnych nowych commitów rozbieżnych względem punktu, z którego odgałęziono gałąź `marketing` (historia gałęzi docelowej to bezpośredni przodek ostatniego commita gałęzi `marketing`). W związku z tym, że nie było rozbieżnych zmian wymagających łączenia dwóch gałęzi, GIT przesunął wskaźnik gałęzi głównej bezpośrednio do przodu na docelowy commit z gałęzi `marketing`.
Różnica takiego rozwiązania względem tego, co było w GIT_7 polega na tym, że:
- w projekcie Scalanie gałęzi `marketing` w trybie fast-forward polegało na tym, że GIT przesunął wskaźnik gałęzi głównej bezpośrednio do przodu na commit gałęzi `marketing` (nie było stworzonego osobnego commita scalającego (merge commit), co wynikało z tego, że  gałęzie nie miały rozbieżnej historii wymagającej łączenia.
- Natomiast w zadaniu "GIT_7" scalenie odbyło się na zasadzie scalania z konfliktem (three-way merge z merge commitem): po utworzeniu gałęzi `test` (`git switch -c test`) wprowadzono równoległe, sprzeczne zmiany na końcu pliku `README.md` (gałąź `main`) i osobno na gałęzi `test`. Następnie zatwierdzono je commitami. W kontekście `git merge test` na gałęzi `main` pojawił się konflikt w `README.md` (znaczniki `<<<<<<<`, `=======`, `>>>>>>>`), którego treść zapisano do `GIT_7_conflict.txt`. Następnie ręcznie usunięto znaczniki konfliktu i dodano pliki do indeksu scalania i zakończono osobnym commitem scalającym.
