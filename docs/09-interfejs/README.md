# Interfejs: Rezerw+WSPA

Wersja 0.1. Ekrany wynikają z przypadków użycia, operacji systemu i tabel. Poniżej lista ekranów, mapa w `mapa-ekranow.md`, przepływy w `przeplywy.md`.

Wireframe ekranu kluczowego: `ekrany/UI-04-moje-zapisy.png`. Link do prototypu (Figma / Penpot): <wstawić po utworzeniu>

## Lista ekranów

| ID | Ekran | Rola | PU / operacja | FR | Dane z tabel |
|---|---|---|---|---|---|
| UI-01 | Logowanie | wszyscy | uwierzytelnienie | FR-14 | app_user.login |
| UI-02 | Lista terminów wykładowcy | Student | PU-01, OP-01, OP-03 | FR-01, FR-02, FR-09, FR-13 | consultation_slot, room, subject |
| UI-03 | Formularz zapisu i potwierdzenie | Student | PU-02, OP-02 | FR-03, FR-04, FR-05, FR-08, FR-15 | app_user, reservation |
| UI-04 | Moje zapisy | Student | PU-03, OP-04 | FR-07, FR-16 | reservation, consultation_slot, room |
| UI-05 | Kalendarz wykładowcy | Wykładowca | PU-04, OP-05 | FR-10 | consultation_slot, reservation |
| UI-06 | Lista zapisanych na dzień | Wykładowca | PU-04, OP-05 | FR-10 | reservation, app_user |
| UI-07 | Definiowanie terminu | Wykładowca | OP-06 | FR-11 | consultation_slot |
| UI-08 | Zmiana sali | Wykładowca | PU-05, OP-07 | FR-12, FR-06 | consultation_slot, room |
| UI-09 | Zarządzanie kontami | Administrator | PU-06, OP-08 | FR-14 | app_user |
| UI-10 | Słowniki (sale, przedmioty) | Administrator | PU-06, OP-09 | FR-02, FR-12 | room, subject |

Ekran bez PU lub FR to pytanie: kto go zamówił? UI-07 nie ma PU (OP-06 w `docs/07-model-dziedzinowy/operacje.md` ma „do ustalenia”): dodać do PU-05 albo utworzyć PU-07 w `docs/05-przypadki-uzycia/`.

## Pliki

- `mapa-ekranow.md`: mapa z podziałem na role
- `przeplywy.md`: przepływy ze ścieżką błędu
- `ekrany/`: karty ekranów i wireframe’y (źródło i eksport PNG obok siebie)
- `szkice/`: zdjęcia szkiców z warsztatu (zmniejszone)
- `test-uzytecznosci-plan.md`: plan testu (zajęcia 11)
- `kandydaci-na-ekrany.md`: pierwsza wersja listy (zajęcia 9)
