# Changelog

## 1.3.114

- Dodano w bibliotece filtr typu (Shorty, LIVE, Wideo) działający razem z wyszukiwaniem, statusem i zaznaczaniem wyników.

## 1.3.113

- Przebudowano panel pobierania i górną nawigację w jasnym i ciemnym motywie, także na telefonach.
- Dodano przejścia z liczników do filtrów biblioteki, wykres zajętości dysku i zwijany podgląd ustawień.

## 1.3.112

- Dodano w zadaniach listę plików tymczasowych z rozmiarami i ręczne usuwanie wybranych pozostałości po pobieraniu przy nieaktywnej kolejce.

## 1.3.111

- Podniesiono numer wersji wydania do 1.3.111; bez zmian funkcjonalnych.

## 1.3.110

- Dodano etykietę linku do kolejki do katalogu tłumaczeń interfejsu.

## 1.3.109

- Ulepszono kończenie nagrań LIVE: finalizacja FFmpeg, watchdog i odzyskiwanie po restarcie.
- Dodano walidację gotowych plików oraz status ostrzeżenia dla pominiętych fragmentów i problemów przejściowych.

## 1.3.108

- Adresy w głównym polu URL są rozdzielane spacjami lub nowymi liniami; przecinki i średniki pozostają częścią linku.

## 1.3.107

- Podniesiono wersję dodatku do 1.3.107 po scaleniu PR #8 z przebudową interfejsu i poprawkami operacji zbiorczych; zsynchronizowano manifest oraz wersję obrazu. Bez dodatkowych zmian funkcjonalnych względem 1.3.106.

## 1.3.106

- Przebudowano interfejs: boczna nawigacja na komputerze, rozwijane menu na telefonie, osobny formularz pobierania i panel magazynu, spójne motywy jasny/ciemny oraz obsługa klawiatury.
- Wydzielono obsługę formularza; naprawiono blokadę przycisków po błędzie w ukrytej karcie i powrocie z historii przeglądarki, dodano limit czasu bez automatycznego ponawiania oraz ochronę przed podwójnym wysłaniem.
- Zachowano odznaczone adresy przy edycji listy URL; dodano komunikaty przy formularzu i walidację odpowiedzi JSON, nie zmieniając tokenów CSRF ani adresów Ingress.
- Masowe usuwanie obejmuje wszystkie pliki zadania, usuwa powtórzenia i kontynuuje pracę po błędach dostępu; ponawianie zachowuje opcje pobrania, magazyn i identyfikator źródła.
- Naprawiono sprzątanie tymczasowych ZIP-ów po błędzie i zamknięciu odpowiedzi WSGI; zabezpieczono nazwy elementów archiwum i rozróżniono kolizje nazw.
- Poprawiono oznaczenie magazynu /media, zakres wskaźnika zajętości dysku, wybór motywu oraz układ aplikacji w trybie kinowym.
- Dodano testy regresyjne operacji zbiorczych i modułu JavaScript oraz opis zakresu weryfikacji.

## 1.3.105

- Zaktualizowano statyczny FFmpeg z `8.1.1` do `8.1.2` przez scalenie aktualizacji Dependabot.
- Dostosowano aktualizację GitHub Actions z konfliktującego PR-a Dependabot do bieżącego `main`: `docker/setup-qemu-action` i `docker/setup-buildx-action` podniesiono z `v3` do `v4`, a `docker/build-push-action` z `v6` do `v7`.
- Zachowano nowsze wersje `actions/checkout@v7` i `actions/setup-python@v7` obecne już w repozytorium, bez cofania ich do wersji z nieaktualnego PR-a.

## 1.3.104

- Dodano uniwersalny fallback dla publicznych odtwarzaczy XFileSharing/JWPlayer, obejmujący formularz `/dl` z `op=embed` i `file_code`, dzięki czemu obsługiwane są m.in. linki LuluVDO bez twardego przypisywania domeny.
- Dodano bezpieczne, statyczne rozpakowywanie Dean Edwards P.A.C.K.E.R. oraz wykrywanie podpisanych źródeł HLS i bezpośrednich plików wideo bez wykonywania kodu JavaScript.
- Zachowano walidację publicznych adresów i przekierowań oraz blokadę DRM; dodano testy regresyjne dla spakowanych playerów, formularza embed i wykrywania źródeł.

## 1.3.102

