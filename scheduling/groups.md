# Groups

A group collects observations, or other groups, that the Scheduler should treat together. There
are two kinds, chosen with the **Type** selector:

| Type | Behavior |
|---|---|
| AND (Scheduling) | Every observation in the group is scheduled, subject to the timing rules set here. |
| OR (Choose *n*) | Only *n* of the observations in the group are scheduled; once *n* of them have started, the others are no longer considered. |

The Type can be changed at any time. Switching to AND sets the minimum delay to zero if none was set,
and turns on a maximum delay no shorter than the minimum (unless Same Night is set). Switching to OR sets
*n* to 1.

Both kinds of group can be given a **Name**. The tile title summarizes the group: "Ordered" or
"Any order" for an AND group, "Choose *n* of *m*" for an OR group, followed by its planned time.

### AND groups

* **Ordered** — the observations are scheduled in the order they are listed, each only after the
  previous one has completed. Left unchecked, the Scheduler may run them in any order.
* **Same Night** — every observation in the group must be scheduled on the same night. It cannot be
  combined with a maximum delay or with the observations-per-night limits.
* **Minimum delay** — how long after one observation completes the next may start.  This defaults to zero, meaning consecutive observations.
* **Maximum delay** — check the box to set the longest time allowed between one observation
  completing and the next starting. Turning it on clears Same Night. The minimum must not exceed
  the maximum.
* **Minimum Observations per Night** — on any night when at least one of the group's observations
  is completed, at least this many must be completed that night. Nights on which none are completed
  are not affected.
* **Maximum Observations per Night** — no more than this many of the group's observations may be
  completed on any one night. Use it to spread the observations over several nights.

Either per-night limit can be left blank. The minimum must not exceed the maximum; setting both to the
same value fixes how many are completed each night. The limits cannot be set on a group that contains
subgroups, so the group must contain only observations; a science observation together with the
calibrations added for it automatically counts as one observation.

All observations in an AND group must have the same science band and be at the same site.

The Scheduler always respects each observation's own absolute timing constraints in addition to these relative group-level rules.

### OR groups

**Observe *n* of *m* observations/subgroups** sets how many of the group's members are needed.
Once that many have been started, the rest are dropped from future scheduling. The field is
available once the group contains at least one observation or subgroup.

### Planned Time

Shown once the group contains observations with a time estimate. When every path through the
group takes the same time, a single **Planned Time** is shown; otherwise a **Minimum** and a
**Maximum Planned Time** are both shown, covering the range the group could take depending on
which observations run. The figure is dimmed with a tooltip while a recalculation is in progress.

### Warnings

A warning is shown below the group's settings when:

* **Mismatched Science Bands** — the observations in an AND group have different science bands.
* **Mismatched Sites** — an AND group has observations at both Gemini North and Gemini South.
* **Undefined Observations** — the group contains observations that are not yet fully defined.
* **Unapproved Observations** — the group contains observations whose configuration has not been approved.

The band and site checks ignore observations that are inactive, undefined or suspended.
