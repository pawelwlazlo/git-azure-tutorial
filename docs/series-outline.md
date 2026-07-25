# Series outline

## Cel serii

Stworzyć praktyczny tutorial dla developerów pokazujący realny workflow pracy z Git i Azure DevOps w projekcie Java/Spring Boot, z naciskiem na IntelliJ IDEA jako główne narzędzie codziennej pracy.

## Odbiorca

- developer Java / Spring Boot
- osoba pracująca na Windows
- osoba znająca podstawy developmentu, ale chcąca uporządkować Git workflow
- zespół pracujący z Pull Requestami i code review

## Główna narracja

Nie robimy akademickiego przeglądu komend Git. Budujemy małą aplikację Spring Boot i przy okazji przechodzimy przez workflow, który developer realnie wykonuje w pracy: setup, commitowanie, branche, synchronizacja, konflikty, PR i merge do głównej gałęzi.

## Odcinek 1 — Setup środowiska

### Zakres

- instalacja Git na Windows
- konfiguracja Git for Windows
- konfiguracja user.name i user.email
- line endings na Windows
- domyślny branch name
- konfiguracja Meld jako diff / merge tool
- integracja z Visual Studio Code
- integracja z IntelliJ IDEA Ultimate
- krótki przegląd terminala Git Bash vs terminal w IntelliJ

### Efekt końcowy

Po tym odcinku widz ma gotowe środowisko do pracy.

## Odcinek 2 — Git basics

### Zakres

- init / clone
- status
- add
- commit
- log
- diff
- restore
- stash
- .gitignore dla Java / IntelliJ / Windows
- dobre wiadomości commitów

### Efekt końcowy

Widz rozumie lokalną pracę z repozytorium.

## Odcinek 3 — Branching w praktyce

### Zakres

- utworzenie feature branch
- praca na branchu w IntelliJ
- porównanie z terminalem
- commitowanie małych zmian
- push brancha
- aktualizacja brancha z main
- branch naming

### Efekt końcowy

Widz rozumie codzienny flow pracy na branchach.

## Odcinek 4 — Merge, rebase, konflikty

### Zakres

- czym różni się merge od rebase
- kiedy użyć merge
- kiedy użyć rebase
- konflikt w kodzie Java
- konflikt w `application.yml`
- konflikt w `pom.xml`
- rozwiązywanie w IntelliJ
- rozwiązywanie w Meld

### Efekt końcowy

Widz umie bez paniki rozwiązać typowe konflikty.

## Odcinek 5 — Azure DevOps workflow

### Zakres

- utworzenie repo w Azure DevOps
- import lub push projektu
- branch policies
- pull request
- reviewerzy
- komentarze i poprawki
- merge strategy
- build validation
- powiązanie brancha z work itemem

### Efekt końcowy

Widz rozumie zespołowy workflow developerski.

## Odcinek 6 — End-to-end demo

### Zakres

- start projektu Spring Boot
- pierwszy endpoint
- kolejna zmiana na branchu
- refactor
- konflikt
- PR
- review fix
- merge do main

### Efekt końcowy

Widz widzi całość jako jeden spójny proces.