- Przeniesiono walidację przejść stanów z monkey-patchingu do `ProcessJobManager` i dodano trwałą pauzę kolejki przechowywaną w `/data/jobs/runtime.json`.
- Dodano wersjonowane endpointy `/api/v1`, strumień Server-Sent Events dla zadań i kolejki oraz zgodność wsteczną z dotychczasowymi ścieżkami `/api`.
- Dodano konfigurowalną rezerwę wolnego miejsca `min_free_space_gb`, sprawdzaną przed uruchomieniem nowego zwykłego pobrania.
- Wzmocniono dostęp bez Ingress o 12-godzinną sesję, wylogowanie i ograniczenie błędnych prób logowania; ujednolicono dokumentację z wymaganiem tokenu.
- Rozszerzono CI o `yamllint`, `pip-audit`, dodatkowe kontrole runtime hardeningu oraz dynamiczne pobieranie wersji obrazu zamiast twardego `BUILD_VERSION`.
- Dodano testy regresyjne trwałości pauzy kolejki, polityki wolnego miejsca oraz zewnętrznej sesji.

## 1.3.101

- Zabezpieczono dostęp bez Ingress osobnym tokenem, trybem fail-closed i blokadą współdzielenia portu 8099 z listenerem zewnętrznym.
- Dodano walidację przejść stanów zadań, pauzę i wznowienie startu nowych pobrań, diagnostykę runtime oraz opcjonalne automatyczne wznawianie przerwanych zwykłych zadań po restarcie.
- Odtworzono CI i walidację release z testami jakości, pełnym zestawem testów oraz buildami `amd64` i `aarch64`; dodano osobny moduł testów hardeningu.
- Przypięto bazową wersję `yt-dlp` do wheelhouse dla odtwarzalnych buildów oraz usunięto śledzony plik `.test-output.txt` z artefaktami testów.

## 1.3.100

- Naprawiono zatrzymywanie zwykłych pobrań przez uruchamianie `yt-dlp` i jego procesów `ffmpeg` w osobnej grupie procesów, którą można przerwać natychmiast po użyciu akcji Stop.
- Zatrzymane ręcznie pobrania kończą się statusem `stopped`, zachowując częściowe pliki do późniejszego wznowienia.

## 1.3.99

- Usunięto pionowy pasek po prawej stronie trybu kinowego przez rozciągnięcie sekcji odtwarzacza na pełną szerokość viewportu.

## 1.3.98

- Podniesiono wersję dodatku po wdrożeniu blokowania duplikatów istniejących plików.

## 1.3.97

- Domyślnie blokowane są duplikaty istniejących plików i aktywnych zadań, natomiast wpisy po usunięciu pliku pozwalają pobrać materiał ponownie.

## 1.3.96

- Szybkie pobieranie pozostaje teraz na stronie startowej, po poprawnym dodaniu pokazuje powiadomienie i czyści pole URL.
- Dodano przycisk do ręcznego czyszczenia pola URL wraz ze stanem walidacji i listą wykrytych linków.

## 1.3.95

- Usunięto czarny pasek wychodzący poza prawą krawędź odtwarzacza przez ograniczenie szerokości podglądu i kontrolek.

## 1.3.94

- Dodano w widoku Podgląd przyciski oraz skróty klawiaturowe do przechodzenia do poprzedniej i następnej klatki filmu.

## 1.3.93

- Poprawiono powrót z trybu kinowego, aby strona nie zachowywała poziomego przesunięcia ani czarnego pasa po prawej stronie.

## 1.3.92

- Usunięto ograniczenie rozmiaru odtwarzacza w pełnym ekranie, eliminując czarny pas po prawej stronie i rozciągając pasek sterowania na całą szerokość.

## 1.3.91

- Poprawiono opcję „Wypełnij ekran” w ustawieniu dopasowania odtwarzacza, aby obraz rzeczywiście zajmował cały obszar odtwarzania.

## 1.3.90

- Wyłączono zapamiętywanie prędkości odtwarzania i dodano natychmiastowe przełączanie tempa przyciskami presetów od 0,25× do 3×.

## 1.3.89

- Dodano repozytoryjną instrukcję automatycznego tworzenia osobnego, odpowiednio opisanego commita po każdej zweryfikowanej zmianie.

## 1.3.88

- Dodano sekcję „Miniatury” w szczegółach ukończonego zadania, obejmującą miniaturę z filmu i miniaturę źródłową.

## 1.3.87

