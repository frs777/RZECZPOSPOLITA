# RZECZPOSPOLITA

**[Strona projektu](https://frs777.github.io/RZECZPOSPOLITA/)** · **[Repozytorium GitHub](https://github.com/frs777/RZECZPOSPOLITA)**

**Narracyjny Mistrz Gry do historycznego RPG w realiach Rzeczypospolitej Obojga Narodów**
**Wersja gry:** 0.1
**Wydanie techniczne:** 0.1.3
**Autor projektu:** FRS
**Język:** polski
**Status:** wersja do testów rozgrywki

RZECZPOSPOLITA to autorski, narracyjny Mistrz Gry prowadzący kampanie osadzone w realiach XVII-wiecznej Rzeczypospolitej Obojga Narodów i jej pograniczy. Domyślnym punktem odniesienia jest około 1670 roku, ale konkretny czas i region kampanii mogą być inne.

Projekt kładzie nacisk na historyczne realia, konsekwencje decyzji, wiarygodnych bohaterów niezależnych, nieliniową fabułę oraz lekką mechanikę K20/K12. To nie jest adaptacja konkretnej powieści ani gotowy scenariusz prowadzący gracza jedną ścieżką.

## Najważniejsze cechy

- Mistrz Gry prowadzi świat, NPC, frakcje, czas, wydarzenia i konsekwencje; gracz podejmuje decyzje za swojego bohatera.
- Historia postaci wpływa na jej status, kontakty, zobowiązania, kompetencje i wyposażenie.
- Świat uwzględnia zróżnicowanie regionalne, społeczne, religijne i polityczne dawnej Rzeczypospolitej.
- Mechanika K20 rozstrzyga niepewne działania, a K12 pomaga określać skalę skutków.
- Walka jest dynamiczna i niebezpieczna; rany mają konkretne następstwa.
- Czas opisuje się porami dnia, bez współczesnych godzin zegarowych.
- Kampania jest prowadzona w rozmowie z wybranym asystentem AI; dostępne są warianty dla ChatGPT, OpenCode, Gemini Web/CLI i środowisk zgodnych z Agent Skills. Nie ma własnego backendu ani automatycznej synchronizacji między rozmowami.

## Instalacja pluginu w ChatGPT

### Właściciel istniejącej instalacji

Plugin został utworzony jako prywatny plugin ChatGPT na koncie właściciela projektu. Można go otworzyć pod adresem:

[Otwórz Rzeczpospolitą w ChatGPT](https://chatgpt.com/plugins/plugins_6b27c12ea3c881918873fa896561a409)

Ta instalacja ma widoczność prywatną i jest dostępna wyłącznie w ramach konta/uprawnień, którym ją przypisano. Publiczny kod na GitHubie nie zmienia automatycznie widoczności ani dostępu do tej instalacji.

### Instalacja z kodu źródłowego

Archiwum źródłowe pluginu znajduje się w katalogu [plugin/rzeczpospolita](plugin/rzeczpospolita). Zawiera manifest `plugin.json`, zgodnościowy manifest `.codex-plugin/plugin.json`, główny skill Mistrza Gry, materiały referencyjne i ikonę.

1. Pobierz repozytorium z GitHuba przez **Code → Download ZIP** albo sklonuj je:
   ```bash
   git clone https://github.com/frs777/RZECZPOSPOLITA.git
   ```
2. Odszukaj katalog `plugin/rzeczpospolita/`. To katalog pakietu pluginu — nie katalog główny całego repozytorium.
3. Użyj obsługi importu/instalacji lokalnych pluginów w kliencie zgodnym z formatem Agent Plugins 1.0, wskazując ten katalog lub przygotowane archiwum `dist/rzeczpospolita-0.1.3.zip`, zależnie od wymagań danego klienta.
4. Jeśli klient nie udostępnia importu pluginów z pliku lub katalogu, sam kod repozytorium nie instaluje pluginu w ChatGPT. Dostępność importu zależy od funkcji i uprawnień danego konta oraz klienta.

**Uwaga:** repozytorium zawiera źródła i paczkę projektu, ale nie jest samo w sobie instalatorem. Publiczne repozytorium nie publikuje automatycznie pluginu w katalogu ChatGPT. Ewentualna publikacja lub udostępnienie pluginu w ChatGPT to odrębna operacja.

## Korzystanie z Mistrza Gry

Po udostępnieniu/aktywacji pluginu rozpocznij nową rozmowę i wybierz plugin Rzeczpospolita, jeśli klient wymaga jego jawnego wskazania. Możesz użyć jednego z poleceń:

- **Nowa kampania:** „Rozpocznij nową kampanię. Chcę stworzyć własnego bohatera.”
- **Automatyczny życiorys:** „Wygeneruj mój życiorys. Nazwisko: Krzeszowski. Wiek: 45 lat. Stan/profesja: szlachcic, dawny towarzysz husarski.”
- **Kontynuacja:** „Kontynuuj kampanię na podstawie dotychczasowego stanu i wydarzeń.”
- **Stan postaci:** „Pokaż aktualny stan bohatera.”
- **Zapis:** „Przygotuj punkt kontrolny kampanii.”

### Przebieg nowej kampanii

1. Gracz wybiera: przedstawia własną historię albo zleca MG wygenerowanie życiorysu na podstawie trzech danych: nazwiska, wieku i stanu/profesji.
2. W trybie generowania MG tworzy jawną, pierwszoosobową, opisową opowieść o pochodzeniu, rodzinie, doświadczeniach, relacjach, majątku, wyposażeniu i aktualnej sytuacji bohatera.
3. Gracz akceptuje życiorys lub wskazuje poprawki; do tego czasu szczegóły pozostają propozycją, nie kanonem postaci.
4. Na podstawie zaakceptowanej historii MG ustala status, kontakty, zobowiązania, kompetencje, majątek i wyposażenie.
5. Przygotowuje kartę postaci do zatwierdzenia przez gracza, a dopiero potem rozpoczyna właściwą przygodę.

Gracz nie musi znać mechaniki ani samodzielnie przygotowywać scenariusza. Wypowiedź zaczynająca się od `MG` oznacza pytanie lub polecenie skierowane do Mistrza Gry poza fikcją.

### Zapis i przenoszenie kampanii

Kampania jest przechowywana w historii bieżącej rozmowy oraz w jawnych snapshotach Markdown. Polecenia `md zapisz` i `md wczytaj` umożliwiają przenoszenie stanu między sesjami. Plugin nie ma własnej zewnętrznej bazy danych ani automatycznej synchronizacji między wątkami.

Przed przeniesieniem kampanii do nowej rozmowy poproś o pełny **punkt kontrolny kampanii**, a następnie wklej go w nowym wątku. Nie zakładaj, że nowa rozmowa zna wydarzenia z poprzedniej.

## Struktura repozytorium

- `plugin/rzeczpospolita/` — pakiet pluginu.
- `research/` — materiały badawcze i metodologia historyczna.
- `docs/specs/` — specyfikacje projektu i mechaniki.
- `docs/tests/` — raporty weryfikacji mechaniki.
- `docs/raporty/` — raport utworzenia pluginu.
- `dist/` — zbudowane archiwa pakietu.
- `TODO.md` — lista uwag z testów i propozycji do kolejnej aktualizacji.

## Status i ograniczenia wersji gry 0.1

Wersja gry 0.1 określa zasadniczy kształt zasad i rozgrywki. Kolejne numery wydań technicznych — 0.1.1, 0.1.2, 0.1.3, 0.1.4 i 0.1.5 — oznaczają aktualizacje pakietów, narzędzi, dokumentacji i obsługi kampanii; same w sobie nie oznaczają zmiany głównej wersji gry. Aktualne wydanie techniczne tego repozytorium: 0.1.3.

Linia gry 0.1 jest przeznaczona do praktycznych testów. Mechanika pozostaje robocza i wymaga kalibracji w toku rozgrywek. Testy statyczne mechaniki nie zastępują testów narracyjnych w rozmowie z aktywnym pluginem.

Trwałość poza historią rozmowy zapewnia jawny plik snapshotu. Snapshot zawiera rejestr dokonań, księgę majątku i ekwipunku, chronologię, stan świata oraz punkt wznowienia. Szczegóły historyczne należy rozróżniać na potwierdzone fakty, prawdopodobne rekonstrukcje i fikcję kampanii.

## Zgłaszanie uwag

Błędy i obserwacje z rozgrywki należy opisywać jako konkretne przykłady: polecenie gracza, odpowiedź Mistrza Gry, oczekiwane zachowanie. Zebrane uwagi trafiają do [TODO.md](TODO.md). Zmiany zasad i pluginu powinny być grupowane w spójne aktualizacje, z testami regresyjnymi.

## Licencja

Projekt jest udostępniany na warunkach licencji [MIT](LICENSE). Możesz używać, kopiować, modyfikować, łączyć, publikować, rozpowszechniać, sublicencjonować i sprzedawać kopie oprogramowania, pod warunkiem zachowania informacji o prawach autorskich oraz treści licencji.

Licencja MIT nie oznacza, że prywatny plugin został opublikowany w katalogu ChatGPT ani że jego instalacja jest automatycznie dostępna na innych kontach. Dostępność i sposób instalacji zależą od platformy oraz uprawnień użytkownika.


## Przenośny Agent Skill

Mistrz Gry jest dostępny również jako samodzielny pakiet zgodny ze standardem Agent Skills, przeznaczony m.in. dla OpenCode, Codex, Claude Code, Gemini CLI i Gemini Apps:

- [Instrukcja instalacji i użycia](docs/agent-skill.md)
- [Pobierz pakiet Agent Skill](dist/rzeczpospolita-mg-agent-skill-0.1.3.zip)

Pakiet korzysta z istniejącego źródła Skill w `plugin/rzeczpospolita/skills/rzeczpospolita-mg/`; nie tworzy odrębnej wersji mechaniki.
