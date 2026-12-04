# Siłaczka

Siłaczka to aplikacja wspierająca planowanie i realizację treningów siłowych oraz monitorowanie postępów.

## Pliki projektu

| Materiał          | Plik                                                                               | Co znajdziesz                        |
| ----------------- | ---------------------------------------------------------------------------------- | ------------------------------------ |
| Makiety aplikacji | [Silaczka.pdf](Silaczka.pdf)                                                       | Makiety w formacie PDF.              |
| Model danych      | [poprawiony model danych silaczka.png](poprawiony%20model%20danych%20silaczka.png) | Diagram encji, ich pól oraz relacji. |

## Podgląd modelu danych

Kliknij obraz, aby otworzyć go w pełnym rozmiarze.

[![Diagram encji i relacji aplikacji Siłaczka](poprawiony%20model%20danych%20silaczka.png)](poprawiony%20model%20danych%20silaczka.png)

## Modele widoku

| Model widoku        | Obszar aplikacji                               |
| ------------------- | ---------------------------------------------- |
| Pulpitu             | Ekran główny i krótkie podsumowanie aktywności |
| Planów treningowych | Tworzenie i zarządzanie planami                |
| Ćwiczeń             | Biblioteka oraz szczegóły ćwiczenia            |
| Aktywnego treningu  | Trening w toku i zapisywanie serii             |
| Historii treningów  | Przegląd zakończonych sesji                    |
| Statystyk           | Analiza postępów i rekordów                    |
| Zdjęć postępów      | Galeria zdjęć sylwetki                         |
| Siłowni             | Mapa i zapisane lokalizacje                    |
| Profilu             | Dane oraz cele użytkownika                     |

## 1. Model widoku pulpitu

### Opis

Model widoku pulpitu odpowiada za przygotowanie danych wyświetlanych na ekranie głównym aplikacji.

Prezentuje podsumowanie aktywności użytkownika, liczbę wykonanych treningów oraz podstawowe informacje dotyczące postępów.

### Główne zadania

- Pobieranie ostatnio wykonanych treningów.
- Obliczanie liczby treningów w bieżącym tygodniu.
- Wyświetlanie daty ostatniego treningu.
- Obliczanie łącznej objętości treningowej.
- Obsługa stanu ładowania i ewentualnych błędów.

### Atrybuty modelu widoku

| Atrybut                    | Typ danych              | Opis                                  |
| -------------------------- | ----------------------- | ------------------------------------- |
| `ostatnieSesje`            | `List<SesjaTreningowa>` | Lista ostatnich treningów             |
| `liczbaTreningowWTygodniu` | `Int`                   | Liczba treningów w aktualnym tygodniu |
| `dataOstatniegoTreningu`   | `Long?`                 | Data ostatniej aktywności             |
| `lacznaObjetoscTreningowa` | `Double`                | Łączna objętość wykonanych ćwiczeń    |
| `czyTrwaLadowanie`         | `Boolean`               | Informacja o pobieraniu danych        |
| `komunikatBledu`           | `String?`               | Komunikat błędu                       |

### Powiązanie z bazą Room

Model wykorzystuje dane z encji:

- `SesjaTreningowa` – identyfikator, daty rozpoczęcia i zakończenia treningów.
- `CwiczenieWSesji` – powiązanie ćwiczeń z treningami.
- `SeriaCwiczenia` – liczba powtórzeń, ciężar i stan ukończenia serii.

---

## 2. Model widoku planów treningowych

### Opis

Model widoku planów treningowych odpowiada za zarządzanie planami treningowymi użytkownika.

Pozwala tworzyć własne plany, przypisywać do nich ćwiczenia i ustalać docelową liczbę serii oraz powtórzeń.

### Główne zadania

- Pobieranie zapisanych planów.
- Tworzenie nowych planów treningowych.
- Edytowanie nazw i opisów planów.
- Dodawanie i usuwanie ćwiczeń z planu.
- Ustalanie kolejności ćwiczeń.
- Zapisywanie zmian w bazie Room.

