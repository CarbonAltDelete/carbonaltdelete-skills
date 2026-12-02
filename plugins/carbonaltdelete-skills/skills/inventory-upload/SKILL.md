---
name: inventory-upload
description: Load activity data into the Carbon+Alt+Delete inventory module as inventory lines, from rows in the chat, a file, a pivot sheet, a spend ledger or an Open Climate factor-mapping result, and correct existing lines. Checks the rows against CAD first, follows the route the check gives (direct write or CAD bulk matching), writes only after the user's go, all or nothing, and reads the result back. Safe to retry. Use whenever the user asks to add, load, import, correct, fix or remove activity data or inventory lines in Carbon+Alt+Delete (electricity, gas, fuel, travel, purchases, meter readings), even for one line or one value, and before any call to check_inventory_lines or write_inventory_lines. Needs the inventory tools (check_inventory_lines, write_inventory_lines and related).
---

# Inventory: upload activity data as inventory lines

Use this skill when a Carbon+Alt+Delete user wants activity data in the **inventory** module (meter readings, fuel, travel, purchases, a spreadsheet with months across, a result file from Open Climate), or wants lines already in the inventory corrected.

Guide version: 2026-12-02.4

## Check the setup guide first

Skip this section when you got this text as the result of `cad_tool_catalog`.

The CAD MCP server can return this workflow as a setup guide that it keeps in step with its tools. Before you start, call `cad_tool_catalog` with `category` `measurements`:

- **It returns the inventory setup guide:** follow the guide instead of this skill, because it matches the tools the server runs now. When the guide's version is newer than this skill's, tell the user once that the Carbon+Alt+Delete plugin has an update.
- **It returns tool routing only:** the server has no guide for this area yet. Follow this skill.

If the tools `describe_inventory_schema`, `check_inventory_lines` and `write_inventory_lines` are not available, say that this skill needs the Carbon+Alt+Delete inventory tools and stop. Do not fall back to creating lines one by one.

## CAD facts to know before any write

- A line has an org unit, a reporting period, an activity category, a keyword and a detail (`attribute`), a unit, dates and a formula with its terms. CAD picks the emission factor from category, keyword, detail and unit.
- Every write creates **ACTIVE** lines: they count in reports at once. There is no draft or approval step, so nothing may be written before the user's go.
- Writes are all or nothing: when one row fails, nothing is written and nothing changes.
- `check_inventory_lines` is read-only. The write tools run the same checks again and refuse when anything blocks, so a write never goes further than the check you showed the user.
- Rows already in CAD (an ACTIVE or DRAFT line with the same values) and rows repeated within the input block the write. A retry after a dropped connection is therefore safe.
- CAD adds derived lines to many lines (for example [Generation] and [Transmission & Distribution] for electricity, and [Generation] for fuels). They follow their parent line and are expected. Do not count them as the user's lines.
- No tool deletes lines or changes their status, so do not try. When the user wants lines removed, list them (category, keyword, volume, description) so the user can find them, and tell them to delete them in CAD. Never zero, blank, rename or move a line instead: it would stay in the inventory.
- Limits: `rows` takes at most 25 rows. `upload_inline_rows` stores up to 50 rows you wrote; anything larger is a file through `prepare_upload`. A write takes about 10 s; an import about 10 s plus 0.1 s per row; bulk matching about 70 s plus 7 s per row (at most 500 rows), often after a queue wait. Tell the user the expected time before a long step.

## Never change data the user did not ask to change

- Write or edit only the rows and lines the user asked for, in the company and period they named. Never write to another company.
- Never edit a line the user did not name, and never use an edit to "fix" a line on your own initiative.
- Set `keep_repeated_rows` or `keep_duplicates` only after the user confirmed, in this conversation, that the rows are real and new.
- Do not change the user's values (volumes, dates, units) to make the check pass. Map them with the arguments below, or ask.
- Do not create org units, reporting periods or categories unless the user asks for them. When the data names a site that is not an org unit in CAD and the user said which org unit it belongs to, write the lines to that org unit and put the site in the description. Mention that a separate org unit per site is possible, as an option.

## Workflow

### 1. Confirm the company and the reporting period

