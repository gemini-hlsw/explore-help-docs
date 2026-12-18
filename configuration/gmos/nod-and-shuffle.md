# Nod & Shuffle
 
Nod & shuffle gives very accurate sky subtraction for faint targets, particularly in the red,
where the sky is dominated by bright, variable emission lines. During each exposure the telescope
nods back and forth between two positions, **A** and **B**, and at each nod the detector shuffles
the charge it has collected so far into an unilluminated storage region of the detector, so that the spectra
from the two positions are recorded side by side and their sky can be subtracted almost exactly.
 
Each **cycle** includes a set of 4 individual exposures (B, A, A, B) exposing for half the time per position at each visit, so it
exposes for the time per position at each of A and B. A **step** of the sequence may include several
cycles read out together. Only the science and dark steps perform nod and shuffle; acquisition images,
flats, and arcs are taken as ordinary exposures.
 
### Nod
 
Choose one of the presets or edit them by hand:
 
| Preset | Position A | Position B | Use for |
|---|---|---|---|
| Nod along slit, compact | q = −5" | q = +5" | Point sources and targets smaller than 5" along the slit |
| Nod along slit, extended | q = −15" | q = +15" | Targets of 5" to 15" along the slit |
| Nod to sky | p = q = 0 | p = q = 60", on sky, unguided | Extended targets that fill the slit |
 
Each position has an offset in p and q and can be guided or not. If you edit a position so that
the pair no longer matches a preset, a revert icon appears to return to the default preset.
 
**Electronic offsetting** makes each nod faster, lowering the overhead of a cycle from 36 s to 23.2 s, 
but it is only possible for small nods up to +/- 1 arcsecond. It is on by default only when both positions
are on the target and no more than 2" apart.
 
### Shuffle and timing
 
* **Shuffle Offset** — how far the charge is shuffled, in unbinned detector rows. The default is
  the detector's standard distance, 1392 rows (about 112").
* **Time per Position** — the exposure at each nod position in each cycle, in whole seconds. The default is 60 s.
* **Cycles** — the number of nod cycles in a step. By default, the most cycles whose exposures and
  overheads fit within 20 minutes, to limit cosmic rays (7 cycles of 60 s, or 8 with electronic offsetting).
* **Step** — the open-shutter time of each step, 2 × time per position × cycles. It is shown, not edited.
 
With a **Time & Count** exposure time mode, the exposure time is the time of a whole step. Unless
you set the cycles, they are the ones that bring the time per position closest to 60 s (or to the
time you set), and the time per position is rounded to an even number of seconds, so that each visit is a
whole number of seconds. If the step cannot last exactly the time you set, the time it will last
is shown, with "Adjusted from" the time you set. Editing the time per position or the cycles
here changes the step, and the exposure time follows. Changing the exposure time returns the time
per position and the cycles to their defaults.
 
