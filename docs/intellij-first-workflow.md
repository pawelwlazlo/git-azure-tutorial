# IntelliJ-first workflow

## Główna decyzja dydaktyczna

Terminal pokazujesz jako ważne źródło prawdy i narzędzie awaryjne, ale główny workflow prowadzisz w IntelliJ IDEA. To najlepiej pasuje do Twojej realnej pracy i będzie bardziej autentyczne.

## Jak to komunikować widzowi

Powiedz wprost na początku serii:

> Będę pokazywał również komendy Git w terminalu, bo warto je rozumieć. Ale mój codzienny workflow jest oparty głównie o IntelliJ IDEA i to właśnie ten sposób pracy będzie tutaj dominował.

## Co pokazywać głównie w IntelliJ

- commit i amend
- podgląd diffów
- log i historia
- tworzenie branchy
- checkout / switch branch
- merge branchy
- rebase na `main`
- rozwiązywanie konfliktów
- interactive staging, jeśli chcesz pokazać świadome commitowanie
- push i pull
- cherry-pick jako bonus

## Co pokazywać równolegle w terminalu

- `git status`
- `git log --oneline --graph --decorate`
- `git branch`
- `git checkout` lub `git switch`
- `git merge`
- `git rebase`
- `git stash`

## Idealna struktura każdego dema

1. Pokaż operację w IntelliJ.
2. Nazwij skrót klawiszowy na głos.
3. Krótko pokaż równoważną komendę w terminalu.
4. Wytłumacz, kiedy terminal jest wygodniejszy.

## Skróty jako część narracji

Skoro naturalnie mówisz skróty na głos, zrób z tego znak rozpoznawczy serii.

Przykład stylu:

- `Control Alt S` — otwieram ustawienia
- `Alt 9` — otwieram okno Git
- `Control K` — commit
- `Control Shift K` — push
- `Control T` — update project
- `Alt Enter` — szybkie akcje i sugestie
- `Control Shift A` — znajdź akcję po nazwie

## Złota zasada

Nie pokazuj IntelliJ jako magicznego GUI. Zawsze tłumacz, jaką operację Git pod spodem wykonujesz. Wtedy widz uczy się workflow, a nie tylko klikania.
