# OvertimeRestCalculatorCZ

A simple tool to estimate how many hours of overtime you can still work while engaged on one or more incident response (IR) projects.

You log overtime per incident. The tool combines it with your regular schedule and checks the result against the working-time and rest rules of the Czech Labour Code (zákoník práce, Act No. 262/2006 Sb.). It answers three questions:

- How long can I keep working now, and when must I stop?
- Does the overtime I already logged break a rule, or make my next regular shift illegal?
- Would the overtime I am planning fit?

> This is a planning aid, not legal advice or an official timesheet. Read [Known limitations](#known-limitations) before you rely on its numbers.

Licensed under the [EUPL v. 1.2](LICENSE). To report a security problem, see [SECURITY.md](SECURITY.md).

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

1. Download [OvertimeRestCalculatorCZ.html](OvertimeRestCalculatorCZ.html) and open it in a current desktop browser. There is nothing to install, and it works offline.
2. **Create a passphrase.** The tool encrypts your data and backups with it (see [Your data](#your-data)), and you enter it each time you open the tool. It needs at least 20 characters, with an uppercase letter, a lowercase letter, a number and a special character. **A forgotten passphrase cannot be recovered**, so keep it in a password manager. If you used an earlier version, your data is encrypted at this step and the unencrypted copy deleted.
3. A welcome note on the Dashboard points you to the next steps. It disappears when you hide it or log your first entry.
4. In **Settings**, enter your regular schedule and add your vacation. The default schedule is Mon–Fri 09:00–17:30 with a 30-minute break. Czech public holidays are already included.
5. Also in **Settings**, check the three switches: breaks, shortened rest and special protection. See [Settings that change the rules](#settings-that-change-the-rules).
6. In **Log hours**, add your overtime. You can create the incident from the same form.
7. Read the result on the **Dashboard**. Click **Lock** in the header when you step away.

## Pages

| Page | What it does |
| --- | --- |
| **Dashboard** | Shows the overtime available now, the stop time and the limit that applies. Also has a timeline, shift/week/year totals, a 7-day outlook and a "Check planned overtime" form. Set **Check as of** to evaluate another moment. |
| **Log hours** | Add, edit, delete, filter and search overtime entries. Each entry shows the rest before it, the total of its shift, problems (red) and notes (amber). An entry that breaks the daily rest also shows the overtime that would be legal instead: how long you could work from its start, and when the next overtime can start after a full rest. |
| **Incidents** | Register of incidents with customer, status, closing date and hours worked. |
| **Weeks** | Regular and overtime hours, longest rest and rule status for each week. |
| **Settings** | Limits, special protection, regular schedules, days off, backup, restore, CSV export, erase, change passphrase and lock. |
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
| **Shortened rest** | Off by default. Turn it on if your employer shortens rest as §90(2) and §92(4) allow: daily rest to 8 h and weekly rest to 24 h. The next daily rest must then be longer by the missing hours, within the 24 h from the start of the next shift: after 8 h of rest, the next shift and its overtime must end within 10 h, leaving 14 h of rest. A long rest afterwards, such as a weekend, does not count. As attendance systems do, every start of overtime also opens a 24 h window: when it holds only a shortened rest, the 24 h right after it need the longer rest too. Two consecutive weekly rests must have at least 70 h together. |
| **Weekend rest into Monday** | Off by default. Lets a weekend rest continue past Monday 00:00. A rest period is still counted for one week only. |

## How the calculation works

1. **Build a timeline.** Regular shifts come from the schedule valid on each date, skipping public holidays and days off. A regular break is placed in the middle of its shift. Logged overtime is added, and everything is sorted by start time.
2. **Group work into shifts.** Work separated by less than the daily rest is one shift. A gap of 11 h or more starts a new shift, and so does a permitted shortened rest. Where a gap could be read either way, the tool uses the reading with the smallest violation, then the least shortening.
3. **Check each block.** The tool checks overlaps, breaks, regular shift length, your own limits, rest within 24 h of the shift start, and make-up rest after a shortened one: both the longer rest within 24 h of the next shift's start and the gap after that shift. For overtime it also checks weekly rest, the overtime limits, the §91 reason and the incident's status.
4. **Count hours.** Hours count in the day, week, month and year in which they were worked, so overtime past midnight is split. Weeks run from Monday 00:00 to Monday 00:00.
5. **Find the stop time.** The tool tries end times from the longest possible down to the minute. It keeps the longest overtime that adds no new problem, with the fewest breaks. The headline names the rule that stops a longer stretch, and the same search runs separately for ordered overtime.

"Check planned overtime" adds the planned entry to a copy of the timeline and runs the same checks. It also reports regular shifts, logged overtime and weeks that the plan would push over a limit. Leave **Break** empty to add the required breaks automatically.

**Example:** with the default schedule, a Monday shift contains 8 h of work, and its break is at 13:00. Overtime from 17:30 needs a break by 19:30, so the stop time is 22:00 with 4 h of overtime and 30 min of break. That is 13 h after 09:00, which still leaves 11 h of rest before the next 24 h are up.

## Your data

- Everything is stored in this browser's local storage, **encrypted**, under the key `otcalc.vault`. Nothing is sent anywhere. Hiding the welcome note is remembered separately under `otcalc.welcomed`, which holds no data and is not part of backups.
- Data does not move between browsers or computers, and clearing browser data deletes it. Use **Settings → Export backup** regularly.
- **Moving or renaming the file.** Up to version 2026.12.3 the file was called `Overtime-rest-calculator_2026.html`. Edge and Chrome share storage between all files opened from disk, so the renamed or moved file opens your existing data. Firefox may tie storage to the file's location, so there, export a backup from the old file and restore it in the new one.
- If the tool is open in several tabs, each takes over the others' changes when you switch to it. Each tab must be unlocked on its own.
- If the saved data itself cannot be read, the tool starts empty, shows a warning and keeps the old data, still encrypted, under `otcalc.vault.broken`.
- CSV export comes in two formats: Czech Excel (`;` and `1,5`) and international (`,` and `1.5`). Text that a spreadsheet could run as a formula gets a leading `'`.

### Encryption and passphrase

- **How it works.** Data is encrypted with AES-256-GCM, which also detects any change to the encrypted text. The key is derived from your passphrase with PBKDF2-SHA-256 over 600,000 rounds and a random salt. Both use the browser's built-in Web Crypto. The key exists only in memory while the tool is unlocked and cannot be read out of the page. Every save uses a new random IV.
- **Passphrase rules.** At least 20 characters, with an uppercase letter, a lowercase letter, a number and a special character such as `! ? # % - _ *`. A space doesn't count as the special character. Letters with accents count, and the passphrase is normalised (Unicode NFC), so it unlocks however the accents were typed.
- **Unlocking.** Every time the page opens, it shows only the unlock screen. **Lock** in the header, or **Settings → Lock now**, closes the data again. The tool also **locks itself after 15 minutes without activity** (keyboard, mouse, touch or scrolling in its tab), including when the computer wakes from sleep after that long. Unsaved text in a form is lost when it locks. Locking reloads the page, so the key and the data are cleared from memory.
- **Forgotten passphrase.** It cannot be recovered or reset. **Forgot your passphrase?** on the unlock screen erases the encrypted data so that you can start over and restore a backup made with a passphrase you remember.
- **Changing the passphrase.** **Settings → Passphrase** re-encrypts the data in this browser. Other open tabs lock and ask for the new passphrase. Backups made before the change still open only with the old passphrase, so export a new backup afterwards.
- **Backups** are encrypted with your passphrase, whether exported to a file or copied. A restore checks the backup first, and if it is incomplete or altered, your current data stays as it is. A backup made with a different passphrase, for example before a change or on another computer, asks for that passphrase. Once restored, the data is stored with your current passphrase. Unencrypted backups from versions before 2026.12.2 still restore; delete those files afterwards.
- **CSV exports are not encrypted,** so that spreadsheets can open them. They contain incident codes, names and notes. Delete them when you no longer need them, and do not commit backups or CSV files to this repository.
- **Older copies of the tool.** Versions before 2026.12.2 stored data unencrypted under `otcalc.v1`. If an old copy of the HTML file is opened in the same browser and saves data, the new version warns about it after unlocking. You can then use that data or delete it.

**What encryption protects against:**
- other HTML files opened from disk, which in Edge and Chrome share storage with this tool;
- someone copying your browser profile or backup files;
- someone who opens the tool on your computer without the passphrase.

**What it does not protect against:** malware or a keylogger on your computer while you use the tool, or someone using it while it is unlocked. For those, rely on BitLocker, a screen lock, the **Lock** button and the auto-lock. Where you can, keep confidential customer details out of incident names and notes, for example by using internal ticket IDs.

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
- **The auto-lock time is fixed at 15 minutes.** Change `IDLE_MIN` in the code to use another value.

## Not covered

- Your employer's own definition of the week, working-time account (konto pracovní doby) or collective agreement terms. Adjust the limits in Settings where they differ.
- Special rules for healthcare (§83a, §90b) and agriculture.
- On-call time without work, which is not working time (§95(3)).

## Development

The tool is one HTML file with inline CSS and plain JavaScript, with no dependencies or build step. The main functions are:

| Function | Purpose |
| --- | --- |
| `boot()` | Runs at page load and shows the passphrase screen: create one on first run, or unlock. Nothing else is rendered until `start()` runs after unlocking. |
| `newKey(pass)`, `deriveKey(pass, salt, iter)` | Derive the AES-GCM key from the passphrase with PBKDF2-SHA-256 (600,000 rounds, random 16-byte salt). |
| `seal(text, kind)`, `unseal(env, key)`, `parseEnv(text)` | Encrypt into, decrypt from and validate the envelope `{fmt:'otcalc-encrypted', v:1, kind, kdf, iter, salt, iv, data}`. `parseEnv` refuses round counts outside 100,000–5,000,000, so a crafted file cannot freeze the page. |
| `save()` | Queues an encrypted write of the current data. Writes happen in order, and the page warns before closing if one is still pending. |
| `restore(text, pass)` | Restores an encrypted backup, asking for its passphrase if it differs from the current one, or an unencrypted backup from an older version. |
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

The HTML file starts with a copyright and licence notice, with the SPDX identifier `EUPL-1.2`. The About page carries the full licence text, so that every copy of the file includes it. Keep both when you change the file.

## Security

The tool encrypts everything it stores. See [Encryption and passphrase](#encryption-and-passphrase) for how this works and what it does not protect against.

Please report security problems privately, as described in [SECURITY.md](SECURITY.md), and not in public issues.

## Licence

Copyright © 2026 Leonardo Mokarzel Falcon

Licensed under the EUPL

This project is licensed under the **European Union Public Licence v. 1.2** (SPDX: `EUPL-1.2`). The full text is in [LICENSE](LICENSE). The European Commission publishes official versions in all EU languages, including Czech, at [joinup.ec.europa.eu](https://joinup.ec.europa.eu/collection/eupl/eupl-text-eupl-12). All language versions are equally valid.

In short (the licence text is what counts):

- **You may** use the calculator for any purpose, at work too, and copy, change and share it.
- **When you share it,** changed or not, keep the copyright and licence notices and include the licence. The HTML file already carries both, so sharing the unchanged file is enough. The source must also be available; the HTML file is its own source code.
- **When you share a changed version,** mark it as changed with the date of the change, and share it under the EUPL. Article 5 also allows a later version of the EUPL. If you combine the calculator with code under a compatible licence listed in its appendix, such as the GPL, you may share the combination under that licence.
- **No warranty.** The calculator is provided as is, with the limits on liability set out in Articles 7 and 8.

Contributions to this repository are accepted under the same licence.
