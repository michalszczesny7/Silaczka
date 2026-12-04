# Siłaczka

Materiały projektu aplikacji siłownianej.

## Pliki projektu

| Materiał          | Plik                                                                               | Co znajdziesz                        |
| ----------------- | ---------------------------------------------------------------------------------- | ------------------------------------ |
| Makiety aplikacji | [Silaczka.pdf](Silaczka.pdf)                                                       | Makiety w formacie PDF.              |
| Model danych      | [poprawiony model danych silaczka.png](poprawiony%20model%20danych%20silaczka.png) | Diagram encji, ich pól oraz relacji. |

## Podgląd modelu danych

Kliknij obraz, aby otworzyć go w pełnym rozmiarze.

[![Diagram encji i relacji aplikacji Siłaczka](poprawiony%20model%20danych%20silaczka.png)](poprawiony%20model%20danych%20silaczka.png)


## Modele widoku

| Model widoku | Obszar aplikacji|
| ----------------- | ------------------------------------ |
|Pulpitu	| Ekran główny i krótkie podsumowanie aktywności|
|Planów treningowych	| Tworzenie i zarządzanie planami|
|Ćwiczeń	| Biblioteka oraz szczegóły ćwiczenia|
|Aktywnego treningu	| Trening w toku i zapisywanie serii|
|Historii treningów	| Przegląd zakończonych sesji|
|Statystyk	| Analiza postępów i rekordów|
|Zdjęć postępów	| Galeria zdjęć sylwetki|
|Siłowni	| Mapa i zapisane lokalizacje|
|Profilu	| Dane oraz cele użytkownika|

### 1. Model widoku pulpitu
Odpowiada za ekran startowy, który prezentuje najważniejsze informacje o aktywności użytkownika. Łączy krótkie podsumowania pochodzące z historii treningowej oraz ułatwia przejście do najczęściej używanych funkcji.
- **Prezentowane informacje**: liczba treningów w bieżącym tygodniu, data ostatniego treningu, wybrane wyniki i informacje o postępach.
- **Obsługiwane działania**: odświeżenie podsumowania, wybranie planu lub przejście do rozpoczęcia treningu.
- **Źródła danych i współpraca**: pobiera zestawienia z repozytorium treningów; nie przechowuje odrębnej kopii historii.


### 2. Model widoku planów treningowych
Zarządza przygotowanymi przez użytkownika zestawami ćwiczeń. Pozwala utrzymywać plan treningowy jako szablon, niezależny od późniejszych, rzeczywiście wykonanych treningów.
- **Prezentowane informacje**: lista planów, nazwy, opisy, kolejność ćwiczeń oraz docelowa liczba serii i powtórzeń.
- **Obsługiwane działania**: utworzenie planu, dodanie lub usunięcie ćwiczenia, zmiana kolejności, edycja i usunięcie planu.
- **Źródła danych i współpraca**: korzysta z repozytorium planów oraz biblioteki ćwiczeń; zmiany są zapisywane lokalnie w Room.

### 3. Model widoku ćwiczeń
Dostarcza dane wspólne dla biblioteki ćwiczeń oraz ekranu szczegółów wybranego ćwiczenia. Dzięki temu wyszukiwanie i prezentacja instrukcji wykorzystują jeden spójny zakres danych.
- **Prezentowane informacje**: nazwa ćwiczenia, grupa mięśniowa, opis wykonania, ilustracje i informacja o dostępnym filmie.
- **Obsługiwane działania**: wyszukiwanie, filtrowanie według partii mięśniowej, wybór ćwiczenia i otwarcie jego szczegółów.
- **Źródła danych i współpraca**: pobiera dane z repozytorium ćwiczeń; odtwarzanie filmu wykonuje komponent interfejsu.

