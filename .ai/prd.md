# Dokument wymagań produktu (PRD) - CodeFlashAI

## 1. Przegląd produktu

CodeFlashAI to webowa aplikacja edukacyjna wykorzystująca sztuczną inteligencję do automatycznego generowania fiszek z treści programistycznych. Narzędzie to zostało zaprojektowane z myślą o studentach informatyki, początkujących programistach oraz profesjonalistach, którzy chcą efektywnie utrwalać wiedzę z zakresu języków programowania przy minimalnym nakładzie czasu.

Główne cechy produktu obejmują:
- Automatyczne generowanie fiszek przez AI na podstawie wprowadzonego tekstu
- Możliwość manualnego tworzenia i edycji fiszek
- System powtórek oparty na algorytmie SM-2
- Organizacja fiszek w foldery i z wykorzystaniem tagów
- Analityka postępów nauki
- Eksport fiszek do popularnych formatów

CodeFlashAI rozwiązuje problem czasochłonności tworzenia wysokiej jakości fiszek edukacyjnych, jednocześnie zapewniając wszystkie zalety metody spaced repetition, uznanej za jedną z najbardziej efektywnych technik zapamiętywania.

## 2. Problem użytkownika

Nauka programowania wymaga przyswojenia ogromnej ilości informacji: składni, koncepcji, wzorców, bibliotek i frameworków. Metoda powtórek rozłożonych w czasie (spaced repetition) jest naukowo udowodnionym sposobem na efektywne zapamiętywanie, jednak tworzenie wysokiej jakości fiszek jest procesem czasochłonnym i pracochłonnym, co skutecznie zniechęca użytkowników do korzystania z tej metody.

Problemy, z którymi borykają się użytkownicy:

1. Manualne tworzenie fiszek zajmuje zbyt wiele czasu, przez co wielu rezygnuje z tej metody nauki
2. Trudność w wyodrębnieniu najważniejszych informacji z materiałów edukacyjnych
3. Brak motywacji do regularnego korzystania z systemu powtórek
4. Trudność w organizacji i zarządzaniu dużymi zbiorami fiszek
5. Brak odpowiedniego formatowania dla treści programistycznych w istniejących aplikacjach

CodeFlashAI rozwiązuje te problemy poprzez automatyzację procesu tworzenia fiszek z wykorzystaniem AI, która analizuje wprowadzony tekst i wyodrębnia najważniejsze informacje, tworząc z nich wysokiej jakości fiszki edukacyjne.

## 3. Wymagania funkcjonalne

### 3.1 Generowanie fiszek przez AI

- System umożliwia użytkownikowi wklejenie tekstu (do 2000 znaków) związanego z programowaniem
- Użytkownik może wybrać fragmenty tekstu do przetworzenia lub system może automatycznie podzielić tekst na sekcje tematyczne
- AI generuje fiszki w formacie "przód" (do 200 znaków) i "tył" (do 500 znaków)
- Wygenerowane fiszki posiadają specjalne formatowanie dla fragmentów kodu
- System waliduje i filtruje wygenerowane fiszki, eliminując duplikaty i fiszki o niskiej jakości
- Użytkownik może zaakceptować, odrzucić lub edytować każdą wygenerowaną fiszkę

### 3.2 Manualne tworzenie i edycja fiszek

- Prosty formularz do ręcznego tworzenia fiszek z polami "przód" i "tył"
- System podpowiedzi bazujących na temacie zestawu lub wcześniej utworzonych fiszkach
- Szablony fiszek dla typowych pytań programistycznych
- Możliwość edycji istniejących fiszek
- Możliwość usuwania fiszek

### 3.3 System kont użytkowników

- Rejestracja i logowanie użytkowników
- Przechowywanie fiszek i postępów nauki w profilu użytkownika
- Prosty onboarding - rejestracja i natychmiastowe przejście do tworzenia fiszek

### 3.4 Organizacja fiszek

