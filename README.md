# OvertimeRestCalculatorCZ

A simple tool to estimate how many hours of overtime you can still work while engaged on one or more incident response (IR) projects.

You log overtime per incident. The tool combines it with your regular schedule and checks the result against the working-time and rest limits of the Czech Labour Code (zákoník práce, Act No. 262/2006 Sb.). It answers three questions:

- How long can I keep working now, and when must I stop?
- Does the overtime I already logged break a rule, or make my next regular shift illegal?
- Would the overtime I am planning fit?

> This is a planning aid, not legal advice or an official timesheet. Read [Known limitations](#known-limitations) before you rely on its numbers.

## Getting started

1. Download [Overtime-rest-calculator_2026.html](Overtime-rest-calculator_2026.html) and open it in a current desktop browser. There is nothing to install, and it works offline.
2. In **Settings**, enter your regular schedule and add your vacation days. The default schedule is Mon–Fri 09:00–17:30 with a 30-minute break. Czech public holidays are already included.
3. In **Log hours**, add your overtime. You can create the incident from the same form.
4. Read the result on the **Dashboard**.

## Pages

| Page | What it does |
| --- | --- |
| **Dashboard** | Shows the overtime available now, the stop time and the limit that applies. Also has a timeline, shift/week/year totals, a 7-day outlook and a "Check planned overtime" form. Set **Check as of** to evaluate another moment. |
| **Log hours** | Add, edit, delete, filter and search overtime entries. Each entry shows the rest before it, the shift's running total and any broken rules. |
| **Incidents** | Register of incidents with customer, status, closing date and hours worked. |
| **Weeks** | Regular and overtime hours, longest rest and rule status for each week. |
| **Settings** | Limits, regular schedules, days off, backup, restore and erase. |
| **Rules** | Short explanation of the rules and the model, inside the tool. |

### Reading the Dashboard

The headline separates overtime by its basis:

| Headline | Meaning |
| --- | --- |
| "You can work 4 h of overtime" | 4 h fit within all limits, ordered or agreed. |
| "You can work 2 h of ordered overtime" | Your employer can order 2 h. The line below shows how much more is possible if you agree. |
| "No ordered overtime left — up to 4 h if you agree" | The weekly or yearly limit for ordered overtime is used up. |
| "No overtime allowed" | A rest, shift or overall overtime limit rules it out. The line below says why, and when you could start again. |

### Logging tips

- **Enter the start time when you know it.** Without one, the tool assumes you started right after your regular shift, or at 09:00 on a day off (configurable). That is the best case and can hide a rest violation.
- **Basis** is *Ordered* (the employer ordered it) or *Agreed* (you consented to it). Only ordered hours count towards the 8 h weekly and 150 h yearly limits.
- **When your regular hours change**, use **Settings → Add schedule** with the date of the change. Earlier weeks keep the old hours. Editing an existing schedule recalculates every week it covers.
- **If you work on a public holiday as a regular day**, remove that holiday in **Settings**.
- An entry is one continuous stretch. Split work with a long break into two entries.
- Log on-call time only for the hours you actually worked.

## Rules and default limits

| Limit | Default | Labour Code | Applies to |
| --- | --- | --- | --- |
| Continuous daily rest | 11 h in any 24 h | §90(1) | All work |
| Work in one shift, including overtime | 12 h | Based on §83 (see below) | All work |
| Continuous weekly rest | 35 h (24 + 11) | §92(1) | All work |
| Ordered overtime per week | 8 h | §93(2) | Ordered overtime |
| Ordered overtime per year | 150 h | §93(2) | Ordered overtime |
| Average overtime per week | 8 h over 26 weeks | §93(4) | All overtime |
| All overtime per year | 416 h (8 × 52) | Derived from §93(4) | All overtime |

Every limit is used in the available hours, the entry checks and "Check planned overtime". A yearly limit flags the entries that go over it, in date order. A weekly limit flags every entry it applies to in that week.

All limits can be changed in **Settings**, except the 8 h weekly average, which is fixed (its reference period can be changed).

**The 12 h limit is stricter than the statute.** The Labour Code defines a shift as *excluding* overtime (§78(1)(c)), so §83 does not directly cap a shift plus overtime at 12 h. The daily rest rule still limits the whole stretch to 13 h from start to finish. Check which limit your employer applies.

## How the calculation works

1. **Build a timeline.** Regular shifts are generated from the schedule valid on each date, skipping public holidays and days off. Logged overtime is added, and everything is sorted by start time. An end time earlier than the start means a night shift.
2. **Group work into shifts.** Blocks separated by less than the minimum daily rest belong to the same shift. A gap of 11 h or more starts a new one. Regular breaks are not counted as work, but they do count towards the shift's 13 h span.
3. **Check each block.** The tool flags overlaps, more than 12 h of work in a shift, and a shift that ends more than 13 h after it started. For overtime it also checks weekly rest, the overtime limits and the incident's status.
4. **Total each week.** Weeks run from Monday 00:00 to Monday 00:00. A block counts entirely towards the week and year in which it starts. Optionally, weekend rest may continue past Monday midnight (off by default).
5. **Find the stop time.** Starting from the check time, or from the end of the block in progress, the tool takes the earliest of these:
   - the point where the shift reaches 12 h of work
   - 13 h after the shift started
   - 11 h before the next shift, or later if the overtime and that shift together still fit the 12 h and 13 h limits
   - the start of the next block, if it already belongs to the same shift
   - the last moment that still leaves 35 h of weekly rest, if this is the week's only long enough rest
   - the point where an overtime limit is used up, calculated separately for ordered and agreed overtime

"Check planned overtime" adds the planned entry to a copy of the timeline and runs the same checks. It also reports regular shifts, logged overtime and weeks that the plan would push over a limit.

**Example:** with the default schedule, a Monday shift contains 8 h of work. The 12 h limit allows 4 h more, until 21:30. The daily rest rule would allow work until 22:00, so the 12 h limit decides and the headline says "You can work 4 h of overtime — stop by Mon … 21:30".

## Your data

- Everything is stored in this browser's local storage under the key `otcalc.v1`. Nothing is sent anywhere.
- Data does not move between browsers or computers, and clearing browser data deletes it. Use **Settings → Export backup** regularly.
- A restore checks the file first. If it is incomplete, your current data stays as it is. Backups from older versions still work.
- If the saved data itself cannot be read, the tool starts empty, shows a warning and keeps the old data under `otcalc.v1.broken`.
- Backups and CSV exports contain incident IDs, names and notes, and backups also contain customer names. Handle them as confidential, and do not commit them to this repository.
- Use one tab at a time. Two open tabs overwrite each other's changes.

## Known limitations

- **Work across midnight is not split.** An entry that starts on Sunday evening or New Year's Eve counts entirely in the old week or year.
- **Entries without a start time ignore timed entries.** They are placed right after the regular shift, so they can overlap a timed entry on the same day. Enter start times for both.
- **The optional weekend-rest setting can count one rest period for two weeks** when it runs from one week into the next.
- **Cancelling an edit keeps the date, incident and basis in the form.** Check them before you add the next entry.
- **CSV files use commas and decimal points.** In Czech Excel, use the text import and set both separators.
- Dates must be between 2000 and 2099.

## Not covered

- Shortened daily rest (§90(2) and (3)) or weekly rest (§92(4)) and the compensation it requires. You can lower the limits, but the tool does not track the make-up rest.
- Overtime compensated with time off, which §93(5) excludes from the average.
- Mandatory breaks after 6 h of work (§88) during overtime.
- Restrictions on work on rest days and holidays (§91), the night work limit (§94), and employees under 18.
- Stricter internal rules your employer may have.

## Development

The tool is one HTML file with inline CSS and plain JavaScript, with no dependencies or build step. The main functions are:

| Function | Purpose |
| --- | --- |
| `normalize(o)` | Validates saved or imported data, fills in missing settings and converts version 1 data. Throws if the data is unusable. |
| `holidays(y)` | Returns the Czech public holidays of a year, including the Easter dates. |
| `build(extra, at)` | Creates the timeline, shifts, weekly and yearly totals, and rule flags. `extra` adds temporary entries. `at` makes sure the timeline covers that time. |
| `quota(M, t)` | Returns the hours left under the weekly, yearly and average overtime limits. |
| `evaluate(M, T)` | Calculates available hours, stop time and limiting rule at time `T`. |
| `checkPlan(rec, M0)` | Lists the problems a planned entry would have or cause. |
| `render()` | Redraws the Dashboard, Log hours, Incidents and Weeks pages. Runs after each change. `tick()` does the same every minute, without the log, when no check time is set. |

Dates use the computer's local time zone. Rest is measured in elapsed time, so daylight saving changes are included.
