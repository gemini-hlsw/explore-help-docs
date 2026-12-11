# Scheduling Windows

Timing windows restrict *when* this observation may be scheduled. With none defined the
observation may be scheduled at any time. An **Include** window allows the observation to be
scheduled only during it, and an **Exclude** window prevents it from being scheduled during it.
Add as many windows as you need; each one is independent, and an Exclude window can be used to
carve a gap out of a broader Include window. All times are UTC.

### Adding and editing windows

Click **Window** to add one, starting now and running forever; click a row to select it and edit
it below, and the trash icon to delete it. A window with an error, such as a start after its end,
is marked with a warning icon.

* **Include** / **Exclude** — whether the observation may only be scheduled during this window, or may not be scheduled during it.
* **from** — when the window starts.
* **Forever** — the window has no end.
* **Through** — the window ends at a specific date and time, which must be after the start.
* **For** — the window lasts a given duration from its start, and can repeat (see below).

### Repeating windows

A window given a duration with **For** can **Repeat with a period of** another duration:

* The period is measured from the start of one window to the start of the next, and must be
  longer than the duration.
* A repeating window can recur **Forever**, or stop after a chosen number of **times**. This is the
  number of repetitions after the first window, so 2 times gives 3 windows in all.

For example, a one-hour window repeated 30 times with a period of 1 day gives 31 one-hour windows,
starting at the same time on 31 consecutive days.

### Importing windows

Click **Import** to add windows from text, for example from another observation or a spreadsheet.
Type or paste the text into the dialog's text box, or click **Read File** to load a `.tw`, `.csv`
or `.txt` file of up to 1 MB into it; the text can then be edited before it is imported.
Each line describes one window:

```
[Type] Start End/Duration [Repeat/Until Period]
```

The fields are separated by spaces, or by commas for CSV; a file whose first line contains a comma
is read as CSV. Blank lines, header lines (beginning with "Type" or "Start") and anything after a
`#` are ignored. For example:

```
# Type   Start                End/Duration       Repeat/Until  Period
include  2027-07-01 10:00:00  1h                 30            1d
exclude  2027-07-10 00:00     2027-07-12 00:00
2027-08-01 00:00              forever
```

The first line is the repeating window from the example above, the second excludes two days, and
the third is an include window with no end.

For a commented example of every option, see
[timing-windows.tw](https://raw.githubusercontent.com/gemini-hlsw/explore-help-docs/main/scheduling/timing-windows.tw),
or [timing-windows.csv](https://raw.githubusercontent.com/gemini-hlsw/explore-help-docs/main/scheduling/timing-windows.csv)
for CSV. Either can be saved and read with **Read File**.

* **Type** — `include` or `exclude`. It may be omitted, in which case the window is an include window.
* **Start** — a date and time, `YYYY-MM-DD HH:MM[:SS]` or `YYYY-MM-DDTHH:MM[:SS][Z]`.
* **End/Duration** — one of:
  * `forever`, for a window with no end;
  * an end date and time, in the same form as Start, which must be later than Start;
  * a duration, as `HH:MM[:SS]` or with units in the order `w d h m s`, such as `1d12h` or `90m`.
    A duration must be a whole number of seconds; a duration of 0 means forever.
* **Repeat/Until** — only for a window given as a duration. Either the number of repetitions
  (`0` for none, `infinite` or `-1` to repeat forever), or a date or date and time: the window then
  repeats for as long as each repetition starts on or before that time (or anywhere on that day,
  for a date).
* **Period** — required when the window repeats, in the same forms as a duration, but to the
  nearest millisecond rather than second: for example `23:56:04.091` or `1.5s`.

The text is checked whenever it changes, and the errors or the preview below the text box are
updated straight away. Any errors are listed with their line numbers, and nothing is imported until
every one is fixed. Otherwise a preview shows each window, with the number of
windows it generates and the start of the last one; windows that repeat forever are counted up to
the end of the program's active period. A line that repeats an earlier one is imported once, and
a window that is already defined is marked as such.

If the observation has no windows, click **Import** to save them. Otherwise choose **Replace** to
replace the existing windows with the imported ones, or **Add** to add the ones that are not
already defined. The dialog warns you if the result would contain only exclude windows, which
leave no time when the observation can be scheduled.

### Exporting windows

Click **Export** to download the windows as a text (`.tw`) or CSV (`.csv`) file, or to copy them to
the clipboard in either format. The windows are written in the import format, sorted by start, so
they can be imported into another observation. Times are written to the nearest second and periods
to the nearest millisecond.

### Read-only windows

If every observation currently selected is completed, the windows are shown read-only. If only
some are completed, the tile warns that only the uncompleted ones will be changed.
