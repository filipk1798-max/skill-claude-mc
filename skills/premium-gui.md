---
name: premium-gui
description: Budowanie ładnych GUI do serwera Minecraft (Skript, DeluxeMenus) w ustalonym stylu - szkło w dwóch kolorach z kratami, tytuł w kapitalikach, układ slotów, stany itemów, panel admina, dźwięki, oraz lista błędów Skripta, których należy unikać. Używaj, gdy użytkownik prosi o "gui", "menu", "sklep", "kalendarz", "panel", skrypt .sk z oknem albo poprawę wyglądu GUI - nawet jeśli nie użyje słowa "gui". Nazwy robi premium-name, lore premium-lore.
---

# Premium GUI

Polski serwer Minecraft. Odpowiadaj po polsku, krótko, oddawaj **jeden gotowy plik**.

## Zasady

1. **Bez dodatków.** "Skrypt bez dodatków" = tylko to, o co prosi: komendy, GUI, logika. Bez bonusowych komend i funkcji "na zapas".
2. **Bez komentarzy** (`#`) w kodzie, chyba że poprosi.
3. **Układ użytkownika jest święty.** Użyj dokładnie jego slotów. Gdy czegoś brakuje (np. za mało wolnych slotów), zmień minimalnie i napisz jednym zdaniem co zmieniłeś.
4. Użytkownik często poprawia plik ręcznie między wiadomościami: **zawsze bierz najnowszą wklejoną wersję jako bazę**.
5. Nazwy itemów z `premium-name`, lore z `premium-lore`.
6. Bez `>>` i `»`.

## Wygląd

- Wypełnienie: `LIGHT_BLUE_STAINED_GLASS_PANE` i `WHITE_STAINED_GLASS_PANE` na przemian, `IRON_BARS` jako akcent na środku górnego i dolnego rzędu. Nazwa wypełniacza `" "`.
- Przykładowy układ (5 rzędów, sloty od 0):
  - jasnoniebieskie: `0;1;7;8;9;17;27;35;36;37;43;44`
  - białe: `2;3;5;6;18;26;38;39;41;42`
  - kraty: `4;40`
  - reszta to sloty na itemy.
- Tytuł: `&8` + małe kapitaliki, drugie słowo z `&n`. Przykład: `&8ᴋᴀʟᴇɴᴅᴀʀᴢ &nᴀᴅᴡᴇɴᴛᴏᴡʏ`.
- Panel admina: `&8ᴀᴅᴍɪɴ ...` w tym samym stylu.
- Każdy stan itemu ma **własny item i kolor**, np. dostępne = chest minecart, odebrane = emerald, stracone = barrier, zablokowane = clock.
- Dźwięki: sukces `entity.player.levelup`, odmowa `entity.villager.no`, zapis admina `entity.experience_orb.pickup`.

## Logika typowa dla nagród

- Dostępne tylko "dzisiaj"; nieodebrane w swoim dniu = stracone (komunikat, że trzeba odebrać następny).
- Nagroda ustawiana przez admina: komenda otwiera GUI z itemami, **po zamknięciu zapisuje**.
- Odbiór: sprawdź miejsce w eq; brak miejsca = wiadomość + dźwięk odmowy i **nie oznaczaj jako odebrane**.
- Po odbiorze odśwież GUI.

## Skript - błędy, które już wyłapaliśmy

Serwer użytkownika: Paper 1.21.x. Trzymaj się tego:

1. **`options:`** - wartości **bez cudzysłowów** (cudzysłowy się podwajają). Kolorowy prefiks wrzuć do funkcji `function kalPrefix() :: string:` i używaj `"%kalPrefix()% treść"`. Hex w `options` może kłócić się z `#` jako komentarzem.
2. **`loop` po liczbach:** `loop 1, 2, 3 and 4:` (z `and` przed ostatnim).
3. **Zakres:** `if {_d} is not between 1 and 24:`, nie `< 1 or > 24`.
4. **Argumenty komendy:** `argument 1`, `argument 2`, nie `arg-2`.
5. **Dźwięk:** `play sound "x" to player`, bez `with volume/pitch`.
6. **Klik w GUI:** `clicked item` nie działa, używaj `event-item`. Stan rozpoznawaj po lore: `set {_l} to "%lore of event-item%"` i `if {_l} contains "LPM":`. **Nie zmieniaj słów kluczowych w lore** bez zmiany warunków. Jeśli `event-item` też zawiedzie, spróbuj `event-slot`.
7. **Metadata GUI:** `open {_inv} to player` **przed** `set metadata value ... of player`, bo zamknięcie poprzedniego okna kasuje metadane.
8. **Odświeżenie po kliknięciu:** `wait 1 tick`, potem otwórz od nowa.
9. **Zapis z GUI admina:** `loop all items in event-inventory:` i `add loop-item to {lista::*}`, bez referencji do slotów.
10. **Sloty:** `set slot N of {_inv} to <item> named " "`.
11. Najpierw policz `{_n}` (np. `size of {lista::*}`), potem wstaw `%{_n}%` do tekstu, bez zagnieżdżonych `%...%`.
12. **Miejsce w eq:** `if {_p}'s inventory can't hold {lista::*}:`.
13. Blokuj też `on inventory drag:` i klik w całym GUI (`cancel event`) przy ustawionej metadata.
14. **Komenda z aliasem:** `aliases: kalendarz-adwentowy` (bez ukośnika).

## Przepływ

1. Weź najnowszą wersję pliku i układ użytkownika.
2. Ustal stany, komendy i kolory motywu.
3. Nazwy (premium-name) i lore (premium-lore) generuj według ich zasad.
4. Sprawdź listę błędów Skripta wyżej.
5. Oddaj cały plik + 2-4 punkty co zrobiłeś i założenia.
