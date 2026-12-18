# Scheduling Mode

The most restrictive scheduling mode among the observations in your program. This is a summary,
not a setting: to change it, set the **Scheduling Mode** of each observation in its Scheduling tile.

| Mode            | Split across visits | Can be interrupted |
|-----------------|:-------------------:|:------------------:|
| Unconstrained   | Yes                 | Yes                |
| No Splitting    | No                  | Yes                |
| Uninterruptible | No                  | No                 |

Every observation counts except calibrations, whatever its state, including inactive and undefined
observations. An observation with a ToO Activation of Rapid or Interrupting is always
Uninterruptible, so a program with such an observation shows Uninterruptible here.

More restrictive modes reduce the Scheduler's flexibility, so use them only where your science
requires it.
