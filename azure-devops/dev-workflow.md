# Azure DevOps dev workflow

## Cel

Pokazać standardowy workflow developerski od lokalnej zmiany aż do merge do głównej gałęzi.

## Flow

1. Pobierz aktualny `main`.
2. Utwórz branch funkcjonalny.
3. Wprowadź zmianę w Spring Boot.
4. Zrób sensowny commit.
5. Wypchnij branch do zdalnego repo.
6. Otwórz Pull Request w Azure DevOps.
7. Przejdź przez review.
8. Wprowadź poprawki.
9. Przejdź walidację builda.
10. Zmerguj PR zgodnie z polityką zespołu.

## Branch naming

- `feature/add-customers-endpoint`
- `bugfix/fix-hello-response`
- `chore/update-readme`

## Branch policies do pokazania

- wymagany reviewer
- build validation
- blokada bez aktualnego brancha względem `main`, jeśli zespół tak pracuje
- konwencja merge strategy

## Merge strategy

W tutorialu warto omówić trzy modele:

- merge commit
- squash merge
- rebase and fast-forward, jeśli zespół na to pozwala

Najważniejsze: nie przedstawiaj jednej strategii jako jedynej słusznej. Powiedz, że zespół powinien wybrać jedną strategię i stosować ją konsekwentnie.

## Co pokazać na ekranie

- zakładkę Repos
- branche
- Pull Request
- policies
- reviewers
- komentarze review
- status builda
- final merge

## Dobra narracja

Nie pokazujesz samego narzędzia Azure DevOps. Pokazujesz przepływ pracy zespołu developerskiego.
