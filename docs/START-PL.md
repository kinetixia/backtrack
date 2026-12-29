<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="images/banner-still.webp">
    <img src="images/banner.webp" width="100%" alt="Napis backtrack na kartce w kratkę. Niebieskim długopisem powstają wieża, krzywa brama i most. Czerwony długopis skreśla bramę, brama znika, a wieża i most zostają">
  </picture>
</p>

# backtrack po polsku

Claude dołożył wieżę, bramę i most. Brama wyszła krzywo. backtrack zabiera samą bramę, a wieża i most zostają.

> backtrack nazywał się wcześniej oops. Plugin nadal instaluje się jako `oops`, a jego historia dalej leży w `~/.oops`.

## Instalacja

Potrzebujesz Claude Code, Node.js 20 lub nowszego i gita. Wpisz w Claude Code po kolei:

```text
/plugin marketplace add kinetixia/backtrack
```

```text
/plugin install oops@oops
```

Uruchom Claude Code ponownie. Od tej chwili każda zmiana jest zapamiętywana. Wcześniejszych zmian backtrack nie zna.

## Jak używać

Pisz zwyczajnie, komendy nie są potrzebne.

| Napisz | Co się stanie |
| --- | --- |
| „cofnij to, co zrobiłeś z zapisem” | zniknie tylko ta zmiana |
| „zostaw nowe menu, ale wywal animację” | zniknie tylko jedna część zmiany |
| „przywróć skasowany plik” | plik wróci |
| „przywróć ten plik do stanu sprzed sklepu” | plik będzie dokładnie taki jak wtedy |
| „co zmieniłeś?” | jedna lista wszystkich zmian z polecenia |
| „wcześniej działało, co to zepsuło?” | znajdzie krok |
| „pokaż oś czasu” | otworzy stronę z krokami |
| „cofnij to cofnięcie” | zmiana wróci |

Na osi czasu niebieski to Claude, zielony to subagent, a szary to Ty. Kliknij polecenie, żeby wybrać wszystkie jego kroki. Możesz też cofnąć jeden plik albo jeden fragment kroku.

Gdy późniejszy krok zmienił te same linijki, backtrack niczego nie rusza i mówi, który to krok. Ty decydujesz, czy cofnąć oba. Zmiany w sąsiednich linijkach sobie nie przeszkadzają, a plik może mieć już inną nazwę. Powrót do dawnego stanu też się zatrzyma, jeśli zabrałby Twoją własną pracę.

## Czego nie cofnie

- Luźnych plików poza folderem projektu. Zmiana w innym projekcie z gitem jest zapamiętywana w tamtym projekcie.
- Rzeczy, które nie są plikami: wysłanego `git push`, bazy danych, wdrożenia, wiadomości, zainstalowanych programów.
- Plików większych niż 100 MB, folderów z `.gitignore` (np. `node_modules`) i osobnych repozytoriów w środku projektu.
- Twoja zmiana zrobiona w trakcie działania komendy liczy się jako część tej komendy.
- To nie jest kopia zapasowa, bo historia leży na tym samym dysku.

## Prywatność

Nic nie jest wysyłane. Historia leży w `~/.oops/` na Twoim komputerze przez 30 dni. Są w niej też kopie małych ignorowanych plików, np. `.env`. Ich treść nigdy nie jest pokazywana. Jeden plik, np. z hasłem, usuniesz z całej historii poleceniem `node ścieżka/do/oops/cli/oops.mjs forget --file .env --yes` w folderze projektu. Ustaw `OOPS_IGNORED=off`, jeśli nie chcesz ich zapamiętywać, albo `OOPS=off`, żeby wyłączyć wszystko.

Nie sprawdzono jeszcze działania na Windowsie i macOS.

## Inne projekty Kinetixia

| Projekt | Co robi |
| --- | --- |
| [cobblecat](https://github.com/kinetixia/cobblecat/blob/main/docs/START-PL.md) | Prawdziwe ulice w Twojej grze |
| [kimpact](https://github.com/kinetixia/kimpact/blob/main/docs/START-PL.md) | Fizyka aut, ludzi i przedmiotów |
| [fpsfit](https://github.com/kinetixia/fpsfit/blob/main/docs/START-PL.md) | Przyspiesza gry |
| [getaway](https://github.com/kinetixia/getaway/blob/main/docs/START-PL.md) | Napady, policja i ruch uliczny |
| [npcbit](https://github.com/kinetixia/npcbit/blob/main/docs/START-PL.md) | Mieszkańcy, którzy mówią i pamiętają |
| [bugrook](https://github.com/kinetixia/bugrook/blob/main/docs/START-PL.md) | Znajduje błędy i dziury |
| [playermind](https://github.com/kinetixia/playermind/blob/main/docs/START-PL.md) | Gdzie utykają gracze Roblox |
| [looplynx](https://github.com/kinetixia/looplynx/blob/main/docs/START-PL.md) | Czemu gra Roblox się zacina |
| [stunttux](https://github.com/kinetixia/stunttux/blob/main/docs/START-PL.md) | Sprawdza zmiany w Linuksie na kopii |
| [tungral](https://github.com/kinetixia/tungral) | Zabezpieczenie Debiana |