### Atrybuty modelu widoku

| Atrybut                 | Typ danych               | Opis                                |
| ----------------------- | ------------------------ | ----------------------------------- |
| `planyTreningowe`       | `List<PlanTreningowy>`   | Lista dostępnych planów             |
| `wybranyPlan`           | `PlanTreningowy?`        | Aktualnie wybrany plan              |
| `cwiczeniaWPlanie`      | `List<CwiczenieWPlanie>` | Lista ćwiczeń przypisanych do planu |
| `nazwaEdytowanegoPlanu` | `String`                 | Nazwa wpisywana w formularzu        |
| `opisEdytowanegoPlanu`  | `String?`                | Opis edytowanego planu              |
| `czyTrwaZapis`          | `Boolean`                | Stan zapisywania danych             |
| `komunikatBledu`        | `String?`                | Komunikat błędu                     |

### Powiązanie z bazą Room

**PlanTreningowy**

| Pole             | Typ danych |
| ---------------- | ---------- |
| `id`             | `Long`     |
| `nazwa`          | `String`   |
| `opis`           | `String?`  |
| `dataUtworzenia` | `Long`     |

**CwiczenieWPlanie**

| Pole                      | Typ danych |
| ------------------------- | ---------- |
| `id`                      | `Long`     |
| `idPlanu`                 | `Long`     |
| `idCwiczenia`             | `Long`     |
| `kolejnosc`               | `Int`      |
| `docelowaLiczbaSerii`     | `Int`      |
| `docelowaLiczbaPowtorzen` | `Int`      |

---

## 3. Model widoku ćwiczeń

### Opis

Model widoku ćwiczeń odpowiada za obsługę biblioteki ćwiczeń oraz wyświetlanie informacji o wybranym ćwiczeniu.

Użytkownik może przeglądać ćwiczenia, filtrować je według grup mięśniowych i zapoznawać się z prawidłową techniką wykonania.

### Główne zadania

- Pobieranie katalogu ćwiczeń.
- Wyszukiwanie ćwiczeń po nazwie.
- Filtrowanie według grup mięśniowych.
- Wyświetlanie szczegółów ćwiczenia.
- Udostępnianie informacji o obrazach i filmach instruktażowych.

### Atrybuty modelu widoku

| Atrybut                 | Typ danych        | Opis                             |
| ----------------------- | ----------------- | -------------------------------- |
| `listaCwiczen`          | `List<Cwiczenie>` | Lista dostępnych ćwiczeń         |
| `frazaWyszukiwania`     | `String`          | Wpisywany tekst wyszukiwania     |
| `wybranaGrupaMiesniowa` | `String?`         | Wybrany filtr mięśni             |
| `wybraneCwiczenie`      | `Cwiczenie?`      | Aktualnie wybrane ćwiczenie      |
| `czyDostepnyFilm`       | `Boolean`         | Dostępność filmu instruktażowego |
| `czyTrwaLadowanie`      | `Boolean`         | Stan pobierania danych           |

### Powiązanie z bazą Room

**Cwiczenie**

| Pole             | Typ danych |
| ---------------- | ---------- |
| `id`             | `Long`     |
| `nazwa`          | `String`   |
| `grupaMiesniowa` | `String`   |
| `opis`           | `String`   |
| `nazwaObrazu`    | `String?`  |
| `nazwaFilmu`     | `String?`  |

---

## 4. Model widoku aktywnego treningu

### Opis

Model widoku aktywnego treningu odpowiada za zarządzanie aktualnie wykonywaną sesją treningową.

Umożliwia dodawanie serii, zapisywanie ciężarów i powtórzeń, oznaczanie wykonanych ćwiczeń oraz kontrolowanie czasu odpoczynku.

### Główne zadania

