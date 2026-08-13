# ExelBud — marka

**Przeczytaj to przed analizą repozytorium.**

ExelBud to deweloper mieszkaniowy z Rzeszowa. Buduje osiedla domów i mieszkań,
sprzedaż prowadzi z otwartym mieszkaniowym rachunkiem powierniczym.

---

## Co w tym repo jest marką, a co nie

To repozytorium jest **statycznym mirrorem strony na WordPressie z motywem
Divi**. Rozróżnienie jest kluczowe, bo większość kodu tutaj nie ma nic
wspólnego z tożsamością ExelBudu.

| Katalog | Status | Co z tym zrobić |
|---|---|---|
| `brand/` | **kanoniczne źródło marki** | stąd bierz kolory, typografię, logo, kształt |
| `index.html` i podstrony | **realne przykłady** | stąd czytaj układ, ton, sposób prezentacji inwestycji |
| `wp-content/uploads/` | zdjęcia i wizualizacje | materiał wizualny inwestycji — patrz zastrzeżenie o logotypach niżej |
| `wp-content/themes/Divi/` | **generyczny framework** | zignoruj — to motyw z rynku, nie marka |
| `wp-includes/` | biblioteki WordPressa | zignoruj |

Reguła: **przy sprzeczności między `brand/` a CSS motywu wygrywa `brand/`.**

---

## Kolory

Kanoniczne:

| Hex | Rola |
|---|---|
| `#e02b20` | akcent — tło CTA, aktywna pozycja menu, ikony |
| `#474747` | tekst treści na jasnym tle |
| `#ffffff` | tło podstawowe |
| `#f8f8f8` | tło alternatywne |
| `#ededed`, `#d6d6d6` | linie i obramowania |
| `#b2b2b2` | tekst drugorzędny |

**Nie są kolorami marki**, mimo że występują w kodzie:

| Hex | Czym naprawdę jest |
|---|---|
| `#e09900` | globalny kolor linków motywu Divi (`a{color:#e09900}`) |
| `#ff741a` | tło przycisku CTA w nawigacji — trzeci ciepły ton |
| `#ffbc7e` | `border-color` przycisków, niewidoczny bo `border:0` |

Na żywej stronie trzy ciepłe akcenty współistnieją. To niespójność wdrożenia
motywu, nie decyzja projektowa. Kanoniczny jest `#e02b20`, bo siedzi na
głównym przycisku CTA i na aktywnej pozycji menu.

---

## Typografia

**Montserrat** — jedyny krój marki. Pliki w `brand/fonts/`, warianty latin
i latin-ext (pełne polskie znaki diakrytyczne).

| Rola | Waga | Cechy |
|---|---|---|
| Nagłówki | 700 / 800 | wersaliki, tracking −0.02em |
| Nawigacja | 700 | wersaliki |
| Treść | 400 | interlinia 1.6 |

Poppins, Roboto Condensed, PT Sans i Open Sans występują w repo, bo ładuje
je motyw Divi. **Nie należą do marki.**

---

## Kształt

**Zero zaokrągleń.** `border-radius: 0px` — potwierdzone dziesięcioma
wystąpieniami w CSS oraz klasą przycisku `.cta`. To celowa cecha marki,
a nie brak stylowania: proste krawędzie wszędzie, także na przyciskach,
kartach i obrazach.

Jednostka bazowa odstępów: **8px**.

Przycisk CTA, wartości produkcyjne: tło `#e02b20`, tekst biały, `border: 0`,
`padding: 14px 15px`, `border-radius: 0`, waga 700.

---

## Logo

Znak marki: **`brand/logo/exelbud-logo.png`** — używany w nagłówku wszystkich
sześciu podstron.

⚠️ **Ostrzeżenie.** W `wp-content/uploads/2020/03/` leżą także logotypy
firm partnerskich: `orlex-invest-logo.png`, `Tynki-Fach-Bud-Logo.png`
oraz `logo.png`. **To nie są logotypy ExelBudu.** Nie wyprowadzaj z nich
kolorów, typografii ani kształtu znaku.

---

## Zastosowanie systemu

Materiały sprzedażowe o stałym kadrze, nie interfejsy aplikacji:

- landing page'y pod pojedyncze inwestycje
- kreacje reklamowe w kadrach 1200×628, 1200×1200, 1080×1350, 1080×1920
  (Google Ads, Meta)
- jednostronicowe karty oferty do PDF

Odbiorca: osoba kupująca mieszkanie w Rzeszowie i okolicy, porównująca
równolegle 3–5 inwestycji, wrażliwa na termin oddania i wiarygodność
wykonawcy.

---

## Świat wizualny

Słownik, z którego można czerpać swobodnie: budowa w toku, materiał
i faktura, geometria elewacji, rzuty i dokumentacja techniczna, skala ludzka
na osiedlu.

Czego unikać, bo czyta się jak domyślny output AI i nie buduje wiarygodności
wykonawcy: stockowi ludzie w kaskach, uściski dłoni, siatki ikon w trzech
kolumnach, gradienty na tekście, karty z cieniem, zaokrąglone przyciski
w stylu SaaS.

Kompozycja, kadrowanie i sposób prowadzenia narracji pozostają otwarte —
różnorodność układów jest pożądana. Niezmienne są tożsamość marki,
czytelność i jeden dominujący punkt uwagi na kreację.

---

## Pliki

```
brand/
├── BRAND.md        ten dokument
├── tokens.css      tokeny CSS + komponent odniesienia
├── specimen.html   wizualna specyfikacja (otwórz w przeglądarce)
├── logo/           logo ExelBud
└── fonts/          Montserrat woff2 (OFL) + CSS
```
