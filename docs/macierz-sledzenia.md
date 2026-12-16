# Macierz śledzenia

**Wersja 0.4** · Jeden wiersz = jedno wymaganie. Pusta komórka lub „—” oznacza pytanie do uzupełnienia.

| Potrzeba | Wymaganie | Historyjka | Priorytet | Proces | Klasa / stan | Ekran |
|---|---|---|---|---|---|---|
| N-01 | FR-01 Lista terminów wykładowcy | — | Must | P-01.1 | `TerminKonsultacji`, `Sala`, `Przedmiot` | UI-02 |
| N-01 | FR-11 Definiowanie podziału godzin | — | Must | P-00.1 (AS-IS), brak w TO-BE | `TerminKonsultacji`, `Sala` | UI-07 |
| N-01 | FR-13 Wyszukiwanie wykładowcy | — | Could | P-01.1 | `Uzytkownik` (rola wykładowca) | UI-02 |
| N-02 | FR-02 Szczegóły terminu | — | Should | P-01.1 | `TerminKonsultacji`, `Sala`, `Przedmiot` | UI-02 |
| N-03 | FR-03 Zapis na konsultacje | US-01 | Must | P-01.2, P-01.4 | `Rezerwacja` (start → AKTYWNA) | UI-03 |
| N-03 | BR-04 Dane wymagane przy zapisie | US-01 | Must | P-01.2 | `Uzytkownik` (imię, nazwisko, kierunek, numerIndeksu) | UI-03 |
| N-04 | FR-04 Odrzucenie drugiego zapisu | US-01 | Must | P-01.3 | `Rezerwacja`, `Uzytkownik` | UI-03 (komunikat), UI-04 |
| N-04 | BR-01 Jeden zapis u jednego wykładowcy | US-01 | Must | P-01.3 | `Rezerwacja`, `Uzytkownik` (reguła) | UI-03 (komunikat), UI-04 |
| N-04 | FR-15 Powód odrzucenia zapisu | US-01 | Must | P-01.6 | — (komunikat błędu, bez klasy) | UI-03 |
| N-05 | FR-05 Potwierdzenie zapisu | US-01 | Must | P-01.5 | — (efekt: e-mail, bez klasy) | — (e-mail) |
| N-05 | FR-06 Powiadomienie o zmianie sali | — | Should | P-02.3 | — (efekt: e-mail, bez klasy) | — (e-mail), UI-08 |
| N-05 | FR-12 Zmiana sali przez wykładowcę | — | Should | P-02.1, P-02.2 | `TerminKonsultacji`, `Sala` | UI-08 |
| N-05 | BR-05 Obowiązek powiadomienia o zmianie sali | — | Should | P-02.3 | `TerminKonsultacji`, `Sala` (reguła) | — (e-mail), UI-08 |
| N-06 | FR-07 Rezygnacja jednym kliknięciem | US-02 | Must | P-03.1, P-03.2 | `Rezerwacja` (AKTYWNA → ANULOWANA) | UI-04 |
| N-06 | BR-03 Rezygnacja w dowolnym momencie | US-02 | Must | P-03.3 | `Rezerwacja` (AKTYWNA → ANULOWANA) | UI-04 |
| N-06 | FR-16 Zwolnienie miejsca po rezygnacji | US-02 | Should | P-03.3 | `Rezerwacja`, `TerminKonsultacji.limitMiejsc` | UI-04 |
| N-07 | FR-08 Blokada zapisu bez miejsc | US-01 | Must | P-01.3 | `TerminKonsultacji.limitMiejsc`, `Rezerwacja` | UI-03, UI-02 |
| N-07 | FR-09 Propozycja najbliższych terminów | US-01 | Should | P-01.7 | `TerminKonsultacji` | UI-02 |
| N-07 | BR-02 Brak miejsc blokuje zapis | US-01 | Must | P-01.3 | `TerminKonsultacji.limitMiejsc`, `Rezerwacja` (reguła) | UI-03, UI-02 |
| N-08 | FR-10 Kalendarz z listą zapisanych | US-03 | Must | — (nie ma kroku w P-01–P-03) | `Rezerwacja` (AKTYWNA, wg dnia), `TerminKonsultacji` | UI-05, UI-06 |
| N-09 | BR-06 Brak listy rezerwowej | — | Won't | — | — (nie ma klasy) | — (Won't, brak ekranu) |
| karta projektu | FR-14 Zarządzanie kontami | — | Should | — (funkcja nadzorcza) | `Uzytkownik` | UI-01, UI-09 |
