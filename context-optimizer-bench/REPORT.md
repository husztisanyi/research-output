# Context-optimizer benchmark — végeredmény

**Mérés:** 2026-08-09/10, `claude-lab` · 178 futás · $39.98 · Claude Sonnet 5
**Terv:** `/workspace/Plans/context_optimizer_benchmark_design.md` (előre bejegyzett végpontok)
**Nyers adat:** `results/trials.jsonl` · **Elemzés:** `results/ANALYSIS.md`

---

## A verdikt egy mondatban

**Egyik vizsgált context-optimizer sem ültetendő át a Loopba.** Mind az öt
**drágábbá** tette a munkát, minőségjavulás nélkül — a leggyengébb 8%-kal,
a legrosszabb 183%-kal.

## Eredménytábla

| Kar | Eszköz | Adoption | Költség-delta (medián) | p | Minőség | Verdikt |
|---|---|---|---|---|---|---|
| A3 | rtk 0.45.0 | 30/36 (83%) | **+8.0%** | 0.041 | ±0.000 | ❌ elvetve |
| A1 | headroom 0.34.0 | 24/24 (100%) | **+15.6%** | 0.028 | ±0.000 | ❌ elvetve |
| A5 | token-optimizer 5.6.1 | 30/30 (100%) | **+107.0%** | 0.002 | ±0.000 | ❌ elvetve |
| A4 | openwolf 2.0.1 | 27/27 (100%) | **+150.8%** | 0.002 | −0.000 (1 task romlott) | ❌ elvetve |
| A2 | lean-ctx 3.9.18 | 25/25 (100%) | **+182.5%** | 0.002 | ±0.000 | ❌ elvetve |

Elsődleges végpont: `total_cost_usd` a `claude -p --output-format json`-ból —
a **számla**, nem az eszköz saját számlálója. Páros Wilcoxon, task-mediánokon,
n=12 taskpár. Nyerési küszöb (előre rögzítve): ≥15% költségcsökkenés
minőségromlás nélkül. **Egyik kar sem került a küszöb közelébe sem — mind az
ellenkező irányba mozdult.**

## A kalibrációs kapu — ezért hihető a fenti tábla

Az A3 (rtk) szándékosan kalibrációs kar volt: erről létezik egy független,
kontrollált mérés a JetBrains-től.

| | ez a harness | JetBrains (független) |
|---|---|---|
| rtk költséghatás | **+8.0%** (p=0.041, n=12) | **+7.6%** (p=0.004) |

Két különböző harness, két különböző feladatkészlet, **fél százalékponton
belül ugyanaz a szám**, azonos előjellel. A kapu előre azért került a tervbe,
hogy kiderüljön, ha a mérőeszköz hibás — nem az. A többi kar számai ugyanazon
a csövön jöttek.

## Miért drágít az, aminek spórolnia kéne

A mechanizmus a token-bontásból olvasható ki (átlagok trialonként):

| Kar | cache_creation | cache_read | költség |
|---|---|---|---|
| A0 baseline | 4 747 | 142 625 | $0.138 |
| A3 rtk | 6 026 | 152 430 | $0.155 |
| A1 headroom | 9 621 | 110 224 | $0.148 |
| A4 openwolf | 14 310 | 302 675 | $0.324 |
| A5 tokopt | 19 499 | 218 038 | $0.292 |
| A2 lean-ctx | 26 699 | 198 545 | $0.335 |

Két, egymást erősítő hatás:

1. **A prompt-cache elrontása.** A Claude Code alapból nagyon jó cache-hányadot
   ér el (a baseline költségének döntő része `cache_read`, ami a friss input
   árának tizede). Az optimalizáló a kontextust *átírja* — a beszúrt saját
   utasításblokk, a tömörített tool-kimenet, a delta-mód mind **elmozdítja a
   cache-prefixet**, amitől a korábban olcsón visszaolvasott tartalom újra
   drága `cache_creation` lesz. Az A2 `new_input` mediánja +996%: a „megspórolt"
   tokenek helyére tízszer annyi *friss* token került.
2. **Több kör.** Az A4-nél a `num_turns` +87%: a tömörített kimenetből a modell
   nem tudta befejezni a feladatot, és újra kellett kérnie ugyanazt.

Ez magyarázza, miért éppen a legagresszívebb eszközök a legrosszabbak: minél
többet nyúl bele a kontextusba, annál nagyobb a cache-kár.

## A minőség nem romlott — de ez nem mentség

Mind az öt karnál a minőség-delta mediánja **0.000**, sign-test p=1.000
(egyetlen kivétel: az A4 egy taskon rosszabb lett). A feladatok tehát
elvégződtek. A kérdés nem az volt, hogy „elrontja-e", hanem hogy „olcsóbb-e" —
és nem az. Egy eszköz, ami ugyanazt az eredményt kétszer annyiért adja,
minőségromlás nélkül is elvetendő.

