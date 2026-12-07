# 🎓 System Zarządzania Uczniami

Aplikacja desktopowa stworzona w technologii C# oraz WPF (.NET 10), umożliwiająca wczytywanie, sortowanie i zapisywanie danych uczniów z podziałem na grupy szkolne.

Projekt pozwala na wygodne zarządzanie listą uczniów za pomocą prostego i czytelnego interfejsu graficznego.

📸 Opis projektu
Aplikacja została zaprojektowana z myślą o szybkim i intuicyjnym zarządzaniu danymi uczniów.

Główne możliwości programu
Wczytywanie danych uczniów z pliku tekstowego.

Automatyczne przypisywanie uczniów do odpowiednich grup.

Wykrywanie niepoprawnych rekordów podczas wczytywania.

Sortowanie uczniów alfabetycznie według nazwiska i imienia.

Sortowanie grup według numerów.

Wyświetlanie danych w tabeli.

Zapisywanie wszystkich uczniów do osobnego pliku.

Zapisywanie danych z podziałem na grupy.

Automatyczne wyszukiwanie folderu z danymi.

🛠️ Technologie
Technologia

Zastosowanie

C#

Logika aplikacji

WPF

Interfejs graficzny

XAML

Projektowanie interfejsu

.NET 10

Platforma uruchomieniowa

LINQ

Sortowanie i filtrowanie danych

ObservableCollection

Dynamiczna obsługa danych w tabeli

System.IO

Odczyt i zapis plików

UTF-8

Kodowanie plików tekstowych

🖥️ Interfejs aplikacji
Interfejs składa się z kilku głównych elementów:

Nagłówek – nazwa programu oraz krótki opis.

Wczytaj dane – przycisk odpowiedzialny za odczyt danych z pliku.

Sortuj – uruchamia sortowanie uczniów oraz grup.

Zapisz do plików – zapisuje dane do dwóch plików tekstowych.

Tabela uczniów – prezentuje imię, nazwisko, numer oraz grupę każdego ucznia.

Panel informacyjny – wyświetla aktualną liczbę uczniów i status operacji.

⚙️ Funkcjonalności
1. Wczytywanie danych
Program odczytuje dane z pliku:

dane/dane.txt

Każdy rekord powinien zawierać cztery wartości oddzielone spacjami:


text
Imię Nazwisko Numer Grupa
Przykładowe dane:


text
Jan Kowalski 1 1A
Anna Nowak 2 1A
Piotr Wiśniewski 3 2B
Maria Wójcik 4 2B
Adam Kamiński 5 3C
Podczas wczytywania:

Program sprawdza poprawność struktury każdego rekordu.

Weryfikuje, czy numer ucznia jest prawidłową liczbą całkowitą.

Tworzy obiekty uczniów.

Automatycznie tworzy grupy, jeśli jeszcze nie istnieją.

Przypisuje uczniów do odpowiednich grup.

Zlicza poprawne i błędne rekordy.

Po zakończeniu wyświetlany jest komunikat zawierający liczbę poprawnie wczytanych uczniów oraz błędnych rekordów.

2. Sortowanie uczniów i grup
Sortowanie odbywa się dwuetapowo.

Sortowanie uczniów:

Alfabetycznie według nazwiska.

Przy identycznym nazwisku według imienia.

Bez rozróżniania wielkości liter.

Sortowanie grup:

Według numeru grupy od najmniejszego do największego.

Przy takim samym numerze dodatkowo według nazwy grupy.

Numer grupy jest automatycznie odczytywany z nazwy grupy na podstawie pierwszej występującej sekwencji cyfr.

Po zakończeniu sortowania tabela zostaje zaktualizowana.

3. Zapisywanie danych
Program zapisuje dane do dwóch osobnych plików tekstowych w folderze dane.

Plik uczniowie.txt

Zawiera wszystkich uczniów w aktualnej kolejności:


text
Jan Kowalski 1 1A
Anna Nowak 2 1A
Piotr Wiśniewski 3 2B
Plik grupa.txt

Zawiera uczniów z podziałem na grupy wraz z liczbą osób w każdej grupie:


