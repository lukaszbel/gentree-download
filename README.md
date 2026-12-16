# Gentree – pobieranie

Najnowsza wersja: **v1.04** – [Gentree-Setup-1.04.exe](https://github.com/lukaszbel/gentree-download/releases/download/v1.04/Gentree-Setup-1.04.exe) (instalator, Windows 10/11).

Za darmo do 200 osób (łącznie we wszystkich drzewach; większe drzewo wczytasz do podglądu). Z licencją: do 2000 osób albo bez limitu. Strona, demo i kontakt: https://gentree.com.pl

**Gentree i Claude:** także w wersji bezpłatnej połączysz program z aplikacją Claude (Claude Desktop, Claude Code) – Claude odpowie na pytania o drzewo i na Twoją prośbę dopisze osoby i fakty. [Instrukcja](GENTREE-I-CLAUDE.md)

Instalator nie wymaga uprawnień administratora. Windows może pokazać ostrzeżenie SmartScreen – kliknij „Więcej informacji” → „Uruchom mimo to”.

Korzystanie z programu wymaga akceptacji [umowy licencyjnej](UMOWA-LICENCYJNA.md) (program pokazuje ją przy pierwszym uruchomieniu).

Znalazłeś błąd albo masz pomysł? [Zgłoś go tutaj](https://github.com/lukaszbel/gentree-download/issues/new/choose) (wymaga konta GitHub; zgłoszenia są publiczne – bez danych osób żyjących).

### Co nowego w v1.04

- **Gentree na telefonie:** program łączy się z bezpłatną aplikacją Gentree na Androida (Google Play) i iPhone'a (App Store). «Telefon» → «Połącz telefon…» pokazuje kod QR do zeskanowania aplikacją. Telefon pokazuje drzewo (osoby, fakty, publiczne zdjęcia, także poza domem), a rodzina wysyła z niego uwagi i zdjęcia do osób oraz propozycje zmian (nowy krewny, poprawka faktów, ślub). Drzewo przesyła się bezpośrednio przez domową sieć Wi-Fi, bez serwera w internecie; osoby żyjące są na telefonie domyślnie ukryte. Uwagi trafiają do drzewa dopiero po «Zatwierdź», a propozycja zmian otwiera zwykłe okno edycji z zaznaczonymi zmianami. W licencji „bez limitu osób”.
- **Scalanie drzewa dołączonego do siebie:** gdy to samo drzewo zostało dołączone drugi raz, menu «Więcej» (⋯) → «Znajdź duplikaty» → «Zaznacz wszystkie» zaznacza wszystkie znalezione pary (liczba w nawiasie), nie tylko 200 widocznych, a «Scal zaznaczone» scala kopie jednym krokiem razem z ich rodzicami. «↶» cofa całość.
- **Utwórz z pliku:** w menu drzewa (nazwa drzewa ▾) przyciski nazywają się «Utwórz z pliku…», «Zastąp plikiem…», «Dołącz drzewo kuzyna z pliku…» i «Aktualizuj z pliku…». Każdy przyjmuje pliki .ged, .zip, .gdz, .dg, .gno i .xml.
- **Graf: widok przy otwarciu:** za pierwszym razem graf otwiera się tak, że żadna karta nie leży pod paskiem ani pod przyciskami. Potem program pamięta dla każdego drzewa ostatni układ, powiększenie i miejsce widoku, także po ponownym uruchomieniu. «Dopasuj do okna» pokazuje cały graf, a «Ułóż od nowa» jest na końcu paska i najpierw pyta.
- **Graf: układ Rody i linia osoby:** «Układ:» na pasku przełącza między «Swobodny» (pokolenia w rzędach, przesuwanie osób i linii) a «Rody» (każdy ród to zwarte drzewko, połączenia z innymi rodami to skróty, kliknięcie przenosi do drugiego końca). Drzewo od 3000 osób otwiera się w układzie «Rody». Kliknięta osoba podświetla swoich przodków, potomków i małżonków, a pod paskiem widać ich liczbę. Wybór w «Szukaj osoby…» (Ctrl+F) płynnie przelatuje do osoby. Po oddaleniu osoby są znakami (□ ○ ◇) z imieniem i latami, a jeszcze dalej widać nazwiska rodzin. Graf jest w licencji „bez limitu osób”.
- **ChatGPT i Codex jako asystent AI:** ⚙ «Ustawienia» → «Asystent AI» ma obok Claude i Google Antigravity także ChatGPT (aplikacja na komputer) i Codex: rozwiń «ChatGPT» albo «Codex» i skopiuj gotowy wpis. Osoby żyjące są ukryte tak samo jak przed Claude.
- **Nowe logo:** nowa ikona programu, okna i instalatora.
- **Karta cmentarza:** na górze mapa z grobami (bliskie groby mają jedną pinezkę z liczbą), pod nią jedna lista «Groby (N)» z pochówkami pod każdym grobem i miniaturą nagrobka, «Po położeniu (kwatera, rząd, nr)» albo «Po roku pochówku». Każdy pochówek to grób, także bez kwatery i numeru; pozostałe fakty z tego cmentarza są w «Inne fakty na cmentarzu».
- **Groby:** na Karcie osoby pod pochówkiem jest «W tym grobie także (N):» z osobami z tego samego grobu. «+ Dodaj do drzewa» na karcie grobu dopisuje krewnego zawsze osobie, od której otwarto kartę, a płeć bierze z odpowiedzi (ojciec, matka, małżonek) albo z imienia; komunikaty mają formę według płci.
- **Oznaczenia na zdjęciach w Karcie osoby:** w dużym podglądzie zdjęcia osoby oznaczone na zdjęciu mają ramki z imionami, a pod zdjęciem jest lista „Na zdjęciu:” (kliknięcie otwiera kartę tej osoby). «▭ Ramki» (albo klawisz R) ukrywa i pokazuje ramki.
- **Kadr zdjęcia profilowego:** przy twarzy, z której wycięto czyjeś zdjęcie profilowe, są «✓ Oznacz» i «Odrzuć». «Odrzuć» pozwala poprawić kadr, przestać używać zdjęcia jako profilowego albo usunąć zły kadr (cofniesz «↶»).
- **Okna na drugim monitorze:** «↗ Karta», «Życiorys» i okno «Analizy» otwierają się tam, gdzie je ostatnio zamknięto (także zmaksymalizowane), a za pierwszym razem na monitorze bez głównego okna Gentree. Okno nigdy nie otworzy się poza ekranem.
- **Kopie zapasowe:** lista kopii pokazuje rozmiar całej kopii (ze zdjęciami) i w nawiasie samej bazy. Stare kopie jednorazowe w folderze drzewa program sprząta przy otwarciu: z każdego rodzaju zostają 3 najnowsze, kopie z ostatnich 7 dni zostają, a kopie sprzed «Zastąp plikiem…» zostają zawsze. Program mówi, ile miejsca zwolnił.
- **Import z pliku:** polskie litery ze starszych plików GED (strony kodowe DOS, ISO-8859-2, Mazovia, plik bez opisu kodowania) wczytują się poprawniej. Linia bez numeru poziomu pod tekstem (np. dalszy ciąg przyczyny zgonu) jest dołączana do linii powyżej i opisana w raporcie, zamiast ginąć. Nieczytelne zdjęcie nie przerywa importu. Skany przy źródłach i cytatach przechodzą także z plików GED, a monografie z plików .dg mają poprawne polskie litery (żeby poprawić wcześniej wczytane, wczytaj plik .dg ponownie przez «Utwórz z pliku…»). «📎 Dopasuj pliki» w «Archiwum» dopasowuje zdjęcia także po nazwie pliku zapisanej w GED.
- **Rodowód** (od wersji 1.03, brakowało go w opisie): zakładka «Rodowód» pokazuje przodków albo potomków od lewej do prawej, kolumna to pokolenie; › rozwija kolejne pokolenie jednej gałęzi, a 🖨 drukuje cały rodowód (A4–A0, PDF, PNG, SVG). W licencji „bez limitu osób”.
- **Asystent AI (MCP):** dodanie faktu nie nadpisuje już istniejących narodzin ani zgonu; asystent widzi osoby żyjące ukryte według ich statusu i dostaje dokładniejsze komunikaty.
- **Umowa licencyjna 1.14** (od 18 grudnia 2026 r.): opisuje połączenie z telefonem i aplikację Gentree mobile (osobna, bezpłatna), ChatGPT i Codex jako asystenta, pobieranie listy unieważnionych kluczy przy każdym uruchomieniu (bez klucza i bez danych drzewa) i „funkcje premium” licencji „bez limitu osób”; dopisuje też prawa konsumenta. Program poprosi o ponowną akceptację umowy.
- **Poprawki:** tekst, tagi i cytat wpisane w oknie materiału w trakcie zapisu nie giną, a słowo wpisane w pole tagu bez Entera też się zapisuje; lista podpowiedzi miejsca nie zasłania sąsiedniego pola i nie przesuwa formularza; scalanie osób nie gubi uzasadnień pewności faktów; podpisy w grafie nie nachodzą na siebie; odtwarzacz migracji nie zasłania legendy ani panelu.
- **Bezpieczeństwo:** poprawki bezpieczeństwa.

### In English

- **Gentree on the phone:** the program connects to the free Gentree app for Android (Google Play) and iPhone (App Store). «Phone» → «Connect a phone…» shows a QR code to scan with the app. The phone shows the tree (people, facts, public photos, also away from home), and the family sends notes, photos and suggested changes (a new relative, corrected facts, a marriage). The tree goes straight over the home Wi-Fi, with no server on the internet; living people are hidden on the phone by default. Nothing enters the tree before «Approve». In the “no people limit” license.
- **Merging a tree joined to itself:** «More» (⋯) → «Find duplicates» → «Select all» selects all pairs found (number in brackets), not only the 200 shown, and «Merge selected» merges the copies with their parents in one step. «↶» undoes it all.
- **Create from file:** the tree menu (tree name ▾) has «Create from file…», «Replace with file…», «Join a cousin's tree from file…» and «Update from file…»; each takes .ged, .zip, .gdz, .dg, .gno and .xml files.
- **Graph: view on opening:** the first time no card lies under the bar or the buttons; then the program remembers the last layout, zoom and place for each tree, also after a restart. «Fit to window» shows the whole graph, and «Lay out again» is at the end of the bar and asks first.
- **Graph: Family lines layout and a person's line:** «Layout:» switches between «Free» (generations in rows, people and lines can be moved) and «Family lines» (each family a compact tree, shortcuts to other families). Trees from 3,000 people open in «Family lines». A clicked person highlights their ancestors, descendants and spouses with counts under the bar; a person picked in search (Ctrl+F) is reached by a smooth flight; zoomed out, people are symbols (□ ○ ◇) with names and years. The graph is in the “no people limit” license.
- **ChatGPT and Codex as AI assistant:** ⚙ «Settings» → «AI assistant» now also has ChatGPT (desktop app) and Codex next to Claude and Google Antigravity. Living people are hidden as from Claude.
- **New logo:** new icon of the program, the window and the installer.
- **Cemetery card:** a map of the graves on top, then one list «Graves (N)» with the burials under each grave and a gravestone thumbnail, sorted by location or by burial year; other facts at the cemetery are listed separately.
- **Graves:** the Person card shows «Also in this grave (N):» under the burial. «+ Add to tree» on the grave card always adds the relative to the person the card was opened for.
- **People marked on photos in the Person card:** the large photo view shows frames with names and the list “In the photo:”; «▭ Frames» (or R) hides and shows the frames.
- **Profile photo crop:** «✓ Tag» and «Reject» at a face used for someone's profile photo; «Reject» fixes the crop, stops using the photo as profile or removes a wrong crop.
- **Windows on a second monitor:** «↗ Card», «Biography» and «Analyses» open where they were last closed (also maximized), the first time on the monitor without the main window, never off screen.
- **Backups:** the list shows the size of the whole copy; old one-off copies are cleaned up on opening (3 newest of each kind, nothing from the last 7 days, copies made before «Replace with file…» always kept).
- **Import from file:** Polish letters in older GED files are read better; a continuation line without a level number is joined to the line above and named in the report instead of being lost; an unreadable photo no longer stops the import; scans of sources and citations come from GED files too; biographies from .dg files have correct letters (load the .dg file again to fix earlier ones). «📎 Match files» also matches by the file name in the GED.
- **Pedigree** (since 1.03, missing from its notes): the «Pedigree» tab shows ancestors or descendants left to right, one column per generation; 🖨 prints the whole pedigree. In the “no people limit” license.
- **AI assistant (MCP):** adding a fact no longer overwrites an existing birth or death; living people are hidden by their status.
- **License agreement 1.14** (from 18 December 2026): the phone connection and the separate free Gentree mobile app, ChatGPT and Codex, the list of revoked keys downloaded at every start (no key and no tree data sent), “premium features” and consumer rights. The program will ask you to accept the agreement again.
- **Fixes:** text, tags and the citation typed in the media window while saving are kept, a word typed in the tag field without Enter is saved too; place suggestions no longer cover the next field; merging people keeps the reasons for certainty; graph labels do not overlap; the migration player does not cover the legend or the panel.
- **Security:** security fixes.


[Wszystkie zmiany w kolejnych wersjach](NOWOSCI.md)