- Rozpoczynanie sesji treningowej.
- Pobieranie ćwiczeń z wybranego planu.
- Dodawanie i edytowanie serii.
- Zapisywanie ciężaru i liczby powtórzeń.
- Oznaczanie ukończonych serii.
- Odliczanie czasu przerwy.
- Kończenie treningu i zapisywanie jego wyników.

### Atrybuty modelu widoku

| Atrybut                      | Typ danych              | Opis                                  |
| ---------------------------- | ----------------------- | ------------------------------------- |
| `aktywnaSesja`               | `SesjaTreningowa?`      | Aktualnie wykonywana sesja            |
| `cwiczeniaWSesji`            | `List<CwiczenieWSesji>` | Ćwiczenia w aktualnej sesji           |
| `serieWybranegoCwiczenia`    | `List<SeriaCwiczenia>`  | Serie wybranego ćwiczenia             |
| `wprowadzanyCiezar`          | `Double?`               | Ciężar wpisany przez użytkownika      |
| `wprowadzanaLiczbaPowtorzen` | `Int?`                  | Wprowadzona liczba powtórzeń          |
| `pozostalyCzasPrzerwy`       | `Int`                   | Pozostały czas odpoczynku w sekundach |
| `czyTrwaZapis`               | `Boolean`               | Stan zapisywania danych               |
| `komunikatBledu`             | `String?`               | Komunikat błędu                       |

### Powiązanie z bazą Room

**SesjaTreningowa**

| Pole                   | Typ danych |
| ---------------------- | ---------- |
| `id`                   | `Long`     |
| `idPlanu`              | `Long?`    |
| `idLokalizacjiSilowni` | `Long?`    |
| `czasRozpoczecia`      | `Long`     |
| `czasZakonczenia`      | `Long?`    |
| `notatki`              | `String?`  |

**CwiczenieWSesji**

| Pole          | Typ danych |
| ------------- | ---------- |
| `id`          | `Long`     |
| `idSesji`     | `Long`     |
| `idCwiczenia` | `Long`     |
| `kolejnosc`   | `Int`      |
| `notatki`     | `String?`  |

**SeriaCwiczenia**

| Pole                | Typ danych |
| ------------------- | ---------- |
| `id`                | `Long`     |
| `idCwiczeniaWSesji` | `Long`     |
| `numerSerii`        | `Int`      |
| `liczbaPowtorzen`   | `Int`      |
| `ciezar`            | `Double`   |
| `czyUkonczona`      | `Boolean`  |

---

## 5. Model widoku historii treningów

### Opis

Model widoku historii treningów odpowiada za prezentowanie wcześniejszych sesji treningowych.

Pozwala użytkownikowi sprawdzić, jakie ćwiczenia wykonywał w określonym dniu oraz jakie ciężary i liczby powtórzeń osiągnął.

### Główne zadania

- Pobieranie historii treningów.
- Sortowanie sesji według dat.
- Filtrowanie treningów.
- Wyświetlanie szczegółów wybranej sesji.
- Prezentowanie wykonanych ćwiczeń i serii.

### Atrybuty modelu widoku

| Atrybut                  | Typ danych              | Opis                             |
| ------------------------ | ----------------------- | -------------------------------- |
| `historiaSesji`          | `List<SesjaTreningowa>` | Lista zapisanych treningów       |
| `wybranaSesja`           | `SesjaTreningowa?`      | Wybrany trening                  |
| `cwiczeniaWybranejSesji` | `List<CwiczenieWSesji>` | Ćwiczenia wykonane podczas sesji |
| `serieWybranejSesji`     | `List<SeriaCwiczenia>`  | Serie wykonane w wybranej sesji  |
| `dataOd`                 | `Long?`                 | Początek zakresu dat             |
| `dataDo`                 | `Long?`                 | Koniec zakresu dat               |
| `czyTrwaLadowanie`       | `Boolean`               | Stan pobierania historii         |

### Powiązanie z bazą Room

