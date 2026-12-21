# Dokumentacja działania

## Panel pobierania

W górnym menu przejdziesz do biblioteki i diagnostyki lub zmienisz motyw.
Na telefonie rozwiń menu przyciskiem z trzema kreskami. W panelu **Pobrania i operacje**
wybierz **Aktywne**, **W kolejce** lub **Błędy**, aby otworzyć bibliotekę z tym filtrem.
Pierścień pokazuje procent zajętego miejsca na dysku. Pod nim rozwiniesz ustawienia dodatku.

## Czyszczenie po nieudanym pobieraniu

W zakładce **Zadania** wybierz **Wyczyść pliki tymczasowe**. Sprawdź nazwy
i rozmiary w bieżącym katalogu pobierania, zaznacz zbędne pliki i wybierz
**Usuń zaznaczone na stałe**. Lista obejmuje pliki `.part`, ich fragmenty
i `.ytdl`, także po usunięciu wpisu zadania. Usunięcie danych zatrzymanego
pobrania może wymusić pobieranie od początku. Czyszczenie jest zablokowane
podczas pracy kolejki, w tym finalizacji LIVE. Zmienione pliki są pomijane.

## Analiza przez yt-dlp

Po przesłaniu URL aplikacja sprawdza schemat, blokuje dane logowania i niestandardowe porty, a następnie najpierw wybiera konkretny extractor `yt-dlp`. Dla publicznej strony bez konkretnego extractora używa `EmbeddedMediaResolver`: weryfikuje publiczne adresy DNS, bezpiecznie śledzi przekierowania i maksymalnie kilka poziomów iframe, a następnie szuka elementów `video`/`source`, HLS, DASH oraz typowych konfiguracji JavaScript. Dopiero potwierdzone bezpośrednie źródło trafia do extractora Generic `yt-dlp`. Każdy znaleziony URL jest sprawdzany ponownie przed pobraniem.

Przepływ strony osadzonej wygląda następująco: `URL strony → resolver → potwierdzony manifest lub plik → yt-dlp/ffmpeg → walidacja ffprobe → gotowy plik`. Resolver przekazuje `Referer`, `Origin` i standardowy `User-Agent`, jeśli źródło ich wymaga. Oryginalny URL pozostaje adresem zadania. Rozwiązane źródło trafia do trwałych metadanych tylko bez parametrów zapytania; URL-e podpisane lub tokenizowane pozostają wyłącznie w pamięci bieżącego uruchomienia i są redagowane w logach.

Przy właściwym pobieraniu aplikacja nie przyjmuje ścieżki docelowej od użytkownika. Wybiera szablon nazwy wewnątrz skonfigurowanego katalogu trwałego i ogranicza nazwy plików do bezpiecznego zestawu znaków obsługiwanego przez `yt-dlp`.

Podstawowy formularz udostępnia prosty wybór jakości filmu: najlepsza dostępna, `1080p`, `720p` albo `360p`. Wybrana rozdzielczość jest limitem maksymalnym, więc przy braku dokładnego wariantu `yt-dlp` pobiera najlepszą dostępną niższą jakość. Nadal można pobrać samo audio w formacie `mp3`, `m4a` albo `opus`, osadzić miniaturę jako okładkę, zapisać metadane lub wskazać konkretny format z tabeli.

Główne pole URL pozwala wkleić jeden link albo do 50 linków naraz, rozdzielonych spacjami lub nowymi liniami. Przecinki i średniki pozostają częścią adresu. Jeden poprawny URL uruchamia standardową analizę. Wiele poprawnych URL-i tworzy osobne zadania `najlepsza`. Aplikacja usuwa powtórzenia z tej samej paczki, a jeśli choć jeden adres jest niepoprawny, pokazuje listę błędów i nie uruchamia żadnego zadania.

Dla playlist formularz pozwala zaznaczyć konkretne elementy, zawęzić zakres polami **Od** i **Do**, ustawić limit pozycji, pominąć elementy już pobrane po ID oraz uruchomić tryb **Pobierz tylko nowe**. Elementy playlisty mogą być zapisywane w osobnym podfolderze nazwanym od playlisty.

## Ingress i panel Home Assistant

W `config.yaml` aktywne są:

```yaml
ingress: true
ingress_port: 8099
panel_icon: mdi:download
panel_title: Media Web Downloader
```

Supervisor przekazuje ruch z panelu bocznego do wewnętrznego portu `8099`. Aplikacja uwzględnia nagłówek `X-Ingress-Path` przy generowaniu formularzy, linków do CSS i JavaScriptu, wywołań API oraz adresów pobieranych plików. Dzięki temu nie zakłada uruchomienia pod ścieżką `/`.

