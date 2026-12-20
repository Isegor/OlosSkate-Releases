# OLOS Skate & Graffiti

Mod do Project Zomboid Build 42.23.0. Jeździj na desce, składaj własny sprzęt, maluj graffiti i szukaj magazynów Haszer i Olos Tecco.

## Co nowego w wersji 0.9.1

- **West Point w solo i multiplayer.** Podejdź do skrzyżowania Main St i 9th St (X=11369, Y=6914). Sklep MAXI RAMP i skatepark powstają domyślnie po załadowaniu okolicy. Tuż po uruchomieniu serwera poczekaj na miejscu około 40 sekund. Mod pomija zajętą działkę.
- **Zestaw na serwerze.** Na piechotę przytrzymaj Shift+K i naciśnij 0 z górnego rzędu. Raz na konto w danym świecie otrzymasz plecak ze 112 przedmiotami. Załóż plecak i naciśnij K, żeby jechać. Kolejne K kończy jazdę.
- **Fizyka deski.** Każde koło sprawdza nachylenie podłoża. Rozpęd i kąt najazdu decydują o wylocie. Gdy zabraknie prędkości, możesz zjechać tyłem. Aby pompować, przytrzymaj spację na zjeździe i puść przy wypłaszczeniu bez gestu triku.

Przed aktualizacją zrób kopię zapisu. Zaktualizuj serwer i wszystkich graczy. W opcjach piaskownicy OLOS Skate możesz wyłączyć budowę (`WestPointPark`) lub zestawy na serwerze (`StarterKit`). Obie opcje są domyślnie włączone. Małe rampy, box i poręcz mają własne kolizje tylko dla deski.

[Wcześniejsze wydania](https://github.com/Isegor/OlosSkate-Releases/releases)

## Instalacja i aktualizacja

- **Windows, gracze.** Zamknij grę i uruchom [Aktualizuj-OLOS.cmd](https://github.com/Isegor/OlosSkate-Releases/releases/latest/download/Aktualizuj-OLOS.cmd).
- **Windows, serwer dedykowany.** Zatrzymaj instancję. Uruchom [Aktualizuj-OLOS-SERWER.cmd](https://github.com/Isegor/OlosSkate-Releases/releases/latest/download/Aktualizuj-OLOS-SERWER.cmd) w katalogu danych `Zomboid` zawierającym folder `Server` lub wskaż ten katalog na żądanie skryptu.
- **Ręcznie.** Pobierz [ZIP i sumę SHA-256 z najnowszego wydania](https://github.com/Isegor/OlosSkate-Releases/releases/latest). Instrukcja znajduje się w ZIP-ie.

Oba aktualizatory pobierają tę samą paczkę. Mod przyznaje XP za jazdę i triki w solo. Graffiti działa w solo i w testowym multiplayer.

## Gdy po aktualizacji wraca stara wersja

Sprawdź, czy w katalogu instalacji gry Steam masz drugą kopię w `ProjectZomboid/mods/OlosSkate`. Przy starcie gra może skopiować ją do profilu. Zamknij grę, przenieś starszą kopię poza oba katalogi modów jako kopię zapasową i ponownie uruchom aktualizator gracza. W menu Mody sprawdź numer wersji.