Model wykorzystuje następujące encje:

- `SesjaTreningowa` – daty rozpoczęcia i zakończenia treningów oraz notatki.
- `CwiczenieWSesji` – ćwiczenia wykonane podczas sesji.
- `SeriaCwiczenia` – ciężary, powtórzenia i numery serii.

---

## 6. Model widoku statystyk

### Opis

Model widoku statystyk odpowiada za analizowanie danych treningowych i przygotowanie informacji o postępach użytkownika.

Na podstawie zapisanych sesji i serii wylicza statystyki, które mogą być prezentowane w postaci wykresów.

### Główne zadania

- Obliczanie liczby wykonanych treningów.
- Obliczanie łącznej objętości treningowej.
- Wyznaczanie maksymalnego podniesionego ciężaru.
- Analiza postępów w wybranym ćwiczeniu.
- Przygotowywanie danych do wykresów.
- Filtrowanie wyników według dat.

### Atrybuty modelu widoku

| Atrybut                | Typ danych           | Opis                                  |
| ---------------------- | -------------------- | ------------------------------------- |
| `liczbaTreningow`      | `Int`                | Liczba ukończonych treningów          |
| `lacznaObjetosc`       | `Double`             | Suma objętości treningowej            |
| `maksymalnyCiezar`     | `Double?`            | Największy osiągnięty ciężar          |
| `idWybranegoCwiczenia` | `Long?`              | Identyfikator analizowanego ćwiczenia |
| `dataOd`               | `Long?`              | Początek zakresu analizy              |
| `dataDo`               | `Long?`              | Koniec zakresu analizy                |
| `punktyWykresu`        | `List<PunktPostepu>` | Dane do przedstawienia na wykresie    |
| `czyTrwaLadowanie`     | `Boolean`            | Stan wykonywania obliczeń             |

Pomocniczy model `PunktPostepu` zawiera:

| Atrybut   | Typ danych |
| --------- | ---------- |
| `data`    | `Long`     |
| `wartosc` | `Double`   |

### Powiązanie z bazą Room

Model korzysta z danych zapisanych w:

- `SeriaCwiczenia` – ciężar, liczba powtórzeń i stan ukończenia.
- `CwiczenieWSesji` – powiązanie serii z ćwiczeniami.
- `SesjaTreningowa` – daty treningów.

Wartości statystyczne są obliczane na podstawie tych danych i nie wymagają osobnych tabel.

---

## 7. Model widoku zdjęć postępów

### Opis

Model widoku zdjęć postępów odpowiada za obsługę galerii fotografii przedstawiających zmiany sylwetki użytkownika.

Umożliwia dodawanie zdjęć wykonanych aparatem telefonu oraz zapisywanie informacji dotyczących daty, masy ciała i notatek.

### Główne zadania

- Pobieranie zapisanych zdjęć.
- Dodawanie nowych fotografii.
- Zapisywanie identyfikatora pliku zdjęcia.
- Przypisywanie dat i notatek.
- Usuwanie zdjęć z galerii.
- Udostępnianie fotografii do porównania.

### Atrybuty modelu widoku

| Atrybut           | Typ danych              | Opis                                 |
| ----------------- | ----------------------- | ------------------------------------ |
| `zdjeciaPostepow` | `List<ZdjeciePostepow>` | Lista zapisanych zdjęć               |
| `wybraneZdjecie`  | `ZdjeciePostepow?`      | Aktualnie wybrane zdjęcie            |
| `noweUriZdjecia`  | `String?`               | URI nowej fotografii                 |
| `nowaMasaCiala`   | `Double?`               | Masa ciała podczas dodawania zdjęcia |
| `noweNotatki`     | `String?`               | Opis fotografii                      |
| `czyTrwaZapis`    | `Boolean`               | Stan zapisywania danych              |
| `komunikatBledu`  | `String?`               | Komunikat błędu                      |

### Powiązanie z bazą Room

**ZdjeciePostepow**