Jeżeli `allow_external_port` ma wartość `true`, skrypt startowy uruchamia dodatkowy bind Gunicorna na porcie z opcji `external_port`, domyślnie `999`. Ten adres omija Ingress i nie wymaga logowania do Home Assistant. W `config.yaml` zadeklarowano port `999/tcp`, więc domyślna konfiguracja może być wystawiona jako `http://<adres-home-assistant>:999`. Zmiana portu wymaga zgodnego mapowania w sekcji **Sieć** dodatku.

Standardowe przełączniki `Start on boot`, `Watchdog`, `Auto update` oraz `Show in sidebar` są renderowane i tłumaczone przez frontend Home Assistant. Dodatek może ustawić wartości wspierające te funkcje, takie jak `boot`, `watchdog`, `ingress`, `panel_title` i `panel_icon`, ale nie może nadpisać tekstów systemowego interfejsu. Polskie objaśnienia znajdują się w `README.md`.

## Zadania i migracja historii

Zwykłe pobrania wykonują się w workerach tła. Liczba równoległych zadań jest ograniczona przez `max_concurrent_jobs`. Stan kolejki jest zapisywany w bazie SQLite `/data/jobs/state.sqlite3`. Po restarcie dodatku lista zostaje odtworzona, a zadania, które były aktywne, otrzymują status `przerwane`. Dodatek nie uruchamia ich automatycznie ponownie.

Na stronie **Zadania** zwykłe pobieranie można zatrzymać i wznowić. Zatrzymanie zachowuje pliki częściowe `yt-dlp`, a wznowienie uruchamia ten sam URL i wariant formatu z aktywną obsługą kontynuacji pobierania. Przycisk **Pełen log** przy zadaniu otwiera w nowej karcie cały zapisany log `yt-dlp` od początku operacji. Filtr **Błędy** pokazuje tylko nieudane zadania, a panel błędów podpowiada najczęstsze przyczyny. Błędne zadania są automatycznie ponawiane do 3 razy z opóźnieniem 5 minut, a termin następnej próby jest widoczny przy wpisie. Przy pojedynczym błędnym zadaniu można kliknąć **Ponów**, a przycisk **Ponów nieudane** uruchamia ponownie wszystkie zadania ze statusem `błąd`. Po analizie URL aplikacja ostrzega, jeśli ten sam URL albo podobny tytuł/plik jest już w aktywnej kolejce albo w ukończonych zadaniach; ostrzeżenie nie blokuje świadomego ponownego pobrania.

Duplikaty są wykrywane po `source_id`, parze extractora i identyfikatora, kanonicznym URL, tytule, nazwie pliku oraz SHA-256 ukończonego pliku. Domyślnie istniejący plik lub aktywne zadanie jest pomijane; sam wpis ukończonego zadania po usunięciu pliku nie blokuje ponownego pobrania. Można też świadomie wybrać ostrzeżenie, nadpisanie lub utworzenie nowej nazwy. Playlisty i tryb **Tylko nowe** używają przede wszystkim trwałego `source_id`, ale uwzględniają tylko aktywne zadania i identyfikatory nadal istniejących plików.

Po zakończeniu operacji wynik jest zapisywany jako zadanie w SQLite:

```text
/data/jobs/state.sqlite3
```

Schemat bazy ma jawnie zapisaną wersję w `schema_meta`. Migracje uruchamiają się przy starcie aplikacji, dodając nowe kolumny, indeksy i tabele bez kasowania istniejącej historii. Najważniejsze pola historii i kolejki są trzymane także w osobnych kolumnach, a pełne logi zadań są zapisywane w tabeli `job_log_lines`; rekord zadania przechowuje tylko krótki podgląd ostatnich linii.

Zadania przetrwają restart kontenera. Przy pierwszym uruchomieniu po aktualizacji stare pliki `/data/jobs/history.json` i `/data/jobs/queue.json` są importowane do bazy SQLite, a następnie wpisy dawnej historii są składane do zakończonych zadań. Od tego momentu aplikacja zapisuje aktywne, nieudane i ukończone pobrania w jednym miejscu: widoku **Zadania**. Stary adres `/history` pozostaje tylko linkiem zgodnościowym i przekierowuje do `/jobs`.

Widok **Zadania** pokazuje statusy na żywo, pozwala filtrować zadania aktywne, ukończone, błędne, zatrzymane i przerwane oraz otworzyć szczegóły z timeline, parametrami i logiem. Przycisk **Pobierz ponownie** przy ukończonym zadaniu uruchamia nowe pobranie z zapisanym URL i wariantem jakości również wtedy, gdy lokalny plik został już usunięty. Podgląd lokalnego pliku także korzysta z metadanych zapisanych w zadaniu.

