
# Zadania

Zadania wystawiamy wspólnie - wspólnie decydujemy, czy zadanie jest potrzebne, czy wpada do sprintu, ile ma punktów ECTS, etc.
Każde zadanie powinno zaczynać się od wyróżnika [WYRÓŻNIK], aby łatwo było zauważyć, czy chodzi o postać, planszę, grafiki etc.
Zadania muszą mieć labelki: US (user story), punkty ECTS, numer sprintu. Przykładowo: SPRINT1, US-5, 6.
Zadanie jest zakończone jeśli powiązany Pull Request jest zamknięty.
Poprawa źle wykonanego zadania powinna zostać zrobiona na nowym issue.

# Pull Requests

Pracujemy na branchach, zakończoną pracę wystawiamy do review w formie Pull Request. Przypisujemy reviewera z zespołu.
Każdy pull request musi zawierać odnośnik do issue które zamyka w formie "Closes #..."

# Review & Merge

Za proces review i merge odpowiedzialny jest reviewer, jeśli zmiana zostaje zaakceptowana to reviewer może od razu zmerdżować zmianę do main.
Reviewer powinien odpaliś zmianę lokalnie i potwierdzić, że zadanie zostało wykonane zgodnie z oczekiwaniami.

# Testowanie regresji

W danym tygodniu lub sprincie, jedna osoba jest wyznaczona na testera. Do obowiązków tej osoby należy zaciągnięcie głównego brancha repozytorium, odpalenie gry i sprawdzenie, czy wprowadzone zmiany nie spowodowały błędów. Jeśli po wmerdżowaniu jakiejś zmiany nastąpiła regesja, tester powinien wycofać zmianę z main i zwrócić do dewelopera do poprawki.

# Zasady pisania kodu

