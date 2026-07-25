# Spring Boot demo plan

## Cel projektu demo

Zbudować bardzo prostą aplikację Spring Boot, która pozwoli naturalnie pokazać pełen workflow Git i Azure DevOps.

## Założenia

- Java 21
- Spring Boot
- Maven
- jeden prosty moduł
- kilka endpointów REST
- prosta struktura pakietów

## Proponowany zakres funkcjonalny

### Etap 1

- wygenerowanie projektu Spring Boot
- endpoint `GET /api/hello`
- pierwszy commit

### Etap 2

- endpoint `GET /api/info`
- dodanie prostego serwisu
- kolejny commit

### Etap 3

- feature branch `feature/customers-endpoint`
- endpoint `GET /api/customers`
- zwracanie statycznej listy

### Etap 4

- drugi branch z równoległą zmianą
- modyfikacja tych samych plików
- przygotowanie konfliktu

### Etap 5

- merge
- rebase
- rozwiązanie konfliktu

### Etap 6

- PR do `main`
- poprawka po review
- final merge

## Struktura pakietów

- `controller`
- `service`
- `model`

## Dobre miejsca do pokazania konfliktów

- `HelloController.java`
- `application.yml`
- `pom.xml`

## Dlaczego to działa dydaktycznie

Projekt jest wystarczająco mały, żeby nie odciągać uwagi od Git workflow, ale wystarczająco realistyczny, żeby pokazać codzienną pracę developera Java.
