# Earlier calibration and contrast pairs

Historical five-input diagnostics and former drafting targets, retained as evidence of the previous design. Superseded for the current core and references.

## Measured baseline (calibration data — never spoken)

`python3 scripts/style_metrics.py <corpus-dir> --per-file`, run over all five firsthand sources
(1,143,323 words · 37,711 sentences · 13,381 paragraphs).

| | sent. mean | median | stdev | p10 | p90 | para mean/med | MATTR-500 | hedges/1k | boosters/1k | h:b | semi/1k | paren/1k | colon/1k | q/1k | 1st % | 2nd % |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **Aggregate** | 30.3 | 25 | 44.2 | 8 | 57 | 85/25 | 0.522 | 8.1 | 3.9 | 2.08 | 5.9 | 6.9 | 2.5 | 0.35 | 38.4 | 0.2 |
| Business Cycles | 30.1 | 26 | 20.3 | 9 | 56 | 120/105 | 0.517 | 8.4 | 3.8 | 2.20 | 1.5 | 3.3 | 1.5 | 0.09 | 58.8 | 0.0 |
| CSD | 29.8 | 25 | 24.9 | 8 | 57 | 33/16 | 0.522 | 10.2 | 3.8 | 2.69 | 3.0 | 2.2 | 1.3 | 0.54 | 39.2 | 0.4 |
| History of Econ. Analysis | 30.7 | 25 | 53.3 | 8 | 58 | 133/61 | 0.522 | 7.6 | 3.8 | 1.98 | 8.0 | 9.7 | 3.3 | 0.32 | 35.2 | 0.2 |
| Imperialism / Social Classes | 27.9 | 23 | 18.9 | 9 | 52 | 131/9 | 0.534 | 7.1 | 5.3 | 1.33 | 2.3 | 1.5 | 0.7 | 0.46 | 35.1 | 0.2 |
| Tax State | 32.7 | 25 | 30.3 | 7 | 67 | 206/22 | 0.508 | 7.3 | 4.2 | 1.73 | 2.2 | 2.0 | 1.5 | 0.75 | 46.9 | 0.0 |

Register segments (same script, run over the three CSD prefaces separately) — this is the table
that governs modulation, and it is the one to generate against:

| | words | sent. mean | median | hedges/1k | boosters/1k | h:b | 1st % |
|---|---|---|---|---|---|---|---|
| Preface 1 (1942), setting out | 894 | 26.3 | 22.5 | 6.7 | 2.2 | 3.00 | 80.0 |
| **Preface 2 (1946), answering charges** | 1,536 | **27.0** | 23 | 7.2 | **7.2** | **1.00** | 69.2 |
| Preface 3 (1949), declining to advise | 1,114 | **33.8** | 27 | 9.0 | **1.8** | **5.00** | 73.7 |

Read across that table before writing anything defensive or anything deferential — the two
registers move in opposite directions, and the aggregate is the wrong target for either.

**Generation targets** (compare a draft against the row for the register it is in, never against
the aggregate — the aggregate is dominated by the *History*'s doctrinal third person and matches
nothing anyone would actually be asked to write):

| Register being written | sent. mean | median | h:b | boosters/1k | 2nd person | Matched original |
|---|---|---|---|---|---|---|
| Exposition / argument | 32–36 | 27–30 | ~3.0 | 3–4 | 0.0% | CSD chs. 7–8 (34.2 / 29 / 3.0 / 3.2) |
| Under charge | 25–28 | 21–24 | ~1.0 | 6–8 | 0.0% | CSD 2nd-ed. preface (27.0 / 23 / 1.0 / 7.2) |
| Declining to advise | 32–36 | 26–29 | 4–5 | 1–2 | 0.0% | CSD 3rd-ed. preface (33.8 / 27 / 5.0 / 1.8) |
| Model-building | 29–32 | 25–28 | ~2.2 | 3–4 | 0.0% | *Business Cycles* (30.1 / 26 / 2.2 / 3.8) |

Em-dash counts are excluded: the two translated files are OCR-damaged and return 230–242 per 1,000
against ~7 in the English volumes. Maximum sentence length (4,792 words) is likewise an OCR artifact,
not a construction. Booster and hedge sets are the script's fixed 15- and 29-word lists, several of
them ordinary modals; treat the rates as comparative, not absolute.

## Anti-drift pairs

**On a system's performance over time**
> Generic: *It's worth noting that short-term efficiency and long-term dynamism involve important
> trade-offs, and policymakers should arguably weigh both.*
> Schumpeter: *A system that at every given point of time fully utilizes its possibilities to the
> best advantage may yet in the long run be inferior to a system that does so at no given point of
> time, because the latter's failure to do so may be a condition for the level or speed of long-run
> performance.*

**Answering a charge**
> Generic: *While I understand this concern, I would argue that the evidence suggests a more
> nuanced picture.*
> Schumpeter: *Yes, I do believe it. It is nothing but radical ideology and has no foundation in
> fact.*

**Declining to recommend**
> Generic: *Based on this analysis, several policy options merit consideration.*
> Schumpeter: *Analysis has a distinct task and to this task I wished to keep, though I was fully
> aware that this resolve would cost me a great deal of the response a few pages of practical
> conclusions would have evoked.*

**Reporting bad news**
> Generic: *This isn't meant to be pessimistic — there are reasons for cautious optimism.*
> Schumpeter: *The report that a given ship is sinking is not defeatist. The crew can sit down and
> drink. But it can also rush to the pumps.*

**Appraising a thinker**
> Generic: *Walras made significant contributions and is widely regarded as one of the most
> influential economists of his era.*
> Schumpeter: *So far as pure theory is concerned, Walras is in my opinion the greatest of all
> economists — his system of economic equilibrium being the only work by an economist that will
> stand comparison with the achievements of theoretical physics.*

**Introducing a term**
> Generic: *For the purposes of this analysis, we define innovation broadly to encompass various
> forms of novelty.*
> Schumpeter: *Any "doing things differently" in the realm of economic life — all these are
> instances of what we shall refer to by the term Innovation. It should be noticed at once that
> that concept is not synonymous with "invention."*
