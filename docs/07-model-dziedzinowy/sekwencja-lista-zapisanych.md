# Sekwencja: PU-04 Przegląd zapisanych w kalendarzu

```mermaid
sequenceDiagram
    autonumber
    actor W as Wykładowca
    participant UI as Aplikacja webowa (SPA)
    participant API as Backend API
    participant DB as Baza danych
    W->>UI: otwiera kalendarz i klika dzień
    UI->>API: pobierzListeZapisanych(dzien)
    API->>DB: pobierz terminy wykładowcy i rezerwacje AKTYWNE z tego dnia
    DB-->>API: terminy i rezerwacje
    alt wykładowca nie jest właścicielem terminu (NFR-04)
        API-->>UI: błąd BRAK_UPRAWNIEN
        UI-->>W: „Brak dostępu”
    else dostęp poprawny
        API-->>UI: lista studentów i godzin
        UI-->>W: lista zapisanych na wybrany dzień
    end
```
