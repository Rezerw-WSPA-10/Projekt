# UI-04 Moje zapisy

Wireframe: `UI-04-moje-zapisy.svg` (wersja 360 px i 1200 px). Link do prototypu w `docs/09-interfejs/README.md`.

![Wireframe UI-04](UI-04-moje-zapisy.svg)

## Układ szkicowy (360 px)

```text
+------------------------------+
| ☰ Rezerw+WSPA      Jan K. ▾  |
| Moje zapisy                  |
| [Nadchodzące] [Archiwalne]   |
|------------------------------|
| Dr Kowalski, sala 12         |
| 14.11.2026, 10:00–11:00      |
| ● Aktywna     [ Rezygnuję ]  |
|------------------------------|
| Dr Nowak, sala 3             |
| 20.11.2026, 12:00–13:00      |
| ● Aktywna     [ Rezygnuję ]  |
+------------------------------+
```

## Karta ekranu

| Pole | UI-04 Moje zapisy |
|---|---|
| Rola / PU / FR | Student / PU-03 / FR-07, FR-16 |
| Dane | `consultation_slot.slot_date, start_time, end_time`, `room.room_number`, `app_user.first_name, last_name` (wykładowca), `reservation.status` |
| Akcje | „Rezygnuję” → operacja `anulujRezerwacje` (OP-04) |
| Walidacja | tylko własne zapisy (macierz rola–operacja), akcja dostępna dla statusu AKTYWNA |
| Komunikaty | „Zapis anulowany. Miejsce zostało zwolnione.”; stan pusty: „Nie masz jeszcze żadnych zapisów”; błąd: „Nie można zrezygnować z tego zapisu” |
| Przejścia | z menu, z UI-03 po zapisie; „Znajdź termin” → UI-02 |

## Dostępność (WCAG 2.1 AA)

- status zapisany słowem i symbolem, nie tylko kolorem,
- wszystkie akcje dostępne klawiaturą (Tab) z widocznym fokusem,
- przycisk opisuje skutek: „Rezygnuję”, nie „OK”,
- kontrast tekstu co najmniej 4,5 : 1 (do sprawdzenia w prototypie).

## Uwagi

Brak daty i autora anulowania w tabeli `reservation` (Q-11).
