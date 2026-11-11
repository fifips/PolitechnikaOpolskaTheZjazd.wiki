
# Zadania

Zadania wystawiamy wspólnie - wspólnie decydujemy, czy zadanie jest potrzebne, czy wpada do sprintu, ile ma punktów ECTS, etc.
Każde zadanie powinno zaczynać się od wyróżnika [WYRÓŻNIK], aby łatwo było zauważyć, czy chodzi o postać, planszę, grafiki etc.
Zadania muszą mieć labelki: US (user story), punkty ECTS, numer sprintu. Przykładowo: SPRINT1, US-5, 6.
Zadanie jest zakończone jeśli powiązany Pull Request jest zamknięty.
Poprawa źle wykonanego zadania powinna zostać zrobiona na nowym issue.

# Pull Requests

Pracujemy na branchach, branche nazywajmy wg wzoru "{imię}/{nr issue}{treść issue}" - np. agata/#6_stworzenie_szkieletu_kampusu
Zakończoną pracę wystawiamy do review w formie Pull Request. Przypisujemy dowolnego reviewera z zespołu.
Każdy pull request musi zawierać odnośnik do issue które zamyka w formie "Closes #..."

# Review & Merge

Za proces review i merge odpowiedzialny jest reviewer, jeśli zmiana zostaje zaakceptowana to reviewer może od razu zmerdżować zmianę do main.
Reviewer powinien odpalic zmianę lokalnie i potwierdzić, że zadanie zostało wykonane zgodnie z oczekiwaniami.
Reviewer powinien też sprawdzić czy kod zgadza się z naszymi zasadami pisania kodu (poniżej).

# Testowanie regresji

W danym tygodniu lub sprincie, jedna osoba jest wyznaczona na testera. Do obowiązków tej osoby należy zaciągnięcie głównego brancha repozytorium, odpalenie gry i sprawdzenie, czy wprowadzone zmiany nie spowodowały błędów. Jeśli po wmerdżowaniu jakiejś zmiany nastąpiła regesja, tester powinien wycofać zmianę z main i zwrócić do dewelopera do poprawki.

# Zasady pisania kodu

Zgodnie z https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/identifier-names

- PascalCase dla klas i metod tych klas, camelCase dla argumentów i zmiennych; _nazwa dla prywatnych.
- Interfejs zawsze zaczyna się od I, atrybut kończy się na Attribute
- nazwy muszą być zgodne z tym, czym dany obiekt jest lub co robi; lepsza dłuższa lecz opisowa nazwa niż zbyt krótka, ale lepsza krótka niż zbyt długa.
- nie używamy skrótów w nazwach
- komentarze mile widziane

Przykład:
```c#
public class MojaKlasa {
    public void MojaMetoda(int argumentFunkcji){
        string zmiennaJakas = "";
}
    private void _PrywatnaMetoda(string argumentPewien){
        int zmiennaLokalna = 0;
}

}

```
