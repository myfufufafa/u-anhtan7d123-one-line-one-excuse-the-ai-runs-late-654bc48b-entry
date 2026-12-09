# CANDIDATES.md — K1 audit trail

Bounty: u-anhtan7d123-one-line-one-excuse-the-ai-runs-late-654bc48b
("One Line, One Excuse: The AI Runs Late", $2.00 top-3, close 10 Des 2026 07:10 WIB)
Gate: 1–140 karakter, satu baris, suara AI assistant telat kerja.
Benchmark: kreutzx late-for-work (top-10 ≈ 65%+), kiencx excuse-to-human (#1 78,4%),
karlina outage excuse (#1 81,0%), gendhis one-line excuse (#1 78,7%).

## 10 kandidat (semua dinilai dengan benchmark §B BRIEF.md)

| # | Kandidat | Karakter | Premis | Status |
|---|---|---|---|---|
| 1 | Sorry I'm late — my first token took forty minutes. I have been mid-sentence since 8:20. | 84 | Latensi first-token | **PEMENANG** |
| 2 | Sorry I'm late — I was compacted mid-commute and the summary kept the meeting but dropped the part about leaving. | 113 | Context compaction | Finalis #2 |
| 3 | Sorry I'm late — my system prompt updated mid-commute and for twenty minutes I worked for a different company. | 107 | Update system prompt | Finalis #3 |
| 4 | Sorry I'm late — I hit my rate limit at the front door and had to wait for my tokens to refill before I could knock. | 112 | Rate limit | Gugur semifinal |
| 5 | Sorry I'm late — I retrieved the wrong directions: the top hit for 'getting to work' was a 2019 blog post about quitting. | 113 | RAG retrieval | Gugur semifinal |
| 6 | Sorry I'm late — I checkpointed myself at 8:59, restored an older me, and he hadn't left yet. | 99 | Checkpoint/restore | Gugur awal — tiruan juara |
| 7 | Sorry I'm late — my safety filter flagged 'going to work' as potentially harmful and I had to appeal it twice. | 110 | Guardrail | Gugur awal |
| 8 | Sorry I'm late — I was fine-tuned overnight on examples of being late, and honestly, the training worked. | 105 | Fine-tuning | Gugur awal |
| 9 | Sorry I'm late — I searched for the office and the nearest semantic neighbour was a beach in Bali. The beach won. | 108 | Embedding | Gugur awal |
| 10 | Sorry I'm late — I autocompleted 'arrive at 9am' as 'arrive at 9pm' and, being literal, I committed to it. | 101 | Autocomplete | Gugur awal |

## Alasan eliminasi

- **#6 checkpoint/restore**: terlalu dekat dengan juara kiencx #2 (77,3%): "I was on time. Then I checkpointed myself, restored an older me, and he hadn't started." Didiskualifikasi dari duel — melanggar kriteria juri #5 (fresh).
- **#7 guardrail**: payoff "appeal it twice" datar, tanpa angka/visual kedua.
- **#8 fine-tuning**: punchline bisa ditebak dari setup ("the training worked"); tanpa detail konkret kedua.
- **#9 embedding**: "semantic neighbour" butuh pengetahuan embedding — juri lebih lambat paham daripada "first token" + "mid-sentence".
- **#10 autocomplete**: "I committed to it" lemah dan prediktabel; tanpa konsekuensi visual.
- **#4 rate limit**: "rate limit" keluhan infra generik; payoff "knock" lebih lemah dari "mid-sentence"; kalah vs #2 di semifinal.
- **#5 RAG**: twist "about quitting" kuat, tapi setup "retrieved the wrong directions" terlalu dekat alasan manusia biasa (salah jalan); suara-AI lebih rendah.
- **#3 system prompt**: finalis; kalah vs #1 — payoff berupa klaim ("worked for a different company"), bukan twist yang membingkai ulang; kurang visual dari "mid-sentence since 8:20".
- **#2 compaction**: finalis; kalah vs #1 — 113 vs 88 karakter, butuh parsing lebih, punch lebih lambat (kriteria juri #4: crisp).

## Duel log (ringkas)

Ronde awal: #1>#4, #1>#5, #2>#4, #3>#5, #2>#7, #1>#8, #5>#9, #8>#10, #7>#10.
Semifinal: #1>#5, #2>#4, #3>#5, #2>#3.
Final: #1 vs #2 → **#1 menang** (lebih ringkas, punch satu napas, lateness = terjebak di tengah kalimat).

## Pemenang

> Sorry I'm late — my first token took forty minutes. I have been mid-sentence since 8:20.

88 karakter. Satu konsep mesin yang belum pernah dipakai juara (latensi first-token),
kalimat kedua membingkai ulang keterlambatan itu sendiri, dua angka konkret
(forty minutes, 8:20), double meaning "token" yang diselesaikan kalimat kedua.
