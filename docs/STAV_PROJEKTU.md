# Stav projektu FXBOT – paměť systému

_Kdo na projektu pracuje (člověk i AI), čte tento soubor jako první a po každé významné změně ho upraví.
Stavy: **HOTOVO/OVĚŘENO** (funguje a ověřilo se testem nebo daty), **ROZPRACOVÁNO**, **BLOKOVÁNO** (chybí
zdroj nebo rozhodnutí), **NEOVĚŘENO** (předpoklad bez důkazu), **CHYBA** (známá chyba).
Podrobná historie změn: `docs/CHANGE_LOG.md`, pokusy učení: `docs/UCENI_LOG.md`._

**PROJEKT ZASTAVEN 2026-12-30 (R-055, rozhodnutí uživatele): všechny workflow na GitHubu i úlohy Claude jsou vypnuté, nic se nestahuje ani neposílá. Nespouštět bez výslovného pokynu uživatele.**

Poslední revize: 2026-11-12 (R-054 GitHub v ostrém režimu, úlohy Claude vypnuté, oprava falešné CHYBY při učení; R-053 nastavení Claude Code: kratší CLAUDE.md, hooky); předtím 2026-10-28 (středeční učení bez změny modelu; R-050 provoz na GitHubu, fáze 1 a 2 sloučené do main).

## 1. Účel

Model hledá na 12 měnových párech obchody s historicky vysokou šancí na zisk. Signály dává uživateli, ten
obchoduje sám. Projekt nikdy neposílá příkazy brokerovi a u brokera nic nemění.

## 2. Jak systém funguje (tok dat)

```
 DATA                       ROZHODOVÁNÍ                         VÝSTUP                ZPĚTNÁ VAZBA
 FXCM hodinové ceny ──┐
 FRED sazby ──────────┼─► simulátor (profit_deep) ─► účet (portfolio_sim) ─► brána učení (self_learn)
 rozhodnutí CB, makro ┤        ▲                                               │ šampion (learning/*.json)
 VIX, výnosy ─────────┘        │                                               ▼
                               │                          živé signály (signals_live, Yahoo ceny)
                               │                                               │
                               │                     diagnostika + stav (aktualizace.py) ─► přehled (web)
                               │                                               │
                               └──── forward test modelu (forward_trades.json) ◄┤
                                     deník uživatele (přehled → denik_uzivatele)◄┘
 týdenní výzkum (tydenni_analyza) ─► most do modelu (vyzkum_most) ─► pokusy přes bránu
 heuristiky (heuristiky.py): registr pravidel (sobota) ─► živé predikce jednou denně ─► deník + sebehodnocení
                             (jen informace, hlavní model nemění; srovnání s ním je součástí vrstvy)
```

Každá změna pravidel vzniká jako pokus, projde testem naslepo na neviděných letech (brána) a teprve pak jde do
živých signálů. Živý výpočet používá stejný kód a stejný čas rozhodnutí (pátek 16:00 New York) jako historie.

## 3. Moduly a stav