### 4. Model widoku aktywnego treningu
Jest głównym elementem logiki aplikacji. Kontroluje przebieg rozpoczętej sesji treningowej, porządkuje wykonywane ćwiczenia i przechowuje aktualny stan wprowadzanych serii. Rozróżnia trening planowany od faktycznie zrealizowanego.
- **Prezentowane informacje**: wybrany plan, ćwiczenia bieżącej sesji, liczba i parametry serii, czas treningu oraz czas odpoczynku.
- **Obsługiwane działania**: rozpoczęcie i zakończenie sesji, dodanie serii, oznaczenie wykonania, poprawienie ciężaru lub powtórzeń, uruchomienie przerwy.
- **Źródła danych i współpraca**: zapisuje sesję i serie przez repozytorium treningów; po zakończeniu odpoczynku może zasygnalizować potrzebę odtworzenia dźwięku przez warstwę interfejsu.

### 5. Model widoku historii treningów
Udostępnia zapis zakończonych treningów w przejrzystej kolejności. Zapewnia dostęp do szczegółów konkretnej sesji bez modyfikowania planu, na podstawie którego została wykonana.
- **Prezentowane informacje**: daty sesji, czas trwania, nazwy ćwiczeń, wykonane serie i notatki.
- **Obsługiwane działania**: przeglądanie historii, filtrowanie po dacie oraz otwieranie szczegółów treningu.
- **Źródła danych i współpraca**: odczytuje utrwalone sesje z repozytorium; nie opiera historii na tymczasowym stanie aktywnego treningu.

### 6. Model widoku statystyk
Odpowiada za przekształcenie historii treningów w mierzalne informacje o postępach. Przygotowuje zestawienia, które widok przedstawia jako liczby i wykresy.
- **Prezentowane informacje**: liczba treningów, suma obciążeń w seriach, największy użyty ciężar, postęp dla wybranego ćwiczenia.
- **Obsługiwane działania**: zmiana analizowanego przedziału czasu i wybór ćwiczenia do porównania wyników.
- **Źródła danych i współpraca**: korzysta z danych treningowych i obliczeń repozytorium; wyniki statystyczne nie wymagają osobnej tabeli w bazie.

### 7. Model widoku zdjęć postępów
Obsługuje informacje o zdjęciach dokumentujących zmiany sylwetki użytkownika. Każde zdjęcie jest powiązane z datą i opcjonalną notatką, aby możliwe było porównywanie efektów treningu.
- **Prezentowane informacje**: miniatury zdjęć, daty wykonania, notatki i opcjonalna masa ciała.
- **Obsługiwane działania**: dodanie zdjęcia z aparatu, przejrzenie galerii, otwarcie zdjęcia i usunięcie wpisu.
- **Źródła danych i współpraca**: przechowuje w Room metadane oraz trwałą lokalizację pliku; samo uruchomienie aparatu i zapis obrazu realizują komponenty systemowe.

### 8. Model widoku siłowni
Odpowiada za informacje o miejscach treningu. Umożliwia wyświetlenie zapisanych siłowni na mapie i powiązanie wykonanej sesji z wybraną lokalizacją.
- **Prezentowane informacje**: nazwa i adres siłowni, współrzędne geograficzne oraz status ulubionej lokalizacji.
- **Obsługiwane działania**: dodanie lokalizacji, wskazanie ulubionej siłowni, wybór miejsca treningu i odświeżenie mapy.
- **Źródła danych i współpraca**: korzysta z repozytorium lokalizacji oraz usługi położenia urządzenia; zgodę na dostęp do lokalizacji obsługuje warstwa systemowa.

### 9. Model widoku profilu
Zarządza podstawowymi informacjami dotyczącymi użytkownika i jego celu treningowego. W pierwszej wersji aplikacji przewidziano jeden lokalny profil, bez modułu zakładania kont.
- **Prezentowane informacje**: imię, wzrost, masa ciała, cel treningowy i data utworzenia profilu.
- **Obsługiwane działania**: edycja danych osobowych i celu treningowego oraz zapis zmian.
- **Źródła danych i współpraca**: odczytuje i aktualizuje pojedynczy profil przez repozytorium profilu; ustawienia interfejsu mogą być przechowywane oddzielnie.