- Dodano przycisk „Otwórz” w szczegółach ukończonego zadania, gdy pobrany plik nadal istnieje.

## 1.3.86

- Dodano automatyczne przewijanie pełnego logu do najnowszych wpisów oraz przyciski ułatwiające przewijanie w górę i w dół.
- Rozszerzono walidację adresów URL tak, aby nie ograniczała serwisów obsługiwanych przez yt-dlp do zdefiniowanej listy domen.
- Dodano menu kontekstowe wierszy Biblioteki, otwierane prawym przyciskiem myszy i udostępniające te same akcje co menu „…”.

## 1.3.85

- Poprawiono menu akcji w listach pobrań, aby otwarcie kolejnego automatycznie zamykało poprzednie.

## 1.3.84

- Podbito wersję dodatku.

## 1.3.83

- Przebudowano pasek narzędzi Biblioteki: kontekstowe akcje zaznaczenia, pojedynczy licznik i responsywne menu dodatkowych działań.
- Dodano zbiorcze pobieranie zaznaczonych plików osobno lub jako ZIP oraz bezpośrednią akcję pobierania przy każdym elemencie Biblioteki.

## 1.3.82

- Dodano bezpośrednią akcję Otwórz plik do powiadomienia o zakończonym pobieraniu i usunięto z niego pozostałe akcje.

## 1.3.81

- Zastąpiono rozwijany podgląd logu przyciskiem Pełen log, otwierającym cały log zadania w nowej karcie.
- Rozbudowano ekran analizy o szczegółową listę sprawdzanych metadanych, formatów, typu materiału, obsługi źródła i możliwych duplikatów.
- Uproszczono powiadomienie o zakończonym pobieraniu do jednej akcji **Otwórz plik**.

## 1.3.80

- Przebudowano panel wokół centralnej Biblioteki z responsywnym wspólnym widokiem pobrań, plików i operacji.
- Dodano przyrostowe odświeżanie zadań, adaptacyjny polling, kompletne tłumaczenia PL/EN oraz dostępne ikony i sterowanie klawiaturą.

## 1.3.79

- Zoptymalizowano trwały stan SQLite przez rekordowe upserty, throttling postępu, retencję logów, migracje z kopią zapasową oraz kontrolę integralności.
- Dodano bezpieczne tryby aktualizacji yt-dlp, rozszerzone endpointy healthcheck i diagnostykę aktualizacji.
- Rozbudowano integrację Home Assistant o selektywne zdarzenia i endpoint stanu dla sensorów.
- Ulepszono wykrywanie duplikatów o trwałe identyfikatory, kanoniczne URL-e, metadane i sumy SHA-256.
- Dodano workflow CI i release z budową wieloarchitekturową, skanem Trivy, SBOM, podpisem Cosign oraz kontrolą Conventional Commits.
- Naprawiono metadane repozytorium i wskazanie bazy SQLite jako głównego źródła stanu.

## 1.3.78

- Szybkie `Pobierz` dla aktywnego live uruchamia teraz zapis od poczatku transmisji.
- Rozszerzono status zapisu live o czas nagrywania, zapisany rozmiar i okresowe wpisy w logu.

- Naprawiono kodowanie polskich komunikatów w interfejsie i logach.

## 1.3.77

- Dodano graceful shutdown, wykrywanie osieroconych procesow yt-dlp po restarcie, rozszerzony stan SQLite, nazwane storage, automatyczne tagi, miniatury zrodlowe, bezpieczniejsze integracje Home Assistant i dokumentacje operacyjna.

## 1.3.76

- Dodano w widoku Podgląd przycisk otwierający bieżący podgląd w nowym oknie.
- Ujednolicono szybkie akcje przy wpisach historii jako kompaktowy pasek ikon.
- Dodano masowe akcje i filtry historii po tagach, statusie, typie oraz źródle.

## 1.3.75

- Dodano opcję wyboru języka interfejsu `ui_language` z obsługą polskiego i angielskiego panelu aplikacji.

## 1.3.74

- Wydanie porzadkowe po przegladzie kodu i przygotowaniu rekomendacji usprawnien.

## 1.3.73

- Rozszerzono akceptowane URL-e na serwisy obsługiwane przez konkretne extractory `yt-dlp`, bez ograniczania wejścia do YouTube, Instagram, Kick i Twitch.
- Ograniczono panel Start / Ostatnie zadania do 10 najnowszych pozycji i ukryto akcje `Pobierz ponownie` dla wpisow z istniejacym plikiem.