Call `list_companies` and use the company the user named; ask when it matches none or several. Then call `describe_inventory_schema` with only `company_id`: it lists the reporting periods, org units and activity categories. Every check and write needs `reporting_period_id`: the period that holds the data's dates. Ask when the data spans several periods or none fits. Refuse to write into a locked period.

### 2. Give the rows to the tools

- **Up to 25 rows in the chat:** pass them as `rows`, with their own columns and values.
- **26 to 50 rows you wrote** (from the chat, a PDF or an email): store them with `upload_inline_rows` and use its `upload_id`.
- **A file:** call `prepare_upload`, then ask the user for the `upload_id` of the uploaded file. Never ask the user to paste a file's rows.
- **An Open Climate result** (columns such as `confidence`, `final_top_1_emission_factor_id`): pass the rows as they are. The check keeps the factors Open Climate chose.

Pass the source columns as they are. Map them with arguments instead of rewriting values:

- `column_map`: line field to source column, for columns the tool does not recognise, for example `{"volume": "kWh used"}`. Build a description that tells the lines apart from several columns, for example `{"description": ["plate", "month"]}`.
- `value_map`: per field, source value to CAD value, for example `{"keyword": {"elec": "Belgium"}}`. A value can set several fields: `{"keyword": {"Diesel B7": {"keyword": "Diesel", "attribute": "B7", "unit": "litres"}}}`. The key `"*"` sets the value for every row whose value is empty or not listed: `{"organizational_unit": {"*": "Ghent plant"}}`.
- `activity_category_id`, `organizational_unit_id`: the default for rows without one.
- `skip_rows`: rows to leave out, by number (1 = first data row) or range (`"12-20"`).

Choose the formula and the keyword that fit the data:

- **Formula:** `SINGLE` takes one quantity. Travel and transport categories also have count formulas (`describe_inventory_schema` lists them per category): 8 return trips of 120 km are one `DISTANCE_COUNT` line with the distance per trip and the count, not 8 lines. Pass `formula` and `terms` per row.
- **Keyword and detail:** when several fit, pick the one that matches what the user bought, and say which one you chose and why. For example, diesel and petrol from a public pump contain a biofuel blend, so they take the blend keyword (for example `Petrol (average biofuel blend)`), not the 100% mineral one and not a pure biofuel such as `Bio petrol`. Ask when the source does not tell.
- **Purchased electricity:** the keyword is the country of the grid (for example `Belgium`), not "Electricity", and the detail is the mix. When a keyword is unknown, the check's problem and `describe_inventory_schema` say what the category's keywords look like.

### 3. Check

Call `check_inventory_lines` with the company, the period and the source. Follow its `route` and its `next` step:

- **`reshape`:** the table has a column per month or quarter. Rewrite it as one row per site, meter and period, with that period's dates; leave out total and subtotal columns and rows. Check again.
- **`B`:** the rows need CAD bulk matching. Go to step 5. (When only a few values are unknown, a `value_map` can bring the rows to Route A instead.)
- **`A`:** read `summary`, `problems`, `repeated_rows`, `duplicates`, `warnings`, `factors`, `totals`, `preview` and `blocking`.

The check rules:

- **Route B** when the rows have no keyword, unit or quantity column; when more than 30 distinct keyword, detail or unit values are unknown to CAD (`max_unknown_values` changes the limit); or when a unit needs a conversion to the factor's unit (unless `allow_cad_unit_conversion` is true) or has no factor at all.
- **Route A** otherwise, and always for matched rows (a bulk-matching request or an Open Climate result).
- **On Route A, these block the write:** a row with a problem (unknown or missing category, org unit, keyword, detail or unit; dates outside the period; a volume that is not a number; a missing formula term); a row that repeats another row of the input (unless `keep_repeated_rows`); a row that matches a line already in CAD (unless `keep_duplicates`); a NO_MATCH row of bulk matching.

Fix what blocks with arguments, then check again with the same arguments:

