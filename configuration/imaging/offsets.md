# Offset Pattern

The telescope positions (dithers) at which the images are taken, given as offsets in p and q, in
arcseconds, from the base position.

A pattern is made of one or more **segments**, listed in the order they are taken. Each segment
takes a number of offsets, either on the object or on sky.

## Segments

Each row of the table is one segment:

* **Purpose** — **Object** offsets are science exposures of the target; **Sky** offsets sample
  blank sky away from it. A pattern needs at least one object segment.
* **Positions from** — where the segment's offsets come from: No Offsets, Explicit, Uniform,
  Spiral, Random or Fixed Grid (see below). Click the segment's number to edit them.
* **Count** — how many offsets the segment takes each time it runs.
* **Guide** — whether the segment's offsets are guided. Object segments are guided and sky
  segments unguided by default. An Explicit segment instead sets guiding on each offset.

Click **Add segment** to add a sky segment, which starts as one unguided offset from a 3×3 Fixed
Grid with 10" steps. The buttons at the end of each row show the segment's offsets on a plot,
move it up or down, duplicate it and remove it. A duplicate takes the same offsets as the
original. The only object segment cannot be removed or changed to sky.

Each segment draws its offsets in turn from its own source, so a segment that runs more than once
takes new offsets each time rather than repeating the same ones. An Explicit list or a Fixed Grid
starts again from its first offset when it runs out.

## How the pattern runs

How the segments repeat depends on the object segments' counts, as the note below the table says:

* **Repeating** — every segment has a count. The segments run in order as a cycle, and the cycle
  repeats until every filter has its object exposures. For example, an Object segment with a count
  of 2 followed by a Sky segment with a count of 1 takes two object offsets, then one sky offset,
  and repeats.
* **Single pass** — the object segment's Count is left empty ("all"), so that it takes every object
  offset the filter needs. The pattern then runs once, and every other segment must be sky: the sky
  segments before it are taken first and those after it last. For example, Sky × 2, Object (all),
  Sky × 2 brackets all the object exposures with two sky offsets on each side.

Each object offset is taken **Exposures per Offset** times; each sky offset once. An offset may be
repeated: each one counts separately, so an offset listed twice is taken 2 × Exposures per Offset
times.

## Filters and the number of offsets

The number of object offsets follows from the exposure count of each filter and the Exposures per
Offset: one offset for every Exposures per Offset exposures, rounding up. Every filter takes the
same offsets, starting from the first, so a pattern supplies as many offsets as the filter that
needs the most. In S/N mode the count comes from the exposure time calculation, so a pattern may
gain or lose offsets when the target, the constraints or the exposure mode change.

With **Grouped**, all of one filter is taken before the next. With **Interleaved**, a repeating
pattern changes filter after each cycle. A single-pass pattern with Interleaved divides the object
offsets into groups that each visit every filter, and takes the same sky segments before and after
every group.

Unless **Take extra exposures to complete the last position and repetition** is checked, a filter
stops taking object exposures as soon as it has enough, so its last offset may have fewer than
Exposures per Offset exposures and its last cycle fewer object offsets. When it is checked, every
offset gets its full Exposures per Offset and every cycle is completed, even if that takes more
exposures than needed.

## Sources of offsets

Choosing a different source resets its values to the defaults, which put every offset at the base
position, except for Fixed Grid.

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
necessarily equal. Offsets are filled row by row, starting from the corner with the largest p and
q, so if the number of offsets does not fill the grid, the last row (lowest q) is incomplete. If
both corners have the same q, the offsets form a single row in p; if they have the same p, a single
column in q.

### Spiral

Offsets spread evenly over a circle whose diameter is **Size**, centered on **Center**. The first
offset is at the center and each later one is further out, following a spiral that rotates by the
golden angle (about 137.5°) at each step, so the offsets are well spread whatever their number.

### Random

Offsets scattered over a square whose side is **Size**, centered on **Center**. The square is
divided into a grid with at least one cell per offset, each offset is placed at a random point near
the center of its cell, and the order is shuffled. This avoids both clumps and a regular pattern.

### Fixed Grid

A fixed set of offsets around **Center**, spaced by **Step p** and **Step q**:

* **2×2** — the four corners of a square.
* **2×2 + center** — the center, then the four corners.
* **3×3** — the center, then the eight offsets around it.

The offsets around the center are taken clockwise on the offsets plot, starting from the one with
the largest p and q, so that each move is a single step.

The random choices for Spiral (the rotation of the spiral) and Random are fixed for the
observation, so the pattern stays the same each time the sequence is regenerated, as long as the
number of offsets does not change.

A pattern in which two segments share a source of offsets can only be created through the API.
Explore then lists its segments, but it cannot be edited here.