- Grupowanie fiszek w zestawy
- Organizacja zestawów w foldery
- System tagów dla fiszek i zestawów
- Wyszukiwanie fiszek po zawartości, tagach i folderach

### 3.5 System powtórek

- Implementacja algorytmu SM-2 dla rozplanowania powtórek
- Interfejs do sesji powtórek z przyciskami oceny zapamiętania (0-5)
- Licznik pozostałych fiszek na dzień
- Możliwość przerwania i wznowienia sesji
- Opcjonalne powiadomienia przeglądarkowe o zaplanowanych powtórkach

### 3.6 Statystyki i analityka

- Dashboard z kluczowymi metrykami nauki
- Wyświetlanie procentu poprawnych odpowiedzi
- Śledzenie dni nauki z rzędu (streak)
- Statystyki fiszek powtórzonych vs zapomnianych
- Trend skuteczności nauki w czasie

### 3.7 Eksport i import danych

- Eksport fiszek do formatu CSV
- Eksport fiszek do formatu Anki TXT
- Zachowanie formatowania kodu w eksportowanych fiszkach

### 3.8 System oceny i feedbacku

- Możliwość oceny jakości wygenerowanych fiszek (👍/👎)
- Opcjonalny krótki komentarz do oceny
- Zbieranie opinii o aplikacji po osiągnięciu określonego progu użytkowania

## 4. Granice produktu

Następujące funkcjonalności NIE wchodzą w zakres MVP:

### 4.1 Funkcje wykluczone

- Własny, zaawansowany algorytm powtórek (wykorzystujemy gotowy SM-2)
- Import wielu formatów (PDF, DOCX, itp.)
- Współdzielenie zestawów fiszek między użytkownikami
- Integracje z innymi platformami edukacyjnymi
- Aplikacje mobilne (na początek tylko wersja webowa)
- Zaawansowany algorytm analizy semantycznej treści
- Obsługa formatów multimedialnych (audio, wideo)

### 4.2 Ograniczenia techniczne

- Maksymalna długość tekstu do przetworzenia przez AI: 2000 znaków
- Maksymalna długość "przodu" fiszki: 200 znaków
- Maksymalna długość "tyłu" fiszki: 500 znaków
- Obsługa tylko treści tekstowych i kodu
- Brak wsparcia dla urządzeń mobilnych w pierwszej wersji
- Brak trybu offline

### 4.3 Przyszłe funkcje (poza MVP)

- Funkcje premium w modelu freemium
- Migracja na modele AI open-source
- Zaawansowana analityka procesu nauki
- Współdzielenie zestawów fiszek
- Aplikacje mobilne
- Integracje z popularnymi platformami edukacyjnymi
- Import z różnych formatów plików

## 5. Historyjki użytkowników

### Rejestracja i konfiguracja

#### US-001: Rejestracja nowego użytkownika
Jako nowy użytkownik chcę założyć konto w systemie, aby móc korzystać z funkcji aplikacji i zapisywać swoje fiszki.

Kryteria akceptacji:
- Użytkownik może zarejestrować się podając email i hasło
- System weryfikuje poprawność i unikalność adresu email
- Po rejestracji użytkownik jest automatycznie zalogowany
- Konto zostaje utworzone i gotowe do użytku

#### US-002: Logowanie do systemu
Jako zarejestrowany użytkownik chcę zalogować się do systemu, aby uzyskać dostęp do moich fiszek i historii nauki.

Kryteria akceptacji:
- Użytkownik może zalogować się podając email i hasło
- System weryfikuje poprawność danych logowania
- Po poprawnym logowaniu użytkownik jest przekierowany do głównego widoku aplikacji
- W przypadku niepoprawnych danych system wyświetla stosowny komunikat

#### US-003: Wylogowanie z systemu
Jako zalogowany użytkownik chcę wylogować się z systemu, aby zabezpieczyć swoje konto na współdzielonym urządzeniu.

Kryteria akceptacji:
- Użytkownik może wylogować się za pomocą przycisku wylogowania
- Po wylogowaniu sesja użytkownika zostaje zakończona
- Użytkownik zostaje przekierowany do strony logowania

