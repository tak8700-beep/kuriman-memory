# Verify a Pay or Retirement Calculation Basis

## Read the definition before you calculate

- Read the regulation article that defines the calculation basis before you take any figure from a payslip or a summary.

- List every component the definition names, and check each one against the payslip, including each allowance the definition includes or excludes.

- Treat a single payslip line as unconfirmed until the definition says what it contains, because a label such as base salary can already include an allowance.

- State the basis you used in the answer, with each component and its amount, so the user can see what went into the figure.

## Recompute and correct before you present

- Recompute the figure from the listed components and compare it with any earlier figure you gave in the same conversation.

- Correct an earlier figure at once when the recomputation differs, and name the component that was missing or wrong.

- Keep the corrected figure and the basis together, so a later summary does not revive the old figure.

- Say what is still unconfirmed when a component has no source, and do not present the result as final until that component is checked.

## Available connectors

- [Google Drive](/opt/hatch/connectors/google_drive/CONNECTOR.md) for the payslip and regulation documents the user stored there.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the user for the current regulation version and the latest payslip when the sources disagree or the version is unclear.

- Show a second scenario with a different retirement date when the date is still undecided, and name the assumption each scenario uses.
