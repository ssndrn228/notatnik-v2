## Zadanie 4.4

### 1. Cztery pliki w pętli SDD
- konstytucja.md
- spec.md
- plan.md
- tasks.md

### 2. Nazwy plików w dwóch narzędziach

**Spec Kit:**
- constitution.md
- spec.md
- plan.md
- tasks.md

**Kiro:**
- product.md, tech.md, structure.md
- requirements.md
- design.md
- tasks.md

### 3. Trzy poziomy według Birgitty Böckeler
- Spec-first – najpierw tworzymy specyfikację, a potem pracujemy z AI.
- Spec-anchored – specyfikacja pozostaje w projekcie i służy do jego dalszego rozwoju.
- Spec-as-source – specyfikacja jest głównym plikiem źródłowym, z którego generowany jest kod.

### 4. Poziom naszego projektu

Nasz notatnik jest na poziomie spec-first, ponieważ najpierw tworzymy specyfikację, a następnie wykorzystujemy ją do pracy z AI. Ma również jedną cechę poziomu spec-anchored, ponieważ spec.md pozostaje w repozytorium.

## Zadanie 4.5 – Porównanie szablonu Spec Kit

**1. User Scenarios & Testing (scenariusze użytkownika)**

Decyzja: Nie dopisywać.

Powód: Nasza specyfikacja zawiera już opis funkcji oraz kryteria akceptacji z przykładami sprawdzania. Dodatkowe scenariusze powtarzałyby te informacje.

**2. Assumptions (założenia)**

Decyzja: Nie dopisywać.

Powód: Najważniejsze założenia dotyczące użytkownika, komputera i działania programu są już opisane w sekcjach „Dla kogo” oraz „Czego nie robi”.

## Zadanie 4.6 – Porównanie planów

Plan wygenerowany przez AI zawiera trzy wymagane części:
1. Sprawdzenie zgodności z konstytucją.
2. Listę plików do utworzenia lub zmiany.
3. Kolejność wykonywania zadań wraz z kryteriami akceptacji.

AI dodało propozycje testów jednostkowych, dodatkowe pliki dokumentacji oraz nowe decyzje dotyczące lokalizacji danych i bezpiecznego zapisu.

Nie pominęło żadnej z trzech głównych części planu. Nie rozstrzygnęło jednak wszystkich kwestii oznaczonych w specyfikacji jako „Do ustalenia”.

Plan wszedł częściowo na teren specyfikacji, ponieważ zaproponował dodatkowe szczegóły, np. blokowanie zapisu po usunięciu białych znaków z tytułu. Tego wymagania nie ma w naszej specyfikacji.

## Zadanie 4.7 – Poziom drugi

Aby nasz projekt osiągnął poziom spec-anchored, specyfikacja musiałaby pozostać aktualnym dokumentem w repozytorium i być wykorzystywana przy każdej kolejnej zmianie oraz rozwijaniu programu.