#### US-004: Zmiana hasła
Jako zarejestrowany użytkownik chcę zmienić hasło do mojego konta, aby zwiększyć jego bezpieczeństwo.

Kryteria akceptacji:
- Użytkownik może zmienić hasło w ustawieniach konta
- System wymaga podania starego hasła w celu weryfikacji
- Nowe hasło musi spełniać wymagania bezpieczeństwa
- Po zmianie hasła użytkownik jest informowany o powodzeniu operacji

### Generowanie fiszek przez AI

#### US-005: Generowanie fiszek z wprowadzonego tekstu
Jako użytkownik chcę wkleić fragment tekstu programistycznego i wygenerować z niego fiszki za pomocą AI, aby zaoszczędzić czas na manualnym tworzeniu.

Kryteria akceptacji:
- Użytkownik może wkleić tekst (do 2000 znaków) w dedykowanym polu
- System przetwarza tekst i generuje zestaw fiszek
- Wygenerowane fiszki są prezentowane użytkownikowi do akceptacji
- Fragmenty kodu są odpowiednio sformatowane
- System informuje o postępie generowania

#### US-006: Zaznaczanie fragmentów tekstu do generowania fiszek
Jako użytkownik chcę zaznaczyć konkretne fragmenty tekstu do przetworzenia przez AI, aby uzyskać bardziej precyzyjne fiszki.

Kryteria akceptacji:
- Użytkownik może zaznaczyć fragment tekstu w interfejsie
- Zaznaczone fragmenty są wizualnie wyróżnione
- System generuje fiszki tylko z zaznaczonych fragmentów
- Użytkownik może dodawać i usuwać zaznaczenia

#### US-007: Akceptacja lub odrzucenie wygenerowanych fiszek
Jako użytkownik chcę ocenić każdą wygenerowaną przez AI fiszkę, aby dodać do zestawu tylko te, które uznam za wartościowe.

Kryteria akceptacji:
- Każda wygenerowana fiszka ma przyciski akceptacji i odrzucenia
- Zaakceptowane fiszki są dodawane do zestawu
- Odrzucone fiszki są usuwane
- System zlicza statystyki akceptacji dla celów analitycznych

#### US-008: Edycja wygenerowanych fiszek
Jako użytkownik chcę edytować wygenerowane przez AI fiszki, aby dostosować je do moich potrzeb.

Kryteria akceptacji:
- Każda wygenerowana fiszka ma przycisk edycji
- Po kliknięciu edycji użytkownik może modyfikować "przód" i "tył" fiszki
- Po zakończeniu edycji fiszka jest zapisywana w zestawie
- Edytowane fiszki są oznaczane jako "zaakceptowane z edycją" w statystykach

### Manualne tworzenie i zarządzanie fiszkami

#### US-009: Manualne tworzenie fiszek
Jako użytkownik chcę ręcznie tworzyć fiszki, aby dodawać treści, których nie mogę wygenerować przez AI.

Kryteria akceptacji:
- Dostępny jest formularz z polami na "przód" i "tył" fiszki
- System waliduje długość wprowadzonych treści (200/500 znaków)
- Po zapisaniu fiszka jest dodawana do wybranego zestawu
- Interfejs pozwala na formatowanie kodu w treści fiszki

#### US-010: Korzystanie z podpowiedzi przy tworzeniu manualnym
Jako użytkownik chcę otrzymywać podpowiedzi podczas manualnego tworzenia fiszek, aby przyspieszyć proces i zachować spójność zestawu.

Kryteria akceptacji:
- System wyświetla podpowiedzi bazujące na temacie zestawu
- Dostępne są szablony fiszek dla typowych pytań programistycznych
- Użytkownik może wybrać podpowiedź jednym kliknięciem
- Podpowiedzi są kontekstowe i dopasowane do aktualnego zestawu

