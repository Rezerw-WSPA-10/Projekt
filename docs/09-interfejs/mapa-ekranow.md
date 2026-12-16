# Mapa ekranów

```mermaid
flowchart TD
    UI01["UI-01 Logowanie"] --> R{"Rola"}
    subgraph STU["Student"]
        UI02["UI-02 Lista terminów wykładowcy"] --> UI03["UI-03 Formularz zapisu"]
        UI03 --> UI04["UI-04 Moje zapisy"]
        UI04 --> UI02
    end
    subgraph WYK["Wykładowca"]
        UI05["UI-05 Kalendarz"] --> UI06["UI-06 Lista zapisanych na dzień"]
        UI05 --> UI07["UI-07 Definiowanie terminu"]
        UI05 --> UI08["UI-08 Zmiana sali"]
    end
    subgraph ADM["Administrator"]
        UI09["UI-09 Zarządzanie kontami"]
        UI10["UI-10 Słowniki"]
    end
    R --> UI02
    R --> UI05
    R --> UI09
    UI09 --> UI10
```

Każda rola widzi tylko ekrany ze swojego bloku (macierz rola–operacja w `docs/06-architektura/bezpieczenstwo.md`).