## 1.3.72

- Ujednolicono akcje i kolumny tabeli zadan oraz ostatnich pobran na Starcie.
- Dodano flagi can_delete, can_retry, can_stop, can_resume i can_repeat w API zadan, aby frontend nie wyliczal akcji po statusach.

## 1.3.71

- Ujednolicono statusy usuwalne miedzy backendem i widokiem Zadania oraz doprecyzowano akcje usuwania pojedynczego zadania.

## 1.3.70

- Dodano usuwanie oczekujacych wpisow z kolejki zadan.

## 1.3.69

- Wydanie porządkowe po naprawie migracji historii do zadań.

## 1.3.68

- Naprawiono start aplikacji po migracji historii, gdy istniejące zadania historyczne miały już wygenerowany identyfikator.

## 1.3.67

- Przeniesiono `Historia pobrań` do widoku `Zadania`: stare wpisy historii są migrowane do zakończonych zadań przy starcie aplikacji.
- Wyłączono osobną stronę historii w głównej nawigacji; stare linki `/history` przekierowują do `Zadania`.
- Startowy panel ostatnich pobrań i podgląd pliku czytają metadane z zadań, dzięki czemu istnieje jedno źródło prawdy.
- Dodano akcję `Pobierz ponownie` przy ukończonych zadaniach.

## 1.3.66

- Dodano filtry statusu w widoku `Zadania`: `W toku`, `Ukończone`, `Błędy`, `Zatrzymane` i `Przerwane`.
- Ulepszono pusty stan filtrów zadań oraz responsywne zawijanie przycisków filtrów.
- Dodano widok szczegółów zadania z timeline, pełnymi parametrami pobierania, ostatnim błędem i historią ponowień.
- Rozszerzono powiadomienia Home Assistant o linki-akcje do ponowienia, logu i usunięcia zadania.
- Dodano w diagnostyce przycisk szybkiego testu `yt-dlp`, `ffmpeg`, zapisu katalogu i sieci.
- Zmieniono wybór prędkości odtwarzania w playerze na suwak do `3x`.
- Uzupełniono `Statystyki dla nerdów` o bieżącą datę/czas oraz stabilniejsze wartości `Connection Speed`, `Network Activity` i `Buffer Health`.
- Naprawiono ponowne pobieranie, aby tytuł zadania i historii był aktualizowany z metadanych `yt-dlp`, zamiast zostawać adresem URL.

## 1.3.65

- Dodano przycisk Pobierz w prywatnym panelu pobierania, uruchamiający zadanie bez wcześniejszej analizy.
- Rozszerzono log zadania o pełne parametry yt-dlp użyte do pobierania.

## 1.3.64

- Dodano własne menu kontekstowe playera pod prawym przyciskiem myszy, bez domyślnego menu przeglądarki.
- Dodano overlay `Statystyki dla nerdów` z danymi debugowania aktualizowanymi na żywo oraz kopiowaniem informacji do schowka.
- Poprawiono style menu, panelu statystyk i komunikatu kopiowania w trybie normalnym, mobilnym oraz fullscreen.
- Naprawiono kodowanie polskich znaków w dokumentacji dodatku.

## 1.3.63

- Dodano menu ustawień playera z prędkością, informacją o jakości, zapętlaniem, auto-play następnego pliku i trybem `contain`/`cover`.
- Dodano prawdziwy tryb theater dla strony podglądu, bez przechodzenia w fullscreen.
- Dodano generowanie zestawu miniaturek osi czasu i wybór najbliższej klatki przy przewijaniu po pasku postępu.
- Dodano proste reguły automatyczne pobierania dla treści podcast/audio oraz wykrytych live z Twitcha.

## 1.3.62

- Dodano skróty klawiaturowe web playera w stylu YouTube: spacja, K, J, L, strzałki, M i F.
- Dodano podgląd czasu i miniatury przy przewijaniu po pasku postępu, gdy dla nagrania istnieje miniatura.
- Rozszerzono powiadomienia Home Assistant o ukończenie playlisty oraz ostrzeżenia o małej ilości miejsca na dysku.
- Rozbudowano diagnostykę o test zapisu katalogu, test ffmpeg, test yt-dlp CLI, test sieci i kontrolę NFS.

## 1.3.61