#### US-011: Tworzenie nowego zestawu fiszek
Jako użytkownik chcę utworzyć nowy zestaw fiszek z określonym tematem, aby uporządkować moje materiały do nauki.

Kryteria akceptacji:
- Użytkownik może utworzyć nowy zestaw podając jego nazwę i opcjonalny opis
- Zestaw jest przypisany do konta użytkownika
- Po utworzeniu zestawu użytkownik może dodawać do niego fiszki
- Zestaw jest widoczny w liście zestawów użytkownika

#### US-012: Organizacja fiszek w foldery
Jako użytkownik chcę organizować zestawy fiszek w foldery tematyczne, aby utrzymać porządek w dużej liczbie materiałów.

Kryteria akceptacji:
- Użytkownik może tworzyć foldery z nazwami
- Zestawy fiszek można przypisywać do folderów
- Struktura folderów jest wyświetlana w interfejsie
- Zestawy można przenosić między folderami

#### US-013: Tagowanie fiszek i zestawów
Jako użytkownik chcę dodawać tagi do fiszek i zestawów, aby ułatwić ich wyszukiwanie i filtrowanie.

Kryteria akceptacji:
- Użytkownik może dodawać tagi do fiszek i zestawów
- Jeden element może mieć wiele tagów
- System wyświetla popularne tagi jako podpowiedzi
- Interfejs pozwala na filtrowanie zawartości według tagów

#### US-014: Edycja istniejących fiszek
Jako użytkownik chcę edytować moje istniejące fiszki, aby aktualizować ich treść lub poprawiać błędy.

Kryteria akceptacji:
- Użytkownik może edytować "przód" i "tył" fiszki
- System waliduje długość wprowadzonych treści (200/500 znaków)
- Po zapisaniu zmiany są natychmiast widoczne
- Historia edycji jest przechowywana w metadanych

#### US-015: Usuwanie fiszek i zestawów
Jako użytkownik chcę usuwać niepotrzebne fiszki i zestawy, aby utrzymać porządek w moich materiałach.

Kryteria akceptacji:
- Użytkownik może usunąć pojedyncze fiszki
- Użytkownik może usunąć całe zestawy
- System wymaga potwierdzenia przed usunięciem
- Usunięte elementy nie są widoczne w interfejsie

### System powtórek i nauka

#### US-016: Rozpoczęcie sesji powtórek
Jako użytkownik chcę rozpocząć sesję powtórek z wybranego zestawu fiszek, aby efektywnie się uczyć.

Kryteria akceptacji:
- Użytkownik może wybrać zestaw do nauki
- System prezentuje fiszki według algorytmu SM-2
- Interfejs pokazuje aktualną fiszkę i przyciski oceny zapamiętania (0-5)
- Wyświetlana jest informacja o liczbie pozostałych fiszek na dziś

#### US-017: Ocenianie zapamiętania fiszki
Jako użytkownik chcę ocenić jak dobrze zapamiętałem daną fiszkę, aby system mógł zaplanować odpowiedni termin powtórki.

Kryteria akceptacji:
- Po zobaczeniu "tyłu" fiszki użytkownik może ocenić swoją odpowiedź w skali 0-5
- System zapisuje ocenę i aktualizuje harmonogram powtórek
- Po ocenie system prezentuje kolejną fiszkę
- Oceny wpływają na statystyki skuteczności nauki

#### US-018: Przerwanie i wznowienie sesji
Jako użytkownik chcę mieć możliwość przerwania sesji powtórek i wznowienia jej później, aby dopasować naukę do mojego harmonogramu.

Kryteria akceptacji:
- Sesję można przerwać w dowolnym momencie
- System zapisuje postęp sesji
- Użytkownik może później wznowić sesję od miejsca przerwania
- Przerywanie nie wpływa negatywnie na statystyki nauki

#### US-019: Podgląd zaplanowanych powtórek
Jako użytkownik chcę widzieć harmonogram zaplanowanych powtórek, aby efektywnie planować czas nauki.

