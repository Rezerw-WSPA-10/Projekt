# Macierz śledzenia

**Wersja 0.3** · Jeden wiersz = jedno wymaganie. Pusta komórka lub „—” oznacza pytanie do uzupełnienia.

| Potrzeba | Wymaganie | Historyjka | Priorytet | Proces | Klasa / stan |
|---|---|---|---|---|---|
| N-01 | FR-01 Lista terminów wykładowcy | — | Must | P-01.1 | `TerminKonsultacji`, `Sala`, `Przedmiot` |
| N-01 | FR-11 Definiowanie podziału godzin | — | Must | P-00.1 (AS-IS), brak w TO-BE | `TerminKonsultacji`, `Sala` |
| N-01 | FR-13 Wyszukiwanie wykładowcy | — | Could | P-01.1 | `Uzytkownik` (rola wykładowca) |
| N-02 | FR-02 Szczegóły terminu | — | Should | P-01.1 | `TerminKonsultacji`, `Sala`, `Przedmiot` |
| N-03 | FR-03 Zapis na konsultacje | US-01 | Must | P-01.2, P-01.4 | `Rezerwacja` (start → AKTYWNA) |
| N-03 | BR-04 Dane wymagane przy zapisie | US-01 | Must | P-01.2 | `Uzytkownik` (imię, nazwisko, kierunek, numerIndeksu) |
| N-04 | FR-04 Odrzucenie drugiego zapisu | US-01 | Must | P-01.3 | `Rezerwacja`, `Uzytkownik` |
| N-04 | BR-01 Jeden zapis u jednego wykładowcy | US-01 | Must | P-01.3 | `Rezerwacja`, `Uzytkownik` (reguła) |
| N-04 | FR-15 Powód odrzucenia zapisu | US-01 | Must | P-01.6 | — (komunikat błędu, bez klasy) |
| N-05 | FR-05 Potwierdzenie zapisu | US-01 | Must | P-01.5 | — (efekt: e-mail, bez klasy) |
| N-05 | FR-06 Powiadomienie o zmianie sali | — | Should | P-02.3 | — (efekt: e-mail, bez klasy) |
| N-05 | FR-12 Zmiana sali przez wykładowcę | — | Should | P-02.1, P-02.2 | `TerminKonsultacji`, `Sala` |
| N-05 | BR-05 Obowiązek powiadomienia o zmianie sali | — | Should | P-02.3 | `TerminKonsultacji`, `Sala` (reguła) |
| N-06 | FR-07 Rezygnacja jednym kliknięciem | US-02 | Must | P-03.1, P-03.2 | `Rezerwacja` (AKTYWNA → ANULOWANA) |
| N-06 | BR-03 Rezygnacja w dowolnym momencie | US-02 | Must | P-03.3 | `Rezerwacja` (AKTYWNA → ANULOWANA) |
| N-06 | FR-16 Zwolnienie miejsca po rezygnacji | US-02 | Should | P-03.3 | `Rezerwacja`, `TerminKonsultacji.limitMiejsc` |
| N-07 | FR-08 Blokada zapisu bez miejsc | US-01 | Must | P-01.3 | `TerminKonsultacji.limitMiejsc`, `Rezerwacja` |
| N-07 | FR-09 Propozycja najbliższych terminów | US-01 | Should | P-01.7 | `TerminKonsultacji` |
| N-07 | BR-02 Brak miejsc blokuje zapis | US-01 | Must | P-01.3 | `TerminKonsultacji.limitMiejsc`, `Rezerwacja` (reguła) |
| N-08 | FR-10 Kalendarz z listą zapisanych | US-03 | Must | — (nie ma kroku w P-01–P-03) | `Rezerwacja` (AKTYWNA, wg dnia), `TerminKonsultacji` |
| N-09 | BR-06 Brak listy rezerwowej | — | Won't | — | — (nie ma klasy) |
| karta projektu | FR-14 Zarządzanie kontami | — | Should | — (funkcja nadzorcza) | `Uzytkownik` |