Po zakończeniu pobierania albo błędzie zadania dodatek wysyła trwałe powiadomienie Home Assistant przez usługę `persistent_notification.create`. Treść zawiera tytuł materiału, typ pobrania i nazwę pliku albo komunikat błędu. Dostęp do API Home Assistant Core jest deklarowany w `config.yaml` przez `homeassistant_api: true`.

## Zapis transmisji live

Aktywna transmisja live jest zapisywana przez osobny proces `yt-dlp`. Menedżer zadań przechowuje PID procesu, czyta jego postęp i pozwala wysłać bezpieczny sygnał przerwania z interfejsu. Jednoczesny drugi zapis tego samego URL jest odrzucany. Mechanizm działa dla publicznych transmisji zwracanych przez extractor jako aktywne live, w tym YouTube, Kick i Twitch, oraz dla potwierdzonych publicznych manifestów HLS/DASH odnalezionych na stronach osadzonych.

Przycisk **Zakończ nagrywanie** wysyła `SIGINT` do całej grupy procesu, dając `yt-dlp` i `ffmpeg` czas na zamknięcie kontenera. Po przekroczeniu limitu następuje `SIGTERM`, a dopiero na końcu `SIGKILL`. Jeżeli `ffprobe` potwierdzi niepusty plik audio/wideo, ręcznie zakończone zadanie otrzymuje status `completed` i metadane `stopped_by_user`. Jeśli nie zapisano użytecznych danych, pozostaje `stopped`; kontrolowane zatrzymanie samo w sobie nigdy nie oznacza błędu.

Zaplanowana transmisja może zostać przeanalizowana, a przycisk **Oczekuj na live** uruchamia zadanie, które monitoruje start i rozpoczyna zapis automatycznie.

Formularze live mają domyślnie zaznaczoną opcję **Pobieraj od początku**, która przekazuje do `yt-dlp` argument `--live-from-start`. Opcję można odznaczyć, jeśli zapis ma ruszyć od bieżącego momentu.

Jeżeli `yt-dlp` zwróci status `was_live`, materiał jest traktowany jako zapis zakończonej transmisji i można pobrać go zwykłym formularzem filmu zamiast uruchamiać oczekiwanie na live.

Bieżący `yt-dlp` nie ma osobnego extractora Instagram live. Dodatek obsługuje publiczne posty, reels, stories, tagi i profile Instagram zwracane przez extractor, ale nie deklaruje zapisu Instagram live.

### Finalizowanie i watchdog

Status `finalizing` pojawia się po komunikacie `Merging formats into` albo wykryciu procesu FFmpeg należącego do nagrania. Samo `100%` pobierania jednego strumienia ani komunikat o brakującym końcowym fragmencie nie kończą zadania. W finalizacji panel pokazuje „Finalizowanie nagrania” oraz „Scalanie obrazu i dźwięku”, zatrzymuje licznik czasu i zachowuje zajęty slot kolejki. Nie można wtedy zatrzymać, usunąć ani ponownie uruchomić zadania; błąd finalizacji nie uruchamia automatycznej próby ponownego nagrania.

Po zakończeniu procesu aplikacja weryfikuje plik wskazany przez bieżące zadanie. `yt-dlp` otrzymuje `--no-overwrites`; sprawdzane są położenie w zarządzanym katalogu, niezerowy i stabilny rozmiar, strumienie audio/wideo oraz długość, jeżeli `ffprobe` ją udostępnia. Pliki `.part`, `.ytdl` i niescalone fragmenty `fNNN` nie są wynikami. Poprawny plik kończy zadanie ze statusem backendu `completed`, postępem 100% i bez błędu. Brakujące fragmenty, przejściowe problemy sieciowe lub niekrytyczne komunikaty trafiają do `warning_message`, a interfejs pokazuje „Zakończone z ostrzeżeniem”. Krytyczny błąd albo niepoprawny plik pozostawia pliki częściowe do diagnostyki.

Watchdog sprawdza logi procesu, rozmiary plików, yt-dlp, FFmpeg i aktywność finalizacji. Opcje dodatku `live_watchdog_no_progress_seconds`, `live_watchdog_end_check_seconds` oraz `live_finalizing_timeout_seconds` mają domyślnie wartości 180, 300 i 900 sekund. Po przekroczeniu progów zapisuje diagnostykę; sam upływ czasu nie zabija działającego FFmpeg.

