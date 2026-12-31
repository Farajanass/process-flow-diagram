# process-flow-diagram

A Claude Code skill that turns a described SAP business process (purchase order, order-to-cash, goods movement, any workflow) into a live, editable diagram published as a Claude Artifact.

- Edit any box in place
- Drag boxes to reposition them
- Add sticky notes directly in the browser
- No install for viewers: the diagram works as soon as the link opens

Built for walking a stakeholder or a dev team through a process on a call and annotating it as the conversation happens.

## Install

1. Copy the `process-flow-diagram` folder (this repo's content) into `.claude/skills/` of your project, or into `~/.claude/skills/` to use it everywhere.
2. Open Claude Code and describe a process, for example: "Draw the SD order-to-cash flow from sales order to billing".

## Requirements

- Claude Code (skills are a Claude Code feature)
- A Claude setup able to publish Artifacts

## Files

- `SKILL.md`: the skill instructions
- `references/template.html`: the diagram template

## License

MIT
