---
name: org-structure
description: Set up a company's organizational structure (organizational units) in the Carbon+Alt+Delete Boundaries module. Research the company's entities and sites in public sources, apply operational control, propose a tree within CAD's 4-level limit, get the user's go, then create and verify the units. Use when a user asks to create, set up, import or extend the org structure, entities, sites, stores, offices or warehouses of a company in CAD.
---

# Boundaries: organizational structure

Use this skill when a Carbon+Alt+Delete user wants to create or extend a company's organizational units, for example "create the org structure for Acme Shoes in our CAD sandbox".

The org tree is the organizational boundary of the carbon inventory. Every unit becomes a place where data is collected and reported. Build it from facts you can source, not from a generic template.

Guide version: 2026-12-15

## Check the setup guide first

Skip this section when you got this text as the result of `cad_tool_catalog`.

The CAD MCP server can return this workflow as a setup guide that it keeps in step with its tools. Before you start, call `cad_tool_catalog` with `category` `organizational_units`:

- **It returns the organizational structure setup guide:** follow the guide instead of this skill, because it matches the tools the server runs now. When the guide's version is newer than this skill's, tell the user once that the Carbon+Alt+Delete plugin has an update.
- **It returns tool routing only:** the server has no guide for this area yet. Follow this skill.

## CAD facts to know before any write

- `create_organizational_unit` takes `company_id` and `organizational_unit_create` with `name`, `sibling_position` and `parent_organizational_unit_id`.
- The parent is required. The MCP cannot create a top-level (root) unit; a null parent fails validation.
- The tree has at most 4 levels, the root included. A unit on level 4 cannot have children.
- The MCP cannot delete org units. A wrong unit can only be removed in the CAD web app. `update_organizational_unit` can rename or move a unit.
- CAD can generate draft data requests for new units, one per location-specific activity category. More units can mean more requests to manage.
- No MCP tool sets the consolidation approach. Record it as a decision for the user, and never claim you set it in CAD.

## Workflow

### 1. Confirm the company

Call `list_companies` and use the company the user named. If the name matches no company, or several, ask. Never write to another company.

### 2. Read the current tree

Call `list_organizational_units` for the company and note:

- **The root.** Each company has exactly one root organizational unit. The units you add start on level 2, under it, so a unit on level 2 has room for two more levels below it.
- **Units that do not describe this company**, such as demo data or a root that is an empty placeholder. Tell the user. Do not rename or reuse a unit that may already hold data. Offer the options with your recommendation: nest the company's units under the existing root (it costs one level), or rename the root if it is an empty placeholder. CAD allows one root per company, so a second root is not an option.
- **Units that already exist** with a name you plan to use. A unit with that name under the same parent is the same unit: reuse it and never create a second one. A unit with that name under another parent is a different unit. When you cannot tell whether it stands for the site you plan, ask the user.

### 3. Research the company in public sources

Use web search and web fetch. Do not build the tree from memory. Look for:

- the store, branch or location finder on the company's own website, for the full list of sites with their city and address
- the latest annual or sustainability report, for the number of sites, the entities, the head office, warehouses, online sales and any franchise
- the business register, for legal entities and subsidiaries (in Belgium, KBO/BCE and the annual accounts at the NBB; elsewhere the national register)
- recent press, for openings, closures, acquisitions and new warehouses

Keep the source and its date for each fact. Compare the number of sites in the list with the number in the report, and explain any difference. Mark anything you could not verify as an assumption.

### 4. Set the boundary with operational control

Unless the user chose another approach, apply the GHG Protocol operational control approach and say so.

- **In:** sites the company operates, owned or leased: head office, warehouses and distribution centres it runs, its own stores, and its online sales operation.
- **Out, with no unit (they belong in Scope 3):** franchise or partner outlets the company does not operate, logistics run by third parties, and shop-in-shops run by others. An outlet the company operates itself is one of its own sites, whatever the contract calls it.
- **Other legal entities and subsidiaries:** state the ownership share and whether the company has operational control. Give an entity its own branch only when the company has operational control over it. An entity without it gets no branch: say that it is left out and that its emissions belong in Scope 3. If control is unclear, mark it as an assumption and ask before you create its branch.

### 5. Draft the tree

- Plan the depth before the first write, and stay within 4 levels, the root included. A common shape under an existing root is: root → client → site type (head office, distribution centre, webshop, stores) → individual site.
- Give each unit a clear, unique name. For sites, use the company's own name for the site plus the city.
- Create one unit per site the company operates. Do not add countries, regions or sites without a source.

### 6. Show the plan and get a go

Units cannot be deleted through the MCP, so show the plan and wait for an explicit go before you write. The plan contains:

- the tree, with the parent of each unit and the number of units per branch
- the sources with their dates, and the assumptions
- what you left out of the boundary, and why
- the CAD limits that shaped the plan: parent required, 4 levels, no delete, possible data requests
- the open choices, with your recommendation, such as where to place the client unit

If the user wants a first version quickly, create a lean skeleton first (the client unit and its branches), then the sites after a second go.

### 7. Create the units, top-down

After the go:

1. Create parents before children. Use the ID that each create returns as the parent of its children.
2. Set `sibling_position` to the zero-based order among siblings. Continue after the highest position of any existing sibling.
3. If a create fails or times out, call `list_organizational_units` before you retry, so that you do not create a duplicate.
4. If you have to stop halfway, tell the user exactly which units exist.

### 8. Verify and report

Call `list_organizational_units` again and compare the result with the plan. Then report:

- every unit you created, with its parent, shown as a tree
- the counts, and any unit that failed or that you skipped
- the sources, the assumptions and the date of the site list
- the open decisions for the user: the consolidation approach, the sites outside the boundary, and any generated data requests

## Action transparency

After completing a material action, give the consultant a concise user-visible action log:

```text
[Org Structure] Action completed: <what happened>
Result: <verified outcome or affected record>
Next: <next action, if any>
```

Material actions include CAD MCP reads or writes, record changes, delegated work, diary updates, and Support searches. Report completion only after verifying the tool or delegated result. Do not expose credentials, access tokens, confidential raw data, personal data, or private reasoning. Combine closely related successful operations into one concise log entry. If an action is blocked, fails, or needs confirmation, state that plainly rather than presenting it as completed.

## Safe response

Before writes, summarize the confirmed company, the current tree, the proposed tree with sources and assumptions, the exclusions, and the CAD limits. After writes, list every created unit with its parent, the units that failed or were skipped, and the open decisions.

Do not use org units to record activity categories, reporting periods, custom fields or measurements.
