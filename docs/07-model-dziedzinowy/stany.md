# Diagram stanów: Rezerwacja

```mermaid
stateDiagram-v2
    [*] --> AKTYWNA : zapis [wolne miejsce, BR-01, BR-02]
    AKTYWNA --> ANULOWANA : rezygnacja studenta
    AKTYWNA --> ANULOWANA : odwołanie konsultacji (założenie, Q-03)
    AKTYWNA --> ZAKONCZONA : termin konsultacji minął
    ANULOWANA --> [*]
    ZAKONCZONA --> [*]
```

AKTYWNA zajmuje miejsce na terminie (BR-02).

## Tabela przejść

| Z | Do | Zdarzenie | Warunek | Kto | Wymaganie |
|---|---|---|---|---|---|
| (start) | AKTYWNA | zapis na termin | wolne miejsce, brak innego zapisu u wykładowcy | Student | FR-03, FR-04, FR-08, BR-01, BR-02 |
| AKTYWNA | ANULOWANA | rezygnacja | rezygnuje własny zapis | Student | FR-07, FR-16, BR-03 |
| AKTYWNA | ANULOWANA | odwołanie konsultacji | decyzja wykładowcy | Wykładowca | założenie, Q-03 |
| AKTYWNA | ZAKONCZONA | upływ czasu | termin minął | System | założenie |

## Decyzje projektowe

- **Bez stanu OCZEKUJĄCA:** klient opisał zapis jako prosty, bez zatwierdzania (wywiad-1). To, czy zapis na pracę dyplomową wymaga zatwierdzenia, jest otwarte (Q-04). Gdy klient odpowie „tak”, dodamy stan i przejścia.
- **Bez stanu NIEOBECNOŚĆ:** klient nie wymagał rejestrowania nieobecności. Pojęcie jest w słowniku jako założenie.
- **Bez stanu SZKIC:** zapis powstaje w jednym kroku (FR-03), żaden FR nie mówi o szkicach.
