# Bezpieczeństwo: macierz rola–operacja

**W** = tylko własne obiekty, **✔** = wszystkie, **—** = zabronione. Czego nie ma w macierzy, jest zabronione.

| Operacja | Student | Wykładowca | Administrator | System |
|---|---|---|---|---|
| `pobierzTerminyWykladowcy` | ✔ | ✔ | — | — |
| `utworzRezerwacje` | W | — | — | — |
| `zaproponujNajblizszeTerminy` | ✔ | — | — | — |
| `anulujRezerwacje` | W | — | — | — |
| `pobierzListeZapisanych` | — | W (własne terminy) | — | — |
| `zdefiniujTermin` | — | W | — | — |
| `zmienSale` | — | W (własne terminy) | — | — |
| `zarzadzajKontem` | — | — | ✔ | — |
| `zarzadzajSlownikami` (sale, przedmioty, jednostki) | — | — | ✔ | — |
| `wyslijPowiadomienia` | — | — | — | ✔ |

## Zasady

- Autoryzacja jest sprawdzana w Backend API, nie w aplikacji webowej (NFR-04).
- „Własne” oznacza: student widzi i zmienia tylko swoje zapisy, wykładowca tylko swoje terminy i ich listy zapisanych.
- Wysyłka powiadomień działa na koncie technicznym, a nie na koncie administratora.
- Administrator nie widzi celu wizyty (założenie z kart klienta, do potwierdzenia z Q-01).

## Pytania otwarte

- Czy administrator może anulować cudzy zapis (np. gdy student odszedł z uczelni)?
- Czy wykładowca może anulować zapis studenta, czy tylko odwołać cały termin (Q-03)?
