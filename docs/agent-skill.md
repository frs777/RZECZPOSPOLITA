# RZECZPOSPOLITA — przenośny Agent Skill

Ten pakiet udostępnia Mistrza Gry RZECZPOSPOLITA w środowiskach obsługujących standard Agent Skills. Zawartość merytoryczna ma jedno źródło: `plugin/rzeczpospolita/skills/rzeczpospolita-mg/`. Nie utrzymujemy oddzielnych kopii zasad dla poszczególnych platform.

## Pakiet

Archiwum dystrybucyjne: `dist/rzeczpospolita-mg-agent-skill-0.1.3.zip`.

Archiwum zawiera pojedynczy Skill: plik `SKILL.md` w katalogu głównym oraz katalog `references/` z materiałami historycznymi, mechaniką, formatem punktu kontrolnego i modułem tworzenia życiorysu bohatera. Nie zawiera skryptów, zależności, sekretów ani plików platformowych.

## Instalacja

Rozpakuj folder Skill o nazwie `rzeczpospolita-mg` do odpowiedniego katalogu:

| Środowisko | Katalog użytkownika | Katalog projektu |
|---|---|---|
| OpenCode | `~/.config/opencode/skills/rzeczpospolita-mg/`* | `.opencode/skills/rzeczpospolita-mg/` |
| Codex | `~/.agents/skills/rzeczpospolita-mg/` | `.agents/skills/rzeczpospolita-mg/` |
| Claude Code | `~/.claude/skills/rzeczpospolita-mg/` | `.claude/skills/rzeczpospolita-mg/` |
| Gemini CLI | `~/.gemini/skills/rzeczpospolita-mg/` | `.gemini/skills/rzeczpospolita-mg/` |

* OpenCode obsługuje także katalog projektu `.opencode/skills/`; ścieżka użytkownika może zależeć od konfiguracji i wersji instalacji. W razie wątpliwości użyj katalogu projektu.

### Gemini w przeglądarce (Gemini Apps)

1. Pobierz archiwum `dist/rzeczpospolita-mg-agent-skill-0.1.3.zip`.
2. Otwórz w Gemini stronę Skills.
3. Wybierz Create → Upload.
4. Wskaż ZIP. W archiwum `SKILL.md` znajduje się na najwyższym poziomie.
5. Sprawdź podgląd importu i zatwierdź utworzenie Skill.

Gemini Apps pozwala importować jeden Skill naraz. Oficjalne limity to 100 MB łącznie, maksymalnie 100 plików i 10 MB dla samego `SKILL.md`. Nieobsługiwane typy plików mogą spowodować odrzucenie importu.

## Rozpoczęcie kampanii

Po aktywowaniu Skill napisz na przykład:

> Rozpocznij nową kampanię RZECZPOSPOLITA. Chcę, abyś wygenerował mój życiorys na podstawie nazwiska, wieku i stanu/profesji. Przedstaw go jako pierwszoosobową opowieść do mojej akceptacji.

Możesz też wybrać własną historię i przedstawić ją MG.

Aby wznowić kampanię w innym wątku lub środowisku, przenieś ostatni punkt kontrolny wygenerowany przez Mistrza Gry. Skill nie zapewnia samodzielnej synchronizacji stanu między aplikacjami.

## Ważne ograniczenia

- Skill dostarcza instrukcje i materiały; nie instaluje się sam i nie zapewnia backendu ani wspólnej bazy kampanii.
- Dostępność importu, automatycznego wykrywania i ręcznego wywołania zależy od konkretnej platformy, wersji i planu konta.
- W Gemini Apps import należy wykonać przez funkcję Skills. Gemini CLI jest odrębnym środowiskiem i korzysta z lokalnych katalogów Skill.
- Zawartość jest po polsku. Model i platforma muszą poprawnie obsługiwać język polski.
- Mechanika pozostaje wersją roboczą 0.1 do testów i kalibracji, zgodnie z dokumentem referencyjnym.

## Licencja

Projekt jest udostępniany na warunkach licencji MIT. Szczegóły znajdują się w pliku [LICENSE](../LICENSE).
