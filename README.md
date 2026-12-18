# AlkoLog

AlkoLog pomaga prowadzić na zegarku dziennik spożytych napojów alkoholowych. Na podstawie zapisanych porcji, czasu ich wypicia oraz masy ciała i płci z profilu szacuje stężenie alkoholu we krwi w promilach. Pokazuje wykres zmian, przewidywane maksimum i przybliżony czas osiągnięcia 0‰. Aplikacja służy do orientacyjnej obserwacji, a nie do pomiaru stężenia alkoholu ani oceny zdolności prowadzenia pojazdów.

> **Ważne:** wynik jest wyłącznie szacunkiem według uproszczonego modelu Widmarka (45 minut wchłaniania i spadek 0,15‰ na godzinę). Rzeczywiste stężenie może się znacząco różnić. Nie używaj wyniku ani przewidywanej godziny 0‰ do podejmowania decyzji o prowadzeniu pojazdów lub innych decyzji dotyczących bezpieczeństwa.

## Ekrany aplikacji

Poniższe zrzuty pochodzą z symulatora Garmin Venu 2S. Dane i wynik na przykładzie prognozy są demonstracyjne.

| Pierwsze uruchomienie | Konfiguracja profilu |
| --- | --- |
| ![Ekran pierwszego uruchomienia](screenshots/venu2s-profil-start.png) | ![Masa ciała i płeć w profilu](screenshots/venu2s-profil.png) |

| Dodawanie napoju | Przykładowa prognoza |
| --- | --- |
| ![Edycja napoju](screenshots/venu2s-napoj.png) | ![Wykres szacowanego stężenia po dodaniu napoju](screenshots/venu2s-prognoza.png) |

**Podgląd Glance** pokazuje szacowane stężenie i przybliżony czas osiągnięcia 0‰ bez otwierania pełnego ekranu aplikacji.

![Podgląd Glance na Venu 2S](screenshots/venu2s-glance.png)

## Instalacja na zegarku

1. Pobierz z [wydań AlkoLog na GitHubie](https://github.com/cezarypiatek/AlkoLogRelease/releases) plik `.prg` odpowiadający dokładnie modelowi Twojego zegarka.
2. Podłącz zegarek kablem USB do komputera i otwórz jego pamięć w Eksploratorze plików. Jeśli pojawi się pytanie o tryb połączenia, wybierz przesyłanie plików.
3. Otwórz folder `GARMIN/Apps` w pamięci zegarka i skopiuj do niego właściwy plik `.prg`.
4. Bezpiecznie odłącz zegarek, a następnie znajdź i uruchom **AlkoLog** na liście aplikacji zegarka. W razie potrzeby uruchom zegarek ponownie.

Zależnie od modelu i oprogramowania plik po instalacji może zostać przeniesiony do niewidocznej pamięci. Ścieżkę instalacji potwierdza [dokumentacja Garmin Connect IQ](https://developer.garmin.com/downloads/connect-iq/wearable-programming-for-the-active-lifestyle.pdf).

## Pierwsza konfiguracja

1. Uruchom **AlkoLog** i wybierz **Profil** na ekranie „Ustaw profil”. Na Venu 2S dotknij przycisku na ekranie; na zegarku obsługiwanym przyciskami możesz użyć przycisku wyboru.
2. Wybierz **Masa ciała**, ustaw masę w kilogramach i zatwierdź **OK**.
3. Wybierz **Płeć**, a następnie odpowiednią opcję używaną w obliczeniu.
4. Wybierz **Gotowe**. Po ustawieniu obu wartości pojawi się ekran główny. Profil można później zmienić w menu aplikacji, w pozycji **Profil**.

## Dodanie pierwszego napoju

1. Na ekranie głównym wybierz **+ Drink**, a następnie rodzaj napoju: piwo, kieliszek wina lub kieliszek wódki.
2. Sprawdź **Objętość** i **Moc alkoholu**; w razie potrzeby zmień wartości. Przewiń menu, aby ustawić **Czas wypicia** — teraz lub określoną liczbę minut temu.
3. Wybierz **Zapisz drink**. Ekran główny pokaże szacowane stężenie i prognozę; wpisy można przeglądać lub usuwać w pozycji **Dziennik** w menu aplikacji.
