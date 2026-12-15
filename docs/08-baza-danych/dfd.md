# DFD

Zasady: każdy proces ma wejście i wyjście, przepływ to dane (rzeczownik), magazyn komunikuje się z terminatorem tylko przez proces.

## Poziom 0

```mermaid
flowchart LR
    S["Student"] -->|dane zapisu, żądanie rezygnacji| S0(("0. Rezerw+WSPA"))
    S0 -->|lista terminów, potwierdzenie, odmowa| S
    W["Wykładowca"] -->|dane terminu, zmiana sali| S0
    S0 -->|lista zapisanych| W
    A["Administrator"] -->|dane kont, słowniki| S0
    S0 -->|stan kont| A
    S0 -->|treść powiadomienia| SMTP["Serwer poczty uczelni"]
```

## Poziom 1

```mermaid
flowchart LR
    S["Student"]
    W["Wykładowca"]
    A["Administrator"]
    SMTP["Serwer poczty uczelni"]
    P1(("1. Uwierzytelnij"))
    P2(("2. Pokaż terminy"))
    P3(("3. Zarejestruj zapis"))
    P4(("4. Anuluj zapis"))
    P5(("5. Zarządzaj terminami"))
    P6(("6. Pokaż zapisanych"))
    P7(("7. Zarządzaj kontami i słownikami"))
    P8(("8. Powiadom"))
    D1[("D1 Użytkownicy")]
    D2[("D2 Terminy konsultacji")]
    D3[("D3 Zapisy")]
    D4[("D4 Sale i przedmioty")]
    S -->|login, hasło| P1
    W -->|login, hasło| P1
    A -->|login, hasło| P1
    D1 -->|dane konta| P1
    S -->|wybór wykładowcy| P2
    D2 -->|terminy| P2
    D4 -->|sale, przedmioty| P2
    P2 -->|lista terminów| S
    S -->|dane zapisu| P3
    D2 -->|termin, limit miejsc| P3
    D3 -->|dotychczasowe zapisy| P3
    P3 -->|nowy zapis| D3
    P3 -->|potwierdzenie lub odmowa| S
    P3 -->|zdarzenie zapisu| P8
    S -->|żądanie rezygnacji| P4
    D3 -->|zapis| P4
    P4 -->|zmieniony status| D3
    P4 -->|potwierdzenie rezygnacji| S
    W -->|dane terminu, nowa sala| P5
    D4 -->|sale| P5
    P5 -->|termin| D2
    P5 -->|zdarzenie zmiany sali| P8
    W -->|wybór dnia| P6
    D2 -->|terminy wykładowcy| P6
    D3 -->|zapisy| P6
    P6 -->|lista zapisanych| W
    A -->|dane kont, słowniki| P7
    P7 -->|konta| D1
    P7 -->|sale, przedmioty| D4
    D3 -->|zapisy terminu| P8
    D1 -->|adresy e-mail| P8
    P8 -->|treść powiadomienia| SMTP
```

## Bilansowanie

Przepływy granicy poziomu 1 odpowiadają poziomowi 0: dane zapisu i rezygnacja od studenta, lista terminów, potwierdzenie i odmowa do studenta, dane terminu od wykładowcy, lista zapisanych do wykładowcy, dane kont od administratora, treść powiadomienia do serwera poczty.

## Magazyny a model

| Magazyn | Tabele | Klasy |
|---|---|---|
| D1 Użytkownicy | app_user, organizational_unit | Uzytkownik |
| D2 Terminy konsultacji | consultation_slot | TerminKonsultacji |
| D3 Zapisy | reservation | Rezerwacja |
| D4 Sale i przedmioty | room, subject, lecturer_subject | Sala, Przedmiot |
