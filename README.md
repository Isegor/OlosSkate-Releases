# OLOS Skate & Graffiti

Mod do Project Zomboid Build 42.23.0. Jeździj na desce, składaj własny sprzęt, maluj graffiti i szukaj pięciu numerów HASZER magazin.

## Co nowego w wersji 0.7.0

- **Sprzęt w świecie gry.** Szukaj desek i części w sklepach sportowych i garażach. W szkolnych szafkach możesz znaleźć części, ubrania i numery HASZER. W warsztatach znajdziesz Skate Tool i śrubki, a w bagażnikach możesz trafić na plecak lub używaną deskę. Ubrania OLOS i HASZER oraz buty pojawiają się też w sklepach.
- **Zombie skaterzy.** Najłatwiej ich spotkać w okolicach szkół i terenów sportowych. Rozpoznasz ich po ubraniach OLOS lub HASZER. Sprawdź plecak, bo w środku mogą być części i używana deska.
- **Skręty i hamowanie.** Blat przechyla się w stronę skrętu, a trucki skręcają w przeciwnych kierunkach. Przednia stopa zostaje na desce także podczas odpychania i hamowania.
- **Walka na desce.** Nowe animacje zamachu jedną ręką i oburącz utrzymują deskę pod stopami podczas ataku i powrotu do jazdy.
- **Zestaw testowy w solo.** Shift+K już nie dodaje sprzętu. Ukryty zestaw zawiera 101 przedmiotów, w tym wszystkie warianty desek, ubrań i kolorów farby. Przedmioty testowe ważą 0 kg tylko w plecaku z zestawu. Po wyjęciu odzyskują zwykłą wagę.

Nowe przedmioty mogą pojawić się przy kolejnym losowaniu zawartości pojemników. Jazdę i animacje zamachów sprawdziliśmy w solo. Synchronizacja nowych animacji i zombie skaterów w multiplayerze wymaga jeszcze testów.

[Wcześniejsze wydania](https://github.com/Isegor/OlosSkate-Releases/releases)

## Instalacja i aktualizacja

- **Windows, gracze.** Zamknij grę i uruchom [Aktualizuj-OLOS.cmd](https://github.com/Isegor/OlosSkate-Releases/releases/latest/download/Aktualizuj-OLOS.cmd).
- **Windows, serwer dedykowany.** Zatrzymaj instancję. Uruchom [Aktualizuj-OLOS-SERWER.cmd](https://github.com/Isegor/OlosSkate-Releases/releases/latest/download/Aktualizuj-OLOS-SERWER.cmd) w katalogu danych `Zomboid` zawierającym folder `Server` lub wskaż ten katalog na żądanie skryptu.
- **Ręcznie.** Pobierz [ZIP i sumę SHA-256 z najnowszego wydania](https://github.com/Isegor/OlosSkate-Releases/releases/latest). Instrukcja znajduje się w ZIP-ie.

Oba aktualizatory pobierają tę samą paczkę. Mod przyznaje XP za jazdę i triki w solo. Graffiti działa w solo i w testowym multiplayer.

## Gdy po aktualizacji wraca stara wersja

Sprawdź, czy w katalogu instalacji gry Steam masz drugą kopię w `ProjectZomboid/mods/OlosSkate`. Przy starcie gra może skopiować ją do profilu. Zamknij grę, przenieś starszą kopię poza oba katalogi modów jako kopię zapasową i ponownie uruchom aktualizator gracza. W menu Mody sprawdź numer wersji.