Kryteria akceptacji:
- Interfejs pokazuje liczbę fiszek zaplanowanych na dziś, jutro i kolejne dni
- Użytkownik może zobaczyć szczegółowe informacje o nadchodzących powtórkach
- System wyświetla informacje o procentowym rozkładzie powtórek na zestawy
- Harmonogram jest aktualizowany po każdej sesji

### Statystyki i analityka

#### US-020: Przeglądanie statystyk nauki
Jako użytkownik chcę przeglądać statystyki mojej nauki, aby śledzić postępy i utrzymać motywację.

Kryteria akceptacji:
- Dashboard pokazuje kluczowe metryki: % poprawnych odpowiedzi, dni nauki z rzędu, liczba opanowanych fiszek
- Dostępny jest wykres trendu skuteczności nauki
- Statystyki są aktualizowane po każdej sesji
- Interfejs jest przejrzysty i intuicyjny

#### US-021: Analiza skuteczności nauki
Jako użytkownik chcę analizować moją skuteczność nauki, aby identyfikować obszary wymagające większej uwagi.

Kryteria akceptacji:
- System pokazuje statystyki dla poszczególnych zestawów
- Użytkownik może porównać skuteczność nauki między zestawami
- Dostępne są informacje o najtrudniejszych fiszkach (najniższe oceny)
- Dane są prezentowane w formie wizualnej (wykresy, diagramy)

#### US-022: Śledzenie regularności nauki
Jako użytkownik chcę śledzić moją regularność nauki, aby utrzymać nawyk codziennych powtórek.

Kryteria akceptacji:
- System pokazuje aktualny "streak" (dni nauki z rzędu)
- Interfejs wizualizuje kalendarz z dniami, w których odbyły się sesje
- Użytkownik otrzymuje pozytywne wzmocnienie za utrzymywanie regularności
- Dostępna jest historia aktywności nauki

### Eksport i import

#### US-023: Eksport fiszek do CSV
Jako użytkownik chcę eksportować moje fiszki do formatu CSV, aby móc korzystać z nich w innych aplikacjach.

Kryteria akceptacji:
- Użytkownik może eksportować pojedyncze zestawy lub wiele zestawów
- Eksportowany plik zawiera wszystkie informacje z fiszek (przód, tył, tagi)
- Format CSV jest prawidłowo sformatowany i zawiera nagłówki
- System informuje o powodzeniu eksportu

#### US-024: Eksport fiszek do formatu Anki
Jako użytkownik chcę eksportować moje fiszki do formatu kompatybilnego z Anki, aby móc korzystać z nich w tej popularnej aplikacji.

Kryteria akceptacji:
- Użytkownik może eksportować zestawy do formatu Anki TXT
- Eksport zachowuje formatowanie kodu
- System konwertuje metadane do formatu kompatybilnego z Anki
- Eksportowane fiszki można zaimportować w Anki bez błędów

### Feedback i ulepszenia

#### US-025: Ocenianie jakości wygenerowanych fiszek
Jako użytkownik chcę oceniać jakość fiszek generowanych przez AI, aby pomóc w ulepszaniu systemu.

Kryteria akceptacji:
- Każda wygenerowana fiszka ma przyciski oceny (👍/👎)
- Użytkownik może dodać opcjonalny komentarz
- System zbiera i analizuje oceny do celów ulepszania AI
- Oceny nie wpływają na doświadczenie użytkownika z fiszką

#### US-026: Zgłaszanie ogólnego feedbacku o aplikacji
Jako użytkownik chcę zgłaszać ogólny feedback o aplikacji, aby pomóc w jej rozwoju.

Kryteria akceptacji:
- Po osiągnięciu określonego progu użytkowania pojawia się popup z prośbą o opinię
- Użytkownik może wybrać szybką ocenę lub napisać bardziej szczegółowy feedback
- System nie wyświetla popupu częściej niż raz na 30 dni
- Feedback jest zbierany i analizowany przez zespół rozwojowy

## 6. Metryki sukcesu

