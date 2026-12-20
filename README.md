# OLOS Skate & Graffiti

Mod do Project Zomboid Build 42.23.0. Jeździj na desce, składaj własny sprzęt, maluj graffiti i szukaj magazynów Haszer i Olos Tecco.

## Co nowego w wersji 0.8.0

- **Deska w dłoni (solo).** Krótkie K wyjmuje deskę z plecaka lub ekwipunku i ją chowa. Przytrzymaj K i puść, żeby wejść na deskę, a z rozbiegu na nią wskoczyć. K podczas jazdy zatrzymuje i podnosi deskę. Doszło osiem animacji. Od poziomu 4 postać podbija deskę stopą, ale do poziomu 6 może ją upuścić.
- **Deska jako broń.** Z deską w ręce celuj i naciśnij LPM. Uderzenia zużywają blat.
- **Nowe tekstury ubrań.** Bluzy, longsleeve’y i jeansy OLOS i HASZER mają sprane kolory, przetarcia i wyblakłe nadruki, bliższe ubraniom z gry.
- **Graffiti Writer i Olos Tecco magazin.** Nowa cecha i umiejętność Graffiti 0–10. Każdy poziom zmniejsza zużycie farby o 2,5%. Pięć numerów magazynu przyspiesza naukę. Działa w solo i multiplayerze.
- **Sklep HASZER i skatepark w West Point (solo).** Włącz je w ustawieniach piaskownicy OLOS Skate i zacznij nowy zapis. Stoją przy Main St i 9th St. Rampy i poręcze są na razie przeszkodami, nie da się po nich jeździć.
- **Muzyka, prototyp (solo).** Walkman OLOS, boombox HASZER i kaseta z bitem testowym. Na razie dostaniesz je tylko w zestawie testowym, pod Shift+K i 0. Walkman wymaga słuchawek.

Złożone deski ze starszych zapisów zmienią się na nowy typ przy pierwszym wyjęciu klawiszem K. Zachowają części i stan. Wczytania starszego zapisu i obrażeń zadawanych deską zombie jeszcze nie sprawdziliśmy w grze.

[Wcześniejsze wydania](https://github.com/Isegor/OlosSkate-Releases/releases)

## Instalacja i aktualizacja

- **Windows, gracze.** Zamknij grę i uruchom [Aktualizuj-OLOS.cmd](https://github.com/Isegor/OlosSkate-Releases/releases/latest/download/Aktualizuj-OLOS.cmd).
- **Windows, serwer dedykowany.** Zatrzymaj instancję. Uruchom [Aktualizuj-OLOS-SERWER.cmd](https://github.com/Isegor/OlosSkate-Releases/releases/latest/download/Aktualizuj-OLOS-SERWER.cmd) w katalogu danych `Zomboid` zawierającym folder `Server` lub wskaż ten katalog na żądanie skryptu.
- **Ręcznie.** Pobierz [ZIP i sumę SHA-256 z najnowszego wydania](https://github.com/Isegor/OlosSkate-Releases/releases/latest). Instrukcja znajduje się w ZIP-ie.

Oba aktualizatory pobierają tę samą paczkę. Mod przyznaje XP za jazdę i triki w solo. Graffiti działa w solo i w testowym multiplayer.

## Gdy po aktualizacji wraca stara wersja

Sprawdź, czy w katalogu instalacji gry Steam masz drugą kopię w `ProjectZomboid/mods/OlosSkate`. Przy starcie gra może skopiować ją do profilu. Zamknij grę, przenieś starszą kopię poza oba katalogi modów jako kopię zapasową i ponownie uruchom aktualizator gracza. W menu Mody sprawdź numer wersji.
