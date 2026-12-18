# Graf tez i orzeczeń – dashboard ewaluacji

Interaktywny dashboard ewaluacji ekstrakcji tez prawnych z 10 orzeczeń arkusza
referencyjnego: model językowy wydobywa tezy z uzasadnienia prawnego, walidator
9 kryteriów je potwierdza, a arkusz dobrych i złych tez służy wyłącznie do oceny.

Zakładki: Gemma 4 31B, Qwen3 32B i Bielik 11B v3 (vLLM), po 3 przebiegi.

Dashboard: `index.html` (jeden plik; dane wbudowane, biblioteka grafu z CDN).
Generowany przez `3_run_evaluation.py --przebiegi` w repozytorium projektu.

## Wyszukiwarka orzeczeń z tezami

`przegladarka/index.html` – narzędzie dla prawników (262 orzeczenia, 1196 potwierdzonych tez): tryby zapytanie,
artykuł, temat, klaster i opis sytuacji; orzeczenia w kolejności trafności i znaczenia (tezy powtórzone w innych
orzeczeniach, powołania); pełna metryka SAOS i tekst orzeczenia jak w oryginale z podświetlonymi tezami; ocena tez
i oznaczanie nowych tez do zbioru walidacyjnego (zapis w przeglądarce, eksport JSON/CSV). Na tej stronie działa
podobieństwo słów (BM25); podobieństwo znaczeniowe (BGE-M3, MMLW, hybrydowe) – po uruchomieniu
`./uruchom_wyszukiwarke.sh` na własnym komputerze. Dane: tezy wydobyte i potwierdzone przez Gemmę 4 31B (vLLM).
Generowana przez `aplikacja/zbuduj_dane.py`.

## Wyszukiwarka – wersja 2 (praca na orzeczeniu)

`przegladarka2/index.html` – środek strony pokazuje wyłącznie treść orzeczenia, a opracowanie modelu (tezy, struktura sprawy,
tematy) jest w prawym panelu z etykietą pochodzenia i odnośnikiem do frazy w orzeczeniu. Panel ma tryb przeglądania i tryb
pracy (oceny, notatki, teczka sprawy). Artykuły i sygnatury w treści orzeczenia są klikalne.

## Graf tez

`graf/index.html` – sam graf tez bez wyszukiwarki: orzeczenia i tezy, tezy podobne scalone w jeden węzeł, powtórzenia tez
między orzeczeniami, sieć cytowań SAOS i przepisy; przeglądanie według tematu i przepisu. Kliknięcie orzeczenia lub tezy
prowadzi do wyszukiwarki (wersja 1).

## Wyniki mojego potoku – orzeczenia arkusza walidacyjnego

`potok/przegladarka/` (wersja 1), `potok/przegladarka2/` (wersja 2) i `potok/graf/` – ta sama przeglądarka z wynikami
mojego potoku dla 31 orzeczeń arkusza walidacyjnego: ekstrakcja Gemmą 4 31B, walidacja agentem E2_przepisy (z narzędziami
do przepisów) i korekta bankiem tez arkusza (bge-reranker-v2-m3). Przy tezie – uzasadnienie walidatora i ocena prawników
odpowiadającej tezy LexAI z arkusza; pod tezami – tezy odrzucone z powodem. Temat orzeczenia (filtr w grafie) = rodzaj sądu
lub organu. Treść orzeczeń: z bazy, a gdy orzeczenia w bazie nie ma – z arkusza.
Generowana przez `aplikacja/z_potoku.py` i `aplikacja/zbuduj_dane.py --graf output/potok_wyniki/graph_data.json`.
