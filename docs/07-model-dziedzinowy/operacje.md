# Operacje systemu

Każda strzałka UI → API w diagramach sekwencji to jedna operacja. Kolumna „Kto” stanie się macierzą rola–operacja (zajęcia 9).

| ID | Operacja | Kto | Dane wejściowe | Wynik | Błędy | PU | Wymagania |
|---|---|---|---|---|---|---|---|
| OP-01 | `pobierzTerminyWykladowcy` | Student | wykładowca | lista terminów z salą i przedmiotami | — | PU-01 | FR-01, FR-02 |
| OP-02 | `utworzRezerwacje` | Student | termin, imię, nazwisko, kierunek, godzina, numer indeksu | rezerwacja AKTYWNA | BRAK_DANYCH, DRUGI_ZAPIS, BRAK_MIEJSC | PU-02 | FR-03, FR-04, FR-05, FR-08, FR-15, BR-01, BR-02, BR-04 |
| OP-03 | `zaproponujNajblizszeTerminy` | Student | termin | lista wolnych terminów | — | PU-02 | FR-09 |
| OP-04 | `anulujRezerwacje` | Student | rezerwacja | rezerwacja ANULOWANA, miejsce wolne | NIE_TWOJA_REZERWACJA | PU-03 | FR-07, FR-16, BR-03 |
| OP-05 | `pobierzListeZapisanych` | Wykładowca | dzień | lista studentów i godzin | BRAK_UPRAWNIEN | PU-04 | FR-10, NFR-04 |
| OP-06 | `zdefiniujTermin` | Wykładowca | data, godziny, sala | nowy termin | BLEDNY_ZAKRES_CZASU | do ustalenia | FR-11 |
| OP-07 | `zmienSale` | Wykładowca | termin, sala | zmieniona sala, powiadomienia | BRAK_UPRAWNIEN | PU-05 | FR-12, FR-06, BR-05 |
| OP-08 | `zarzadzajKontem` | Administrator | konto, akcja (załóż, zablokuj) | zmienione konto | — | PU-06 | FR-14 |
| OP-09 | `zarzadzajSlownikami` | Administrator | słownik (sala, przedmiot, jednostka), akcja (dodaj, zmień, usuń) | zmieniony słownik | — | PU-06 | FR-02, FR-12 |
| OP-10 | `wyslijPowiadomienia` | System | zdarzenie (zapis, zmiana sali), adresaci | wysłane powiadomienia | do ustalenia (Q-08) | wyzwalana przez OP-02 i OP-07 | FR-05, FR-06, BR-05 |

Operacja bez PU lub PU bez operacji to pytanie: OP-06 nie ma PU (dodać do PU-05 lub utworzyć PU-07).
Numery PU zrównajcie z waszym plikiem `docs/05-przypadki-uzycia/`.
