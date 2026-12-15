# Sekwencja: PU-02 Zapis na konsultacje

```mermaid
sequenceDiagram
    autonumber
    actor S as Student
    participant UI as Aplikacja webowa (SPA)
    participant API as Backend API
    participant DB as Baza danych
    participant SMTP as Serwer poczty uczelni
    S->>UI: wybiera termin, podaje dane, klika „Zapisz się”
    UI->>API: utworzRezerwacje(terminId, imie, nazwisko, kierunek, godzina, numerIndeksu)
    API->>API: sprawdź komplet danych (BR-04)
    API->>DB: pobierz termin, liczbę zapisanych i zapisy studenta u wykładowcy
    DB-->>API: dane terminu i zapisy
    alt student ma już zapis u tego wykładowcy (BR-01)
        API-->>UI: błąd DRUGI_ZAPIS
        UI-->>S: „Masz już zapis u tego wykładowcy”
    else brak wolnych miejsc (BR-02)
        API-->>UI: błąd BRAK_MIEJSC
        UI-->>S: „Brak miejsc” i propozycja najbliższych terminów
    else zapis możliwy
        API->>DB: zapisz rezerwację (status AKTYWNA)
        DB-->>API: rezerwacja zapisana
        API-)SMTP: potwierdzenie z salą, datą i wykładowcą (FR-05)
        API-->>UI: rezerwacja utworzona
        UI-->>S: potwierdzenie zapisu
    end
```
