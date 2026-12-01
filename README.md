# Polski

Ćwiczenia z polskiego dla dzieci: https://paduszynski.github.io/polski/

Ortografia:
- **Ó czy U?**, **Rz czy Ż?** i **Ch czy H?**: słowo z luką i dwa przyciski. Po odpowiedzi strona pokazuje regułę albo dowód (wóz → wozy, morze → morski, mucha → muszka) i czeka na „Dalej”. Błędne słowa wracają w tej samej rundzie.
- **Dyktanda** (ó/u, rz/ż, ch/h): telefon czyta zdanie (synteza mowy pl-PL), dziecko wstawia brakujące litery. Każde zdanie jest poprawiane „czerwonym długopisem”, a na końcu jest ocena 1–6.

Wiedza o języku:
- **Alfabet**: jaka litera jest po/przed, układanie wyrazów w kolejności alfabetycznej (pierwsza albo druga litera).
- **Litery i głoski**: ile liter, ile głosek; po odpowiedzi rozkład na litery i głoski (dwuznaki, zmiękczenia).
- **Sylaby**: ile sylab i dzielenie wyrazu na sylaby.

Za odpowiedzi są gwiazdki (wspólna `skarbonka.js`, kopia z [Naukagier](https://paduszynski.github.io/naukagry/)). W stopce „📊 Podsumowanie dla rodzica”: co dziecko robiło danego dnia i w ostatnich 7 dniach, plus zapis i wczytanie kopii postępów z pliku; pigułka w nagłówku i „Gry ★” w menu prowadzą do gier.

Pod każdym ćwiczeniem jest krótka ściąga, a reguła pasująca do odpowiedzi podświetla się. Pełna **Ściąga** ma wszystkie reguły i słowa pokolorowane według postępu.

Dane są na górze skryptu w `index.html`: `OU_BANK`, `RZ_BANK`, `CH_BANK` (luka w nawiasach, reguła, dowód), `DYKTANDA` (pole `set`: ou/rz/ch; każde ó/u, rz/ż albo ch/h w zdaniu staje się luką; odmienione słowa dopisz do `EXTRA_FORMS`, `RZ_FORMS` albo `CH_FORMS`, żeby poprawka podała właściwą regułę), `LG` (głoski rozdzielone kropkami), `SY` (sylaby rozdzielone myślnikami), `AB_WORDS`.

Cała strona to jeden plik `index.html` (GitHub Pages z gałęzi `master`), działa offline i instaluje się z przeglądarki. Przy każdej zmianie podbij wersję (znaczek, stopka, meta, `CACHE` w `sw.js`).