| Pole            | Typ danych |
| --------------- | ---------- |
| `id`            | `Long`     |
| `uriZdjecia`    | `String`   |
| `dataWykonania` | `Long`     |
| `masaCiala`     | `Double?`  |
| `notatki`       | `String?`  |

---

## 8. Model widoku siłowni

### Opis

Model widoku siłowni odpowiada za zarządzanie lokalizacjami miejsc treningowych oraz współpracę z funkcjami geolokalizacji urządzenia.

Umożliwia wyświetlanie siłowni na mapie i zapisywanie ulubionych lokalizacji.

### Główne zadania

- Pobieranie zapisanych lokalizacji siłowni.
- Dodawanie nowych miejsc treningowych.
- Oznaczanie ulubionych siłowni.
- Udostępnianie współrzędnych do wyświetlenia na mapie.
- Obsługa informacji o położeniu użytkownika.
- Wybieranie miejsca wykonywanego treningu.

### Atrybuty modelu widoku

| Atrybut                   | Typ danych                 | Opis                               |
| ------------------------- | -------------------------- | ---------------------------------- |
| `lokalizacjeSilowni`      | `List<LokalizacjaSilowni>` | Lista zapisanych siłowni           |
| `wybranaSilownia`         | `LokalizacjaSilowni?`      | Aktualnie wybrana siłownia         |
| `szerokoscUzytkownika`    | `Double?`                  | Szerokość geograficzna użytkownika |
| `dlugoscUzytkownika`      | `Double?`                  | Długość geograficzna użytkownika   |
| `czyMaZgodeNaLokalizacje` | `Boolean`                  | Stan uprawnienia lokalizacyjnego   |
| `komunikatBledu`          | `String?`                  | Komunikat błędu lokalizacji        |

### Powiązanie z bazą Room

**LokalizacjaSilowni**

| Pole                    | Typ danych |
| ----------------------- | ---------- |
| `id`                    | `Long`     |
| `nazwa`                 | `String`   |
| `szerokoscGeograficzna` | `Double`   |
| `dlugoscGeograficzna`   | `Double`   |
| `adres`                 | `String?`  |
| `czyUlubiona`           | `Boolean`  |

---

## 9. Model widoku profilu

### Opis

Model widoku profilu odpowiada za zarządzanie podstawowymi informacjami o użytkowniku aplikacji.

Umożliwia odczytywanie i edytowanie danych osobowych oraz określanie celu treningowego.

### Główne zadania

- Pobieranie informacji o użytkowniku.
- Edytowanie imienia.
- Aktualizowanie masy ciała.
- Zapisywanie wzrostu.
- Określanie celu treningowego.
- Walidacja danych przed ich zapisaniem.
- Aktualizowanie profilu w lokalnej bazie Room.

### Atrybuty modelu widoku

| Atrybut                  | Typ danych           | Opis                        |
| ------------------------ | -------------------- | --------------------------- |
| `profilUzytkownika`      | `ProfilUzytkownika?` | Dane użytkownika            |
| `edytowaneImie`          | `String`             | Imię wpisywane w formularzu |
| `edytowanaMasaCiala`     | `Double?`            | Aktualizowana masa ciała    |
| `edytowanyWzrost`        | `Int?`               | Wzrost użytkownika          |
| `edytowanyCelTreningowy` | `String?`            | Cel treningowy              |
| `czyTrwaZapis`           | `Boolean`            | Stan zapisywania danych     |
| `komunikatBledu`         | `String?`            | Komunikat błędu             |

### Powiązanie z bazą Room

**ProfilUzytkownika**

| Pole             | Typ danych |
| ---------------- | ---------- |
| `id`             | `Long`     |
| `imie`           | `String`   |
| `masaCiala`      | `Double?`  |
| `wzrost`         | `Int?`     |
| `celTreningowy`  | `String?`  |
| `dataUtworzenia` | `Long`     |

---