| Modul | Úloha | Stav | Čím ověřeno |
|---|---|---|---|
| Data cen (FXCM) | historie pro učení | HOTOVO/OVĚŘENO, viz bod 5 (zpoždění) | diagnostika „ceny“ |
| Sazby FRED, CB, makro | fundamenty bez pohledu do budoucna | HOTOVO/OVĚŘENO | audit R-029, testy |
| Simulátor + účet | obchody a účet se složeným úročením, propad i z otevřených obchodů | HOTOVO/OVĚŘENO | 12 testových souborů (`python fxbot.py test`, i na čistém klonu bez `data/`); výsledky bit po bitu stejné před a po přesunu do `src/core` (R-048) |
| Živé jádro `src/core` (R-048) | ceny, sazby, indikátory, signály a vzorec vstupu / cíle / stopu; živé skripty neimportují výzkumné laby | HOTOVO/OVĚŘENO | `test_h1_core.py` (hranice importů + 702 uložených obchodů syntetického scénáře); reálná data do 2026-10-16: 660 polí, signály, obchody obou šampionů a hodnocení brány shodné |
| Cíl a stop: živý plán = backtest = forward test (R-048) | živý plán měří od ceny vstupu včetně půl spreadu a skluzu jako backtest | HOTOVO/OVĚŘENO | `test_h2_levels.py` (67 obchodů, obě strany, TP / SL / čas); dřív se při měření od střední ceny lišilo 43 z 67 obchodů |
| Registr pokusů + trezor + DSR / PBO (R-049) | append-only registr (332 pokusů, řetězec otisků); data od 2026-10-01 zamčená; DSR / PSR / PBO; kontrola šampiona na 16 párech HistData | HOTOVO/OVĚŘENO jako nástroj; VÝSLEDEK: šampion po korekci NEPROŠEL (DSR 0,87 / 0,86 < 0,95) | `test_i1_hygiena.py`; `docs/FAZE2_VYSLEDEK.md`, `docs/FAZE2_TABULKY.md`, `docs/KONTROLA_HISTDATA.md`; trezor zavřený |
| Brána učení v3 | změna jen při zlepšení na neviděných letech | HOTOVO/OVĚŘENO | audit R-029 (asi 5 % náhodných změn projde) |
| Zmrazení nových pokusů (R-047) | do `EXPERIMENTS` se nic nepřidává; `self_learn.py` nový pokus odmítne | HOTOVO/OVĚŘENO (kód + test_g0_zmrazeni); platí pro rutiny po sloučení do `main` | testovací roky 2019–26 opotřebované: 332 pokusů v logu, 8 přijatých; learning/zmrazeni_pokusu.json |
| Šampioni (měsíční, max) | živá pravidla | HOTOVO/OVĚŘENO | test naslepo 2019–22 a 2023–26 |
| Živé signály | totéž co historie, pátek 16:00 NY | HOTOVO/OVĚŘENO | forward test = backtest (R-029) |
| Přehled + deník | signály, plán, deník uživatele | HOTOVO/OVĚŘENO | aktualizace jednou denně po–pá 17:07 New York (R-041) |
| Provoz na GitHubu (R-050, docs/GITHUB_PROVOZ.md) | denní běh, páteční signály, učení a přehled bez Claude: GitHub Actions + Pages, deník v prohlížeči | HOTOVO – režim **ostry** od 12. 11. 2026 (R-054): GitHub je jediný zapisovatel, úlohy Claude vypnuté; obnova každou hodinu po–pá a oznámení přes ntfy (R-051); předtím stin od 22. 10. | test_j1_github; souběh 22. 10. – 12. 11.: 250 z 254 běhů OK (4 selhání jen 22. 10. při zprovoznění), 12 učení OK, páteční signály 23. 10. shodné s Claude, ntfy HTTP 200; ukládání robota do `main` a hodinové běhy vůči limitům Yahoo ověří první ostré běhy (NEOVĚŘENO) |
| Forward test | skutečné obchody modelu od 2. 10. 2026 | ROZPRACOVÁNO | 2 obchody, závěr až po 4+ týdnech |
| Týdenní výzkum | popis a vysvětlení týdne, kandidáti na pokusy | HOTOVO/OVĚŘENO | archiv learning/tydenni |
| Velikost podle rizika | stop stojí nejvýš zvolené % účtu (výchozí 5 %) | HOTOVO/OVĚŘENO (R-037) | test naslepo 2019–22, 2023–26; test_f3_audit; přehled v prohlížeči |
| Limit na jednu měnu (R-052) | součet ztrát při stopu se stejnou sázkou na měnu nejvýš 1,5 × ztráta obchodu (přehled), povinný stop loss a marže v deníku, R v deníku | HOTOVO (přehled); historický dopad na výnos NEOVĚŘENO (záměrně, R-047) | Chromium: zmenšení / Nevstupuj, validace; test_j1 (oznámení) |
| Heuristický model | 5 760 měřitelných pravidel, stavy, živé predikce, deník s řetězcem otisků, sebehodnocení | HOTOVO/OVĚŘENO jako systém (R-038); žádné pravidlo AKTIVNÍ | test_f4_heuristics (bez pohledu do budoucna, deník), záložka v prohlížeči; docs/HEURISTIKY.md |
| Nastavení Claude Code (R-053) | CLAUDE.md pod 200 řádků (fronta nápadů v docs/FRONTA_POKUSU.md); hooky blokují ruční úpravy deníků, registru a trezoru, kontrolují syntaxi a před commitem s .py pouštějí testy | HOTOVO/OVĚŘENO v izolovaném testu; v živém sezení Claude Code NEOVĚŘENO | test_k1_claude_hooky.py; docs/CHANGE_LOG.md R-053 |