- Poprawiono web player w stylu YouTube: ciemny overlay, responsywne kontrolki, przewijanie i auto-ukrywanie sterowania.
- Naprawiono tryb fullscreen playera, aby wideo było wyśrodkowane, skalowane z zachowaniem proporcji i osadzone na czarnym tle.

## 1.3.60

- Odświeżono styl sekcji startowej `Prywatny panel pobierania` i nagłówka `Twoje media`.
- Dodano mobilne menu z podświetleniem aktywnej sekcji oraz toastami po akcjach.
- Dodano mobilny tryb kompaktowy historii i ikonowe szybkie akcje dla wpisów historii.
- Ulepszono puste stany historii i zadań oraz dodano linki w toastach do zadań i logów błędów.
- Rozbudowano diagnostykę o osobną kartę stanu `yt-dlp`.
- Dodano podgląd wielu wklejonych URL-i przed startem z możliwością odznaczenia wybranych linków.
- Zastąpiono natywne kontrolki audio/wideo nowoczesnym, responsywnym custom playerem z przewijaniem, głośnością, mute, stop i fullscreen.
- Player zapamiętuje głośność, wyciszenie, prędkość odtwarzania oraz ostatnią pozycję pliku; dla wideo dodano Picture-in-Picture.
- Panel wielu URL-i pozwala usuwać pojedyncze pozycje oraz kopiować lub usuwać błędne linki.
- Player dostał tryb pętli, skoki `-30s` i `+30s` oraz overlay play/pause z czasem na wideo.

## 1.3.59

- Dodano jawne migracje schematu SQLite do wersji 2.
- Znormalizowano kluczowe pola historii i kolejki w osobnych kolumnach z indeksami.
- Przeniesiono pełne logi zadań do osobnej tabeli, zostawiając w zadaniu krótki podgląd.

## 1.3.58

- Przeniesiono historię i kolejkę z plików JSON do bazy SQLite z migracją istniejących danych.

## 1.3.57

- Poprawiono panel diagnostyczny: pokazuje kluczowe informacje techniczne w kartach i tabeli statusów OK, ostrzeżenie lub błąd.

## 1.3.56

- Dodano tagi w widoku `Podgląd`, z linkami do filtrowanej historii.
- Zmieniono `Panel diagnostyczny` na poziomy panel sekcji.
- Dodano linkowanie tytułu i miniatury zadań do podglądu.
- Naprawiono widok `Pełny log`, aby pokazywał log od początku zadania.
- Ustawiono `Najlepsza jakość` jako domyślny profil pobierania.

## 1.3.55

- Dodano skrypt do automatycznego podbijania wersji w config.yaml, Dockerfile i CHANGELOG.md.

## 1.3.54

- Dodano panel diagnostyczny z wersją `yt-dlp`, stanem aktualizacji, wersją `ffmpeg`, miejscem na dysku, ścieżkami i statusem Home Assistant API.

## 1.3.53

- Dodano profile pobierania: `Audio MP3`, `1080p`, `Archiwum live` i `Tylko Twitch`.
- Po analizie playlisty można zaznaczyć konkretne elementy i uruchomić je jako osobne zadania.
- Ujednolicono przyciski akcji w historii dla tabeli, widoku mobilnego i galerii.

## 1.3.52

- Poprawiono przewijanie podglądu logu zadań, aby ukryty widok mobilny/desktopowy nie resetował pozycji do góry.
- Dodano przycisk `Pełen log`, który otwiera cały log zadania na osobnej stronie.

## 1.3.51

- Naprawiono odświeżanie podstron: po F5 na `Historia` aplikacja przywraca ostatnią wewnętrzną ścieżkę zamiast zostawać na stronie głównej.

## 1.3.50

- Naprawiono przewijanie podglądu logu zadań: automatyczne odświeżanie kolejki nie resetuje już pozycji logu do góry.

## 1.3.49

- Usunięto kolumny `Serwis` i `Plik` z tabeli pełnej historii pobrań.
- Naprawiono zwijanie logu zadań: otwarty podgląd logu pozostaje otwarty po automatycznym odświeżeniu kolejki.

## 1.3.48

- Scalono pojedynczą analizę URL i import listy URL w jedno główne pole z przyciskiem `Analizuj`.
- Pole obsługuje wiele linków rozdzielonych nowymi liniami lub przecinkami, usuwa duplikaty i blokuje start zadań, jeśli którykolwiek URL jest niepoprawny.

## 1.3.47

