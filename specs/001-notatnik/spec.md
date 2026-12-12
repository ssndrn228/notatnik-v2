# Specyfikacja: Notatnik

## 1. Cel

Celem projektu jest stworzenie prostego programu do zapisywania i przeglądania notatek. Program ma umożliwiać szybkie zapisywanie informacji oraz powracanie do nich po ponownym uruchomieniu.

## 2. Dla kogo

Program jest przeznaczony dla jednej osoby korzystającej z jednego komputera. Użytkownik zapisuje krótkie notatki w języku polskim.

## 3. Co robi

1. Umożliwia wpisanie tytułu i treści notatki.
2. Umożliwia zapisanie notatki, jeśli jej tytuł nie jest pusty.
3. Wyświetla listę zapisanych notatek od najnowszej do najstarszej.
4. Zapisuje notatki w jednym pliku w formacie Markdown.
5. Zachowuje zapisane notatki po zamknięciu programu.
6. Wyświetla poprawnie polskie znaki.
7. Wyświetla komunikaty o błędach w języku polskim.

## 4. Czego nie robi

- Nie wymaga połączenia z internetem.
- Nie wysyła danych poza komputer użytkownika.
- Nie korzysta z dodatkowych bibliotek.
- Nie umożliwia wyszukiwania notatek w tej wersji.
- Nie umożliwia synchronizacji notatek między urządzeniami.

## 5. Kryteria akceptacji

**K1. Polskie znaki**

Kiedy użytkownik zapisze notatkę zawierającą polskie znaki, to znaki będą poprawnie wyświetlane w pliku i na liście notatek.

Sprawdzenie: zapisać notatkę z tytułem „Zażółć gęślą jaźń” i sprawdzić jej wygląd w pliku oraz programie.

**K2. Aktualność listy**

Kiedy użytkownik zapisze nową notatkę, to lista zostanie zaktualizowana i pokaże tę notatkę na górze.

Sprawdzenie: zapisać nową notatkę i sprawdzić listę bez ponownego uruchamiania programu.

**K3. Pusta notatka**

Kiedy użytkownik pozostawi pusty tytuł, to przycisk zapisu będzie nieaktywny i notatka nie zostanie zapisana.

Sprawdzenie: pozostawić pole tytułu puste, sprawdzić stan przycisku i zawartość pliku.

**K4. Ponowne uruchomienie**

Kiedy użytkownik zamknie program i uruchomi go ponownie, to wcześniej zapisane notatki będą nadal widoczne na liście.

Sprawdzenie: zapisać notatkę, zamknąć program, uruchomić go ponownie i sprawdzić listę.

**K5. Czas uruchamiania**

Kiedy użytkownik uruchomi program, to program będzie gotowy do użycia w czasie krótszym niż dwie sekundy.

Sprawdzenie: zmierzyć czas od uruchomienia programu do wyświetlenia gotowego interfejsu.

## 6. Do ustalenia

- [DO USTALENIA] Czy lista ma być aktualizowana również po zmianie pliku poza programem?
- [DO USTALENIA] Jak dokładnie ma wyglądać pojedynczy wpis w pliku Markdown?
- [DO USTALENIA] Jakie zachowanie oznacza bezpieczny zapis i co ma się stać, gdy zapis się nie powiedzie?

