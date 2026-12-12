# Notatnik-v2

## 1. Plik reguł

- Metoda nie może być dłuższa niż dwadzieścia linii.
- Nie zmieniaj plików, o które nie było prośby.
- Wszystkie pliki w UTF-8.

## 2. Specyfikacja

- Kiedy tytuł notatki jest pusty, zapisanie notatki nie jest możliwe.
- Notatki są wyświetlane od najnowszej do najstarszej.
- Program uruchamia się w czasie krótszym niż dwie sekundy.

## 3. Konstytucja

- Program nie wymaga połączenia z internetem.
- Program jest dla jednej osoby na jednym komputerze.
- Dane nigdy nie opuszczają komputera użytkownika.
- Komunikaty o błędach są po polsku.

## 4. Zapis decyzji

- Wybraliśmy Markdown zamiast JSON, ponieważ plik ma być czytelny w edytorze tekstu.
- Zrezygnowaliśmy z wyszukiwania w tej wersji, ponieważ zwiększyłoby zakres projektu.

## 5. Kryteria akceptacji

**1. Polskie znaki**

Kiedy użytkownik zapisze notatkę zawierającą polskie znaki, to znaki będą poprawnie wyświetlane w pliku i na liście notatek.

Sprawdzenie: zapisać notatkę z tytułem „Zażółć gęślą jaźń” i sprawdzić jej wygląd w pliku oraz programie.

**2. Aktualność listy**

Kiedy użytkownik zapisze nową notatkę, to lista pokaże ją na pierwszym miejscu.

Sprawdzenie: zapisać nową notatkę i sprawdzić, czy pojawiła się na górze listy.

Do ustalenia pozostaje aktualizacja listy po zmianie pliku poza programem.

**3. Bezpieczny zapis**

Nie można jeszcze określić kryterium bez decyzji, co oznacza bezpieczny zapis i jak program ma reagować na błąd zapisu.

Sprawdzenie: po ustaleniu zachowania przygotować test błędu zapisu.

**4. Pusta notatka**

Kiedy użytkownik pozostawi pusty tytuł, to notatka nie zostanie zapisana.

Sprawdzenie: pozostawić pusty tytuł, spróbować zapisać notatkę i sprawdzić, czy nie pojawił się nowy wpis.

**5. Ponowne uruchomienie**

Kiedy użytkownik zamknie program i uruchomi go ponownie, to wcześniej zapisane notatki będą nadal dostępne.

Sprawdzenie: zapisać notatkę, zamknąć program, uruchomić go ponownie i sprawdzić listę.

## 6. Podział promptu z pokazu na cztery pliki

Prompt z pokazu dotyczył aplikacji Fiszki.

**Konstytucja**
- Stały stos technologiczny: C#, .NET 8, WPF i Windows.
- Zakaz zmiany ustalonego stosu.
- Brak zewnętrznych pakietów NuGet, chyba że ich użycie zostanie uzasadnione.

**Specyfikacja**
- Tworzenie i usuwanie zestawów.
- Dodawanie, edytowanie i usuwanie fiszek.
- Tryb powtórek z oceną „Umiem” i „Nie umiem”.
- Zachowywanie danych po ponownym uruchomieniu.
- Wyświetlanie liczby fiszek do powtórki.
- Trzy przykładowe zestawy przy pierwszym uruchomieniu.
- Instrukcja obsługi po polsku.
- Polski interfejs z poprawnymi znakami diakrytycznymi.

**Plan**
- Wybór formatu i lokalizacji przechowywania danych.
- Ustalenie zasad porównywania odpowiedzi.
- Ustalenie odstępów między powtórkami.
- Zaplanowanie struktury kodu i wyglądu aplikacji.

**Zadania**
- Utworzenie projektu Fiszki w bieżącym katalogu.
- Implementacja wymaganych funkcji.
- Zbudowanie projektu poleceniem `dotnet build`.
- Uruchomienie aplikacji poleceniem `dotnet run`.
- Sprawdzenie działania i przygotowanie README po polsku.
- Zapisanie podjętych decyzji w `DECISIONS.md`.

W prompcie nie było osobnego pliku `spec.md`. Wymagania znajdowały się tylko w treści promptu, dlatego po zakończeniu rozmowy brakowało trwałego dokumentu opisującego oczekiwany rezultat. Niezdecydowane kwestie pozostawiono agentom, co mogło prowadzić do różnych rozwiązań.

## 7. Zdania dwuznaczne

- Program nie wymaga połączenia z internetem – konstytucja, jeśli brak internetu jest stałą zasadą projektu, lub specyfikacja, jeśli dotyczy tylko obecnej wersji.
- Komunikaty o błędach są po polsku – konstytucja, jeśli dotyczy całego programu, lub specyfikacja, jeśli dotyczy tylko jednej funkcji.

## 8. Zasada z GitHub Spec Kit

- Konstytucja ma pierwszeństwo przed zwykłymi ustaleniami projektu. Specyfikacja nie może jej łamać.
- Źródło: https://github.com/github/spec-kit/blob/main/.specify/memory/constitution.md
- Data odczytania: 01.12.2026
- Ta zasada jest przydatna, ale rozbudowane zasady zarządzania konstytucją i zatwierdzania zmian byłyby niepotrzebne w małym projekcie notatnika.