- Dodano przełącznik motywu jasny/ciemny w navbarze z ikoną słońca/księżyca.
- Wybrany motyw jest zapisywany w przeglądarce i ustawiany przed załadowaniem widoku.

## 1.3.46

- W `Wyniku analizy` dodano klikalny link `Źródło` z analizowanym adresem URL.

## 1.3.45

- Zakończone transmisje ze statusem `was_live` są traktowane jak zapisane filmy i można je pobrać zwykłym formularzem.
- W wyniku analizy dodano informację, że `was_live` to zapis zakończonego live, a nie aktywna transmisja do oczekiwania.

## 1.3.44

- Dodano `Import listy URL` na stronie głównej: wklejenie wielu linków tworzy osobne zadania pobierania.
- Import usuwa powtórzenia z jednej paczki i pomija niepoprawne lub nieobsługiwane adresy.

## 1.3.43

- Usunięto kolumnę `Plik` z krótkiej tabeli `Historia pobrań` na stronie głównej.
- Dodano pojedynczy przycisk `Usuń plik` w pełnej historii, także w widoku galerii i na telefonie.

## 1.3.42

- Dodano w widoku `Podgląd` przycisk `Usuń nagranie`, który usuwa aktualnie oglądany plik i aktualizuje historię.

## 1.3.41

- Dodano domyślnie zaznaczoną opcję `Pobieraj od początku` dla zapisu live i oczekiwania na live.
- Włączona opcja przekazuje do `yt-dlp` argument `--live-from-start`; ustawienie jest zapisywane w zadaniu live.

## 1.3.40

- Dodano automatyczne ponawianie błędnych zadań: do 3 prób z opóźnieniem 5 minut.
- Harmonogram automatycznego ponowienia jest zapisywany w trwałej kolejce i odtwarzany po restarcie.

## 1.3.39

- Dodano ostrzeżenia o możliwych duplikatach po analizie URL, gdy ten sam URL albo podobny tytuł/plik jest już w historii lub kolejce.
- Bezpośredni start pobierania pokazuje ostrzeżenie o duplikacie, ale nie blokuje świadomego ponownego pobrania.

## 1.3.38

- Dodano zwijany podgląd ostatnich linii logu `yt-dlp` przy zadaniach.
- Log zadań jest zapisywany w trwałej kolejce i widoczny przez odświeżane API.

## 1.3.37

- Dodano przycisk `Kopiuj błąd` przy nieudanych zadaniach, kopiujący komunikat błędu do schowka.

## 1.3.36

- Dodano filtr `Błędy` w widoku `Zadania`, panel z krótkim wyjaśnieniem oraz szybkie akcje dla nieudanych zadań.
- Dodano ponawianie pojedynczego błędnego zadania z listy zadań.

## 1.3.35

- Dodano mini odtwarzacz audio/wideo bezpośrednio w Historii, bez przechodzenia do osobnego podglądu.

## 1.3.34

- Dodano przycisk `Ponów nieudane` w widoku `Zadania`, który ponawia wszystkie zadania ze statusem błędu.

## 1.3.33

- Dodano przełącznik widoku Historii: tabela albo galeria miniaturek.
- Widok galerii obsługuje zaznaczanie wpisów, masowe akcje, tagi i pobieranie plików.
- Domknięto wyścig przy zatrzymaniu transmisji live oczekującej na wolny slot.

## 1.3.32

- Tagi w Historii są teraz klikalne i od razu filtrują widok po wybranym tagu.

## 1.3.31

- Dodano automatyczne tagi historii, m.in. `youtube`, `twitch`, `kick`, `audio`, `video`, `live` i `1080p`.
- Wyszukiwarka historii uwzględnia tagi automatyczne razem z ręcznymi.

## 1.3.30

- Dodano ręczne tagowanie wpisów na stronie `Historia`, np. `muzyka`, `tutoriale`, `live` albo `archiwum`.
- Wyszukiwarka historii uwzględnia zapisane tagi.

## 1.3.29

- Dodano masowe akcje na stronie `Historia`: usuwanie wpisów, usuwanie plików oraz ponowne pobieranie zaznaczonych pozycji.

## 1.3.28

- Dodano sortowanie osobnej strony `Historia` po dacie, rozmiarze, długości, tytule i serwisie.

## 1.3.27