Status i kandydaci wyniku są zapisywani w trwałym stanie zadania. Po restarcie dodatek monitoruje FFmpeg powiązany z plikiem, a po jego zakończeniu czeka na stabilny wynik i uruchamia tę samą walidację. Poprawny plik kończy odzyskiwane zadanie; gdy proces zniknął, a poprawnego wyniku nie ma, zadanie zostaje `interrupted`, a pliki częściowe pozostają na dysku.

## Lokalizacja plików

Domyślny katalog:

```text
/share/youtube_downloader
```

Pliki są dostępne w udziale Home Assistant `/share`. Można przenieść je zwykłym narzędziem obsługującym udział Samba, dodatkiem File editor, SSH lub innym rozwiązaniem administracyjnym używanym w danej instalacji Home Assistant. Alternatywnie ustaw `download_dir` na katalog wewnątrz `/media`, aby udostępnić pliki w obszarze multimediów.

## Magazyn NFS zarządzany przez Home Assistant

NFS należy dodać po stronie Home Assistant w **Ustawienia → System → Pamięć masowa → Dodaj magazyn sieciowy**. Dla magazynu używanego na pobrania wybierz typ **Media**. Po zapisaniu udział jest dostępny dla dodatku jako `/media/<nazwa>`.

Przykładowa konfiguracja dodatku:

```yaml
storage_mode: nfs
nfs_server: 192.168.1.20
nfs_export_path: /volume1/media
nfs_username: ""
nfs_password: ""
nfs_mount_options: vers=4
nfs_download_dir: /media/nas/youtube_downloader
```

Po wyborze `nfs` karta **Konfiguracja** pokazuje dodatkowe pola na adres serwera, ścieżkę/export, opcjonalny login, opcjonalne hasło oraz opcje montowania. Hasło jest traktowane jako pole poufne i panel aplikacji pokazuje tylko informację, czy zostało ustawione. Klasyczny NFS zwykle nie używa loginu ani hasła; te pola są dostępne dla instalacji, w których konfiguracja magazynu sieciowego ich wymaga.

Przy trybie `nfs` dodatek sprawdza przed uruchomieniem, czy główny katalog udziału, na przykład `/media/nas`, istnieje oraz czy katalog docelowy jest zapisywalny. Brak udziału zatrzymuje start dodatku z błędem w logach. Zapobiega to niezauważonemu zapisowi na lokalnym dysku, gdy NFS jest niedostępny.

Dodatek korzysta wyłącznie z magazynu zamontowanego przez Home Assistant. Nie montuje NFS wewnątrz kontenera, nie wymaga `privileged: true` ani dodatkowych uprawnień systemowych.

## Zmiana limitu zadań

Na karcie **Konfiguracja** dodatku ustaw `max_concurrent_jobs` na wartość od `1` do `5`, zapisz opcje i uruchom dodatek ponownie. Większy limit zwiększa obciążenie CPU, pamięci, sieci i miejsca docelowego.

## Aktualizacja extractora

Przy każdym starcie skrypt usługi próbuje wykonać:

```sh
/venv/bin/python -m pip install --no-cache-dir --retries 3 --timeout 20 --upgrade yt-dlp
```

Niepowodzenie jest logowane, ale nie blokuje startu panelu. Aktualizowany jest extractor `yt-dlp`, nie serwisy źródłowe.

Wynik aktualizacji jest zapisywany w `/data/jobs/ytdlp_update.json`. W trybie `startup` aktualizacja oraz test CLI i extractorów odbywają się przed startem Gunicorna. Tryb `manual` uruchamia aktualizację wyłącznie przyciskiem w diagnostyce i tylko bez aktywnych zadań. Tryb `disabled` nie aktualizuje `yt-dlp`. Aplikacja nie wykonuje aktualizacji okresowych ani aktualizacji przed analizą lub pobieraniem.

## Komunikaty błędów

Panel rozpoznaje najczęstsze problemy operacyjne i pokazuje prostą wskazówkę zamiast surowego komunikatu narzędzia:

- problem z internetem lub połączeniem z serwisem źródłowym,
- brak wolnego miejsca w katalogu pobrań,
- błąd przetwarzania pliku przez `ffmpeg`.

Jeżeli `ffmpeg` nie wygeneruje samej miniatury, gotowy film pozostaje dostępny. Widok zadań pokazuje wtedy ostrzeżenie, a szczegóły techniczne pozostają w logach dodatku.

Strona **Diagnostyka** (`/diagnostics`) pokazuje wersję `yt-dlp`, datę ostatniej aktualizacji extractora, wersję `ffmpeg`, wolne miejsce, katalog pobrań, status połączenia z Home Assistant API oraz ostatni błąd diagnostyczny.

