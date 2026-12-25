### Cześć, tu Michał P. Dudek 👋

Tworzę hobbystycznie edukacyjne aplikacje mobilne na system Android w języku Kotlin (Jetpack Compose).

#### ⚓ Flagowy projekt
- **Sternik - symulator FPV** *(Aplikacja szkoleniowa, wersja 4.0)*  
  Edukacyjny symulator żeglugi śródlądowej z widoku dziobu łodzi: **168 losowych sytuacji** (zakręcająca rzeka w górę i w dół, mgła, żegluga nocna ze szperaczem, śluzy, mosty, bieg WSTECZ, wyprzedzanie z syreną, pławy kardynalne N/E/S/W z animacją rytmu błysków, ostrzeżenia burzowe 40/90 bł./min, znaki dzienne i światła specjalne statków, ratownictwo), **84 wektorowe znaki i sygnały**, **Kompendium (92 hasła z wyszukiwarką)** oraz **Quiz (15 pytań)** zgodne z Ustawą z 21.12.2000 r. oraz Rozporządzeniem MI z 28.04.2003 r.
  
  📄 **Dla instruktorów:** wbudowany **Generator Testów PDF A4 (75 unikalnych pytań)** z opcją wpisania nazwy ośrodka szkoleniowego, wyborem nagłówka (*Egzamin próbny* z kodem QR lub czysty *Egzamin na patent*) oraz kluczem odpowiedzi do szybkiego sprawdzania.
  🌐 Strona aplikacji: https://mickanovi.github.io/  
  🔒 Polityka prywatności: https://mickanovi.github.io/polityka-prywatnosci.html

#### 📬 Kontakt
- E-mail: sternikfpv@gmail.com
#### 📈 Ewolucja projektu (Historia wersji)
### Wersja 4.1.1
- **Obsługa systemowego przycisku „Cofnij”** – na ekranach pobocznych wraca do Menu głównego, podczas aktywnego rejsu bezpiecznie włącza Pauzę (chroniąc przed przypadkowym gestem cofnięcia), a na ekranie głównym wyświetla komunikat i zamyka aplikację po ponownym naciśnięciu.
- **Potwierdzenie wyjścia do Menu** – dotknięcie przycisku `MENU` podczas rejsu zatrzymuje symulację i prosi o potwierdzenie, aby uniknąć przypadkowej utraty postępu.
- **Sterowanie dotykowe na wodzie** – łodzią można sterować także bezpośrednio na widoku rzeki (przytrzymując lub przesuwając palec po lewej albo prawej stronie wody, z wizualnym wskaźnikiem wychylenia steru).
- **Ikona koła ratunkowego na kokpicie** – zastąpiła skrót tekstowy klasycznym symbolem ratowniczym, zwalniając dodatkowe miejsce dla przycisków `LEWA BURTA` / `PRAWA BURTA`.
- **Skalowanie przy powiększonej czcionce (125%+)** – elastyczne wysokości kart Menu głównego oraz poprawione nagłówki w Quizie, Kompendium i na pozostałych ekranach (brak ucinania opisów i łamania przycisków).
- **Porządki w opisach sytuacji** – czytelne oznaczenia znaków w komunikatach (np. `A.2` zamiast nazw technicznych) i zaktualizowane podpowiedzi ratownicze.
- **Google Play In-App Updates** – automatyczne sprawdzanie nowszych wydań w lokalnym Sklepie Play przy uruchomieniu aplikacji.

### Wersja 4.1
- **Nowa morska szata graficzna Menu głównego** – górny baner z różą wiatrów i sylwetką jachtu motorowego, miniatury FPV dziobu łodzi i pławy na kartach rejsów oraz pasek **„Twój postęp nauki: X / 168”**.
- **Wyszukiwarka sytuacji z filtrami statusu** – filtrowanie 168 sytuacji nie tylko po kategorii i haśle, ale też po statusie (*Wszystkie*, *Do powtórki*, *Opanowane*, *Nowe*).
- **Poziom Ekspert (bez opisów na ekranie)** – przełącznik w Menu głównym ukrywający alerty obserwatora i podpowiedzi tekstowe podczas rejsu.
- **Przycisk PAUZA** – wstrzymywanie symulacji w trakcie rejsu bez przyciemniania treści zadania i podpowiedzi.
- **Samouczek** – nowy ekran krok po kroku omawiający sterowanie, manetkę, pławy, sygnały dźwiękowe, śluzy i ratownictwo.
- **Historia rejsów i Powtórka błędów** – dziennik ukończonych rejsów z możliwością ponownego przećwiczenia pojedynczych sytuacji oraz dedykowany tryb powtarzania błędnych manewrów.
- **Ulepszone Podsumowanie rejsu** – filtr **„Tylko błędy”** oraz klikalne karty ze szczegółowym wyjaśnieniem i przyciskiem **„Ćwicz tę sytuację”**.
- **Klikalne ramki „Podstawa prawna”** – otwierają okno z pełnymi wyciągami przepisów z Ustawy z 21.12.2000 r. oraz Rozporządzenia MI z 28.04.2003 r.
- **Widoczne ostrzeżenia § 4.03 ust. 1** – komunikaty o nieprawidłowym lub nieuzasadnionym użyciu sygnałów dźwiękowych wyświetlają się także wtedy, gdy przed dziobem aktywny jest obiekt.
- **Kompendium** – automatyczny powrót na górę listy po zmianie kategorii lub wpisaniu hasła w wyszukiwarkę.
- **Generator testów PDF dla instruktorów** – dodano możliwość wgrania **logo ośrodka/szkoły (`PNG`/`JPG`)** do nagłówka testu A4 i klucza odpowiedzi oraz automatyczne zapamiętywanie nazwy ośrodka i logo między uruchomieniami.
- **Od autora** – odświeżony opis i sekcja autorskiej szanty żeglarskiej.
- 
- **v4.0 (12.2026)** – **168 sytuacji**, **84 znaki wektorowe**, **92 hasła w Kompendium**: nowa grafika 2.5D (zakręty rzeki, skały, pomosty z łodziami, kompas i szperacz), bieg `WSTECZ -5`, 5 sygnałów dźwiękowych, pławy kardynalne na wodzie z nocnym rytmem błysków (`Q`, `Q(3)`, `Q(6)+LFl`, `Q(9)`), niebieskie stożki/światła statków, ostrzeżenia burzowe (40/90 bł./min) oraz wyszukiwarka haseł.
- 
- **v3.0 (11.2026)** – **128 losowych sytuacji**, znaki kardynalne N/E/S/W w Kompendium i Quizie, Pełny Maraton, mgła i żegluga nocna, zakładka *„Od autora”*, nazwa *Sternik - symulator FPV*.
- 
- **v2.0 (11.2026)** – **20 sytuacji** (rejs w dół rzeki, śluzy, rozgałęzienia), **28 znaków**, Quiz wiedzy, ekran powitalny i własna ikona aplikacji.
- 
- **v1.0 (11.2026)** – Pierwszy prototyp FPV z dziobu łodzi, **12 sytuacji** z polskich przepisów śródlądowych, syntezator syreny i tryb egzaminacyjny.

📜 Pełna oś czasu zmian: https://mickanovi.github.io/historia-wersji.html
