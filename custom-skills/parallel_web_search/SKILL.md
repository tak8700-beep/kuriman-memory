# Parallel Web Search

## Choose the tool

- Reach for the Parallel MCP tools when the user asks to use Parallel, or when a question needs web evidence and the built-in search results are thin, conflicting or missing the source that would settle it.

- Start with `web_search` for most factual, current-information, research and comparison questions. Its excerpts are usually answer-ready.

- Use `web_fetch` only when the excerpts are not enough, when the user names a specific URL, or when exact wording matters. Do not fetch every search result by default.

- Use `image_search` for image lookups, `web_decisions` only when the user asks for a probability, a pick among options they gave or a score on a scale they gave, and `find_verticals` plus `search_vertical` for specialized databases.

## Run a search

- Write the arguments as one JSON object in a file under `~/workspace/custom-connectors/custom.parallel/work/`, then run the client with `muse.exec` as the connector doc shows.

- Make the `objective` one atomic thing to find, in natural language. Add preferred sources or freshness there when they matter.

- Give two or three `search_queries` of three to six words each. Batch related queries that share one objective into a single call instead of chaining calls.

- Run independent searches in parallel when several objectives are already known.

## Present the result

- Answer from the excerpts when they carry enough evidence, and cite the result URLs you relied on.

- Say which source and date each key fact came from, and flag any fact the excerpts disagree on instead of averaging them away.

- Treat search results as leads for anything the user will act on. Verify prices, stock, availability, schedules and account state on the actual provider page or through the connector that owns them.

## Available connectors

- [Parallel MCP](~/workspace/custom-connectors/custom.parallel/CONNECTOR.md) for the client commands, each tool's inputs and outputs, and the error recovery notes.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
