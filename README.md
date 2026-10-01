# WAVES × ProAUDIO

Polski serwis Live Sound i Hardware dla waves.proaudio.pl. Pierwszy prototyp do przeglądu; nie został opublikowany na home.pl.

## Podgląd

Otwórz `index.html` lub uruchom `python3 -m http.server 8010` w katalogu projektu i przejdź do http://localhost:8010.

## Zawartość

- 14 podstron, w tym katalog i siedem kart rozwiązań.
- Wyszukiwanie, menu mobilne i kontakt z nazwą produktu.
- Wiadomości przygotowywane w programie pocztowym, adres waves@proaudio.pl.
- Brak cen, koszyka i wysyłki przez serwer.

Układ jest roboczy i nie stanowi kopii aktualnego waves.com. Oferta, opisy, oryginalne zdjęcia i logo WAVES oraz dokumentacja wymagają weryfikacji na materiałach producenta. Indeksowanie pozostaje wyłączone. Szczegóły przeglądu i wdrożenia: [PRZEGLAD-I-HOMEPL.md](PRZEGLAD-I-HOMEPL.md).

## Edycja

Pliki HTML można edytować bezpośrednio. `build.py` jest generatorem początkowych podstron; jego ponowne uruchomienie nadpisuje HTML. Dalsze zmiany treści należy wprowadzać w generatorze albo zrezygnować z ponownego generowania. Style: `assets/site.css`, zachowanie: `assets/site.js`.

## Docelowy kierunek

Polska lokalizacja oryginalnego serwisu WAVES, ze zdjęciami i układem 1:1, skupiona na Live Sound i Hardware, bez cen. Obecny prototyp nie jest zaakceptowanym projektem graficznym. Szczegóły: [ZAKRES-WAVES.md](ZAKRES-WAVES.md).
