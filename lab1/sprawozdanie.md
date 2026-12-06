Link do repozytorium: https://github.com/JustJackieJack/Tdst

**Claude Code · Claude Sonnet 5 · High**

## 1. Zlecenie i granice

Na początku poprosiłem agenta o przeczytanie `CLAUDE.md`, `README.md` oraz `lab-1-assignment.md` — zawierały one kluczowe informacje o projekcie oraz ogólne zasady pracy. Następnie agent przejrzał projekt i kod.

Kolejnym etapem było ustalenie kroków działania: jaki plik zostanie wczytany, jaki kod zostanie uruchomiony, gdzie zostanie zapisany wynikowy plik oraz czy tworzyć `.venv`. Poprosiłem agenta także o przygotowanie planu przed wykonaniem.

## 2. Jak powstał raport

Raport powstał poprzez uruchomienie przez agenta komendy:

```bash
/home/shared/Projects/Tdst/lab1/.venv/bin/python3 describe_data.py --data data/exercise.csv --out results/exercise-summary.json
```

Nietypowa ścieżka projektu wynika z tego, że w moim środowisku agent działa na osobnym koncie użytkownika z ograniczonymi uprawnieniami — wszystkie pliki, do których agent ma mieć dostęp, muszą znajdować się w odpowiednim, współdzielonym folderze.

Komenda zawierała wcześniej określone parametry pliku wejściowego i wyjściowego. Wykonanie zakończyło się sukcesem i wygenerowaniem raportu [results/exercise-summary.json](results/exercise-summary.json).

Po przejrzeniu raportu liczebności (`total_messages: 8`, `ham: 5`, `spam: 3` — stan przed zmianą etykiety w etapie 2) zgadzały się z ręcznym przeliczeniem etykiet w `data/exercise.csv`.

## 3. Wyjaśniony fragment

Poprosiłem agenta o wyjaśnienie pliku `describe_data.py`. Po przeanalizowaniu opisałem własnymi słowami, jak rozumiem działanie programu. Agent poprawił mnie w kilku kwestiach, co wynikało z użytych przez mnie skrótów myślowych, a nie z błędów w rozumowaniu.

Dodatkowo podałem trzy scenariusze wraz z opisem, jak moim zdaniem zachowa się program w każdym przypadku, z czym agent się zgodził.

## 4. Test

```bash
/home/shared/Projects/Tdst/lab1/.venv/bin/python3 -m unittest discover -s tests -v
```

```
test_cli_writes_expected_counts (test_report.ReportTest.test_cli_writes_expected_counts)
The CLI saves a report for the intended input with counts 3 / 2 / 1. ... ok

----------------------------------------------------------------------
Ran 1 test in 0.042s

OK
```

Test był elementem wcześniej zaakceptowanego planu wykonania (obok uruchomienia skryptu i odczytu raportu). Po wygenerowaniu raportu agent uruchomił test, który przeszedł pomyślnie — status `OK`, kod wyjścia 0.

## 5. Etap 2 — zmiana etykiety

Poprosiłem agenta o zmianę etykiety wiadomości `exercise-008` z `ham` na `spam`. Agent wykonał tę zmianę. Przed uruchomieniem podałem przewidywane nowe liczebności; wynik po ponownym uruchomieniu raportu był zgodny z przewidywaniem.

| | przed zmianą | po zmianie |
|---|---|---|
| ham | 5 | 4 |
| spam | 3 | 4 |
| total | 8 | 8 |

Podczas edycji etykiety agent popełnił błąd: przy ręcznym przepisywaniu kontekstu usunął spację w linii podpisu jednej z nietkniętych wiadomości (błąd narzędzia edycji, nie błąd w danych czy w skrypcie). Po zapytaniu o przyczynę ustaliłem, że wynikało to z niedokładnego odtworzenia fragmentu tekstu z pamięci, a nie z kopiowania go bezpośrednio z pliku. Błąd został wykryty poprzez porównanie na poziomie bajtów/sumy kontrolnej i poprawiony — pozostała, jedyna rzeczywista zmiana w pliku to etykieta `exercise-008`.
