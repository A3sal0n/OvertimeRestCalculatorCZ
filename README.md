# OvertimeRestCalculatorCZ

A simple tool to estimate how many hours of overtime you can still work while engaged on one or more incident response (IR) projects.

You log overtime per incident. The tool combines it with your regular schedule and checks the result against the working-time and rest rules of the Czech Labour Code (zákoník práce, Act No. 262/2006 Sb.). It answers three questions:

- How long can I keep working now, and when must I stop?
- Does the overtime I already logged break a rule, or make my next regular shift illegal?
- Would the overtime I am planning fit?

> This is a planning aid, not legal advice or an official timesheet. Read [Known limitations](#known-limitations) before you rely on its numbers.

## Who it's for

The tool is built for **IT professionals employed in the Czech Republic who handle security incidents**: incident responders at consulting firms and members of CSIRT or CIRT teams.

Incident response work fits badly into a regular working day:

- An incident can start at any hour and run for days, often straight after a full regular shift.
- Several incidents can run at once, sometimes for different customers.
- Work spills into nights, weekends and public holidays.
- It is easy to lose track of rest, weekly overtime and the yearly total while you are busy.

The tool helps you see, at any moment, how much more you can legally work, and keep a per-incident record of your hours for your own planning and for timesheets.

**It is meant for employees under a Czech employment contract,** because it applies the Czech Labour Code. Keep this in mind:

- **It does not fit self-employed contractors** (OSVČ, working on a trade licence). The Labour Code's working-time rules don't apply to them.
- **It does not model work under DPP or DPČ agreements.**
- **It does not apply other countries' rules.** If you work for a Czech employer from abroad, or for a foreign employer, other rules may apply.
- **Anyone covered by the Czech Labour Code can use it,** although the wording and the incident register assume incident response work.

The same explanation is on the tool's **About** page, so a copy of the HTML file passed on without this README still says who it is for.

## Getting started

1. Download [Overtime-rest-calculator_2026.html](Overtime-rest-calculator_2026.html) and open it in a current desktop browser. There is nothing to install, and it works offline. On first open, a welcome note on the Dashboard points you to the next steps. It disappears when you hide it or log your first entry.
2. In **Settings**, enter your regular schedule and add your vacation. The default schedule is Mon–Fri 09:00–17:30 with a 30-minute break. Czech public holidays are already included.
3. Also in **Settings**, check the three switches: breaks, shortened rest and special protection. See [Settings that change the rules](#settings-that-change-the-rules).
4. In **Log hours**, add your overtime. You can create the incident from the same form.
5. Read the result on the **Dashboard**.

## Pages

| Page | What it does |
| --- | --- |
| **Dashboard** | Shows the overtime available now, the stop time and the limit that applies. Also has a timeline, shift/week/year totals, a 7-day outlook and a "Check planned overtime" form. Set **Check as of** to evaluate another moment. |
| **Log hours** | Add, edit, delete, filter and search overtime entries. Each entry shows the rest before it, the total of its shift, problems (red) and notes (amber). |
| **Incidents** | Register of incidents with customer, status, closing date and hours worked. |
| **Weeks** | Regular and overtime hours, longest rest and rule status for each week. |
| **Settings** | Limits, special protection, regular schedules, days off, backup, restore, CSV export and erase. |
| **About** | Who the tool is for and who it doesn't fit, the disclaimer, the version and a link to this repository, followed by a short explanation of the rules and the model. Called **Rules** in earlier versions; old `#help` links still open it. |

### Reading the Dashboard

The headline separates overtime by its basis:

| Headline | Meaning |
| --- | --- |
| "You can work 4 h of overtime" | 4 h fit within all limits, ordered or agreed. |
| "You can work 2 h of ordered overtime" | Your employer can order 2 h. The line below shows how much more is possible if you agree. |
| "No ordered overtime left — up to 4 h if you agree" | The weekly or yearly limit for ordered overtime is used up. |
| "No overtime allowed" | A rest, break, shift or overall overtime limit rules it out. The line below says why, and when you could start again. |

The line below the headline also says:

- how many minutes of breaks the stop time includes, and the latest time to take the first one
- whether the overtime would shorten your rest, and how long the make-up rest must then be
- whether the day is a rest day or holiday, where ordered work needs a reason

### Logging tips

- **Enter the start time when you know it.** Without one, the tool places the entry right after your regular shift, or at 09:00 on a day off (configurable), in the first free slot. That is a guess in your favour and can hide a rest problem.
- **Basis** is *Ordered* (the employer ordered it) or *Agreed* (you consented to it). Only ordered hours count towards the 8 h weekly and 150 h yearly limits.
- **More options** under "Breaks, time off, rest-day reason, emergency":
  - **Break (min):** break time inside the entry, added to the hours worked. If you leave it empty and the entry needs a break, you get a note instead of a problem.
  - **Time off given (h):** overtime you were compensated for with time off. It does not count towards the average or the 416 h a year (§93(5)).
  - **Reason for ordered work on a rest day:** the §91 reason, needed for ordered work on a day without a regular shift or on a holiday.
  - **Emergency work (§90(3)):** work to avert an accident or other extraordinary event. Allows daily rest of 6 h and weekly rest of 24 h, made up for later.
- **When your regular hours change**, use **Settings → Add schedule** with the date of the change. Earlier weeks keep the old hours.
- **For vacation**, enter the first and last day as one period. **If you work on a public holiday as a regular day**, remove that holiday in Settings.
- An entry is one continuous stretch, apart from the break you enter. Split work with a longer pause into two entries.
- Log on-call time only for the hours you actually worked.

## Rules and default limits

| Rule | Default | Labour Code | Applies to |
| --- | --- | --- | --- |
| Continuous daily rest | 11 h in any 24 h | §90(1) | All work |
| Break | 30 min after at most 6 h of work | §88(1) | All work |
| Regular shift length | at most 12 h, without overtime | §83 | Regular shifts |
| Continuous weekly rest | 35 h (24 + 11) | §92(1) | All work |
| Ordered overtime per week | 8 h | §93(2) | Ordered overtime |
| Ordered overtime per year | 150 h | §93(2) | Ordered overtime |
| Average overtime per week | 8 h over 26 weeks | §93(4) | Overtime without time off given |
| All overtime per year | 416 h (8 × 52) | Derived from §93(4) | Overtime without time off given |
| Rest days and holidays | ordered work needs a listed reason | §91 | Ordered overtime |
| Night work | regular shifts at most 8 h, or 8 h on average | §94(1) | Night workers |
| Special protection | no overtime, or agreed only | §78(1)(i), §241(3), §245(1) | As set in Settings |

Every rule is used in the available hours, the entry checks and "Check planned overtime". The numbers can be changed in Settings, and the reference period can be up to 52 weeks if a collective agreement allows it.

The law does not limit regular shift plus overtime to 12 h; daily rest and breaks limit them together. With the normal 11 h rest, the most you can work in one stretch is 12 h, including one break. If your employer has a stricter internal rule, enter it under **Your own limits**: work per shift, overtime per week, overtime per month.

### Settings that change the rules

| Setting | Effect |
| --- | --- |
| **Special protection** | *Under 18:* no overtime, 12 h daily and 48 h weekly rest, a break after 4.5 h, shifts of at most 8 h (§245, §79a, §90, §92, §88). *Pregnant:* no overtime (§241(3)). *Part time, or caring for a child under 1:* overtime can be agreed but not ordered (§78(1)(i), §241(3)). |
| **Check the 30 min break** | On by default. Turn it off only if your work cannot be interrupted and breaks count as working time (§88(1)). |
| **Shortened rest** | Off by default. Turn it on if your employer shortens rest as §90(2) and §92(4) allow: daily rest to 8 h and weekly rest to 24 h. The next daily rest must then be longer by the missing hours, and two consecutive weekly rests must have at least 70 h together. |
| **Weekend rest into Monday** | Off by default. Lets a weekend rest continue past Monday 00:00. A rest period is still counted for one week only. |

## How the calculation works

1. **Build a timeline.** Regular shifts come from the schedule valid on each date, skipping public holidays and days off. A regular break is placed in the middle of its shift. Logged overtime is added, and everything is sorted by start time.
2. **Group work into shifts.** Work separated by less than the daily rest is one shift. A gap of 11 h or more starts a new shift, and so does a permitted shortened rest. Where a gap could be read either way, the tool uses the reading with the smallest violation, then the least shortening.
3. **Check each block.** The tool checks overlaps, breaks, regular shift length, your own limits, rest within 24 h of the shift start, and make-up rest after a shortened one. For overtime it also checks weekly rest, the overtime limits, the §91 reason and the incident's status.
4. **Count hours.** Hours count in the day, week, month and year in which they were worked, so overtime past midnight is split. Weeks run from Monday 00:00 to Monday 00:00.
5. **Find the stop time.** The tool tries end times from the longest possible down to the minute. It keeps the longest overtime that adds no new problem, with the fewest breaks. The headline names the rule that stops a longer stretch, and the same search runs separately for ordered overtime.

"Check planned overtime" adds the planned entry to a copy of the timeline and runs the same checks. It also reports regular shifts, logged overtime and weeks that the plan would push over a limit. Leave **Break** empty to add the required breaks automatically.

**Example:** with the default schedule, a Monday shift contains 8 h of work, and its break is at 13:00. Overtime from 17:30 needs a break by 19:30, so the stop time is 22:00 with 4 h of overtime and 30 min of break. That is 13 h after 09:00, which still leaves 11 h of rest before the next 24 h are up.

## Your data

- Everything is stored in this browser's local storage under the key `otcalc.v1`. Nothing is sent anywhere. Hiding the welcome note is remembered separately under `otcalc.welcomed`, so it is not part of backups.
- Data does not move between browsers or computers, and clearing browser data deletes it. Use **Settings → Export backup** regularly.
- If the tool is open in several tabs, each takes over the others' changes when you switch to it.
- A restore checks the file first. If it is incomplete, your current data stays as it is. Backups from older versions still work.
- If the saved data itself cannot be read, the tool starts empty, shows a warning and keeps the old data under `otcalc.v1.broken`.
- CSV export comes in two formats: Czech Excel (`;` and `1,5`) and international (`,` and `1.5`). Text that a spreadsheet could run as a formula gets a leading `'`.
- Backups and CSV exports contain incident IDs, names and notes, and backups also contain customer names. Handle them as confidential, and do not commit them to this repository.

## Known limitations

- **Breaks are placed in your favour.** A regular break is assumed in the middle of the shift, and breaks in overtime entries where they help most. An entry with no break entered gets a note, not a problem.
- **Entries without a start time are a guess in your favour.** Enter the time for late-night work.
- **Shortened rest is checked conservatively and applied broadly.** The make-up always has to come in the next separate rest, even if the shortened rest itself continues long enough. The setting applies to all your work, while §90(2) allows shortening only in listed cases such as overtime and uneven schedules.
- **Rest days are days without a regular shift.** Under §91 a rest day is the day your weekly rest falls on. The tool records the reason you give but cannot judge it.
- **Night work uses the reference period from Settings,** and regular shifts from before you started logging are taken from your schedule. The night-work rule does not limit overtime.
- **Weeks are fixed Monday to Sunday.** Your employer may define a different 7-day period.
- **Under-15s and pupils** have stricter rules than other under-18s (14 h rest, 7 h shifts, §79a(1), §90(1)). The tool applies the rules for 15–17-year-olds.
- **Planned overtime with breaks across midnight** spreads the break time evenly over both days. This can cost a few minutes against a weekly or monthly limit.
- Dates must be between 2000 and 2099.

## Not covered

- Your employer's own definition of the week, working-time account (konto pracovní doby) or collective agreement terms. Adjust the limits in Settings where they differ.
- Special rules for healthcare (§83a, §90b) and agriculture.
- On-call time without work, which is not working time (§95(3)).

## Development

The tool is one HTML file with inline CSS and plain JavaScript, with no dependencies or build step. The main functions are:

| Function | Purpose |
| --- | --- |
| `normalize(o)` | Validates saved or imported data, fills in missing settings and converts older versions. Throws if the data is unusable. |
| `limits()` | Returns the settings as they apply to this employee, for example with the stricter rules for under-18s. |
| `holidays(y)` | Returns the Czech public holidays of a year, including the Easter dates. |
| `build(extra, at)` | Creates the timeline, shifts, totals per week, month and year, and the problems and notes of every block. `extra` adds temporary entries. `at` makes sure the timeline covers that time. |
| `analyse(blocks, L)` | Groups blocks into shifts and checks daily rest, make-up rest, breaks and shift length. |
| `weekRest(gaps, weeks, L)` | Checks weekly rest, including shortened weekly rest and the 70 h over two weeks. |
| `trial(M, loc, rec)` | Returns the new or worse problems one extra block would cause, on the part of the timeline around it. |
| `longest(...)` | Finds the longest overtime without new problems, starting or ending at a given time. |
| `evaluate(M, T)` | Calculates available hours, stop time, breaks and limiting rule at time `T`. |
| `checkPlan(rec, M0)` | Lists the problems a planned entry would have or cause, using a full rebuild. |
| `render()` | Redraws the Dashboard, Log hours, Incidents and Weeks pages after each change. `tick()` does the same every minute, without the log, when no check time is set. |
| `renderWelcome()` | Shows the first-run welcome note while nothing is logged and the note has not been hidden. |
| `APP_VERSION` | The version shown on the About page. Update it with each release. |

`evaluate` and `checkPlan` work separately, `trial` on part of the timeline and `checkPlan` on all of it. Comparing them on random data is a good way to test changes.

Dates use the computer's local time zone. Rest is measured in elapsed time, so daylight saving changes are included.
