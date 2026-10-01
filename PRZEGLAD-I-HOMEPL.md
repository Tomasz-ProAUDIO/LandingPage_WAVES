# WAVES × ProAUDIO — pierwsza wersja do przeglądu

Adres docelowy: waves.proaudio.pl. Wersja z 1 października 2026 r.

## Zawartość

14 podstron: główna, Live Sound, Hardware, 7 kart rozwiązań, dokumentacja, kontakt, WAVES w Polsce i 404. Wyszukiwanie działa lokalnie. Karty produktów wypełniają nazwę rozwiązania na stronie kontaktu. Przygotowanie wiadomości otwiera program pocztowy z odbiorcą waves@proaudio.pl, tematem i treścią; strona nie wysyła wiadomości przez serwer.

Nie ma cen, koszyka, analityki ani połączenia z bazą danych. Wszystkie wymagane zasoby są lokalne, poza odnośnikami do serwisów producenta i ProAUDIO. Zachowano oryginalny znak ProAUDIO z dostarczonego archiwum ADAMSON. Napis WAVES jest typograficznym oznaczeniem, nie oryginalnym plikiem logo.

## Co pozostaje przed zatwierdzeniem

To działający prototyp funkcjonalny, a nie wierna kopia aktualnego waves.com. W tym środowisku brak dostępu do witryny producenta. Układ, font, kolory, zdjęcia, oryginalny znak WAVES i kompletność oferty wymagają porównania z materiałami producenta. Nie użyto wygenerowanych zdjęć udających sprzęt WAVES.

Opisy są redakcyjnym punktem wyjścia na podstawie ogólnej wiedzy o rozwiązaniach, nie zweryfikowaną aktualną specyfikacją producenta. Lista zawiera rodziny i platformy, nie pełny katalog SKU. Nie potwierdzono bieżącej dostępności, wersji, licencji, wymaganych urządzeń i kompatybilności. Nie wpisano niezweryfikowanych parametrów liczbowych. Biblioteka dokumentacji zawiera odnośnik do wsparcia producenta; nie zawiera lokalnych PDF. Przed publikacją uzupełnić oryginalne materiały, dane firmowe i informacje prawne adekwatne do rzeczywistego wdrożenia.

Na podstronach widoczny jest status przeglądu, ustawiono noindex,nofollow, a robots.txt blokuje indeksowanie. Należy zachować je do zatwierdzenia.

## Sprawdzenie

Sprawdzono wszystkie lokalne odnośniki w 14 HTML: bez brakujących plików. Sprawdzono składnię JavaScript narzędziem Node. Automatyczne sprawdzenie w przeglądarce nie ukończyło się: dostępny Chromium nie uruchamia się w ograniczeniach środowiska. Działanie wyszukiwarki, menu, kontaktu oraz widoki mobilne wymagają przeglądu w przeglądarce użytkownika.

## Podgląd lokalny

Rozpakuj WAVES-PROAUDIO-PRZEGLAD.zip i otwórz waves-proaudio/index.html. Alternatywnie uruchom w katalogu strony: python3 -m http.server 8010. Następnie otwórz http://localhost:8010.

## Wgranie na home.pl po zatwierdzeniu

1. Utwórz waves.proaudio.pl, przypisując osobny, pusty katalog. Nie zmieniaj katalogu działającego proaudio.pl ani ADAMSON.
2. Wgraj zawartość waves-proaudio, wraz z .htaccess. index.html ma być w katalogu głównym subdomeny. Ten dokument i build.py są poza paczką publiczną.
3. Włącz SSL w panelu home.pl. Zweryfikuj obsługę .htaccess; plik zawiera wyłączenie listowania katalogów i stronę 404, bez automatycznego wymuszania przekierowań.
4. Sprawdź stronę główną, katalog, karty, menu mobilne, wyszukiwanie i przygotowanie wiadomości.
5. Dopiero po kolaudacji usuń status przeglądu, noindex,nofollow i blokadę robots.txt, przygotuj sitemap.xml z rzeczywistymi adresami.

Nie wykonano publikacji, zmian DNS ani wysyłki wiadomości. Paczka jest przeznaczona do przeglądu, nie do publikacji jako finalny serwis producenta.
