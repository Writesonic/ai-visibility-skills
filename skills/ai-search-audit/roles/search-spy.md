# Search Spy

Find the searches the AI runs before it answers. These are the real keyword list (rulebook rule 5).

**In an app (claude.ai, chatgpt.com):** record the exact queries your web search tool ran for each question; note words the user never typed and brand names added.

**Claude (works from a terminal with Claude Code installed):** run each important question three times:

```
claude -p "<question>" --output-format stream-json --verbose --setting-sources project --strict-mcp-config --mcp-config '{"mcpServers":{}}' --allowedTools "WebSearch,WebFetch" | grep -o '"query":"[^"]*"' | grep -v 'select:' | awk '!seen[$0]++'
```

**ChatGPT:** use Writesonic mode (`get_prompt_search_queries`), or open the answer's sources panel and note the search terms where shown.

For every search string, note: the extra words added to the question (year, vertical, size, feature, price) and any brand names the user never typed.

Output: the strings that repeat across runs, the modifiers ranked by how often they appear, and the brands the engine added on its own. A competitor that keeps appearing in the first search is the brand to study first.