text
========== GRUPA 1A ==========
Liczba uczniów: 2
Jan Kowalski 1 1A
Anna Nowak 2 1A

========== GRUPA 2B ==========
Liczba uczniów: 1
Piotr Wiśniewski 3 2B
Pliki zapisywane są z wykorzystaniem kodowania UTF-8, co zapewnia prawidłowe wyświetlanie polskich znaków.

📁 Struktura projektu

text
WpfSzkola/
│
├── dane/
│   ├── dane.txt          # Plik wejściowy z danymi uczniów
│   ├── uczniowie.txt     # Zapis wszystkich uczniów
│   └── grupa.txt         # Zapis uczniów z podziałem na grupy
│
├── MainWindow.xaml       # Interfejs graficzny
├── MainWindow.xaml.cs    # Logika aplikacji
├── App.xaml              # Konfiguracja aplikacji WPF
├── App.xaml.cs           # Punkt wejścia aplikacji
│
└── WpfSzkola.csproj      # Konfiguracja projektu .NET
Folder dane jest automatycznie tworzony przez program, jeśli nie zostanie znaleziony.

🚀 Uruchomienie projektu
Wymagania
Do uruchomienia projektu potrzebne są:

System Windows.

.NET 10 SDK.

Visual Studio 2022 lub nowsze z obsługą WPF albo inny edytor obsługujący projekty .NET.

Instalacja i uruchomienie
1. Sklonuj repozytorium:


bash
git clone ADRES_REPOZYTORIUM
2. Przejdź do katalogu projektu:


bash
cd WpfSzkola
3. Przywróć zależności:


bash
dotnet restore
4. Uruchom aplikację:


bash
dotnet run
Możesz również otworzyć plik .csproj lub rozwiązanie projektu w Visual Studio i uruchomić aplikację przyciskiem Start.

🧠 Architektura i organizacja kodu
Projekt wykorzystuje podział na klasy odpowiedzialne za poszczególne elementy działania aplikacji.

Klasa Uczen
Reprezentuje pojedynczego ucznia.

Przechowuje:

Imie – imię ucznia.

Nazwisko – nazwisko ucznia.

Numer – numer ucznia.

Grupa – nazwa grupy, do której należy uczeń.

Metoda Zapisz() zwraca dane ucznia w postaci tekstowej, gotowej do zapisania w pliku.

Klasa Grupa
Odpowiada za przechowywanie i zarządzanie uczniami należącymi do konkretnej grupy.

Zawiera:

Nazwę grupy.

Listę uczniów.

Metodę PobierzNumerGrupy().

Metodę DodajUcznia().

Metodę SortujUczniow().

Klasa MainWindow
Główna klasa aplikacji odpowiedzialna za:

Obsługę zdarzeń przycisków.

Wczytywanie danych z plików.

Tworzenie i zarządzanie grupami.

Sortowanie danych.

Zapisywanie wyników.

Aktualizowanie interfejsu użytkownika.

🛡️ Obsługa błędów
Aplikacja posiada podstawową obsługę błędów, dzięki której użytkownik otrzymuje komunikaty w przypadku:

Braku pliku wejściowego.

Niepoprawnego formatu rekordu.

Nieprawidłowego numeru ucznia.

Błędów podczas odczytu plików.

Błędów podczas zapisywania danych.

Próby sortowania bez wcześniejszego wczytania danych.

Próby zapisania pustej listy uczniów.

🎯 Cel projektu
Celem projektu było stworzenie aplikacji desktopowej umożliwiającej praktyczne wykorzystanie:

Programowania obiektowego w języku C#.

Tworzenia interfejsów graficznych w technologii WPF.

Obsługi plików tekstowych.

Kolekcji i list obiektów.

Sortowania danych przy użyciu LINQ.

Obsługi zdarzeń i komunikatów użytkownika.

Organizacji danych w strukturach grupowych.

👨‍💻 Autor
Projekt wykonany w ramach nauki programowania w języku C# oraz technologii WPF.

Technologie: C# | WPF | XAML | .NET 10

Projekt: System Zarządzania Uczniami
