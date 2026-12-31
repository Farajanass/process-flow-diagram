# process-flow-diagram

A Claude skill that turns a described SAP business process (order-to-cash, procure-to-pay, returns, stock transfer, any workflow) into a live, editable diagram you can change during a meeting.

- Edit any text in place, drag boxes, arrows reroute around other boxes
- Add steps, connect or disconnect boxes, remove boxes, drop sticky notes
- Save HTML: a standalone file with every change, to keep or send to the client
- Copy JSON: paste it back to Claude to rebuild a saved version, exactly as you left it
- Export PNG for slides and emails, Print / PDF from the saved file
- A glossary table of transactions and document types under the diagram
- A visible warning if the diagram data is inconsistent (unknown ids, overlapping boxes)

Built for SAP functional consultants walking a stakeholder or dev team through a process on a call. The skill tells Claude to ask for the release (ECC or S/4HANA), the warehouse setup and the audience, and never to invent transaction codes: anything uncertain is marked `(to confirm)`.

## Install

**Claude Code**
Copy this folder into `.claude/skills/process-flow-diagram/` in your project, or into `~/.claude/skills/` to use it everywhere. Then ask, for example: "Draw the SD order-to-cash flow with credit block, S/4HANA, for a business workshop".

**Claude apps (claude.ai, desktop)**
Zip this folder and upload it as a skill in Settings, under Capabilities (Skills). Claude publishes the diagram as an artifact.

**Any other AI tool**
Give the tool `SKILL.md` and `references/template.html`, then ask for your process and for "the complete HTML file". Save the answer as a `.html` file and open it in your browser. Everything works offline.

## Files

- `SKILL.md`: instructions for the AI
- `references/template.html`: the diagram engine, with a working SAP MM procure-to-pay example

## Tested on

SAP MM procure-to-pay, SD order-to-cash with credit block and order-related billing, SD customer returns with quality decision, and MM plant-to-plant stock transport order. Checks cover arrow routing (no arrow through a box), labels off boxes, edits, drag, add/connect/remove, Save HTML and Copy JSON round trips, PNG export, and behaviour inside the sandboxed Claude viewer.

## License

MIT