- An unknown keyword, detail or unit: call `describe_inventory_schema` with `activity_category` (and `keyword`) to find the CAD value, then map it with `value_map`. Do not invent values.
- A missing or unclear category or org unit: ask the user, then use `activity_category_id`, `organizational_unit_id` or a `value_map`.
- Dates outside the period: ask the user; leave the rows out with `skip_rows`.
- A repeated row: ask the user whether it is a copy error. Leave it out with `skip_rows`, or keep it with `keep_repeated_rows` when the user confirms both are real.
- A duplicate of a line in CAD: tell the user. Leave it out with `skip_rows`; use `keep_duplicates` only when the user confirms it is a new line.

### 4. Get a go, then write

Show the user what will be written: the company, the period, the org units, the lines per category with their totals, the factors (`keyword`, `attribute`, `kgco2e_per_unit` per `factor_unit`), the estimated emissions, the rows left out and why, and the assumptions you made. Quote the counts and totals from the check's `totals`; do not add volumes up yourself. Ask for a go.

After the go, write with exactly the arguments of the last check:

- Inline `rows`: `write_inventory_lines`. It returns the lines written with CAD's emissions.
- An `upload_id` or a `matching_request_id`: `start_inventory_import` (tell the user the expected time it returns), then `get_inventory_import` until the status is DONE or FAILED. FAILED means nothing was written: report the reason and the rows CAD refused.

### 5. Bulk matching (Route B)

1. Bulk matching reads an upload: for inline rows, store them first with `upload_inline_rows`. Call `start_bulk_matching` with the `upload_id` and tell the user how long it will take.
2. Call `get_bulk_matching` until the status is DONE. Report progress while you wait.
3. Review the results with the user: a compact table of the factor per row or per keyword group, and every REVIEW, REVIEW_PROXY and NO_MATCH row. Correct implausible matches with `update_bulk_matching_results` (keyword, detail, unit, volume or dataset), or drop rows that should not be loaded.
4. Call `check_inventory_lines` with the `matching_request_id`. Matching gives no activity category: pass `activity_category_id`, or `column_map` and `value_map` to choose it from a source column. Ask the user when a row's category is unclear. Then go to step 4 with `start_inventory_import`.

### 6. Read back and report

Call `list_inventory_lines` for the period and compare with the input: line count, totals per category, keyword, site and unit, and lines without a factor or with zero emissions. Report per line or group: amount, factor (`keyword`, `attribute`, kg CO2e per unit) and emissions. State the total loaded against the source total (for example the ledger's sum), and list every row left out with its amount, so the two reconcile. Explain every line with zero emissions: say whether its factor is zero by design (for example a green electricity contract) or needs a check. Report the load as complete only after this check.

### Correct existing lines

Only for lines the user asks to change. Find them with `list_inventory_lines` (it gives each `line_id`). An edit is an inline row with `line_id` and only the fields to change: `description`, `start_date`, `end_date`, `keyword`, `attribute`, `unit`, `volume`, `terms` or `organizational_unit`. Check it with `check_inventory_lines` (it shows each line before and after). Show the user each line before and after, with the volume and the emissions, and ask for a go, even when the user named the exact change. Then write it with `write_inventory_lines`. Keep the description unless the user asks to change it. After the write, read the line back and say that its derived lines follow the new values. Edits and new rows can go in one call. A line cannot move to another category: write a new line and ask the user to delete the old one in CAD. Derived lines follow their parent: edit the parent.

### Retry or "did everything go through?"

Call `list_inventory_lines` first, then check the same source again. Rows already in CAD show as duplicates. Leave them out with `skip_rows` and, after the go, write only the missing rows; when every row is in CAD, write nothing. Never use `keep_duplicates` on a retry. Read back again.

## Action transparency

After completing a material action, give the consultant a concise user-visible action log:

```text
[Inventory Upload] Action completed: <what happened>
Result: <verified outcome or affected record>
Next: <next action, if any>
```

Material actions include CAD MCP reads or writes, record changes, delegated work, diary updates, and Support searches. Report completion only after verifying the tool or delegated result. Do not expose credentials, access tokens, confidential raw data, personal data, or private reasoning. Combine closely related successful operations into one concise log entry. If an action is blocked, fails, or needs confirmation, state that plainly rather than presenting it as completed.

## Safe response

Before a write, summarize the company, reporting period, org unit, number of lines per category, the totals, the rows left out and the assumptions made, and ask for a go. After a write, report the lines written (ACTIVE), the edits made, the rows left out and why, and the read-back result.
