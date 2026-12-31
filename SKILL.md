---
name: process-flow-diagram
description: Turn a described SAP business process (purchase order, order-to-cash, goods movement, or any other workflow) into a live, editable diagram published as a Claude Artifact. Boxes can be edited in place, dragged to reposition, and sticky notes added directly in the browser — built for walking a stakeholder or dev team through a process on a call and annotating it as the conversation happens. Use whenever someone needs a diagram to explain or walk through an SAP process, especially when they want to adjust or annotate it live during a meeting.
---

# SAP Process Flow Diagram

Produces a self-contained HTML page (published as an Artifact) that renders a process
diagram from a small JSON description. Every box is editable text, every box is
draggable, and a toolbar button adds sticky notes — all client-side, no install,
works the moment the link opens in a browser.

The bundled `references/template.html` already contains the full rendering engine
(layout, SVG connector routing, drag, edit, notes, print). Building a new diagram
means replacing its `DIAGRAM_DATA` object — never rewrite the engine.

## Step 1 — Gather the process

Ask for whatever isn't already given:
- Process name and module (e.g. "SAP MM purchase order", "SD order-to-cash", "EWM goods receipt")
- The ordered steps, with the SAP transaction code and document type for each if known
- Decision or branch points (e.g. "is a vendor already sourced", "does the match pass")
- Where it can fail or loop back (blocked, rejected, reworked)

**Do not invent transaction codes or document types you're not confident about.**
If the user hasn't specified them and you don't know them cold, ask, or leave the
`detail` field to plain business language instead of fabricated tcodes. A wrong
tcode in a meeting undermines the whole diagram.

## Step 2 — Map to the grid

The layout is a simple grid, not a free-form canvas:
- **Columns** = sequence/stage, left to right. The main flow lives in column order.
- **Row 0** = the main spine — the steps that happen in the normal, no-exceptions path.
- **Row 1, 2...** = branches below the step they hang off (decision points, alternate
  paths, error/rework outcomes).

Look at the bundled example in `references/template.html` (a full SAP MM purchase
order flow: PR → sourcing decision → optional RFQ → PO → GR → IR → three-way match →
payment, with a blocked/rework branch) before building a new one — it demonstrates
every pattern below in a working diagram.

Assign each node a `type`, which drives both color and meaning:
| type | use for |
|---|---|
| `trigger` | the event that starts the process (amber) |
| `decision` | a branch point, rendered as a pill (amber) |
| `process` | a normal step (blue tint) |
| `hero` | the one document/step everything else refers back to — use once per diagram (solid blue) |
| `success` | the end state when everything goes right (green) |
| `error` | a blocked/rejected/failure state (red) |

Zones are optional vertical bands (e.g. "Procurement" / "Warehouse" / "Finance")
defined by a column range — use them when the steps naturally group by department
or system, skip them for a simple linear process.

## Step 3 — Build the diagram

1. Copy `references/template.html` to a new file.
2. Set the static `<title>` tag at the top of the file to match `meta.title` — the
   page's JS also sets `document.title` at runtime, but the Artifact publish step
   reads the static tag before any script runs, so both need to agree.
3. Replace the `DIAGRAM_DATA` object only:
   - `meta`: eyebrow (module/context line), title, subtitle, footnote
   - `zones`: optional column-range bands
   - `nodes`: `{ id, col, row, type, title, short, detail }` — `detail` is optional,
     plain text with `\n` for line breaks, keep it to 2-4 short lines (tcode, doc
     type, doc number pattern, one line of what it captures). `short` is an optional
     abbreviation used in the bottom summary strip (defaults to `id` uppercased) —
     set it explicitly for row-0 nodes whenever the id isn't already a clean label.
   - `edges`: `{ from, to, kind, label }` — `kind` is `main` (normal flow),
     `branch` (off a decision), `evidence` (dashed reference line, e.g. into a
     three-way-match check), or `reject` (failure/rework path). `label` is optional
     ("Yes" / "No" / "match" / "no match" / short rework note).
   - `glossary`: optional table of `{ step, tcode, doc, note }` rows for a reference
     table under the diagram — good for anything with more than ~4 steps.
3. Leave everything else (CSS, layout engine, drag/edit/note JS) untouched — it's
   generic and handles arbitrary node counts and positions automatically. Only reach
   into the routing logic if a specific connector needs an explicit `waypoints`
   override (rare — the auto-router handles same-row, branch-down, and branch-up
   cases on its own).
4. Publish with the Artifact tool. Favicon: pick one emoji that fits the process
   (e.g. 🧾 for procurement, 📦 for logistics, 💳 for finance).

## Step 4 — Tell the user what they can do with it

Mention, briefly:
- Click any box's title or detail text to edit it in place
- Drag a box to reposition it — connectors follow automatically
- "+ Add note" drops a sticky note anywhere on the canvas for live annotation
- "Export PNG" downloads just the diagram itself (boxes, connectors, notes — no
  header, toolbar, or glossary) as an image, sized at 2x for sharing/embedding
- "Print / PDF" captures the whole page — title, diagram, and glossary — at the
  state it's in when clicked
- None of this persists after the tab closes or reloads — it's a live working
  surface for the meeting, not a saved document. If they want to keep the result,
  print/export before closing, or ask to have the diagram rebuilt from the final
  state as a new artifact.
