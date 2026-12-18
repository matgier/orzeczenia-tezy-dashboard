# Przeglądarka tez – orzeczenia arkusza walidacyjnego

Strona pokazuje wyłącznie wyniki mojego potoku dla 31 orzeczeń arkusza walidacyjnego: ekstrakcja tez Gemmą 4 31B,
walidacja agentem E2_przepisy (z narzędziami do przepisów) i korekta bankiem tez arkusza (bge-reranker-v2-m3).

- `przegladarka/` – wyszukiwarka i widok orzeczenia (wersja 1); przy tezie uzasadnienie walidatora i ocena prawników
  odpowiadającej tezy LexAI z arkusza, pod tezami – tezy odrzucone z powodem;
- `przegladarka2/` – wersja 2 (praca na orzeczeniu);
- `graf/` – graf tez z filtrem tematu (rodzaj sądu lub organu) i przepisu;
- `index.html` – przekierowanie do `przegladarka/`.

Na tej stronie działa wyszukiwanie według słów (BM25); wyszukiwanie według znaczenia – po uruchomieniu
`DANE=output/potok_wyniki/aplikacja ./uruchom_wyszukiwarke.sh` na własnym komputerze.
Generowana przez `aplikacja/z_potoku.py` i `aplikacja/zbuduj_dane.py --graf output/potok_wyniki/graph_data.json`
w repozytorium projektu.
