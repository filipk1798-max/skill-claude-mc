---
name: premium-name
description: Tworzenie ładnych nazw itemów, tytułów i napisów do serwera Minecraft - gradient hex małymi kapitalikami z symetrycznym "błyskiem" na środku, pogrubiony, plus paleta kolorów serwera. Używaj, gdy użytkownik prosi o "nazwę itemu", "gradient", "kapitaliki", "ładny tytuł", "nazwę gradientową", nowy kolor motywu albo poprawę nazwy - nawet jeśli nie użyje słowa "gradient".
---

# Premium name - nazwy i gradienty

Polski serwer Minecraft. Odpowiadaj po polsku, krótko, oddawaj gotowy tekst do wklejenia.

## Zasady

1. **Nie rób gradientów ręcznie.** Zawsze generuj skryptem z sekcji niżej.
2. Nazwa = małe kapitaliki + `&l` przy każdej literze + gradient hex **na każdą literę**.
3. Gradient jest **symetryczny**: kolor główny na brzegach, najjaśniejszy na środku. Pierwsza i ostatnia litera mają dokładnie kolor główny.
4. Liczby, nazwy graczy i nazwy własne zostają normalnym pismem (bez kapitalików), zwykle `<główny>&l<wartość>`.
5. Jeśli użytkownik poda kolor, użyj dokładnie jego. Jeśli nie, dobierz z palety pasujący do tematu.
6. Bez ozdobników, ramek i strzałek `>>` / `»`.

## Format koloru

| Gdzie | Format |
|---|---|
| Skript | `<#RRGGBB>&l` |
| Pluginy (FancyHolograms, DeluxeMenus, configi) | `&#RRGGBB&l` |

Przykład (dzień 5, złoty, Skript):
`<#FCD05C>&lᴅ<#FDE39D>&lᴢ<#FEF6DE>&lɪ<#FDE39D>&lᴇ<#FCD05C>&lɴ <#FCD05C>&l5`

## Mapa małych kapitalików

```
a→ᴀ b→ʙ c→ᴄ d→ᴅ e→ᴇ f→ꜰ g→ɢ h→ʜ i→ɪ j→ᴊ k→ᴋ l→ʟ m→ᴍ
n→ɴ o→ᴏ p→ᴘ q→ǫ r→ʀ s→ѕ t→ᴛ u→ᴜ v→ᴠ w→ᴡ x→x y→ʏ z→ᴢ
```

`s` to **cyrylickie `ѕ`** (U+0455). Polskie znaki upraszczamy: ą→ᴀ, ć→ᴄ, ę→ᴇ, ł→ʟ, ń→ɴ, ó→ᴏ, ś→ѕ, ź/ż→ᴢ.

## Generator

```python
SC = dict(zip("abcdefghijklmnopqrstuvwxyz",
              "ᴀʙᴄᴅᴇꜰɢʜɪᴊᴋʟᴍɴᴏᴘǫʀѕᴛᴜᴠᴡxʏᴢ"))
PL = dict(zip("ąćęłńóśźż", "acelnoszz"))
FMT = "<#{}>"        # dla pluginów: "&#{}"

def sc(text):
    return "".join(SC.get(PL.get(c, c), c) for c in text.lower())

def grad(text, main_hex, white=0.8):
    main = [int(main_hex[i:i+2], 16) for i in (0, 2, 4)]
    peak = [round(c + (255 - c) * white) for c in main]
    letters = [PL.get(c, c) for c in text.lower()]
    n = len([c for c in letters if c != " "])
    out, k = "", 0
    for c in letters:
        if c == " ":
            out += " "
            continue
        t = 1 - abs((k / max(n - 1, 1)) * 2 - 1)
        col = "".join(f"{round(m + (p - m) * t):02X}" for m, p in zip(main, peak))
        out += FMT.format(col) + "&l" + SC.get(c, c)
        k += 1
    return out

print(grad("dzien", "FCD05C"))
```

Spacje przechodzą bez kodu koloru, gradient płynie przez całe słowa. Kolor jasny (do podkreśleń w lore) = ok. 60-70% w stronę bieli od głównego.

## Paleta serwera

| Motyw | Kolor główny | Jasny |
|---|---|---|
| złoty, nagroda | `FCD05C` | `FFE9A8` |
| zielony, itemshop | `65DB44` | `B3F6A0` |
| jaskrawa zieleń, sklep | `03FF00` | |
| czerwony, ulepszenia | `FC5C5C` | `FFA3A3` |
| niebieski, afk/teleport | `4498DB` | `9CCBF2` |
| jasnoniebieski | `5DB7FF` | |
| fiolet, enderchest | `9863E7` | |
| żółty, warpy | `FFF23A` | |
| discord | `3A57FF` | |

Gdzie brak jasnego, policz go z `white=0.65`.

## Przepływ

1. Ustal tekst nazwy i kolor.
2. Wygeneruj gradient skryptem.
3. Oddaj gotowy ciąg (w bloku kodu) i jednym zdaniem napisz, jaki kolor przyjąłeś.
