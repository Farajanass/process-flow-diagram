---
name: process-flow-diagram
description: Turn a described SAP business process (order-to-cash, procure-to-pay, returns, goods movement, warehouse flow, or any other workflow) into a live, editable diagram published as a Claude Artifact, or saved as a standalone HTML file when Artifacts are not available. Boxes can be edited, dragged, added, removed and connected in the browser, sticky notes added, and the result copied back as JSON to keep a saved version. Built for walking a stakeholder or dev team through a process on a call and changing it as the conversation happens. Use whenever someone needs a diagram to explain, design or walk through an SAP process, especially in a workshop or meeting.
---

# SAP Process Flow Diagram

Produces one self-contained HTML page that renders a process diagram from a small JSON
object. Everything runs client-side: no install, works the moment the page opens.

During the meeting the user can:
- edit any text in place, drag boxes, and the arrows reroute around other boxes
- **+ Add step**, **Connect** two boxes (connect the same pair again to remove the arrow), remove a box with its ×
- drop sticky notes
- **Save HTML**: a standalone file of the diagram with every edit and note, to keep or email to the client
- **Copy JSON** to take the edited diagram back to Claude and save it as a new version
- **Export PNG** (diagram only, for slides and emails) or **Print / PDF** (whole page, from a standalone file)

`references/template.html` holds the full engine and a working SAP MM procure-to-pay
example. Building a new diagram means replacing its `DIAGRAM_DATA` object and the static
`<title>`. Never rewrite the engine.

## Step 1: Gather the process

Ask only for what is missing, in one short message. Sensible defaults are listed so you
can proceed without a second round trip.

| Need | Why it matters | Default if not given |
|---|---|---|
| Process and module (e.g. "SD order-to-cash", "EWM inbound") | Title, zones, vocabulary | none, must ask |
| Release: ECC or S/4HANA | Transactions, document types and some flows differ (e.g. credit management, embedded EWM) | S/4HANA, and say so in the eyebrow |
| Warehouse: none, WM, or EWM | Picking and putaway steps look different | leave the warehouse step generic |
| Ordered steps, with tcode and document type if known | Box content | standard SAP flow for that process |
| Decision points and failure paths (blocks, rejections, rework) | Branches, the part stakeholders argue about | the standard block points for that process |
| Audience: business users or IT/dev | Business: plain words, fewer tcodes. IT: tcodes, doc types, movement types | business |

If the user gives a client-specific process ("our returns flow"), keep their step names
and Z-transactions exactly as given. Do not standardise them.

## Step 2: Accuracy rules (an SAP consultant will read this diagram)

A wrong transaction code in front of a client undermines the whole diagram.
- Only write a tcode, document type, movement type or billing type you are certain of.
- If you are unsure, write plain business language in `detail`, or write the value followed by `(to confirm)` so the consultant checks it before the meeting.
- Never invent document numbers that look real for a specific client. Example numbers like `PO 4500012345` are fine and read as illustrative.
- Do not mix releases in one diagram. If a step differs between ECC and S/4HANA, follow the release in the eyebrow and mention the other in the footnote.
- When you made assumptions (release, warehouse type, standard flow), list them in one line when you hand over the diagram.

## Step 3: Map to the grid

The layout is a grid:
- **Columns** = sequence, left to right.
- **Row 0** = the main spine, the normal path with no exceptions. The summary strip under the diagram is built from row 0.
- **Row 1, 2...** = branches below the step they hang off: decisions, alternative paths, blocks, rework.

Node `type` drives both colour and meaning:

| type | use for |
|---|---|
| `trigger` | the event that starts the process |
| `decision` | a branch point, short question ending in "?" |
| `process` | a normal step |
| `hero` | the one core document everything refers back to. Use once per diagram. |
| `success` | the end state when everything goes right |
| `error` | a blocked, rejected or failure state |

Edge `kind`:

| kind | use for |
|---|---|
| `main` | the normal flow along the spine |
| `branch` | out of a decision, or an alternative path (e.g. order-related billing that skips delivery) |
| `evidence` | dashed reference line, e.g. PO, GR and invoice feeding the three-way match |
| `reject` | failure or rework path, including "released" back into the flow |

Layout rules that keep the diagram readable:
- Two nodes must never share the same column and row.
- 5 to 12 nodes per diagram. Above 12, split into two diagrams (e.g. "order to delivery" and "billing to cash") rather than shrinking text.
- `detail`: 2 to 4 short lines (tcode and doc type, example number, one line of what it captures). Use `\n` for line breaks.
- Edge labels: 1 to 4 words ("Yes", "No", "released", "service items").
- Set `short` on every row-0 node whose id is not already a clean label.
- Zones are optional vertical bands (e.g. Sales / Logistics / Billing & FI) by column range. Use them when steps clearly belong to departments or systems.

## Step 4: Build the page

1. Copy `references/template.html` to a new file.
2. In `<head>`, set the static `<title>` to the diagram title, and rewrite the `claude:search` meta to two or three plain sentences on this process (e.g. "Interactive SAP SD order-to-cash flow with credit block...").
3. Replace the `DIAGRAM_DATA` object only:
   - `meta`: eyebrow (module, process, release), title, subtitle (one sentence on scope), footnote (the one nuance a consultant would add out loud)
   - `zones`, `nodes`, `edges` as in Step 3
   - `glossary`: optional `{ step, tcode, doc, note }` rows, recommended above 4 steps
   - `notes`: optional `{ x, y, text }` sticky notes, normally only present in JSON copied back from the page
4. Leave everything else untouched. The router picks clean orthogonal routes around boxes and places labels off the boxes on its own. Use `waypoints` on an edge only as a last resort.
5. Check before publishing. The page shows a yellow "Diagram data issues" banner (and console warnings) for duplicate ids, arrows to unknown nodes, unknown types or kinds, two nodes in one cell, or more than one hero. If you can run a browser or a script, open the page and confirm the banner is absent. Otherwise re-read your node and edge ids against each other.

## Step 5: Deliver

- **Artifact tools available** (Claude apps, or a Claude Code session with an artifacts server): publish the page as an artifact. If the tool asks for an icon, use a plain word such as `diagram`. Then, if a `declare_capabilities` tool exists, declare `{ "downloads": {} }` on it: the Claude viewer blocks plain downloads and printing, and this capability lets Export PNG and Save HTML save files. Without it the page still works and falls back to showing the image or the HTML to copy.
- **No artifact tool** (other AI tools, plain Claude Code): save the page as a `.html` file with a clear name (e.g. `sd-order-to-cash.html`) and tell the user to open it in a browser. Everything works the same offline.

Then tell the user, briefly:
- click text to edit, drag boxes, + Add step, Connect (click source, then target, Esc to stop)
- edits live only in the open page. To keep them: **Save HTML** for a file they own, or **Copy JSON** pasted back to you so you publish a saved version
- in the Claude viewer, print from a saved HTML file (the viewer blocks printing)
- the assumptions you made (release, warehouse, any `(to confirm)` values)

## Step 6: Saving a version from pasted JSON

When the user pastes JSON copied from the page (it starts with "Rebuild this process-flow-diagram"):
- use it as `DIAGRAM_DATA` as-is. It contains pixel `x`/`y` positions for every box, so the layout comes back exactly as they left it, with their notes
- do not reorder, rename or "clean up" their edits unless asked
- republish (same artifact if possible) or save the file again
