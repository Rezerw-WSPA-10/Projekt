# Kandydaci na ekrany

Z przypadków użycia i operacji systemu. Mapa ekranów i wireframe'y powstaną na zajęciach 10.

| Ekran | Rola | PU / operacja | Dane z tabel |
|---|---|---|---|
| Logowanie | wszyscy | uwierzytelnienie | app_user.login |
| Lista terminów wykładowcy | Student | PU-01, OP-01 | consultation_slot, room, subject |
| Formularz zapisu | Student | PU-02, OP-02 | app_user, reservation |
| Potwierdzenie zapisu | Student | PU-02 | reservation, consultation_slot, room |
| Propozycja innych terminów | Student | OP-03 | consultation_slot |
| Moje zapisy | Student | PU-03, OP-04 | reservation |
| Kalendarz wykładowcy | Wykładowca | PU-04, OP-05 | consultation_slot, reservation |
| Lista zapisanych na dzień | Wykładowca | PU-04, OP-05 | reservation, app_user |
| Definiowanie terminu | Wykładowca | OP-06 | consultation_slot |
| Zmiana sali | Wykładowca | PU-05, OP-07 | consultation_slot, room |
| Zarządzanie kontami | Administrator | PU-06, OP-08 | app_user |
| Słowniki (sale, przedmioty) | Administrator | zarzadzajSlownikami | room, subject |