## Az eszközök saját számlálói — külön tanulság

Egyik tool sem hazudott szándékosan, de **egyik számlálója sem használható**
döntéshez, mert mind a saját kontrafaktuálisát méri, nem a számlát:

| Eszköz | amit magáról állít | amit a számla mond |
|---|---|---|
| rtk | „77.1% tokent megspórolva" | +8.0% költség |
| headroom | „3.7% megspórolva, $0.076 elkerülve" | +15.6% költség |

A `headroom` állítása abban az értelemben igaz, hogy a *saját* átalakítása
előtti és utáni szöveget hasonlítja össze. Csak épp nem azt méri, ami minket
érdekel: hogy a teljes session végén mennyi jelenik meg a számlán.

## Mérésmódszertani melléktermék: hat néma hibamód

A telepítés és az indítás során hat olyan hiba került elő, amelyek mindegyike
**sikeresnek látszó, de értéktelen mérést** adott volna (tiszta fixture,
`status: ok`, akár 1.0 pont — semmi jel arról, hogy baj van):

1. **A `.bashrc` nem töltődik be** nem-interaktív shellben → a shell-hookos
   eszköz telepítve van, de sosem fut.
2. **Az eszközök saját számlálója nem bizonyítja a futást** → saját
   `adoption_probe.sh` kellett minden hook elé.
3. **`git clean -fd` leszerelte volna az A4-et** minden trial előtt → mind a
   36 A4-futás baseline lett volna.
4. **Kar-átszivárgás `~/.claude.json`-on át** → az egyik smoke-trial három kar
   keverékével futott.
5. **A `run_bench.py` nem hívta a kar-aktiválást** → mind a 216 futás egyetlen
   karral ment volna, hatszor lemérve.
6. **`UnicodeDecodeError` a `subprocess(text=True)`-ban** → az első indítás az
   első trialon elhalt (ez legalább zajosan bukott, nem némán).

Az 1–5. mind ugyanaz az osztály: *„az eszköz nem futott" megkülönböztethetetlen
attól, hogy „futott, de nem segített"*. Bármely jövőbeli eszköz-összehasonlítás
első kérdése ez legyen, ne a költségdelta.

## Ajánlás

**Ne ültess át egyiket sem.** A Loop jelenlegi kontextuskezelése (a Claude Code
saját prompt-cache-e + a `.claude/rules/context-discipline.md` fegyelme) mérhetően
jobb, mint bármelyik vizsgált eszköz.

Ami ehelyett érdemes lehet — a mérésből következően, de **nem ebben a
mérésben igazolva**:

- A cache-prefix stabilitása a legfontosabb költségtényező. Bármi, ami a rendszer-
  prompt vagy a `CLAUDE.md` elejét futásonként változtatja, ugyanezt a kárt okozza,
  mint az optimalizálók. Ez a Loopra is áll — külön vizsgálat tárgya lehet.
- A `context-discipline.md` meglévő szabályai (bash-output korlát, `jq`-szűrés,
  részleges `Read`) *nem* a kontextust írják át, hanem eleve kevesebbet hoznak be —
  ez a beavatkozási pont bizonyul járhatónak, nem az utólagos tömörítés.

**Licenc-döntés nem szükséges**: az A5 (PolyForm Noncommercial) elvetésre került,
így a kérdés tárgytalan.

## Amit a mérés nem fed le (őszinte korlátok)

- **A k=3 ismétlés nem teljes**: a fő fázis a $40-os költségplafonnál állt meg
  106/144 futásnál. **Minden kar mind a 12 taskot lefedte**, tehát a páros elemzés
  teljes (n=12 taskpár mindenütt) — de néhány taskon 3 helyett 1-2 ismétlés van,
  ami a task-mediánokat zajosabbá teszi. Az eredmény irányát ez nem befolyásolja:
  a leggyengébb hatás is +8% volt, a legnagyobb +183%.
- **Egy modell** (Sonnet 5), **egy feladattípus-készlet** (12 Loop-reprezentatív
  task), **egy környezet**. Más munkaterhelésen — pl. tényleg extrém hosszú,
  cache-en kívüli kontextusnál — az arány elvileg megfordulhat.
- **Alapértelmezett konfiguráció** minden eszköznél. Egy agresszívabban hangolt
  beállítás elvileg jobb lehet; ezt nem vizsgáltuk.
- Az A3 adoptionja 83%: a T02 és T07 (`Read`/`Grep` terhelésű) taskokon az rtk
  hookja szerkezetileg vak. Ez a `tasks.yaml`-ben előre jelölve volt, nem utólagos
  magyarázat.