- Dodano osobną stronę `Historia` z wyszukiwarką po tytule, nazwie pliku, serwisie, URL, dacie, rozmiarze i długości.
- Nowe rekordy historii zapisują długość materiału, jeśli była dostępna w analizie.

## 1.3.26

- Dodano powiadomienia Home Assistant po zakończeniu pobierania i po błędzie zadania.

## 1.3.25

- Usunięto sztywny pin `yt-dlp` z `requirements.txt`, aby build instalował najnowszą dostępną wersję.

## 1.3.24

- Dodano stan aktualizacji `yt-dlp` w `/data/jobs/ytdlp_update.json`.
- Aplikacja ponawia aktualizację `yt-dlp` co 24 godziny oraz przed analizą lub pobieraniem, jeśli ostatnia aktualizacja jest nieaktualna albo nieudana.

## 1.3.23

- `yt-dlp` jest teraz zawsze aktualizowany przy starcie dodatku, bez osobnego przełącznika w konfiguracji.

## 1.3.22

- Dodano obsługę publicznych kanałów, VOD i klipów Twitch obsługiwanych przez `yt-dlp`.

## 1.3.21

- Kliknięcie miniatury lub tytułu w historii pobrań otwiera podgląd filmu.
- Dodano przycisk `Pobierz plik` w historii pobrań i na ekranie podglądu.

## 1.3.20

- Dodano kolumnę `Tytuł` obok `Miniatura` w tabeli historii pobrań.

## 1.3.19

- Dodano opcję uruchomienia panelu na osobnym porcie bez Home Assistant Ingress.
- Dodano domyślne mapowanie portu `999/tcp` dla publicznego dostępu w zaufanej sieci.

## 1.3.18

- Dodano miniatury w widoku `Zadania`.
- Rozszerzono opcje NFS o adres serwera, export, login, hasło i opcje montowania.
- Dodano nową ikonę aplikacji.

## 1.3.16

- Dodano przycisk `Usuń wpis` obok `Pobierz ponownie` w historii pobrań.
- Usunięcie wpisu z historii nie kasuje pobranego pliku z dysku.
- Dotychczasową akcję zwalniania miejsca opisano wyraźniej jako `Usuń plik`.

## 1.3.15

- Historia pobrań w sekcji `Biblioteka` wykorzystuje pełną szerokość widoku na komputerze.
- Panele ustawień i miejsca na dysku są wyświetlane poniżej biblioteki w dwóch równych kolumnach.

## 1.3.14

- Dodano usuwanie pojedynczych zakończonych zadań z widoku `Zadania`.
- Dodano zaznaczanie wielu rekordów i przycisk `Usuń zaznaczone`.
- Dodano czyszczenie listy zadań z zachowaniem aktywnych pobrań i zapisów live.

## 1.3.13

- Widok `Zadania` odświeża postęp pobierania na żywo co `500 ms` i synchronizuje się natychmiast po powrocie do karty.
- Wyłączono cache odpowiedzi API zadań, aby Home Assistant Ingress nie pokazywał nieaktualnego postępu.

## 1.3.12

- Ukryto storyboardy YouTube `sb*` w formacie `mhtml` na liście plików do pobrania.
- Zablokowano ręczne uruchamianie pobierania storyboardów przez pole ID konkretnego formatu.

## 1.3.11

- Dodano proste komunikaty błędów dla problemów z internetem, braku miejsca na dysku oraz błędów `ffmpeg`.
- Nieudane generowanie miniatury nie przerywa poprawnego pobrania filmu: panel pokazuje ostrzeżenie w historii i przy zadaniu.

## 1.3.10

- Dodano przycisk `Pobierz ponownie` przy rekordach historii zwykłych pobrań, także po usunięciu lokalnego pliku.
- Historia zachowuje ID konkretnego formatu, aby ponowne pobranie odtwarzało również wybór z tabeli formatów.

## 1.3.17

- Dodano tryb oczekiwania na transmisje live i automatyczny start nagrywania po rozpoczęciu.

## 1.3.16

- Dodano przycisk `Usuń wpis` obok `Pobierz ponownie` w historii pobrań.
- Usunięcie wpisu z historii nie kasuje pobranego pliku z dysku.
- Dotychczasową akcję zwalniania miejsca opisano wyraźniej jako `Usuń plik`.
- Dodano podgląd miniaturek w historii pobrań oraz automatyczne usuwanie miniatury razem z plikiem wideo.

## 1.3.7

