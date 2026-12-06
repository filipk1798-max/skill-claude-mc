---
name: premium-lore
description: Pisanie ładnego lore itemów do serwera Minecraft - układ linii, punktory ≡, status w kapitalikach, pogrubione wartości w kolorze motywu, jedno podkreślone słowo kluczowe, bezpieczne znaczki. Używaj, gdy użytkownik prosi o "lore", "opis itemu", "ładniejsze lore", opis nagrody, sklepu, questa, skrzyni albo poprawę wyglądu lore - nawet jeśli nie użyje słowa "lore". Nazwy i gradienty robi skill premium-name.
---

# Premium lore

Polski serwer Minecraft. Odpowiadaj po polsku, krótko, oddawaj gotowy kod.

## Zasady

1. **Bez przesady.** Lore ma 3-6 linii. Bez ramek, długich separatorów i dodatkowych sekcji.
2. **Żadnych strzałek `>>` ani `»`.** Punktory to `≡` albo `•`.
3. Zdania zwykłym pismem, **kapitaliki tylko w nagłówkach i statusach**.
4. Tekst po polsku, z polskimi znakami.
5. Jeden znaczek na linię, nie więcej.
6. Gdy użytkownik napisze "za dużo", "słabo", "za bardzo" - wróć do prostszego stylu, mniej linii i kolorów.
7. Kolory i gradienty bierz z `premium-name` (paleta + generator).

## Anatomia

```
""
"&8≡ &fStatus: <#MAIN>&l✓ ᴏᴅᴇʙʀᴀɴᴇ"
"&8≡ &fPrzedmiotów: <#MAIN>&l%ilosc%"
""
"&fKliknij <#MAIN>&lLPM&f, aby <#LIGHT>&nodebrać&f nagrodę!"
```

- Pierwsza linia pusta.
- Linie informacyjne: `&8≡ &f` + opis + wartość w `<#MAIN>&l...`.
- Status: małe kapitaliki, pogrubione, w kolorze motywu, znaczek z przodu.
- Linia akcji na końcu, po pustej linii: `&f` tekst, `LPM`/`PPM` w kolorze głównym i pogrubione, **jedno** słowo kluczowe w jaśniejszym kolorze z `&n`.
- Linię akcji ma tylko stan, w którym coś da się kliknąć.

## Stany (kalendarz, sklep, questy, nagrody)

| Stan | Kolor główny | Jasny | Znaczek | Treść |
|---|---|---|---|---|
| dostępne | `FCD05C` | `FFE9A8` | brak | linia akcji "Kliknij LPM, aby odebrać" |
| odebrane | `65DB44` | `B3F6A0` | `✓` | "Nagroda jest już odebrana." |
| stracone | `FC5C5C` | `FFA3A3` | `✘` | "Nie odebrałeś nagrody w tym dniu." |
| zablokowane | `4498DB` | `9CCBF2` | `⌛` | "Odblokuje się X grudnia." |

Każdy stan ma własny kolor, żeby od razu było widać różnicę.

## Znaczki

Tylko ze `znaczki.txt` użytkownika i **bez VS16** (U+FE0F), bo inaczej wychodzą jako kolorowe emoji:

`☆ ★ ≡ ∙ • ✓ ✘ × ≈ ⌛ ❤ ❄ ☠ ⚔ ⚠ ① ② ③ ④ ⑤ ⑥ ⑦ ⑧ ⑨ ⑩`

Nie używaj `✔️`, `☃️` itp. z doklejonym VS16. Gdy znaczek ma wersję z i bez, bierz bez.

- `≡` punktor, `✓` i `✘` status, `⌛` oczekiwanie, `★` / `☆` ocena (zdobyte `★` w kolorze głównym i pogrubione, puste `☆` w jaśniejszym).

## Wiadomości na czacie (pasują do lore)

Prefiks z gradientem kapitalików + ` &8≡ &f` + zwykły tekst, ważne słowo w kolorze motywu. Przykład: `<prefiks> &8≡ &fOdebrano nagrodę z dnia <#FCD05C>&l5&f!`

## Przepływ

1. Ustal stan/typ itemu i kolor motywu.
2. Złóż lore według anatomii.
3. Oddaj kod i 2-4 punkty co zrobiłeś.
