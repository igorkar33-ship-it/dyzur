# Dyżur — instalacja na telefonie (Android)

Paczka zawiera kompletną aplikację PWA. Po wgraniu na GitHub Pages instaluje się
na telefonie jak zwykła aplikacja: ikona w szufladzie, pełny ekran, działa offline.

## Pliki

| Plik | Rola |
|------|------|
| `index.html` | cała aplikacja — interfejs, logika, dane |
| `manifest.webmanifest` | nazwa, ikona, kolory, tryb pełnoekranowy |
| `sw.js` | service worker — działanie bez internetu |
| `icon-192.png`, `icon-512.png`, `icon-512-maskable.png` | ikony |

## Wdrożenie — GitHub Pages (jednorazowo, ~10 minut)

1. Wejdź na `github.com` → **New repository**.
   - Nazwa: `dyzur`
   - Widoczność: **Public** (Pages nie działa na darmowym prywatnym repo)
   - Zaznacz **Add a README file** → **Create repository**
2. W repo: **Add file → Upload files**. Przeciągnij **zawartość** tego folderu
   (same pliki, nie folder `pwa`). → **Commit changes**
3. **Settings → Pages** (menu po lewej).
   - Source: **Deploy from a branch**
   - Branch: **main**, folder: **/ (root)** → **Save**
4. Odczekaj 1–2 minuty. Na górze strony Pages pojawi się adres:
   `https://TWOJ-LOGIN.github.io/dyzur/`

## Instalacja na telefonie

1. Otwórz ten adres w **Chrome** na Samsungu.
2. Chrome sam pokaże pasek **„Zainstaluj aplikację"**. Jeśli nie —
   menu ⋮ → **Zainstaluj aplikację** / **Dodaj do ekranu głównego**.
3. Ikona ląduje w szufladzie aplikacji. Od tej chwili działa bez internetu.

Ten sam adres wyślij tacie. Każdy telefon ma **własne, niezależne dane** —
nic się między wami nie miesza.

## Aktualizacja aplikacji

1. Wgraj nowy `index.html` do repo (Upload files nadpisuje).
2. W `sw.js` podbij numer w linii `const CACHE = 'dyzur-v4';` na `dyzur-v5`.
   **Bez tego telefon zostanie przy starej wersji.**
3. Telefon pobierze nową wersję przy następnym otwarciu (czasem przy drugim).

## Dane i kopia zapasowa

Dane siedzą w pamięci przeglądarki telefonu (`localStorage`), nie w chmurze.
Nie giną przy braku internetu ani przy aktualizacji aplikacji, ale **zniknęłyby
przy czyszczeniu danych Chrome lub zmianie telefonu**.

Dlatego raz w miesiącu: zakładka **Podsumowanie → Backup JSON**.
Plik trafia do Pobranych — wrzuć go na Dysk Google.
Odtworzenie: **Wczytaj backup** (dopisuje brakujące wpisy, nie duplikuje istniejących).

## Gdyby coś nie działało

- **Brak opcji „Zainstaluj"** — sprawdź, czy adres zaczyna się od `https://`.
  Bez HTTPS instalacja nie zadziała, dlatego GitHub Pages, a nie plik lokalny.
- **Aplikacja nie widzi zmian** — nie podbity `CACHE` w `sw.js` (punkt 2 wyżej).
- **Puste ekrany po aktualizacji** — Chrome → ustawienia witryny → wyczyść dane
  aplikacji, ale **najpierw zrób Backup JSON**, bo to skasuje godziny.
