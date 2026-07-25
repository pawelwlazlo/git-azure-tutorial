# On-screen script

## Setup — przykład tekstu podczas pokazywania

Teraz otwieram ustawienia Git-a i konfiguruję podstawowe dane użytkownika. To są rzeczy, które powinny być ustawione od początku, bo potem trafiają do historii commitów i stają się częścią pracy zespołowej.

Używam teraz `Control Alt S`, żeby wejść do ustawień IntelliJ. Następnie przechodzę do sekcji Git, gdzie mogę sprawdzić, czy IDE poprawnie widzi zainstalowanego Git-a.

Teraz pokażę też terminal, żeby było jasne, jaka operacja dzieje się pod spodem. IntelliJ jest tutaj bardzo wygodne, ale dobrze wiedzieć, jaka komenda Git odpowiada za konkretną akcję.

## Basics — przykład tekstu podczas pokazywania

Używam `Alt 9`, żeby otworzyć okno Git. Tutaj mogę przejrzeć lokalne zmiany, historię commitów i bieżący branch bez wychodzenia z IDE.

Teraz zaznaczam tylko część zmian do commita. To ważne, bo profesjonalny workflow nie polega na wrzucaniu wszystkiego do jednego dużego commita, tylko na grupowaniu zmian logicznie.

## Branche — przykład tekstu podczas pokazywania

Teraz tworzę nowy branch pod konkretną zmianę. Chcę, żeby każdy branch miał czytelny cel i sensowną nazwę, bo potem taka nazwa pojawia się w Pull Requestach i historii repozytorium.

Pokażę to najpierw z poziomu IntelliJ, a za chwilę porównam z terminalem. Dzięki temu zobaczysz, że to nie są dwa różne światy, tylko dwa interfejsy do tego samego mechanizmu.

## Konflikty — przykład tekstu podczas pokazywania

W tym miejscu celowo doprowadzam do konfliktu, żeby pokazać, jak wygląda jego rozwiązanie bez zgadywania. Konflikt nie oznacza, że Git się zepsuł. To po prostu informacja, że dwie zmiany dotykają tego samego miejsca i trzeba świadomie wybrać wynik końcowy.

Teraz otwieram narzędzie merge w IntelliJ i przechodzę przez różnice krok po kroku. Jeśli będzie to pomocne, pokażę ten sam konflikt również w Meld.

## Azure DevOps — przykład tekstu podczas pokazywania

W tym momencie lokalna praca jest gotowa, więc przechodzimy do Azure DevOps. Tutaj branch zaczyna żyć w kontekście zespołu — pojawiają się reviewerzy, polityki i walidacja builda.

Teraz otwieram Pull Request i sprawdzam, czy opis, zakres zmian i branch docelowy są poprawne. To jest dobry moment, żeby pokazać, że profesjonalny workflow to nie tylko napisanie kodu, ale też czytelne przekazanie intencji zmiany.
