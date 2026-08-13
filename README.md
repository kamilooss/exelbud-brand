# exelbud.pl — mirror strony + warstwa marki

Źródło design systemu dla **Claude Design**. Statyczna kopia strony
**https://www.exelbud.pl/** (WordPress + Divi), pobrana 2026-08-13,
uzupełniona o jednoznacznie oznaczoną warstwę marki.

## 👉 Zacznij od `brand/BRAND.md`

Repo zawiera dwa rodzaje treści i mieszanie ich daje zły wynik:

| | Co to jest | Jak traktować |
|---|---|---|
| **`brand/`** | tokeny, logo, fonty, specyfikacja | **kanoniczne źródło marki** |
| `index.html` i podstrony | wyrenderowane strony | realne przykłady — układ, ton, prezentacja oferty |
| `wp-content/themes/Divi/` | motyw z rynku | **zignoruj — to nie jest marka** |
| `wp-includes/` | biblioteki WordPressa | zignoruj |

Przy sprzeczności między `brand/` a CSS motywu **wygrywa `brand/`**.

## Warstwa marki

```
brand/
├── BRAND.md        opis marki, co jest a co nie jest tożsamością
├── tokens.css      tokeny CSS + przycisk CTA odwzorowany 1:1 z produkcji
├── specimen.html   wizualna specyfikacja — otwórz w przeglądarce
├── logo/           logo ExelBud (bez logotypów partnerów)
└── fonts/          Montserrat woff2, latin + latin-ext, licencja OFL
```

Skrót najważniejszego:

- akcent **`#e02b20`**, treść `#474747`, biel `#ffffff`, szarości `#ededed` / `#b2b2b2`
- **Montserrat** — jedyny krój marki; 700/800 nagłówki wersalikami, 400 treść
- **`border-radius: 0`** — proste krawędzie jako celowa cecha marki
- `#e09900`, `#ff741a` oraz Poppins, Roboto Condensed, PT Sans, Open Sans
  to **domyślne ustawienia Divi, nie marka**
- logotypy Orlex Invest i Tynki Fach-Bud w `wp-content/uploads/` należą do
  **partnerów**, nie do ExelBudu

## Zawartość mirrora

6 podstron, ok. 120 zasobów. Linki przepisane na względne, więc kopia działa
offline i pod GitHub Pages bez zmian.

```
index.html                          Start
o-nas/                              O nas
realizacje/                         Realizacje
mieszkaniowy-rachunek-powierniczy/  Mieszkaniowy rachunek powierniczy
rzeszow-ul-miejska-v-etap/          Rzeszów – ul. Miejska – V etap
kontakt/                            Kontakt
wp-content/uploads/                 zdjęcia i wizualizacje inwestycji
```

## Czego tutaj nie ma

To kopia **wygenerowanego HTML-a**, nie kod źródłowy serwera. Bez dostępu do
hostingu nie da się pobrać plików PHP, bazy danych ani konfiguracji.
Nie działa formularz kontaktowy i wyszukiwarka — wymagają PHP.

## Podgląd lokalny

```bash
python3 -m http.server 8777
```

Strona: http://localhost:8777/ · specyfikacja marki:
http://localhost:8777/brand/specimen.html

## Prawa

Treść, zdjęcia i znaki towarowe należą do ExelBud; wykorzystanie poza
pracami nad marką wymaga zgody właściciela strony. Montserrat rozpowszechniany
na licencji SIL Open Font License 1.1.
