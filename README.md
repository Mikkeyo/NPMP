# Analiza energijske učinkovitosti multiplekserjev v QCA

Seminarska naloga pri predmetu Nekonvencionalne platforme in metode procesiranja (skupina 28).
Primerjava petih objavljenih izvedb multiplekserja 2:1 v QCADesigner-E 2.2 (deset variant).

## Struktura

| Pot | Vsebina |
|---|---|
| `veza1_almatrood/` | Almatrood et al. 2021: MUX1, MUX2 (1 in 2 coni) — `.qca`, izpisi energije, posnetki |
| `veza2_asferstani/` | Naji Asfestani in Rasouli Heikalabad 2017 (1 in 2 coni) |
| `veza3_alkaldy/` | AlKaldy et al. 2020: postavitvi L1 (`mux1_*`) in L2 (`mux2_*`), izvirnik in 2 coni |
| `porocilo/` | poročilo: `skupina28.tex` (glavna datoteka), `svmult.cls`, `references.bib`, `skupina28.pdf` |
| `porocilo/Skupina28/` | poglavje v LaTeXu (`main.tex`, `img/`); novi viri so na koncu `references.bib` |

## Ponovitev simulacij

1. Namestite QCADesigner-E 2.2: <https://github.com/FSillT/QCADesigner-E>.
2. Odprite datoteko `.qca`, izberite *Simulation → Simulation Engine Setup → Coherence Vector (w/ Energy)*
   s privzetimi nastavitvami (tabela 1.1 v poročilu) 
3. Zaženite simulacijo (Ctrl+M). Energijski blok iz okna *Command History* shranite kot `.txt`.

