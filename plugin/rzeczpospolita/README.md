# RZECZPOSPOLITA

**Autor / developer:** FRS  
**Wersja:** 0.1.0  
**Przeznaczenie:** prywatny plugin ChatGPT, skills-only  
**Widoczność zamierzona:** PRIVATE

## Zakres

Narracyjny Mistrz Gry do kampanii historycznej w realiach Rzeczypospolitej Obojga Narodów i jej pograniczy, domyślnie około 1670 r. Plugin prowadzi rozgrywkę w wątku ChatGPT, korzystając z instrukcji i materiałów referencyjnych. Nie zawiera backendu, MCP, zewnętrznej bazy danych ani synchronizacji kampanii między wątkami.

## Struktura

- plugin.json — przenośne metadane pluginu Agent Plugins 1.0.
- .codex-plugin/plugin.json — zgodnościowy overlay dla lokalnych/starszych klientów; zsynchronizowany z manifestem głównym.
- skills/rzeczpospolita-mg/SKILL.md — główne instrukcje Mistrza Gry.
- skills/rzeczpospolita-mg/references/ — mechanika, stan kampanii i materiały badawcze.
- assets/icon.png — ikona projektu.

## Ważne ograniczenie

Kampania jest przechowywana w historii bieżącej rozmowy i w jawnych zapisach kontrolnych. Długi wątek może przekroczyć dostępny kontekst modelu. Przy zmianie wątku należy przenieść ostatni zapis kontrolny. Plugin nie ma własnej trwałej pamięci poza tym, co zapewnia ChatGPT i co zostanie jawnie przeniesione.

## Status

Wersja 0.1.0 jest pierwszą wersją do prób rozgrywki. Szczegółowa kalibracja liczbowa pozostaje robocza i może być zmieniana wyłącznie po uzgodnieniu z użytkownikiem.