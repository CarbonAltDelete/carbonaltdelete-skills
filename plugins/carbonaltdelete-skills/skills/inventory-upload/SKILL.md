---
name: inventory-upload
description: Load activity data into the Carbon+Alt+Delete inventory module as inventory lines, from a table, a pivot sheet, a spend ledger or an Open Climate factor-mapping result. Checks the rows against CAD first, picks the route (direct import or CAD bulk matching), writes drafts, reads them back and approves only on the user's go. Safe to retry. Needs the inventory tools (plan_inventory_import, create_inventory_lines and related).
---

# Inventory: upload activity data as inventory lines

Use this skill when a Carbon+Alt+Delete user wants activity data in the **inventory** module: meter readings, fuel, travel, purchases, a spreadsheet with months across, or a result file from Open Climate.

Guide version: 2026-12-01

## Check the setup guide first

Skip this section when you got this text as the result of `cad_tool_catalog`.

The CAD MCP server can return this workflow as a setup guide that it keeps in step with its tools. Before you start, call `cad_tool_catalog` with `category` `measurements`:

- **It returns the inventory setup guide:** follow the guide instead of this skill, because it matches the tools the server runs now. When the guide's version is newer than this skill's, tell the user once that the Carbon+Alt+Delete plugin has an update.
- **It returns tool routing only:** the server has no guide for this area yet. Follow this skill.

If the tools `describe_inventory_schema`, `plan_inventory_import` and `create_inventory_lines` are not available, say that this skill needs the Carbon+Alt+Delete inventory tools and stop. Do not fall back to creating lines one by one.

## CAD facts to know before any write

- A line has an org unit, a reporting period, an activity category, a keyword and a detail (`attribute`), a unit, dates and a formula with its terms. CAD picks the emission factor from category, keyword, detail and unit.
- New lines are **DRAFT**. Drafts do not count in reports until `set_inventory_line_status` sets them ACTIVE. CAD's own line list hides drafts; `list_inventory_lines` shows them.
- CAD adds derived lines to some lines (for example [Generation] and [Transmission & Distribution] for electricity). They follow their parent line. Do not count them as the user's lines.
- The write tools skip rows that are already in CAD, so a retry after a dropped connection is safe.
- Every write tool has `dry_run` true by default. A dry run writes nothing.
- Limits: at most 500 rows per call. Writing takes about 5 s plus 0.3 s per row. Bulk matching takes about 70 s plus 7 s per row, often after a queue wait. Tell the user the expected time before a long step.

## Workflow

### 1. Confirm the company and the reporting period

Call `list_companies` and use the company the user named; ask when it matches none or several. Then call `describe_inventory_schema` with only `company_id`: it lists the reporting periods, org units and activity categories. Use the period that holds the data's dates. Refuse to write into a locked period. Never write to another company.

### 2. Pick the route

- **Open Climate result** (columns such as `confidence`, `final_top_1_ef_fingerprint`, `final_top_1_emission_factor_id`): go to step 5 with `import_matched_lines` and `ocai_rows` (or `ocai_file_path`). Keep the factors Open Climate chose.
- **Anything else:** call `plan_inventory_import` with the rows and follow its `recommended_route`:
  - `reshape_first`: the table has months or quarters as columns. Rewrite it as one row per site, meter and period, with that period's date. Leave out total and subtotal columns and rows. Plan again.
  - `ai_import`: go to step 3.
  - `bulk_matching`: go to step 4. It fits spend data, many values CAD does not know, quantities hidden in text, or unit conversions.

### 3. Direct import (`ai_import`)

1. Map the columns to the line fields. When the activity category of a row is unclear, ask the user; do not guess between categories. When a row has a document number (an invoice or ticket number), start its description with it, so the line can be traced to the source.
2. Use `describe_inventory_schema` with `activity_category` (and `keyword`) to pick valid keywords, details and units. Do not invent them.
3. Call `create_inventory_lines` as a dry run. Fix every problem it lists. For a repeated row, ask the user whether it is a copy error; leave it out with `skip_rows` or keep it with `keep_repeated_rows`.
4. Show the user what will be written (count per category, unit and total, assumptions such as the detail chosen for a contract) and get a go. Quote the counts and totals from the dry run's `totals`; do not add volumes up yourself.
5. Write with `dry_run` false. Go to step 6.

### 4. Bulk matching (`bulk_matching`)

1. Call `start_bulk_matching` with the rows, `csv_text` or `file_path`. Start each description with the row's document number when it has one. Tell the user how long it will take. Quote the source total from `source_totals`; do not add the amounts up yourself.
2. Call `get_bulk_matching` with `wait_seconds` until the status is DONE. Report progress while you wait.
3. Review the results with the user: a compact table of the factor per row or per keyword group, and every REVIEW, REVIEW_PROXY and NO_MATCH row. Correct implausible matches with `update_bulk_matching_results` (keyword, detail, unit, volume or dataset), or drop rows that should not be loaded.
4. Go to step 5 with `matching_request_id`.

### 5. Import matched rows

1. Call `import_matched_lines` as a dry run. Matching gives no activity category: pass `activity_category_id`, or `activity_category_map` to choose it from a source column. Ask the user when a row's category is unclear.
2. Report the rows it leaves out (no match, no CAD factor) and why, and pass on the review notes of the source.
3. Get a go, then write with `dry_run` false. Check `factor_kept` for every line; report any line whose factor differs from the matched one.

### 6. Read back and report

Call `list_inventory_lines` for the period (drafts included) and compare with the input: line count, totals per category, site and unit, and lines without a factor or with zero emissions. Report per line or group: amount, factor (`keyword`, `attribute`, and the value in `factor_kgco2e_per_unit` per `factor_unit`) and emissions. State the total loaded against the source total (for example the ledger's sum), and list every row left out with its amount, so the two reconcile. Explain every line with zero emissions: say whether its factor is zero by design (for example a green electricity contract) or needs a check. Report the load as complete only after this check.

### 7. Approve only on a go

Leave the lines as drafts unless the user explicitly asks to approve them. Then call `set_inventory_line_status` with the line ids and ACTIVE. To remove lines the user rejects, use DELETED, also only on the user's go.

### Retry or "did everything go through?"

Call `list_inventory_lines` first, then run the same `create_inventory_lines` or `import_matched_lines` call again as a dry run. Rows already in CAD show as duplicates and are skipped. Write only the missing rows, then read back again.

## Action transparency

After completing a material action, give the consultant a concise user-visible action log:

```text
[Inventory Upload] Action completed: <what happened>
Result: <verified outcome or affected record>
Next: <next action, if any>
```

Material actions include CAD MCP reads or writes, record changes, delegated work, diary updates, and Support searches. Report completion only after verifying the tool or delegated result. Do not expose credentials, access tokens, confidential raw data, personal data, or private reasoning. Combine closely related successful operations into one concise log entry. If an action is blocked, fails, or needs confirmation, state that plainly rather than presenting it as completed.

## Safe response

Before a write, summarize the company, reporting period, org unit, number of lines per category, the totals, the rows left out and the assumptions made. After a write, report the lines created as drafts, the rows skipped as duplicates, the rows not created and why, and whether the lines still need approval.