## 4. Co se už zkoušelo (aby se to neopakovalo)

Seznam zamítnutých rodin je ve frontě nápadů v `docs/FRONTA_POKUSU.md` (do 2026-11-12 v `CLAUDE.md`) a v `docs/UCENI_LOG.md`. Souhrnné závěry:
intradenní a minutové obchodování (INTRADAY.md), systémy z hazardu (HAZARD.md), pivoty (PIVOTY2.md),
anomálie z literatury (ANOMALIE.md), mezitrhy (VYZKUM_POHYBY_2026-10-02.md).

## 5. Otevřené body

| Bod | Stav | Poznámka |
|---|---|---|
| Historie FXCM končí 25. 9. 2026 (12 dní) | NEOVĚŘENO | příčina (zpoždění týdenních souborů zdroje?) se ověří v sobotu po stažení; živé signály berou ceny z Yahoo |
| Páka u brokera uživatele pro AUD/NZD (počítáme 1:20) | NEOVĚŘENO | potvrdit u brokera |
| Rozhodování těsně před zavřením místo 16:00 | NEOVĚŘENO | posledních 10 minut dne nemáme v datech |
| Dny oznámení BoE 2015-05/06/07 | NEOVĚŘENO | uložený den může být den hlasování |
| BoE 8/2015–12/2016, BoC, RBNZ | BLOKOVÁNO | zdroj nedostupný |
| Intradenní strategie | BLOKOVÁNO | jen s ECN účtem (< 0,3 pipu) a automatickým zadáváním |
| Mezera přes víkend za stopem | OVĚŘENO (zanedbatelné v historii) | 1 z 31 stopů, o 4,5 % vzdálenosti stopu; budoucí krize NEOVĚŘENO |
| Forward test s velikostí podle rizika | ROZPRACOVÁNO | nové záznamy mají váhu stupně; vyhodnotit po 4+ týdnech |
| Heuristiky: živý deník | ROZPRACOVÁNO | od 7. 10. 2026; skutečný test heuristik (historie 2019–26 nebyla pro nápady úplně neviděná); první závěry po stovkách vyhodnocených predikcí |
| Živé ceny Yahoo: hodinové svíčky občas zpětně chybí (7. 10. 2026 středa 15–18 h New York) | OVĚŘENO (ošetřeno R-040) | heuristiky počítají horizont podle kalendáře a nečekají na chybějící hodiny déle než 2 h; páteční rozhodnutí hlavního modelu bez svíčky 15–16 h New York se nevyhodnotí (chyba páru, signals_live) |
| Doručení naplánovaných úloh platformou | OVĚŘENO (mimo projekt) | 9.–11. 10. 2026: páteční aktualizace 23:07 a sobotní učení doručeny až v neděli 05:22 našeho času; signály a forward test tím nic neztratí (páteční signál proběhl včas, forward test počítá z cen), heuristiky ztratily denní svíčky pátku 9. 10. (12, zpětně se nedopisují, zmeskano) |
| Relativní výnosová křivka (R-043) | OVĚŘENO (zamítnuto branou) | 2023–26 pomáhala (propad 28 → 19 %), 2019–22 škodila; znovu jen s daty po 10/2026 (2027-04); v živém stavu informace `zmena_krivky_3m` |
| Rutiny v nových sezeních (R-044, docs/RUTINY.md) | VYPNUTO od 12. 11. 2026 (R-054; učení a výzkum agenta od 29. 10.) – úlohy dělá GitHub v ostrém režimu; nesmazané, zapnout jen po návratu GitHubu na `stin` | rutina → dispečer → nové sezení s repozitářem (Sonnet); denní běh ověřen 11. 10. (70 s, push OK, ~7× levněji); staré rutiny vypnuté; učení přes dispečera poprvé ve středu 14. 10. |
| Výzkum zlepšení agenta (R-045, research/agent/) | POZASTAVENO (rutina vypnutá 29. 10. 2026, poslední běh 29. 10.) | složka a protokol založeny 13. 10. 2026, rutina 3× týdně (út, čt, ne 07:23 Praha) přes dispečera; zatím žádný běh, žádný zdroj; metriky provozu NEOVĚŘENO (N-001) |
| Repozitář liberdamarek-del/FXbot- je VEŘEJNÝ | OVĚŘENO (informace) | kdokoli vidí kód, model, forward test a heuristiky; deník uživatele v gitu není; data FXCM se proto do gitu nedávají |
| Heuristiky: kalibrace odhadu | OVĚŘENO (negativní) | subjektivní odhad konfluence je opačně kalibrovaný (víc souhlasu = o něco nižší úspěšnost); zobrazuje se jen jako srovnání |
| `scripts/pivot_lab.py` řádek 147: „nedefinovaná“ proměnná `row_wk` | OVĚŘENO: falešný poplach statické analýzy (R-048) | proměnná se čte až od druhé iterace, první ji nastaví; skript navíc nedosáhne žádná rutina |
| Yahoo vs FXCM úroveň cen (R-046) | OVĚŘENO (úroveň), dopad na signál NEOVĚŘENO | EUR/USD, AUD/USD, NZD/USD: Yahoo stabilně o ca 0,03 % výš; ostatní páry < 0,01 %; zbývá změřit obrácení signálu (VYZKUM_FRONTA) |
| Skutečný počet pokusů | NEOVĚŘENO | registr (R-049) má 332 záznamů z logu učení; pivoty (1 080 variant), intradenní studie (300) a `profit_lab2` (213 840 systémů) v něm nejsou, takže je počet vyšší; DSR šampiona závisí na něm: 0,87 / 0,86 při 332, 0,90 / 0,95 i v nejmírnějším čtení při 213 840 |
| Kritérium zastavení po fázi 2 (DSR < 0,95) | SPLNĚNO (R-049) | šampion po korekci neprošel; čeká na rozhodnutí uživatele, zda pokračovat (doporučení: fáze 3 ano, fáze 4 jen se souhlasem, fáze 5 odložit, reálné peníze ne) |
| Šampion na 16 jiných párech (HistData) | OVĚŘENO (negativní report) | úspěšnost 77–81 %, ale průměr obchodu kolem nuly a roční výnos −11,5 … −1,5 % (spready předpoklad, jen BID); není kritériem výběru |
| Trezor dat od 2026-10-01 | HOTOVO/OVĚŘENO, ZAVŘENÝ | výzkum vidí data do 2026-09; otevřít jen jednou a jen se souhlasem uživatele (`scripts/trezor.py otevri`) |
| Archiv V7.8.0 a nevolaných labů (R-048) | HOTOVO/OVĚŘENO | 140 souborů v `archive/` (nic nesmazáno, commit `5669c4e`, tabulka v `archive/README.md`); `python fxbot.py` umí jen `test` |
| Telefonní cron `scripts/termux_schedule.sh` (staré příkazy V7.8.0) | NEOVĚŘENO | skript je v archivu; jestli na telefonu uživatele ještě běží, nevím; po stažení této větve by `fxbot.py run` už nic neudělal |
| Chyby živého systému | žádná otevřená CHYBA | diagnostika 0 chyb, testy prošly (python fxbot.py test) |

## 6. Postup práce (pravidlo)

POZOROVAT → POCHOPIT → PROPOJIT INFORMACE → ANALYZOVAT → NAVRHNOUT → IMPLEMENTOVAT → OTESTOVAT → VYHODNOTIT.
Před změnou zjistit, které části systému změna ovlivní (simulátor, účet, brána, živé signály, přehled, forward
test, diagnostika). Po změně ověřit všechny dotčené části a testy. Chybějící údaje nedoplňovat odhadem
(NEOVĚŘENO). Výsledky forward testu a deníku jsou zpětná vazba pro další rozhodnutí.
