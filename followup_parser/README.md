## Follow-up WhatsApp Parser

Parses newcomer follow-up posts from the Follow Up team WhatsApp export into CSV. One newcomer block becomes one row. A single message may contain several blocks.

The script reads old and new WhatsApp text exports (12-hour and 24-hour times). Field labels are matched case-insensitively. Numbering (`1.`, `2.`) is optional. Bold may sit on either side of the colon (`*Field* :` or `*Field :*`).

---

## Parsing flow

1. Export the Follow Up team WhatsApp chat **without media** as a `.txt` file.
2. Count the updates in the window you are about to parse. Count newcomer blocks, not only messages.
3. **Regular updates:** last Sunday through today. Run on **Tuesday** with `--only-regular`.
4. **Midweek updates:** last Wednesday through today. Run on **Friday or Saturday** with `--only-midweek`, so regular rows are not created again.
5. Confirm `hsg_newcomers_2026.csv` is in this folder, next to `parse_followup_updates.py`. New IDs continue from the highest ID in that file. If the file is missing, the next regular run starts again at `HSGNC0001`.
6. Run the script and check the printed count against step 2. A regular run prints `Parsed N follow-up updates`. A midweek run prints `Applied N midweek updates`, plus the lowest and highest newcomer ID it applied.
7. For regular updates, confirm new rows in `hsg_newcomers_2026.csv` received the next IDs: `HSGNC` plus four digits (`HSGNC0001`, `HSGNC0002`, …). Midweek updates do not create IDs; each block must already name an existing `Newcomer ID`.
8. Copy the new rows into the **HSG Newcomers 2026** Google Sheet on the **support@rwo.life** account. The script only updates the local CSV.

> **Important:** If the local CSV and the Google Sheet drift, download the online sheet and replace `hsg_newcomers_2026.csv` before the next run. That file is what the script uses for the next IDs and for midweek matching.

---

## Run

Python 3 (`python3` on macOS). From this folder:

**Tuesday — regular updates only** (last Sunday through today):

```bash
python3 parse_followup_updates.py \
  --file /absolute/path/to/followup_chat.txt \
  --start-date 01/03/2026 \
  --end-date 03/03/2026 \
  --output followup_output.csv \
  --only-regular
```

**Friday or Saturday — midweek only** (last Wednesday through today):

```bash
python3 parse_followup_updates.py \
  --file /absolute/path/to/followup_chat.txt \
  --start-date 04/03/2026 \
  --end-date 07/03/2026 \
  --only-midweek
```

Replace the dates. Format is `DD/MM/YYYY`. Both ends are inclusive.

| Option | Required | Effect |
| --- | --- | --- |
| `--file` | yes | Path to the WhatsApp `.txt` export |
| `--start-date` | yes | First day to include |
| `--end-date` | yes | Last day to include (normally today) |
| `--output` | no | Regular CSV. Default `followup_output.csv`. Ignored with `--only-midweek` |
| `--only-regular` | no | Parse and append regular updates only. Do not apply midweek blocks |
| `--only-midweek` | no | Skip regular parsing, ID assignment, and `followup_output.csv`. Still updates `hsg_newcomers_2026.csv` |

`--only-regular` and `--only-midweek` cannot be used together. With neither flag, the script parses regular updates and then applies midweek blocks from the same file and date range.

If the parsed count is short, check field spelling, missing colons, and the date window.

---

## Files

- `followup_output.csv` — regular updates from this run only (overwritten each run).
- `hsg_newcomers_2026.csv` — master sheet. Regular runs append rows. Midweek runs update matching rows. Missing columns are added on the next run and left blank for older rows (nothing is backfilled).
- `midweek_updates_applied.csv` — one row per matched midweek update, sorted by newcomer ID. Written only when at least one update matches. Unknown IDs are skipped with a console warning and are not in this file.

Columns, in order: `Date`, `Time`, `Volunteer Name`, `Newcomer ID`, then the regular template fields, then `Interested in Powerhouse`, `Powerhouse Available`, `Connected to Powerhouse`, `Midweek Update Notes`.

---

## Regular template

Labels and colons must match. Hints in parentheses are for volunteers; the parser stores whatever follows the colon.

```text
*Newcomer Name* :
*Area* : (general locality only)
*Outstation* : Yes / No
*Planted in another church* : Yes / No
*Service Attended* :
*Came for Healing* : Yes / No
*Healing Progress* :
*New Believer* : Yes / No
*Showing desire to grow in the Lord* : Yes / No
*Showing interest in being part of HSG* : Yes / No
*Consent for sharing testimony on social media* : Yes / No
*Action Required* :
*Comments* :
```

A new block starts at each `Newcomer Name` line. A mistyped label or a missing colon leaves that cell empty.

---

## Midweek template

Same formatting rules as the regular template. A new block starts at each `Newcomer ID` line. `Name` and `Newcomer Name` are both accepted; the ID is what selects the row.

```text
*Newcomer ID* : HSGNC0001
*Name* :
*Interested in Powerhouse* : Yes / No / No update
*Powerhouse Available* : Yes / No / No update
*Connected to Powerhouse* : Yes / No / No update
*Update* :
```

Option fields (`Interested in Powerhouse`, `Powerhouse Available`, `Connected to Powerhouse`):

- `Yes`, `Y`, and the same with quotes or trailing punctuation (`Yes!`, `"No"`) become `Yes` or `No`.
- `No update`, `N.A.`, `N/A`, `NA`, and a blank become **No update**, which leaves the existing cell unchanged. The words `No update` are not written into the sheet.
- Any other text is kept as typed.

`Update` is appended to `Midweek Update Notes`, separated by ` | `, so earlier notes stay. `No update`, `N.A.`, and a blank are not appended.

Other cases:

- Missing `Newcomer ID`: block skipped.
- ID not in `hsg_newcomers_2026.csv`: warning, then skipped. The run continues.
- Only some fields filled in: only those fields change.
- No midweek blocks in the date range: the newcomers file is left as the regular pass wrote it.
