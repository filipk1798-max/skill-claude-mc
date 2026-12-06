---
name: hologramy-mc-styl
description: Tworzenie i poprawianie hologramów do serwera Minecraft (FancyHolograms - holograms.yml z NPC, oraz hologramy skrzyń/crate w configach z polem hologram.lines) w ustalonym stylu serwera - gradient hex małymi kapitalikami, biały tekst, kolorowe PPM/LPM i podkreślone słowo kluczowe. Używaj zawsze, gdy użytkownik wklei config z hologramami (text:, lines:, npc-..., linkedNpc, &#RRGGBB), poprosi o "ulepsz hologram", "zrób hologram", "ładniejszy hologram", "popraw tekst na NPC", nowego NPC, nowy kolor, skrzynię albo gradient - nawet jeśli nie użyje słowa "hologram".
---

# Hologramy MC - styl serwera

Użytkownik prowadzi polski serwer Minecraft. Wkleja YAML z hologramami (FancyHolograms oraz hologramy skrzyń) i oczekuje **gotowego, wklejalnego pliku** w jego stylu. Odpowiadaj po polsku, krótko.

## Najważniejsze zasady (użytkownik już na nie narzekał)

1. **Nie przesadzaj.** Hologram ma być mały i czysty. Dla NPC to dokładnie 4 linie (tytuł, pusta, 2 linie opisu). Żadnych ramek, separatorów, ozdobnych symboli, podtytułów ani dodatkowych sekcji, chyba że użytkownik o to poprosi.
2. **Zachowaj jego styl**, tylko go dopieszczaj. Nie wymyślaj nowego layoutu.
3. **Skala `1.4` zostaje.** Nigdy nie zwiększaj. Zmniejszaj tylko na wyraźną prośbę (np. `1.0`, we wszystkich trzech polach `scale_x/y/z`).
4. **Nie ruszaj** niczego poza tekstem: `location` (x, y, z, yaw, pitch), `visibility_distance`, `linkedNpc`, `persistent`, `translation_*`, `background` itd. zostają dokładnie jak w wklejonym pliku. Użytkownik często zmienia pozycje między wiadomościami, więc zawsze bierz **najnowszą wklejoną wersję** jako bazę.
5. **Zwracaj cały plik**, nie fragmenty, w jednym bloku ```yaml. Hologramów, których nie dotyczy zmiana, nie modyfikuj ani znaku.
6. **Po bloku kodu**: krótka lista (2-4 punkty) co zmieniłeś. Bez lania wody.

## Typowy błąd do wyłapywania: kopiowane teksty

Użytkownik duplikuje hologram (np. discord -> warpy -> sklep) i zmienia tylko tytuł. Zostają **stare kolory PPM/LPM i stary opis** ("link do discorda", "ulepszeń ekwipunku"). Przy każdym wklejeniu sprawdź każdy NPC:
- czy PPM/LPM i podkreślone słowo mają kolor **tego** NPC (z jego gradientu),
- czy opis pasuje do nazwy NPC.

Napraw je, a w odpowiedzi napisz, jakie założenie przyjąłeś o funkcji NPC (np. "zakładam, że sklep otwiera menu, nie wysyła linku").

## Szablon NPC (FancyHolograms)

```yaml
    text:
    - '<GRADIENT TYTUŁU>'
    - ''
    - '&fKliknij &#MAIN&lPPM &flub &#MAIN&lLPM&f,'
    - '&faby <czasownik> <reszta> &#LIGHT&n<słowo kluczowe>&f <reszta>!'
```

- `&f` = biały tekst opisu.
- `&#MAIN&lPPM` / `&#MAIN&lLPM` = **pierwszy kolor gradientu tytułu** (najciemniejszy/najintensywniejszy), pogrubiony.
- `&#LIGHT&n...` = jaśniejszy odcień z gradientu, **podkreślone jedno słowo kluczowe** (np. "link", "sklep", "warpów", "enderchest").
- Zdanie w opisie dzielimy na 2 linie mniej więcej równo. Typowe formuły:
  - "aby otrzymać link do ..." / "aby otworzyć menu ..." / "aby otworzyć sklep z przedmiotami!" / "aby teleportować się na AFK!"
- Cały tekst z polskimi znakami, bez angielskiego.

## Tytuł: gradient + małe kapitaliki

Tytuł jest **zawsze**: małymi kapitalikami (Unicode), pogrubiony (`&l` przy każdej literze) i z gradientem hex **na każdą literę**: `&#RRGGBB&l<litera>`.

### Mapa małych kapitalików

```
a→ᴀ b→ʙ c→ᴄ d→ᴅ e→ᴇ f→ꜰ g→ɢ h→ʜ i→ɪ j→ᴊ k→ᴋ l→ʟ m→ᴍ
n→ɴ o→ᴏ p→ᴘ q→ǫ r→ʀ s→ѕ t→ᴛ u→ᴜ v→ᴠ w→ᴡ x→x y→ʏ z→ᴢ
```

Uwaga: `s` to **cyrylickie `ѕ`** (U+0455), tak jak w istniejących configach. Polskie znaki w tytule upraszczamy (ą→ᴀ, ę→ᴇ, ł→ʟ, ó→ᴏ, ś→ѕ, ż/ź→ᴢ, ć→ᴄ, ń→ɴ).

### Gradient jest symetryczny

Kolor idzie od koloru głównego do jasnego **na środku** i z powrotem do głównego (efekt "błysku" w środku). Środek może dochodzić do prawie białego (`#FFFFFF`/`#CDFFBF`). Pierwsza i ostatnia litera mają dokładnie kolor główny.

Przykład (zielony, "ITEMSHOP"):
`&#65DB44&lɪ&#7FE463&lᴛ&#99ED82&lᴇ&#B3F6A0&lᴍ&#CDFFBF&lѕ&#AAF396&lʜ&#88E76D&lᴏ&#65DB44&lᴘ`

### Generator gradientu (użyj zamiast liczyć na oko)

Odpal w bash/pythonie dla nowego tytułu i koloru:

```python
SC = dict(zip("abcdefghijklmnopqrstuvwxyz",
              "ᴀʙᴄᴅᴇꜰɢʜɪᴊᴋʟᴍɴᴏᴘǫʀѕᴛᴜᴠᴡxʏᴢ"))
PL = dict(zip("ąćęłńóśźż", "acelnoszz"))

def grad(text, main_hex, white=0.8):
    main = [int(main_hex[i:i+2], 16) for i in (0, 2, 4)]
    peak = [round(c + (255 - c) * white) for c in main]
    letters = [PL.get(c, c) for c in text.lower()]
    idx = [i for i, c in enumerate(letters) if c != " "]
    n = len(idx)
    out, k = "", 0
    for c in letters:
        if c == " ":
            out += " "
            continue
        t = 1 - abs((k / max(n - 1, 1)) * 2 - 1)   # 0 na brzegach, 1 na środku
        col = "".join(f"{round(m + (p - m) * t):02X}" for m, p in zip(main, peak))
        out += f"&#{col}&l{SC.get(c, c)}"
        k += 1
    return out

print(grad("warpy", "FFF23A"))
```

Kolor `LIGHT` do podkreślonego słowa weź jako ~60-70% w stronę bieli od koloru głównego (albo jeden z jaśniejszych kolorów z gradientu).

### Długie tytuły z kilkoma słowami

Gradient przechodzi przez spacje bez przerwy (spacja bez kodu koloru). Plugin sam zawija dłuższe linie w pliku YAML po zapisie; ty pisz tytuł **w jednej linii** w apostrofach.

## Paleta kolorów używana na serwerze

| NPC / motyw | Kolor główny |
|---|---|
| itemshop, zielony | `65DB44` |
| sklep, jaskrawa zieleń | `03FF00` |
| afk / teleport, niebieski | `4498DB` |
| discord | `3A57FF` |
| ulepszenia, czerwony | `FC5C5C` |
| enderchest, fiolet | `9863E7` |
| warpy, żółty | `FFF23A` |
| złoty (legendarna) | `FCD05C` |
| jasnoniebieski (skrzynia AFK) | `5DB7FF` |

Dla nowego NPC dobierz kolor pasujący do tematu i nieużyty jeszcze w sąsiednich hologramach. Jeśli użytkownik poda kolor, użyj dokładnie jego.

## Hologramy skrzyń (pole `hologram.lines`)

Inny plugin, inny format. Zachowaj **układ użytkownika**: migające `K` po bokach, `≡` przy statystykach, stały prefiks "skrzynia" i nazwa rzadkości z gradientem.

```yaml
hologram:
  enabled: true
  height: 1.2
  lines:
  - '&8&kK &f&lsᴋʀᴢʏɴɪᴀ <GRADIENT RZADKOŚCI> &8&kK'
  - ''
  - '&8≡ &fJakość dropu: &#MAIN&l★★★&#LIGHT☆☆ &8≡'
  - '&8≡ &fOtwarto już: &#MAIN&l%opened% &8≡'
  - ''
  - '&fKliknij &#MAIN&lPPM&f, aby &#LIGHT&notworzyć&f!'
```

Zasady dla skrzyń:
- **Zamiast `&2`** (ciemna zieleń vanilla) używaj koloru **danej skrzyni** (`&#MAIN`). `&f` zostaje tam, gdzie był biały tekst.
- Puste linie jako `''`, nie `'&f'`.
- Gwiazdki: zdobyte `★` w kolorze głównym i pogrubione, puste `☆` w jaśniejszym odcieniu. Liczba gwiazdek zostaje taka jak w oryginale (np. 3 z 5, 5 z 5).
- `%opened%` zostaje jako placeholder, tylko koloruj.
- Ostatnia linia "Kliknij PPM, aby otworzyć!" jest dodatkiem; zaznacz w odpowiedzi, że można ją usunąć razem z pustą linią nad nią i że PPM trzeba zmienić na LPM, jeśli skrzynia otwiera się inaczej.
- Blok `particles:` zostaw bez zmian, chyba że użytkownik chce zmienić kolor cząsteczek (`color: '#RRGGBB'` dopasowany do skrzyni).
- Pozostałe pola (`preview-gui`, `permission`, `key-amount`, `animation`, `model` itd.) nie ruszaj.
- Kilka skrzyń naraz: zwróć każdą w osobnym bloku ```yaml z podpisem rzadkości (np. **Epicka (fiolet)**).

## Przepływ pracy

1. Weź najnowszą wersję pliku od użytkownika.
2. Zidentyfikuj, co ma się zmienić (nowy NPC? poprawka kopii? kolor? rozmiar?). Jeśli prośba jest ogólna ("ulepsz"), popraw tylko to, co faktycznie wygląda źle (kopiowane teksty, `&2` zamiast koloru motywu, brak spacji/odstępu), reszty nie przerabiaj.
3. Gradienty generuj skryptem z sekcji wyżej, nie ręcznie.
4. Sprawdź: skala 1.4, pozycje bez zmian, apostrofy przy każdej linii tekstu, wcięcia YAML (4 spacje przed `text:`, `- '...'` na tym samym poziomie), `linkedNpc` nietknięte.
5. Oddaj cały plik + krótkie podsumowanie zmian + ewentualne założenie ("zakładam, że ten NPC robi X; jeśli nie, zmień tekst").

## Dodatkowe uwagi

- Gdy użytkownik skomentuje "za duże", "tak dużo tego", "słabo" - to sygnał, że poszedłeś za daleko od jego stylu. Wróć do jego oryginału i zmieniaj mniej.
- Jeśli prosi o "mniejszy tekst", zmniejsz skalę (np. 1.0) tylko dla wskazanego hologramu.
- Jeśli prosi o "inne kolory PPM", zmień tylko kolor `&#MAIN` przy PPM/LPM, nie przebudowuj reszty.
- Opcjonalnie możesz zaproponować (ale nie wprowadzaj bez pytania): półprzezroczyste tło (`background: '#80000000'`), inne znaki zdobiące, wariant "premium".
- Nie używaj `&k` (migające litery) w nowych hologramach NPC. W hologramach skrzyń zostaw `&8&kK`, bo to element stylu użytkownika.
