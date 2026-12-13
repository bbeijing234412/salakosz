# Sale do kosza – uruchomienie pod własnym adresem

Potrzebny komputer, konto Google i konto GitHub. Nazwy przycisków mogą się trochę różnić.

## 1. Baza (Firebase, darmowy plan Spark)
1. https://console.firebase.google.com → nowy projekt (Analytics możesz wyłączyć).
2. **Firestore Database → Create database**, lokalizacja w Europie, tryb **production**.
3. **Rules**: wklej całość `firestore.rules` i kliknij **Publish**.
4. **Project settings → Your apps → Web (`</>`)**: przepisz `apiKey`, `authDomain`, `projectId`, `appId` do `config.js`.

## 2. Strona (GitHub Pages)
1. Repozytorium `salakosz` (na darmowym koncie publiczne).
2. **Add file → Upload files**: `index.html` i `config.js`.
3. **Settings → Pages → Deploy from a branch → main / (root) → Save**.
4. Adres: `https://TWOJA-NAZWA.github.io/salakosz/`.

Na tym etapie działa wszystko poza czasami na żywo.

## 3. Czasy z Google Maps (opcjonalne, wymaga karty płatniczej)
1. https://console.cloud.google.com → wybierz ten sam projekt → włącz rozliczenia (**Billing**).
2. **APIs & Services → Library**: włącz **Maps JavaScript API** i **Routes API**.
3. **Credentials → Create credentials → API key**. Nie używaj tu klucza z Firebase.
4. Edytuj nowy klucz:
   - **Application restrictions → Websites**: `https://TWOJA-NAZWA.github.io/*`
   - **API restrictions**: tylko Maps JavaScript API i Routes API.
5. Ustaw dzienny limit, żeby nie dostać rachunku: **Google Maps Platform → Quotas → Routes API → Edit**, np. 300 elementów dziennie dla Route Matrix. Dodaj też **Billing → Budgets & alerts** (alert tylko powiadamia, nie blokuje).
6. Wpisz klucz do `MAPS_API_KEY` w `config.js` i wrzuć plik ponownie.

Zużycie: jedna szkoła to 9 elementów, grupa 10 szkół to 90. Darmowy limit dla tras z ruchem (SKU Pro) to 5000 miesięcznie, więc np. 10 pobrań po 20 szkół (1800) mieści się z zapasem.
Cennik: https://developers.google.com/maps/billing-and-pricing/pricing

## Jak działają grupy
- **Rozmawialiśmy:** status „Odebrali”, „Czekamy”, „Wolne terminy”, „Zarezerwowane” albo zapisany przez Was cennik/harmonogram. Tylko dla tej grupy jest przycisk pobierania czasów.
- **Jeszcze bez rozmowy:** reszta, także po 1–3 nieudanych próbach.
- **Odpadły:** status „Nie wynajmują” lub 4 razy „Nie odebrali” z rzędu. Powrót: notatka ze statusem „Przywróć na listę”.

## Aktualizacje
Gdy dostaniesz nową wersję, podmień w repozytorium `index.html`. **Nie nadpisuj `config.js`** (tam są Twoje ustawienia i klucz). Jeśli zmieniły się `firestore.rules`, wklej je ponownie w Firebase. Po minucie lub dwóch wystarczy odświeżyć stronę; notatki i cenniki zostają w bazie.

## Jak liczone są czasy na żywo
Najbliższy wybrany dzień tygodnia; dojazd: średnia z wyjść o 17:30 i 19:00, powrót: 21:15 i 22:30.
Auto uwzględnia przewidywany ruch, MPK – rozkład. Wyników strona nie zapisuje (zasady Google).

## Bezpieczeństwo
Nie ma kodu ani logowania. Każdy, kto trafi na stronę lub repozytorium, może dodawać i usuwać notatki oraz nadpisywać cenniki. Nie wpisuj prywatnych danych, a ważne ustalenia trzymajcie też u siebie.