### 6.1 Metryki użytkownika

#### 6.1.1 Wskaźnik akceptacji fiszek
- Cel: 75% fiszek generowanych przez AI jest akceptowanych przez użytkowników
- Sposób pomiaru: (zaakceptowane + edytowane) / wszystkie wygenerowane
- Częstotliwość: pomiar ciągły, raport tygodniowy
- Działanie korygujące: jeśli wskaźnik spadnie poniżej 70%, priorytetyzacja optymalizacji promptów AI

#### 6.1.2 Wykorzystanie generowania AI
- Cel: Użytkownicy tworzą 75% fiszek z wykorzystaniem AI
- Sposób pomiaru: liczba fiszek wygenerowanych przez AI / całkowita liczba utworzonych fiszek
- Częstotliwość: pomiar ciągły, raport tygodniowy
- Działanie korygujące: jeśli wskaźnik spadnie poniżej 70%, analiza przyczyn i usprawnienie interfejsu generowania

#### 6.1.3 Retencja użytkowników
- Cel: 40% użytkowników powraca do aplikacji w ciągu 7 dni
- Sposób pomiaru: liczba użytkowników aktywnych w ciągu 7 dni / liczba wszystkich zarejestrowanych
- Częstotliwość: raport tygodniowy
- Działanie korygujące: jeśli wskaźnik spadnie poniżej 30%, implementacja dodatkowych mechanizmów angażujących

#### 6.1.4 Regularność nauki
- Cel: Średnio 3 dni nauki tygodniowo na aktywnego użytkownika
- Sposób pomiaru: suma dni z aktywnością / liczba aktywnych użytkowników
- Częstotliwość: raport tygodniowy
- Działanie korygujące: jeśli wskaźnik spadnie poniżej 2 dni, analiza punktów tarcia w interfejsie powtórek

### 6.2 Metryki produktowe

#### 6.2.1 Skuteczność nauki
- Cel: Średnia ocena zapamiętania powyżej 3.5/5 w systemie SM-2
- Sposób pomiaru: średnia ocen zapamiętania ze wszystkich sesji
- Częstotliwość: raport miesięczny
- Działanie korygujące: jeśli wskaźnik spadnie poniżej 3.0, analiza jakości generowanych fiszek

#### 6.2.2 Czas generowania fiszek
- Cel: Średni czas generowania zestawu 10 fiszek poniżej 5 sekund
- Sposób pomiaru: czas od wysłania zapytania do API do otrzymania odpowiedzi
- Częstotliwość: pomiar ciągły
- Działanie korygujące: jeśli czas przekroczy 8 sekund, optymalizacja zapytań API lub rozważenie cache'owania

#### 6.2.3 Wskaźnik błędów generowania
- Cel: Mniej niż 5% zapytań do AI kończy się błędem
- Sposób pomiaru: liczba błędów / liczba wszystkich zapytań
- Częstotliwość: pomiar ciągły, raport dzienny
- Działanie korygujące: jeśli wskaźnik przekroczy 8%, priorytetyzacja naprawy błędów i implementacja mechanizmów retry

### 6.3 Metryki biznesowe

#### 6.3.1 Wzrost liczby użytkowników
- Cel: 20% miesięczny wzrost liczby zarejestrowanych użytkowników
- Sposób pomiaru: (nowi użytkownicy w miesiącu / wszyscy użytkownicy na początku miesiąca) * 100%
- Częstotliwość: raport miesięczny
- Działanie korygujące: jeśli wzrost spadnie poniżej 10%, analiza lejka akwizycji i poprawa marketingu

#### 6.3.2 Koszt API AI na użytkownika
- Cel: Średni miesięczny koszt API poniżej $0.50 na aktywnego użytkownika
- Sposób pomiaru: całkowity koszt API / liczba aktywnych użytkowników
- Częstotliwość: raport miesięczny
- Działanie korygujące: jeśli koszt przekroczy $0.80, implementacja mechanizmów optymalizacji kosztów lub limitów
