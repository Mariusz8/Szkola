# 🎓 SYSTEM ZARZĄDZANIA UCZNIAMI

Aplikacja desktopowa stworzona w technologii **C# / WPF (.NET 10)**, służąca do zarządzania listą uczniów oraz ich podziałem na grupy szkolne.

Program umożliwia wczytywanie danych z plików tekstowych, automatyczne tworzenie grup, sortowanie uczniów oraz zapisywanie uporządkowanych danych do plików.

---

## 🛠️ TECHNOLOGIE

- **C#** – język programowania
- **WPF** – tworzenie interfejsu graficznego
- **XAML** – projektowanie widoków aplikacji
- **.NET 10** – platforma uruchomieniowa
- **LINQ** – sortowanie i przetwarzanie danych
- **ObservableCollection** – dynamiczne przechowywanie danych wyświetlanych w tabeli
- **System.IO** – obsługa plików i katalogów

---

## ✨ FUNKCJONALNOŚCI

### 📥 Wczytywanie danych

- Odczytywanie danych uczniów z pliku `dane.txt`.
- Automatyczne tworzenie obiektów uczniów.
- Grupowanie uczniów według przypisanej grupy.
- Automatyczne tworzenie nowych grup.
- Sprawdzanie poprawności rekordów.
- Zliczanie poprawnych i błędnych wpisów.
- Wyświetlanie komunikatów o wyniku wczytywania.

### 🔃 Sortowanie

- Sortowanie uczniów alfabetycznie według nazwiska.
- Sortowanie według imienia w przypadku identycznych nazwisk.
- Ignorowanie wielkości liter podczas sortowania.
- Sortowanie grup według numerów.
- Dodatkowe sortowanie grup według nazwy.
- Automatyczne odświeżanie tabeli po sortowaniu.

### 💾 Zapisywanie danych

Program zapisuje dane do dwóch osobnych plików:

- `uczniowie.txt` – lista wszystkich uczniów.
- `grupa.txt` – lista uczniów z podziałem na grupy.

Pliki zapisywane są w kodowaniu UTF-8.

### 🖥️ Interfejs graficzny

- Czytelna tabela uczniów.
- Kolumny: imię, nazwisko, numer, grupa.
- Przycisk wczytywania danych.
- Przycisk sortowania.
- Przycisk zapisywania danych.
- Licznik aktualnej liczby uczniów.
- Panel wyświetlający status aplikacji.
- Komunikaty informujące o błędach i wykonanych operacjach.

---

## 📂 STRUKTURA PROJEKTU

```text
WpfSzkola/
│
├── dane/
│   ├── dane.txt
│   ├── uczniowie.txt
│   └── grupa.txt
│
├── MainWindow.xaml
├── MainWindow.xaml.cs
├── App.xaml
├── App.xaml.cs
│
└── WpfSzkola.csproj
