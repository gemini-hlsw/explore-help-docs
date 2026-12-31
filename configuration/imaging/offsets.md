# Offset Pattern

The telescope positions (dithers) at which the images are taken, given as offsets in p and q, in
arcseconds, from the base position. Every offset is measured from the base position, not from the
previous offset.

A pattern is made of one or more **segments**, listed in the order they are taken. Each segment
takes a number of offsets, either on the object or on sky, from its own source of offsets.

The **Offset Presets** can fill in the whole pattern for you; see its own
help. Any change made here afterwards makes the pattern a custom one.

## Segments

Each segment is shown as a one-line summary, for example
"Object × 2 · Fixed Grid 3×3, Δp 10″, Δq 10″, center (0, 0) · guided". 
Click the summary or the segment's number to open it and edit:

* **Purpose** — **Object** offsets are science exposures of the target; **Sky** offsets sample
  blank sky away from it. A pattern needs at least one object segment.
* **Positions from** — where the segment's offsets come from: No Offsets, Explicit, Uniform,
  Spiral, Random or Fixed Grid (see below). The source's own fields appear below.
* **Count** — how many offsets the segment takes each time it runs.
* **Exp.** — how many exposures are taken at each of the segment's offsets. Left empty, object
  segments use **Exposures per Offset (object default)** and sky segments take one exposure. In
  modes without Exposures per Offset, this field is **Steps**, the number of steps at each offset.
* **Guide** — whether the segment's offsets are guided. Object segments are guided and sky
  segments unguided by default. An Explicit segment instead sets guiding on each offset.

The buttons at the end of each row show the segment's offsets on a plot, move it up or down,
duplicate it and remove it. A duplicate takes the same offsets as the original. The only object
segment cannot be removed or changed to sky. The plot of a segment, or of the whole pattern, shows
object and sky offsets together, joined in the order they are taken.

Click **Add segment** to add a sky segment. It starts as one unguided offset from a 3×3 Fixed Grid
with 10" steps **centered on the base position**, so set its Center well away from the target.

Each time a segment runs, it continues from where it left off in its source, rather than starting
again from the first offset. For example, a segment with a count of 2 and an Explicit list of four
offsets takes offsets 1 and 2 in the first cycle and offsets 3 and 4 in the second. Once a source
has used all its offsets, it starts again from the first: an Explicit list or a Fixed Grid when it
runs out, and any other source after its **Total offsets**, if set. Without a total, Uniform,
Spiral and Random make as many offsets as the sequence needs, so they never repeat.

## How the pattern runs

How the segments repeat depends on the object segments' counts, as the note below the segments
says:

* **Repeating** — every segment has a count. The segments run in order as a cycle, and the cycle
  repeats until every filter has its object exposures. For example, an Object segment with a count
  of 2 followed by a Sky segment with a count of 1 takes two object offsets, then one sky offset,
  and repeats.
* **Single pass** — the object segment's Count is left empty ("all"), so that it takes every object
  offset the filter needs. The pattern then runs once, and every other segment must be sky: the sky
  segments before it are taken first and those after it last. For example, Sky × 2, Object (all),
  Sky × 2 brackets all the object exposures with two sky offsets on each side.

An offset may be repeated: each one counts separately, so an offset listed twice is taken twice
its segment's exposures per offset.

## Filters and the number of offsets

The number of object offsets follows from the exposure count of each filter and the exposures per
offset: one offset for every exposures-per-offset exposures, rounding up. Every filter takes the
same offsets, starting from the first, so a pattern supplies as many offsets as the filter that
needs the most. In S/N mode the count comes from the exposure time calculation, so a pattern may
gain or lose offsets when the target, the constraints or the exposure mode change, unless its
sources have a Total.

With **Grouped**, all of one filter is taken before the next. With **Interleaved**, a repeating
pattern changes filter after each cycle. A single-pass pattern with Interleaved divides the object
offsets into groups that each visit every filter, and takes the same sky segments before and after
every group.

Unless **Take extra exposures to complete the last position and repetition** is checked, a filter
stops taking object exposures as soon as it has enough, so its last offset may have fewer exposures
than the others and its last cycle fewer object offsets. When it is checked, every offset gets all
its exposures and every cycle is completed, even if that takes more exposures than needed.
Choosing an Offset Preset checks it.

## Sources of offsets

Choosing a different source resets its values to the defaults, which put every offset at the base
position, except for Fixed Grid.

Uniform, Spiral, Random and Fixed Grid have **Total offsets**: the number of offsets the source
makes before it starts again from the first. Left empty ("As needed"), it makes as many as the
sequence needs, so the layout of Uniform, Spiral and Random follows the exposure count. Set it to
keep the layout the same whatever the exposure count; set it equal to the segment's Count for
every cycle to take the complete pattern.

### No Offsets

The base position. It is only available for object segments.

### Explicit

A list of offsets that you enter yourself, each measured from the base position, so (2, 2) listed
twice returns to the same place. Click **+** to add an offset and the trash icon to remove one (the
first offset cannot be removed). The crosshairs icon turns guiding on or off for that offset.

### Uniform

A regular grid filling the rectangle between **Corner A** and **Corner B**. The grid has roughly as
many columns per row as the rectangle's width in p is to its height in q, and it always spans
exactly from one corner to the other. The spacing along p and q is therefore similar but not
necessarily equal, and it depends on the number of offsets. Offsets are filled row by row, starting
from the corner with the largest p and q, so if the number of offsets does not fill the grid, the
last row (lowest q) is incomplete. If both corners have the same q, the offsets form a single row
in p; if they have the same p, a single column in q.

### Spiral

Offsets spread evenly over a circle whose **Size** is its diameter, centered on **Center**. The
first offset is at the center. After that, each offset is the one that best fills in the pattern
so far, so the first few already land spread across the whole circle rather than near its middle.

### Random

Offsets scattered at random, but without clumps, over a **Shape** centered on **Center**:

* **Square**, whose side is **Side** — the square is divided into a grid with at least one cell per
  offset, each offset is placed at a random point near the center of its cell, and the order is
  shuffled.
* **Circle**, whose diameter is **Diameter** — offsets evenly spread over the circle are each
  shifted by a random amount, and they are taken in the same spread-out order as Spiral.

Circle is the default for Flamingos-2, and Square for the other instruments.

### Fixed Grid

A grid of **Rows** × **Columns** offsets around **Center**, spaced by **Step p** and **Step q**.
**Add center** adds the center as an extra first offset when it is not already a grid point (when
the rows or the columns are even). **Order** sets the order in which the offsets are taken:

* **Rings** — the center first, if it is an offset, then each ring of the grid from the inside
  outward, each ring clockwise on the offsets plot from its largest p and q corner, so that each
  move is a single step.
* **Serpentine** — row by row from the largest p and q corner, reversing direction on every row,
  so that every move is a single step. Suited to mapping.
* **Even** — the spread-out order of Spiral, so that every few offsets cover the whole grid.

The random choices for Spiral and Random are fixed for the observation, so the pattern stays the
same each time the sequence is regenerated, as long as the number of offsets does not change.

A pattern in which two segments share a source of offsets can only be created through the API.
Explore then lists its segments, but it cannot be edited here.