- Dodano rozmiar pobierania w widoku `Zadania`, w tym bieżącą i całkowitą liczbę bajtów, gdy `yt-dlp` ją udostępnia.

## 1.3.6

- Dodano zatrzymywanie i wznawianie zwykłych pobrań z zachowaniem częściowych plików `yt-dlp`.
- Zapamiętywany jest wybrany identyfikator formatu, aby wznowienie używało tego samego wariantu.

## 1.3.5

- Zastąpiono nazwę pliku przy zadaniu czytelnym przyciskiem `Pobierz`.

## 1.3.4

- Dodano przycisk `Pobierz` przy każdym formacie zwróconym przez analizę materiału.

## 1.3.3

- Dodano trwałą kolejkę zadań w `/data/jobs/queue.json` oraz status `przerwane` dla operacji aktywnych podczas restartu.
- Przeniesiono listę obsługiwanych domen i aktywnych statusów do backendu, który przekazuje je frontendowi jako JSON.
- Dodano filtrowanie, sortowanie i paginację historii pobrań.

## 1.3.2

- Dodano czytelny komunikat błędu pollingu zadań bez usuwania ostatniego poprawnego stanu listy.
- Dodano licznik aktywnych zadań w nagłówku oraz walidację pola identyfikatora konkretnego formatu.

## 1.3.1

- Ujednolicono nazwę dodatku, repozytorium, obrazu i logów startowych na `Media Web Downloader`.

## 1.3.0

- Dodano jawny tryb magazynu `nfs` dla udziałów zamontowanych przez Home Assistant.
- Dodano opcję `nfs_download_dir` oraz kontrolę obecności i zapisywalności udziału przy starcie.
- Wykres miejsca na dysku automatycznie pokazuje pojemność wybranego udziału NFS.

## 1.2.1

- Potwierdzenie usuwania pliku pokazuje teraz nazwę oraz rozmiar wybranego pliku.

## 1.2.0

## 1.3.17

- Dodano tryb oczekiwania na transmisje live i automatyczny start nagrywania po rozpoczęciu.

## 1.1.2


## 1.1.1

- Dodano polskie objaśnienia standardowych przełączników Home Assistant: `Start on boot`, `Watchdog`, `Auto update` oraz `Show in sidebar`.
- Wyjaśniono, że etykiety tych przełączników są tłumaczone przez frontend Home Assistant, a nie przez pliki tłumaczeń dodatku.

## 1.1.0

- Dodano publiczne materiały Instagram obsługiwane przez `yt-dlp`: posty, reels, stories, tagi i profile.
- Dodano publiczne kanały live, VOD i klipy Kick obsługiwanych przez `yt-dlp`.
- Uogólniono mechanizm zapisu aktywnego live i dodano nazwę rozpoznanego serwisu w wyniku analizy.
- Zachowano dotychczasowy slug oraz katalog pobrań, aby aktualizacja nie zmieniała lokalizacji danych.

## 1.0.5

- Dodano rozmiar pliku w historii pobrań na komputerze i telefonie.
- Rozmiar jest utrwalany w historii i pozostaje widoczny po usunięciu pliku.

## 1.0.4

- Dodano spinner, blokadę przycisku i komunikat oczekiwania po uruchomieniu analizy URL.

## 1.0.3

- Poprawiono katalog roboczy i ścieżkę importu Gunicorna dla aplikacji skopiowanej do `/app`.

## 1.0.2

- Usunięto zależność buildu od serwerów pakietów Alpine.
- Dodano statyczne wieloarchitekturowe binaria `ffmpeg` i `ffprobe`.
- Dodano lokalny wheelhouse Pythona instalowany offline podczas budowania obrazu.

## 1.0.1

- Dodano ponawianie instalacji pakietów Alpine podczas budowania obrazu po chwilowych błędach DNS.
- Dodano jawne limity czasu i ponawianie pobierania zależności Python.

## 1.0.0

- Pierwsze wydanie dodatku Home Assistant.
- Panel Ingress z analizą filmów, Shorts, playlist i transmisji live.
- Pobieranie w tle z postępem, prędkością i ETA.
- Kontrolowane uruchamianie i zatrzymywanie zapisu live.
- Trwała historia JSON oraz pliki w `/share` lub `/media`.
- Wieloarchitekturowe budowanie dla aktualnie wspieranych platform `amd64` i `aarch64`.
- Opcjonalna aktualizacja `yt-dlp` przy każdym starcie dodatku.