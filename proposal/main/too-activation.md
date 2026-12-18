# ToO Activation

The most disruptive [Target of Opportunity (ToO)](http://www.gemini.edu/observing/phase-i/too)
activation among the observations in your program. This is a summary, not a setting: to change it,
set the **ToO Activation** of each observation in its Observation Details tile.

| Activation | Meaning |
|---|---|
| None | Not a ToO program; no observation may be triggered. |
| Rapid | At least one observation is observed as soon as possible once triggered, without displacing an observation already running. |
| Interrupting | At least one observation is observed as soon as possible once triggered, and may displace an observation already running. |

Every observation counts except calibrations, whatever its state, including inactive and undefined
observations.

There is no separate level for a ToO that can wait until it is convenient to observe it: such an
observation is scheduled like any other, so its activation is *None*.

### When the proposal is accepted

On acceptance, the value shown here becomes the program's **ToO Activation Ceiling**, the most
disruptive activation its observations may use; an observation above the ceiling cannot be set to
Ready. Classical, Poor Weather and Keck proposals always receive a ceiling of *None*. Make sure each
observation has the activation it needs before you submit.
