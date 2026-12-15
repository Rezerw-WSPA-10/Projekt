# Model dziedzinowy

Źródło: słownik 0.3, historyjki US-01–US-03, przypadki użycia, wywiad-1. Wartości oznaczone „założenie” nie padły w wywiadzie.

## Kandydaci na klasy

| Kandydat | Decyzja | Uzasadnienie |
|---|---|---|
| Konsultacja / Termin konsultacji | klasa `TerminKonsultacji` | przedział czasu wykładowcy, na który zapisują się studenci |
| Rezerwacja (zapis) | klasa `Rezerwacja` | ma własny status i datę, łączy studenta z terminem |
| Sala | klasa `Sala` | przy terminie student widzi salę (U-02), sala się zmienia (U-05) |
| Przedmiot | klasa `Przedmiot` | przedmioty wykładowcy widoczne przy terminie (U-02) |
| Student, Wykładowca, Administrator | klasa `Uzytkownik` + atrybut `rola` | role, nie osobne klasy |
| Konto użytkownika | atrybuty `Uzytkownik` (login, hasło) | konto to dane użytkownika |
| Jednostka organizacyjna | klasa `JednostkaOrganizacyjna` | założenie, do potwierdzenia |
| Kierunek | atrybut `Uzytkownik.kierunek` | wartość podawana przy zapisie (U-03) |
| Numer indeksu | atrybut `Uzytkownik.numerIndeksu` | U-03 |
| Imię, nazwisko | atrybut | U-03 |
| Godzina, data | atrybut | |
| Limit miejsc | atrybut `TerminKonsultacji.limitMiejsc` | założenie, Q-02 |
| Tryb konsultacji | atrybut `TerminKonsultacji.tryb` | założenie |
| Cel wizyty | atrybut `Rezerwacja.celWizyty` | założenie, Q-01 |
| Harmonogram, podział godzin | odrzucony | zbiór obiektów `TerminKonsultacji`, nie osobna klasa |
| Lista zapisanych | odrzucony | widok: `Rezerwacja` danego terminu |
| Potwierdzenie rezerwacji | odrzucony | efekt zapisu (e-mail), nie klasa |
| Powiadomienie | odrzucony | efekt systemu |
| Zmiana sali | odrzucony | operacja na `TerminKonsultacji` |
| Odwołanie konsultacji | odrzucony | operacja, zmiana statusu rezerwacji |
| Anulowanie rezerwacji | odrzucony | operacja, zmiana statusu |
| Nieobecność (no-show) | odrzucony | założenie, klient nie wymagał |
| Limit zapisów u wykładowcy | odrzucony | reguła BR-01, nie klasa |
| Brak miejsc | odrzucony | reguła BR-02 |
| Serwer poczty uczelni | odrzucony | system zewnętrzny |
| Wyszukiwanie, kalendarz, formularz | odrzucony | interfejs |

## Diagram klas

```mermaid
classDiagram
    direction LR
    class Uzytkownik {
        imie
        nazwisko
        rola
        kierunek
        numerIndeksu
        login
    }
    class TerminKonsultacji {
        data
        godzinaOd
        godzinaDo
        tryb
        limitMiejsc
    }
    class Rezerwacja {
        dataZapisu
        celWizyty
        status
    }
    class Sala {
        numer
    }
    class Przedmiot {
        nazwa
    }
    Uzytkownik "1" -- "0..*" TerminKonsultacji : prowadzi
    Uzytkownik "1" -- "0..*" Rezerwacja : składa
    TerminKonsultacji "1" -- "0..*" Rezerwacja : dotyczy
    TerminKonsultacji "0..*" -- "1" Sala : odbywa się w
    Uzytkownik "0..*" -- "0..*" Przedmiot : naucza
```

Czytamy: „Jeden użytkownik (wykładowca) prowadzi zero lub wiele terminów. Jeden termin dotyczy zera lub wielu rezerwacji.”

## Uwagi

- Na diagramie nie ma `id` ani kluczy obcych (to warstwa bazy, zajęcia 9).
- Rola `Student` ma atrybuty `kierunek` i `numerIndeksu`, dla pozostałych ról są puste.
- BR-01 (jeden zapis u jednego wykładowcy) to reguła, nie klasa.
