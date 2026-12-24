# RZECZPOSPOLITA

**Autor / developer:** FRS  
**Wersja gry:** 0.1

**Wydanie techniczne:** 0.1.3
**Przeznaczenie:** prywatny plugin ChatGPT, skills-only  
**Widoczność zamierzona:** PRIVATE

## Zakres

Narracyjny Mistrz Gry do kampanii historycznej w realiach Rzeczypospolitej Obojga Narodów i jej pograniczy, domyślnie około 1670 r. Plugin prowadzi rozgrywkę w wątku ChatGPT, korzystając z instrukcji i materiałów referencyjnych. Nie zawiera backendu, MCP, zewnętrznej bazy danych ani synchronizacji kampanii między wątkami.

## Struktura

- plugin.json — przenośne metadane pluginu Agent Plugins 1.0.
- .codex-plugin/plugin.json — zgodnościowy overlay dla lokalnych/starszych klientów; zsynchronizowany z manifestem głównym.
- skills/rzeczpospolita-mg/SKILL.md — główne instrukcje Mistrza Gry.
- skills/rzeczpospolita-mg/references/ — mechanika, stan kampanii, materiały badawcze oraz moduł tworzenia życiorysu bohatera (`tworzenie-zyciorysu.md`).
- assets/icon.png — ikona projektu.

## Tworzenie bohatera

Przy rozpoczęciu kampanii gracz może przedstawić własną historię albo poprosić MG o wygenerowanie życiorysu. W drugim wariancie wystarczą trzy dane: nazwisko, wiek i stan/profesja. MG tworzy jawną, pierwszoosobową opowieść, przedstawia ją do akceptacji i dopiero po zatwierdzeniu wyprowadza z niej kartę postaci.

## Ważne ograniczenie

Kampania jest przechowywana w historii bieżącej rozmowy i w jawnych zapisach kontrolnych. Długi wątek może przekroczyć dostępny kontekst modelu. Przy zmianie wątku należy przenieść ostatni zapis kontrolny. Plugin nie ma własnej trwałej pamięci poza tym, co zapewnia ChatGPT i co zostanie jawnie przeniesione.

## Status

Gra pozostaje w wersji 0.1: jej zasadnicze reguły i główny model rozgrywki nie otrzymują tu nowego numeru. Wydanie techniczne 0.1.3 obejmuje rozwój pakietu i narzędzi kampanii, w tym generator życiorysu, rejestry dokonań, księgę majątku oraz snapshot kampanii 2.0. Szczegółowa kalibracja liczbowa pozostaje robocza i może być zmieniana wyłącznie po uzgodnieniu z użytkownikiem.

## Zmiany techniczne wydania 0.1.3

- Ukryty rejestr istotnych dokonań i prób oraz ostrożna ocena rozwoju i regresu.
- Otwarta lista szerokich umiejętności, bez dublowania siedmiu Cech.
- Jedna księga pieniędzy, majątku i ekwipunku.
- Snapshot kampanii v2.0 i komendy `md zapisz` / `md wczytaj`.
