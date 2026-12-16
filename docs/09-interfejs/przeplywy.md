# Przepływy użytkownika

## Przepływ 1: PU-02 Zapis na konsultacje (Student)

| Ekran | Akcja | Następny ekran |
|---|---|---|
| UI-01 | loguje się | UI-02 |
| UI-02 | wybiera wykładowcę, przegląda terminy | UI-02 (lista terminów) |
| UI-02 | wybiera termin | UI-03 |
| UI-03 | podaje dane i klika „Zapisz się” | UI-03 (potwierdzenie) |
| UI-03 | **student ma już zapis u tego wykładowcy (BR-01)** | **UI-04** z komunikatem „Masz już zapis u tego wykładowcy” |
| UI-03 | **termin zapełnił się w międzyczasie (BR-02)** | **UI-02** z propozycją najbliższych terminów, wybór wykładowcy zachowany |
| UI-03 | potwierdzenie | UI-04 |

```mermaid
flowchart TD
    A["UI-02: lista terminów"] --> B["UI-03: formularz zapisu"]
    B --> C{"Dane kompletne? (BR-04)"}
    C -- nie --> B
    C -- tak --> D{"Masz już zapis u wykładowcy? (BR-01)"}
    D -- tak --> E["UI-04: komunikat o istniejącym zapisie"]
    D -- nie --> F{"Są wolne miejsca? (BR-02)"}
    F -- nie --> G["UI-02: najbliższe terminy"]
    F -- tak --> H["UI-03: potwierdzenie zapisu"] --> I["UI-04: Moje zapisy"]
    G --> B
```

## Przepływ 2: PU-03 Rezygnacja (Student)

| Ekran | Akcja | Następny ekran |
|---|---|---|
| UI-04 | klika „Rezygnuję” przy zapisie | UI-04 (zapis ma status Anulowana, miejsce wolne) |
| UI-04 | **zapis już nie istnieje lub nie należy do studenta** | UI-04 z komunikatem „Nie można zrezygnować z tego zapisu” |

Rezygnacja jest jednym kliknięciem (NFR-01), bez ekranu potwierdzenia.

## Przepływ 3: PU-04 Przegląd zapisanych (Wykładowca)

| Ekran | Akcja | Następny ekran |
|---|---|---|
| UI-05 | klika dzień w kalendarzu | UI-06 |
| UI-06 | **brak zapisanych** | UI-06 z komunikatem „Na ten dzień nikt się nie zapisał” |
| UI-06 | wraca | UI-05 |
